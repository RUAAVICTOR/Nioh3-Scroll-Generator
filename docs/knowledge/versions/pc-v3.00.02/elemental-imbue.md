# Nioh 3 PC v3.00.02 Elemental Weapon Imbue Damage & Override Mechanics (Developer Reference)

> **Tested version**: `Nioh3.exe` (PC `v3.00.02` / `FILEVERSION 3.0.2.0`)  
> **Evidence basis**: Read-only live process memory table extraction + x64 disassembly + Dojo hardware execution breakpoint split capture (`0x68E823`, `0x68476C`; no game code patching or save writes).  
> **Player guide**: [武器属性赋予伤害计算与覆盖机制玩家指南](elemental-imbue-player.md) · **Version index**: [PC v3.00.02 knowledge base](README.md)

---

## 1. Core Elemental Damage Settlement (`Nioh3.exe + 0x68476C`)

### 1.1 Base elemental damage generation (`0x685590 .. 0x6855D4`)
Inside the main damage settlement function `0x68476C` (direct caller `0x92F1C3: call 0x68476c`, return RVA `0x92F1C8`, `rcx = rdi = attack`, held in `r14`):

```asm
00685590: cmp      byte ptr [rbp + 0x528], bl
00685596: jne      0x6855a0
00685598: cmp      byte ptr [rbp + 0x530], bl
0068559E: je       0x6855df
006855A0: movd     xmm1, dword ptr [r14 + 0x18]    ; attack->imbue_pct (integer %)
006855A6: movaps   xmm0, xmm8                      ; 1.0f
006855AA: cvtdq2ps xmm1, xmm1
006855AD: mulss    xmm1, dword ptr [rip + 0x387110b] ; * 0.01f
...
006855CC: mulss    xmm1, xmm0
006855D0: mulss    xmm1, xmm6                      ; * base_elem_motion_scaled ([rbp+0xe0])
006855D4: movss    dword ptr [rsp + 0x60], xmm1    ; base_elem_dmg -> [rsp + 0x60]
```

- `attack + 0x18` (`int32`) stores the unified elemental imbue percentage integer (e.g. `33` = `33%`).
- Physical and elemental channels then accumulate into independent positive-additive / negative-multiplicative pools (`+0x59B2C4`):
  - Physical pool `pool1_phys`: `[rbp + 0x20]` (`0x68E227` → `[r14 + 0x224]`)
  - Elemental pool `pool2_elem`: `[rbp + 0x48]` (`0x68E233` × `xmm13` → `[r14 + 0x228]`)
- Final clamped writeback (`0x68E7B3 .. 0x68E81A`, clamped `>= 0` via `0x6DF6C0`):
  - `[r14 + 0x224]`: physical damage (`phys`)
  - `[r14 + 0x228]`: elemental damage (`elem`)
  - `[r14 + 0x218]`: total damage (`phys + elem`)
  - `[r14 + 0x220]`: ki damage (`ki`)

### 1.2 Motion-value divergence: active imbue buff vs weapon affix (`0x684E24 .. 0x684F8F`)
```asm
00684E24: mov      r8, qword ptr [r14 + 0x190]     ; attack motion record
00684E2B: mov      ecx, dword ptr [r14 + 0x13c]    ; attack flags
00684E32: movsx    eax, word ptr [r8 + 0x10]       ; xmm0  = motion_phys (int16)
00684E3B: movsx    eax, word ptr [r8 + 0x12]       ; xmm11 = motion_elem (int16)
...
00684E77: bt       ecx, 0x18                       ; bit 24: global scaling table root+0x408
00684E7B: jae      0x684f47
...
00684F47: bt       ecx, 0x1c                       ; bit 28: set ONLY by active imbue buff (0x4EF6EA)
00684F4B: jae      0x684f5a                        ; weapon affix skips override -> keeps motion_elem
00684F4D: movaps   xmm11, xmm0                     ; active buff overrides motion_elem with motion_phys!
...
00684F7B: movss    dword ptr [rbp + 0x88], xmm0    ; physical base
00684F8F: movss    dword ptr [rbp + 0x10], xmm0    ; elemental base (from xmm11 * xmm10)
```

- **Active imbue buffs** set bit 28 (`0x4EF6EA: bts dword ptr [r15 + 0x13c], 0x1c`), forcing `motion_elem := motion_phys` at `0x684F4D`.
- **Weapon imbue affixes** do **not** set bit 28, so elemental damage scales off the move's independent `motion_elem` (`[r8 + 0x12]`). Code does not enforce `motion_elem < motion_phys` globally; it depends on each move record.
- On the bit 24 global scaling branch (`0x684E77..0x684F40`), `root + 0x408` (101 rows, stride `0x40`) has a constant `+0x10 / +0x0c` ratio of **`0.6000`** (`0.60 / 1.00` or `0.66 / 1.10`), with an additional `0xE8EC` (`0.60`) multiplier when `0x684F0B` matches.

---

## 2. Four-Tier Mutually Exclusive Priority (`0x4EF68C..0x4EF7A9` / `0x3DD2CE..0x3DD3CE`)

At `0x4EF9F6..0x4EFA13`, `[rsp + 0x50]` (`elem_pct`) is copied verbatim into `[r15 + 0x18]` (`attack + 0x18`). Selection is strictly mutually exclusive:

| Priority | Predicate | `elem_type` source | `elem_pct` (`attack + 0x18`) | Notes |
|---:|---|---|---|---|
| 1 | `status + 0x188 & 2` | `status + 0x18c` | Special override channel | Highest priority |
| 2 | `status + 0x2eb4 != -1` | `status + 0x2eb4` | **`status + 0x2ebc`** (`buff->+0xb0`) | Active imbue buff (`vtable 0x3DCCFA8`: Onmyo talismans, 幻缠之法, Living Weapon); sets bit 28 and **jumps directly to `0x4EF7A9`**, skipping weapon affixes |
| 3 | `modifiers + 0x788 > 0` | `modifiers + 0x78c` / `+0x790` (toggled by bit `0x200000000000`) | **`modifiers + 0x788`** | Dual-element / special modifier imbue |
| 4 | `0xA9D0FC(stats, slot) != -1` | `0xA9D0FC` | **`0xAC7CD8(stats, slot)`** (`weapon_info[slot] + 0x1c`) | Single-element weapon affix (`weapon_info` at `stats + 0x24 + slot * 0x40`) |

---

## 3. Active Imbue Buff Class (`vtable 0x3DCCFA8`) & All Callers

### 3.1 Construction & modifier sync
- **Constructor**: `0x22F9A3C` (sole `.text` reference to `vtable 0x3DCCFA8` at `0x22F9A63`):
  - `buff + 0xa8` / `+0xac`: primary / secondary `elem_type`
  - `buff + 0xb0`: integer `imbue_pct`
  - `buff + 0xb8`: float scale (`1.0f` for both Onmyo talismans and 幻缠之法)
- **Status sync (`vtable + 0xe8` = `0x23175B4`, called at `0x355C89`)**: writes `buff + 0xa8/+0xac` to `status + 0x2eb4/+0x2eb8` and `buff + 0xb0` to `status + 0x2ebc/+0x2ec0`.

### 3.2 Same- vs cross-element replacement (`0x2308208` `add_imbue_2`)
At `0x2308276 .. 0x23082AC`:
1. Fetches the active weapon imbue buff via `0xAB6228`.
2. Compares existing `elem_type` (`vtable + 0xc0`) against new `elem_type` (`esi`):
   - **Different element (`eax != esi`)**: unconditionally overwrites the active buff.
   - **Same element (`eax == esi`)**: compares existing remaining duration `[rbx + 0x20]` against new duration `xmm6`; **if remaining duration > new duration, returns `false` without overwriting**.

### 3.3 Complete caller inventory of `0x2308208` (`add_imbue_2`) & `0x2308304` (`add_imbue_3`)

| Call RVA | Source | Table / Parameter | `imbue_pct` (`r9d`) | Base Duration (ticks, `60 = 1s`) |
|---|---|---|---|---|
| `0x573E34` | **Onmyo talismans (召火/召水/召风/召雷符)** inside `0x56DFF8` | `root + 0x1e0` (stride `0x2c`, rows `138..141`) | **`30 + floor(OnmyoPower / 100)`** (uncapped) | **`1800 + 0.05 * OnmyoPower`** (`30.0s + OnmyoPower / 1200`) |
| `0x25E4736` | **Ninja skill 幻缠之法** (`0x25EC518 → 0x25E4668`) | `root + 0x7a8` (stride `0x2c`, idx `262..267`) | Fixed **`15`** | Fixed **`300`** (`5.0s`) |
| `0x230365E` | **Living Weapon / Guardian Spirit permanent imbue** (`0x23034E4 → 0x2308304`) | `root + 0x230` key `0x2BAC` (`idx = 3025`) | Fixed **`75`** | Permanent |
| `0x22D5EB3` | Wind imbue trigger | `root + 0x230` keys `0x761A` / `0x91E9` | Fixed **`50`** | Fixed **`1800`** (`30.0s`) |
| `0x9380E3` / `0x938165` | Hit/transfer imbue | Immediate `0x1E` | Fixed **`30`** | `[rax + 0x194]` / `[rax + 0x24]` |
| `0x3E177A` | Skill/action param imbue | `0x396378` struct `+0x154/+0x158/+0x15c` | Dynamic | Dynamic |
| `0x228AE5E` | Sync / minimal imbue | Immediate `1` | `1` | Decoded field |

---

## 4. Native Table Dumps & Weapon Affix Pass-Through

### 4.1 Onmyo talisman scaling (`0x56E197..0x56E2A4`, `0x573D99..0x573DB6`)
- `0x56E197`: `cmp dword ptr [r13 + 0x20], 2` (`2` = Onmyo Magic Power)
- `0x56E1C0`: `mov r8d, dword ptr [rcx + 0x1c4]` (live player `stats + 0x1c4`)
- `0x56E1F2..0x56E214`: `r11d = trunc(float(([r13 + 0x0c] // 100) * OnmyoPower) * 0.01f)`
- `0x573D99..0x573DB6`: `imbue_pct = trunc(float([r13 + 0x08]) * xmm9) + r11d` (`xmm9 = 1.0f`)

`root + 0x1e0` (707 rows, stride `0x2c`) selected rows:

| Row | `id` | `type` | `base(+0x08)` | `scale(+0x0c)` | `dur_base(+0x14)` | `dur_scale(+0x18)` | `stat(+0x20)` | Notes |
|---:|---|---:|---:|---:|---:|---:|---:|---|
| `138` | `0x3AE8` | `3` (Fire) | `30` | `100` | `1800` | `5` | `2` (Onmyo) | 召火符 |
| `139` | `0xE208` | `4` (Water) | `30` | `100` | `1800` | `5` | `2` (Onmyo) | 召水符 |
| `140` | `0x32CC` | `452` (Wind) | `30` | `100` | `1800` | `5` | `2` (Onmyo) | 召风符 |
| `141` | `0x1E09` | `5` (Lightning) | `30` | `100` | `1800` | `5` | `2` (Onmyo) | 召雷符 |
| `197..200` | `0x70DB` etc. | `3/4/452/5` | `30` | `100` | `3600` | `0` | `2` (Onmyo) | 60s variant |
| `17..21` | `0x39DC` etc. | `3/4/452/5` | `50` | `0` | `1800` | `0` | `0` (None) | Fixed 50% imbue |

### 4.2 幻缠之法 table (`0x25EC518..0x25EC5B5` → `root + 0x7a8`)
Maps `[rax + 8]` element ID to `root + 0x7a8` keys: Fire(`0`)→`0x284` (`idx=262`), Water(`1`)→`0x1CE` (`idx=263`), Lightning(`2`)→`0x13C` (`idx=264`), Wind(`0x16`)→`0x30F` (`idx=265`), Elem3→`0x047` (`idx=266`), Elem4→`0x082` (`idx=267`). All 6 rows share `val(+0x00) = 15`, `dur(+0x0c) = 300` (`5.0s`).

### 4.3 Weapon imbue affix pass-through (`0x6FD1C8 → 0x6FDF4F..0x6FDF62`)
In `0x6FD1C8` (called from `0x3176AA` with `r8d = [rax+4] + [rax+8]` = final scaled integer affix value `N` in `esi`), all 6 single-element imbue affix branches (Fire `0x1BDBAD2`, Water `0x1BDD071`, Lightning `0x6FDF4F` / prefix `0xBB6D`, Wind `0x1BDD7F9`, Elem3 `0x1BE06F4`, Elem4 `0x1BDEB1E`) converge at `0x6FDF56` and execute `mov dword ptr [rax + 0x1c], esi` with **no lookup curve**. Each branch guards `cmp dword ptr [rax + 0x18], -1` so only the first single-element affix on a weapon applies.

---

## 5. Live Dojo Verification (Hardware Breakpoint at `0x68E823`)

Target: isolated Dojo actor (`key = 0x93457`, `hp_max = 95364`), same mid-stance light attack:

| Test Case | Live `stats+0x1c4` (Onmyo) | Derived `attack+0x18` | Live `phys` (`+0x224`) | Live `elem` (`+0x228`) | Live `total` (`+0x218`) | Live `ki` (`+0x220`) | Check |
|---|---:|---:|---:|---:|---:|---:|---|
| Baseline (no imbue) | `300..399` | `0` | `377.00` | `0.00` | `377.00` | `57.65` | Baseline |
| Fire Talisman (before leveling Magic) | `300..399` | `33` | `377.00` | **`124.00`** | `501.00` | `57.65` | `377 × 0.33 = 124.41 → 124` exact |
| Fire Talisman (after leveling Magic) | **`449`** | `34` | `377.00` | **`128.00`** | `505.00` | `57.65` | `377 × 0.34 = 128.18 → 128` exact |
| 幻缠之法 | `449` (unused) | `15` | `384.00` (incl. 1-stack 千手千变) | **`31.00`** | `415.00` | `57.65` | Duration `6.93s ≈ 5.0×1.392`; `31/(384×0.15)≈0.54` open for Fire-ninjutsu re-check |
| Weapon Star Imbue Wind `+58` (Switchglaive) | — | `58` | `233.00~237.00` | **`71.00~72.00`** | `304.00~309.00` | `80.71` | `71/233 = 30.5%` → `k = motion_elem/motion_phys ≈ 0.525` |
