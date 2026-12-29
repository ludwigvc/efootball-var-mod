# eFootball VAR Mod 1.1.4 — Installation

How the mod works: **HOW_IT_WORKS.md**. Bug reports: **BUG_REPORT.md**.

---

## 0. Which download is which

| Download | From | What is in it |
|---|---|---|
| **eFootball_VAR_Mod_v1.1.4.zip** — **the mod** | GitHub releases of the mod (link in the first post of the Evoweb thread) | `efootball_var.lua`, `efootball_var_menu.lua`, `efootball_var.ini`, `goal_line_test.lua` (alston2016), `var_overlay.addon64`, `reshade-var`, `content\efootball_var` |
| **VAR.zip** (optional) | MaiconCosta222's thread | only the VAR room scenes: `VAR\Scenes` and `VAR\modules\FoulScenes.lua` |

If you only have `Scenes` and `FoulScenes.lua`, you downloaded VAR.zip, not the mod: the three
`lua.module` lines of step 2 refer to files of the mod's zip.

---

## 1. Requirements

**Required**
- **SP Football Life 2027** (PC, Windows), with or without update **27.1.2** (both `FL_2027.exe`
  versions are supported; see step 4 for Goal Line Test on 27.1.2).
- **Sider 7.3.3 – 7.4.x** (tested in game with 7.3.3, the Sider of SP Football Life 2027; Sider 7.4.1
  supported since 1.1, checked on its code; a user's screenshot shows it working on Sider 7.4.3).
- **ReShade 6.x with full add-on support** (the installer variant "with full add-on support"; tested
  with ReShade 6.9.0), installed on the game's `FL_2027.exe` (DirectX 11).

**Optional** (not included: download them from their authors; see [section 5](#5-optional-mods))
- **Scenes & VAR** by MaiconCosta222: the VAR room cutscene. The old "Scenes & VAR 0.1 FIX" link is
  dead; use his **VAR.zip** (VAR scenes only), see [section 5](#5-optional-mods).
- **MatchCinematics** by MaiconCosta222: the referee at the pitch-side monitor and the card scenes.
- **Offside VAR** by Kris1982: the offside line in the VAR replay and the wall on the goal line.
- **handball.lua** by distinghamm_joulie: handball penalties reviewed by the VAR.

**Included:** Goal Line Test by alston2016 (`goal_line_test.lua`), the goal-line part of the mod.

---

## 2. What is in the package

| Package folder / file | Goes to (the game folder is the one with `FL_2027.exe`) |
|---|---|
| `var_overlay.addon64` | next to `FL_2027.exe` |
| `reshade-var\` (Shaders, Textures) | next to `FL_2027.exe` |
| `SiderAddons\modules\efootball_var.lua` | the game's `SiderAddons\modules\` |
| `SiderAddons\modules\efootball_var_menu.lua` | the game's `SiderAddons\modules\` |
| `SiderAddons\modules\efootball_var.ini` | the game's `SiderAddons\modules\` |
| `SiderAddons\modules\goal_line_test.lua` | the game's `SiderAddons\modules\` |
| `SiderAddons\content\efootball_var\` | the game's `SiderAddons\content\` |
| `SiderAddons\livecpk\VAR_Scenes\README_Scenes_and_VAR.txt` | only a note: where Scenes & VAR goes |
| `source\` | source code of the ReShade add-on (not needed to play) |
| `*.md`, `*.txt` | documentation (not needed to play) |

---

## 3. Install

> Close the game first. Make a copy of `SiderAddons\sider.ini` and of `ReShade.ini` (next to
> `FL_2027.exe`) before you start.

**Step 1 — Copy the files.** Copy `var_overlay.addon64`, `reshade-var` and `SiderAddons` from the
package into the game folder and **merge** the folders when Windows asks.

**Step 2 — Edit `SiderAddons\sider.ini`** (inside `[sider]`). Check that these lines are there:

```ini
livecpk.enabled = 1
match-stats.enabled = 1
lua.enabled = 1
luajit.ext.enabled = 1
```

Then add the module lines. Order matters:

```ini
; EARLY in the list, before any menu module (MenuServer, SorterMenu...):
lua.module = "efootball_var_menu.lua"

; ... your other lua.module lines ...

; NEAR THE END of the list, in this order:
lua.module = "offside.lua"          ; only if you use Offside VAR (Kris1982)
lua.module = "goal_line_test.lua"
lua.module = "efootball_var.lua"
```

`efootball_var_menu.lua` must come before the menu modules, otherwise the VAR+GLT row does not appear
in General Settings. `goal_line_test.lua` must come before `efootball_var.lua`.

**Step 3 — ReShade search paths.** Open `ReShade.ini` (next to `FL_2027.exe`), section `[GENERAL]`, and
add the mod's folders at the end of the two lines, after a comma. Example:

```ini
EffectSearchPaths=.\reshade-shaders\Shaders\**,.\reshade-var\Shaders
TextureSearchPaths=.\reshade-shaders\Textures\**,.\reshade-var\Textures
```

You can also do it in the game: ReShade overlay (Home key) > **Settings** > **Effect search paths** /
**Texture search paths**. The add-on switches the **VarOverlay** effect on by itself. If you use an
anti-aliasing effect (FXAA, SMAA...), keep **VarOverlay after it** in the effect list.

**Step 4 — Start the game** and check:
1. ReShade overlay > tab **Add-ons**: **VAR Overlay** is in the list and enabled.
2. **General Settings** before a match: the **VAR+GLT** row is there (On).
3. `SiderAddons\content\efootball_var\efootball_var.log`: the first lines say
   `eFootball VAR Mod v1.1.4 (build 1.1z30)` and which optional mods were found.
4. **Goal Line Test**: if the mod's page in the Sider overlay starts with
   `!! Goal Line Test is NOT loaded`, the `lua.module = "goal_line_test.lua"` line is missing or comes
   after `efootball_var.lua`. Without it the VAR works, but the referee never makes goal-line errors
   for the VAR to correct (no ghost goals).
   **FL27 update 27.1.2:** its `FL_2027.exe` has one more section, and Goal Line Test v6.1 alone stops
   with `Disabled - FL27 signature D8`. Since 1.1.2 `efootball_var_menu.lua` lets it start on that
   exe, if `lua.module = "efootball_var_menu.lua"` comes **before** `lua.module = "goal_line_test.lua"`
   (as in step 2). If the mod's page says `!! Goal Line Test v6.1 did not start on this FL_2027.exe
   (update 27.1.2)`, fix that order and restart the game.
5. **ReShade add-on**: if the mod's page starts with `!! ReShade add-on NOT loaded`, ReShade is not the
   variant "with full add-on support", or `var_overlay.addon64` is missing or of another version. The
   VAR still works, but without its graphics.
6. **VAR cutscene**: a line `-- Optional: VAR cutscene OFF` means the VAR scenes were not found in any
   `cpk.root` folder; `!! VAR cutscene OFF: another module already uses its hook` means FoulScenes.lua
   is loaded (section 5).

### Updating

- **From 1.1.3 or 1.1.2:** close the game and replace only `SiderAddons\modules\efootball_var.lua` with the
  one of this package. Nothing else changed: settings, graphics and `sider.ini` stay as they are.
- **From 1.1.1, 1.1 or 1.0 Stable:** close the game and replace `SiderAddons\modules\efootball_var.lua`
  **and** `SiderAddons\modules\efootball_var_menu.lua` with the ones of this package. Settings,
  graphics and `sider.ini` stay as they are (only check that `efootball_var_menu.lua` comes before
  `goal_line_test.lua`). Check that `goal_line_test.lua` is in `SiderAddons\modules` and loaded by
  `sider.ini` (step 2).

---

## 4. The first start and the first match

- The mod creates `SiderAddons\content\efootball_var\efootball_var.log` and adds any missing setting to
  `efootball_var.ini`.
- **With Scenes & VAR**, at the first match the mod builds its copies of the VAR room (the room raised
  so that players at the centre spot are not seen inside it, the officials, the wall panel and the
  screens). Each room variant takes about 25 MB in `content\efootball_var\room\`. The files of
  Scenes & VAR are never changed.
- The theme graphics are prepared a few seconds after the game starts (you may notice a short hitch
  in the menu).
- **Goal Line Test** is set by the mod at every match (`goal_line_errors_cm` in `efootball_var.ini`).
  If you want to use Goal Line Test's own keys in the Sider overlay, set `goal_line_errors_cm = 0`.

---

## 5. Optional mods

Download them from their authors and install them following their instructions. Then:

| Mod | Folder | `sider.ini` |
|---|---|---|
| **Scenes & VAR** or **VAR.zip** (MaiconCosta222) | best `SiderAddons\livecpk\VAR_Scenes` (since 1.1.1 any `cpk.root` folder works) | `cpk.root = ".\livecpk\VAR_Scenes"` |
| **MatchCinematics** (MaiconCosta222) | `SiderAddons\livecpk\MatchCinematics` | `cpk.root = ".\livecpk\MatchCinematics"`, **below** the VAR_Scenes line |
| **Offside VAR** (Kris1982) | its files (module, add-on, `reshade-offside`, wall model in `livecpk\root`) | `lua.module = "offside.lua"` before `goal_line_test.lua`, and its `cpk.root = ".\livecpk\root"` |
| **handball.lua** (distinghamm_joulie) | `SiderAddons\modules\handball.lua` | `lua.module = "handball.lua"` |

The order of the `cpk.root` lines used in the tests:

```ini
cpk.root = ".\livecpk\VAR_Scenes"
cpk.root = ".\livecpk\MatchCinematics"
cpk.root = ".\livecpk\root"
```

**VAR.zip** (MaiconCosta222, the VAR scenes only; link in the Evoweb thread of this mod). Inside the zip
the scenes are in `VAR\Scenes\common\...`. Two ways, both fine since 1.1.1:
- recommended: copy the **content** of `VAR\Scenes` (the folder `common`) into
  `SiderAddons\livecpk\VAR_Scenes\`, so that you get `SiderAddons\livecpk\VAR_Scenes\common\demo\...`,
  and use `cpk.root = ".\livecpk\VAR_Scenes"`;
- or keep the zip's own layout (`SiderAddons\Scenes\common\...` with `cpk.root = ".\Scenes"`).

Do **not** add `lua.module = "FoulScenes.lua"` from VAR.zip (nor its `copy to sider.ini.txt` module line):
eFootball VAR Mod already changes the game's scene lists itself, on the same spot. If FoulScenes.lua is
loaded first, the mod's page in the Sider overlay shows a `!!` line: remove that `lua.module` line and
keep only the `cpk.root` line.

With Offside VAR also add `.\reshade-offside\Shaders` and `.\reshade-offside\Textures` to the ReShade
search paths, as its instructions say.

---

## 6. Uninstall

1. Remove from `sider.ini` the lines `lua.module = "efootball_var_menu.lua"`,
   `lua.module = "efootball_var.lua"` and, if you do not use Goal Line Test alone,
   `lua.module = "goal_line_test.lua"`.
2. Remove `.\reshade-var\Shaders` and `.\reshade-var\Textures` from `ReShade.ini`.
3. Delete `var_overlay.addon64`, `reshade-var\Shaders\VarOverlay.fx` and the `var_*.png` files in
   `reshade-var\Textures` (the whole `reshade-var` folder if nothing else is in it),
   `SiderAddons\modules\efootball_var.lua`, `efootball_var_menu.lua`, `efootball_var.ini`,
   `goal_line_test.lua` (if you do not use it alone), the folder `SiderAddons\content\efootball_var`
   and, if present, `var_overlay_hang.txt` next to `FL_2027.exe`.
