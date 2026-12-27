# eFootball VAR Mod 1.1.1 — Reporting a bug

Thank you for reporting: every report with the right files makes the next version better.
The mod writes everything it does in a log, so with the files below the problem can usually be found
without asking you to play the match again.

---

## 1. Before you report

- Check that you have the latest version (first line of `efootball_var.log`:
  `eFootball VAR Mod v1.1.1 (build ...)`).
- Check that the **testing settings are at 0** in `efootball_var.ini` (`card_review_test`,
  `penalty_review_test`, `penalty_line_test`, `offside_check_test`, `goal_line_missed_test`,
  `goal_line_test`) unless you set them on purpose.
- Read **Known limits** in HOW_IT_WORKS.md: the problem may already be known.
- **Do not start the game again before you copy the files**: some of them are rewritten at every start.

---

## 2. Always attach

All paths start from the game folder (the one with `FL_2027.exe`). Put the files in one zip.

| File | Where | Why |
|---|---|---|
| `efootball_var.log` | `SiderAddons\content\efootball_var\` | everything the mod did, second by second |
| `sider.log` | `SiderAddons\` | Lua errors of every module, the list of modules loaded |
| `efootball_var.ini` | `SiderAddons\modules\` | your settings |
| `sider.ini` | `SiderAddons\` | the mods you use and their order |

And a short description (template in [section 5](#5-what-to-write)).

---

## 3. Attach also, depending on the problem

| Problem | Extra files |
|---|---|
| **No VAR graphics**, wrong or broken graphics | `ReShade.log` (next to `FL_2027.exe`), a screenshot of the ReShade overlay's **Add-ons** tab, a screenshot of the graphic |
| **The game freezes** (picture stuck, no crash) | `var_overlay_hang.txt` (next to `FL_2027.exe`, written by the add-on when no frame is drawn for 3 seconds) |
| **The game crashes** | the crash dump, if Windows saved one: `FL_2027.exe.<number>.dmp` in `%LOCALAPPDATA%\CrashDumps` (type it in the Explorer address bar) or in the game's `CrashDumps` folder. Take the one with the time of the crash. |
| **The VAR+GLT row is missing** in a menu | `menu_requests.log` (`SiderAddons\content\efootball_var\`) and the name of the mode and of the page |
| **A wrong decision** (a goal disallowed or given wrongly, a wrong penalty, card or restart) | the **minute** of the match and, if you can, a **video** or screenshots |
| **Something in the VAR room or at the monitor** | which optional mods you use (Scenes & VAR, MatchCinematics) and their versions |

---

## 4. For hard bugs: detailed logs

When the normal log is not enough (the problem comes back but is not clear), switch on the detailed
logs:

1. Close the game, open `SiderAddons\modules\efootball_var.ini` and set `debug_logs = 1`.
2. Play until the problem comes back.
3. Close the game and attach, besides the files of section 2, from `SiderAddons\content\efootball_var\`:
   `state.log`, `files.log`, `comment.log` (they can be large: zip them).
4. Set `debug_logs = 0` again: these files grow quickly.

To make a rare case happen at every chance (for example a red card review or a penalty review), use
the testing settings in HOW_IT_WORKS.md, section 13, "Testing only". A **COM vs COM** match on
**Superstar** difficulty shows many cases in a few minutes. Say in the report which one you used.

---

## 5. What to write

Copy this and fill it in:

```
Mod version (first line of efootball_var.log):
Game: SP Football Life 2027, Sider version, ReShade version:
Mode (Exhibition / Master League / League / Cup / Become a Legend), competition, teams:
Difficulty and match time:
Optional mods: Scenes & VAR / MatchCinematics / Offside VAR / handball.lua (which ones, which version):
Settings you changed in efootball_var.ini:

What happened (minute of the match, and the time on your clock if you know it):
What you expected:
Does it happen again? How do you make it happen?
Attached files:
```

The time on your clock helps: every line of the log starts with it.

---

## 6. Where to send it

Post it in the mod's thread on **Evoweb**, with the zip attached or linked, or contact the author
(Gigilgrafico) on Evoweb or through luigicascella.it.

Feedback and ideas are welcome too, not only bugs: what feels wrong compared with real football,
what you would like the VAR to do, how often the referee errors should happen.

---

## 7. Privacy

The logs contain only data about the game and the mod. Paths in `sider.log` and `ReShade.log` can
include your Windows user name (for example `C:\Users\Name\...`): edit it out before posting if you
prefer. The mod has no network access and sends nothing anywhere.

---

## 8. Not caused by the VAR mod (seen during the tests)

- **League, COM vs COM**: every match is recorded twice (the game also simulates it). With Coach Mode
  on the user's side the match is recorded once. Same with VAR+GLT Off.
- **RealAddedTime**: a goal in the very last second of a half can end the half in the same frame.
- **Master League**: a crash while advancing the calendar, in the game's own database code (a squad
  entry pointing to a player slot that now holds another player), with no match running.
