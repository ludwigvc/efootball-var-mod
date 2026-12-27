# eFootball VAR Mod 1.1.3

**VAR and goal-line technology for SP Football Life 2027** (Sider 7.3.3 – 7.4.x + ReShade)
Free mod · version 1.1.3 · December 2026

The VAR checks **offside goals, penalties, red cards, second yellow cards and goal-line decisions**,
and it can also **confirm** the referee, as it often happens on TV. Every graphic is in the style of
the competition you are playing, and with the optional cutscene mods you get the VAR room or the
referee at the pitch-side monitor. The game's decision is changed for real: a disallowed goal leaves
the score and the statistics, a missed penalty or card is given, play restarts the right way.

| Document | What is in it |
|---|---|
| **README.md** (this file) | who made the mod, terms, compatible mods, credits |
| **HOW_IT_WORKS.md** | what the mod does, every case in which the VAR steps in, every setting of the ini |
| **INSTALL.md** | requirements, installation, uninstall |
| **BUG_REPORT.md** | what to attach when you report a bug |
| **CHANGELOG.txt** | what changed in each version |
| **COMPETITIONS.txt** | every competition with its graphics and goal-line technology |
| **LICENSE.txt**, **AI_DISCLAIMER.txt** | terms of use, use of AI |

**Two downloads, do not mix them up.** The mod is the zip from the GitHub releases
(`eFootball_VAR_Mod_v1.1.3.zip`): it has `efootball_var.lua`, `efootball_var_menu.lua`,
`goal_line_test.lua`, the ReShade add-on and the graphics. MaiconCosta222's **VAR.zip** is a different,
optional download with only the VAR room scenes (`Scenes` and `FoulScenes.lua`): it is not the mod.
INSTALL.md, section 0.

---

## A. Who made it

- **Gigilgrafico** (Luigi Leonardo Cascella): the mod, its idea, design and graphics, tests in game.
- **alston2016**: the **goal-line technology** part, with his **Goal Line Test** (included in the
  package as `goal_line_test.lua`, his work, unchanged) and the research on goal-line decisions done
  together.

---

## B. Work in progress: your feedback makes it better

This mod is **always in development**. It is made by one person and tested on one PC: it cannot cover
every setup, every mode and every situation of a football match.

- Some features are **not yet confirmed in game**: HOW_IT_WORKS.md and CHANGELOG.txt mark them
  clearly. They are included and checked with automated tests, but nobody has seen them in a match yet.
- Settings, defaults and behaviour can change from one version to the next.
- **Please tell me what you see.** A bug, a decision that does not look right, a case the VAR should
  review, how often the referee should be wrong, an idea: every piece of feedback helps.
  For bugs, BUG_REPORT.md says which files to attach so that I can find the cause.
- Post in the mod's thread on **Evoweb**, or contact me on Evoweb or through luigicascella.it.

---

## C. Free, always: no paywall

eFootball VAR Mod is **free and will stay free**.

**It is not allowed to put it behind a paywall** of any kind: no selling, no Patreon / Ko-fi /
membership tiers, no "early access", no paid Discord roles, no ad-gated or pay-per-download links,
no paid patches or packs that include it. If you paid for this mod, you were scammed: please tell me.

Share the official download link. Full terms in **LICENSE.txt**.

---

## D. Mods it was tested with

"Tested" means: installed and running together with the VAR mod during the author's test matches,
with no conflict seen. It is not a guarantee for every version of every mod.

### Mods the VAR works with directly

| Mod | Author | What it gives to the VAR | Status |
|---|---|---|---|
| **Goal Line Test** v6.1 | alston2016 | the referee's goal-line errors (ghost goals) for the VAR to review; set by the mod at every match | included, tested (FL27 update 27.1.2: see CHANGELOG 1.1.2) |
| **Scenes & VAR** / **VAR.zip** | MaiconCosta222 | the VAR room cutscene | optional, tested (VAR.zip: checked offline, same files) |
| **MatchCinematics** | MaiconCosta222 | the referee at the pitch-side monitor, card scenes | optional, tested |
| **Offside VAR** | Kris1982 | the offside line in the VAR replay, the wall on the goal line | optional, tested |
| **handball.lua** 0.21-R23 | distinghamm_joulie | handball penalties for the VAR to review | optional, supported, **not yet tested in game** |
| **font_server** | Aoba | the font of the competition in the VAR graphics | tested |
| **CustomExhibitionMatch** | — | the competition you choose decides the VAR graphics | tested |
| **FL xG** | Gigilgrafico | same graphic themes as the VAR graphics | tested |

### Other mods loaded together during the tests

- **Sider modules**: RealAddedTime, KickoffToss, TouchSync, teammate_sprint, shot_error_realism,
  gk_humanizer, FoulLogger 3.11.1 (see the note below), A Not-So-Fair Referee 1.0, goalnets, nets,
  BroadCastCam, StadiumCam, camera, turf-evolution, TurfLoader, Shape-turf-loader,
  PostProcessingEditor, MenuServer, SorterMenu, PRDX Body Style Evolved 1.2.0 with PRDX Referee Body
  and Referee Faces (prdx_evolved, prdx_dynamic_tape, prdx_hookfix), kitglobal, kits, SleeveBadge,
  shirt_realism, anthem_jacket, Real_Coach, coreografie, Entrance and Entrance_fix, HalfCinematics,
  stadiums, Scoreboard-Server, referee, audio, omb, movieintro, weather, matchset, SPcolor,
  SPclassics, CommonLib, nesalib, Anti-Cheat, Overlay Hub, Substitution Ticks, FL Monitor.
- **Tested with an earlier test build**: MatchFocus 2.1.11 (its card camera and the VAR's free camera hook
  the game one after the other).
- **livecpk packs**: TelecronacaPardo, Adboard FL26, F4L-SPFP-COP V6, Real Coach, GP JP Animation Mod,
  UltraGraphicsConfig, menu pack, goal nets.
- **ReShade add-ons**: FLGraphics, FL Monitor Overlay, FL xG, GrassDistance, KitFabric, Offside banner
  (Kris1982), SubTicks, Shader Toggler.
- **Other**: ShieldTackleMod, SkillMod.

### Questions that come up often

- **Is ReShade needed?** For the VAR graphics (CHECKING GOAL, DECISION, the goal-line graphic), yes:
  ReShade 6.x with full add-on support. Without it the VAR works the same (reviews, disallowed goals,
  penalties, cards, the VAR room and the replays), only without those graphics. A version that draws
  the graphics with the game itself is being studied.
- **Why are the officials in the VAR room in full match kit, shorts and socks?** The people in the VAR
  room are the match officials of the game: the game gives them the referee kit for the whole match and
  cannot dress them differently in one scene. Long trousers would need another 3D body for the
  referees. In real life it changes from one competition to another: at the 2018 World Cup FIFA had the
  video assistant referees wear the full kit, shorts and socks included, in the room in Moscow; in many
  leagues they wear the referee shirt with trousers.
- **"Disabled - FL27 signature D8"** in the Goal Line Test page: see INSTALL.md, step 4.

### Notes

- **OFFSIDE – The Human Whistle** (alston2016) changes the same offside code of the game as this mod:
  **do not use them together** in this version.
- **FoulLogger 3.11.1**: once, right after a VAR replay, the game crashed inside FoulLogger's own code
  (it read a player that the game had already removed from memory). If you get crashes after VAR
  replays with FoulLogger installed, try without it and tell its author.
- Other mods that change the offside, the goal or the scene lists of the game may conflict. When the
  VAR mod finds a part of the game already changed by another mod, it leaves that part alone and writes
  it in its log.

---

## E. Credits

- **Gigilgrafico** (Luigi Leonardo Cascella): author, concept, design, graphics, testing.
- **alston2016**: Goal Line Test and the goal-line technology part of the mod; partner in the research
  on goal-line decisions; OFFSIDE – The Human Whistle.
- **MaiconCosta222**: Scenes & VAR (VAR room and cutscenes), MatchCinematics (referee at the monitor,
  card scenes) and the FoulScenes technique of changing the game's scene lists, on which the VAR
  cutscene of this mod is based.
- **Kris1982**: Offside VAR, whose wall model draws the offside line in the VAR replays; the free
  camera uses the same controls as his.
- **distinghamm_joulie** (afiqjordan, offlinesmasher): handball.lua (supported, not included).
- **Aoba**: font_server (supported, not included).
- **juce**: Sider.
- **crosire**: ReShade and its add-on API (BSD 3-Clause licence).
- **Rasmus Andersson**: the Inter typeface of the PNG graphics (SIL Open Font License).
- **SmokePatch team**: SP Football Life.
- The **Evoweb** community, and the users who asked for a VAR that also confirms the referee.
- Developed with **Claude** (Anthropic): see AI_DISCLAIMER.txt.

---

This mod is not affiliated with or endorsed by Konami, the SmokePatch team, any league, club,
federation, FIFA or IFAB. Names and logos of competitions belong to their owners.
