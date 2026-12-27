# eFootball VAR Mod

**VAR and goal-line technology for SP Football Life 2027** (Sider 7.3.3 – 7.4.x + ReShade).
By **Gigilgrafico**, with **alston2016** for the goal-line technology part. Free, always.

### [⬇ Download the latest version](https://github.com/ludwigvc/efootball-var-mod/releases/latest)

---

## What it does

The referee in SP Football Life never makes a mistake, so a VAR has nothing to review. This mod
gives the referee realistic errors, with chances you choose, and lets the VAR correct them the way it
works on TV. The game's decision is changed for real: a disallowed goal leaves the score and the
statistics, a missed penalty or card is given, and play restarts the right way.

- **Offside goals:** the assistant keeps the flag down on tight offsides, and the VAR checks the goal
  with a replay frozen on the pass and the offside line, then disallows it. Tight but onside goals are
  checked and confirmed.
- **Penalties:** a penalty the referee missed is given by the VAR; a penalty he gives can be confirmed
  at the pitch-side monitor; a foul placed on the wrong side of the penalty-area line is corrected.
- **Red cards and second yellow cards**, reviewed following the IFAB rules.
- **Goal-line technology** in the competitions that use it in real life; elsewhere the VAR reviews
  ghost goals and goals the referee did not see.
- **VAR room or referee at the monitor**, with the optional cutscene mods: factual decisions in the
  room, judgement calls at the monitor.
- **TV graphics in the style of every competition**, drawn with the game's own font.
- **On/Off in the game:** the VAR+GLT row in General Settings, Master League, Become a Legend, League
  and Cup.

## Requirements

- SP Football Life 2027 (PC), with or without update 27.1.2
- Sider 7.3.3 – 7.4.x with Lua and LuaJIT extensions enabled
- ReShade 6.x with full add-on support

Optional, not included: **Scenes & VAR** and **MatchCinematics** by MaiconCosta222 (VAR room and
referee at the monitor), **Offside VAR** by Kris1982 (offside line in the replays), **handball.lua**
by distinghamm_joulie (handball penalties).

## Install in short

1. Download the zip from [Releases](https://github.com/ludwigvc/efootball-var-mod/releases/latest)
   and copy its contents into the game folder (the one with `FL_2027.exe`), merging the folders.
2. Add the module lines to `SiderAddons\sider.ini`.
3. Add the `reshade-var` folders to the ReShade search paths.
4. Start the game and check that **VAR Overlay** is listed in the ReShade **Add-ons** tab.

Every step, with the exact lines: [INSTALL.md](https://github.com/ludwigvc/efootball-var-mod/blob/main/INSTALL.md).

## Documentation

| File | What is in it |
|---|---|
| [README.md](https://github.com/ludwigvc/efootball-var-mod/blob/main/README.md) | authors, terms, mods it was tested with, credits |
| [HOW_IT_WORKS.md](https://github.com/ludwigvc/efootball-var-mod/blob/main/HOW_IT_WORKS.md) | every case in which the VAR steps in, every setting |
| [INSTALL.md](https://github.com/ludwigvc/efootball-var-mod/blob/main/INSTALL.md) | requirements, installation, uninstall |
| [BUG_REPORT.md](https://github.com/ludwigvc/efootball-var-mod/blob/main/BUG_REPORT.md) | what to attach when something goes wrong |
| [CHANGELOG.txt](https://github.com/ludwigvc/efootball-var-mod/blob/main/CHANGELOG.txt) | what is in each version |
| [COMPETITIONS.txt](https://github.com/ludwigvc/efootball-var-mod/blob/main/COMPETITIONS.txt) | every competition with its graphics and goal-line technology |

## Feedback and bug reports

The mod is always in development, and some features are not yet confirmed in game (the docs mark
them). Feedback, ideas and bug reports are welcome: post in the mod's thread on **Evoweb** or open an
[issue](https://github.com/ludwigvc/efootball-var-mod/issues), with the files listed in
[BUG_REPORT.md](https://github.com/ludwigvc/efootball-var-mod/blob/main/BUG_REPORT.md).

## Free, no paywall

eFootball VAR Mod is free and must stay free: it may not be sold, put behind a paywall, membership or
early access, or shared through ad-gated links. Share the link to this page. Full terms:
[LICENSE.txt](https://github.com/ludwigvc/efootball-var-mod/blob/main/LICENSE.txt).

## Credits

**Gigilgrafico** (Luigi Leonardo Cascella): author, design, graphics, testing ·
**alston2016**: Goal Line Test and the goal-line technology part ·
**MaiconCosta222**: Scenes & VAR, MatchCinematics ·
**Kris1982**: Offside VAR ·
**distinghamm_joulie**: handball.lua ·
**Aoba**: font_server ·
**juce**: Sider ·
**crosire**: ReShade ·
**SmokePatch team**: SP Football Life ·
the **Evoweb** community.

Developed with AI assistance (Claude by Anthropic) and tested in game by the author: see
[AI_DISCLAIMER.txt](https://github.com/ludwigvc/efootball-var-mod/blob/main/AI_DISCLAIMER.txt).
Not affiliated with or endorsed by Konami, the SmokePatch team, any league, club, federation, FIFA or
IFAB.
