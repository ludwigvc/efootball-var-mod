# eFootball VAR Mod 1.1.4 — How it works

This file explains what the mod does during a match, every case in which it steps in, and every
setting of `efootball_var.ini`. Installation: **INSTALL.md**. Bug reports: **BUG_REPORT.md**.

Each case says whether it was **confirmed in game** by the author or is **not yet confirmed in game**
(included and checked with automated tests, but not seen in a match yet).

---

## Contents

1. [The idea](#1-the-idea)
2. [What each part needs](#2-what-each-part-needs)
3. [Switching it on and off](#3-switching-it-on-and-off)
4. [Goals](#4-goals)
5. [Goal line](#5-goal-line)
6. [Penalties](#6-penalties)
7. [Red cards and second yellow cards](#7-red-cards-and-second-yellow-cards)
8. [The assistant referee's flag](#8-the-assistant-referees-flag)
9. [VAR room or pitch-side monitor](#9-var-room-or-pitch-side-monitor)
10. [Graphics](#10-graphics)
11. [After a decision: score, statistics, highlights](#11-after-a-decision-score-statistics-highlights)
12. [Free camera in the VAR replay](#12-free-camera-in-the-var-replay)
13. [Settings: efootball_var.ini](#13-settings-efootball_varini)
14. [Other files you can edit](#14-other-files-you-can-edit)
15. [Known limits](#15-known-limits)

---

## 1. The idea

In SP Football Life the referee never makes a mistake: the game always knows if there was offside, a
foul or a goal. A VAR only makes sense if the referee can be wrong. So the mod does two things:

1. **It creates realistic referee errors**, with a chance you choose: a tight offside not flagged, a
   penalty not given, a foul placed on the wrong side of the penalty-area line, a ball on the goal line
   judged wrongly, a goal not seen.
2. **The VAR corrects them**, the way it works on TV: the check, the VAR room or the referee at the
   pitch-side monitor, the replay, the graphics, the decision.

The game's decision is changed **for real**: a disallowed goal leaves the score, the match events and
the players' statistics; a penalty or a card the referee missed is given; play restarts the right way
(free kick from the offside spot, penalty, goal kick, kick-off).

The VAR also **confirms** decisions, as often happens in real football: a tight but regular goal is
checked and stands, a penalty is confirmed at the monitor.

The VAR only steps in for **clear and obvious errors** and for **factual** decisions (offside, goal
line, where a foul was), following the IFAB Laws of the Game 2026/27. Light contacts stay the
referee's call.

---

## 2. What each part needs

| Part | What you need |
|---|---|
| Offside goals, penalties, cards, checks that confirm, graphics, replays, disallowed goals | the mod only |
| Ghost goals (a goal given with the ball not wholly over the line) | **Goal Line Test** by alston2016, included in the package |
| Goal not seen, goal-line technology replay, saves on the line | the mod only |
| VAR room cutscene | **Scenes & VAR** by MaiconCosta222 (optional, not included) |
| Referee at the pitch-side monitor, card scenes | **MatchCinematics** by MaiconCosta222 (optional, not included) |
| Offside line in the VAR replay, wall on the goal line | **Offside VAR** by Kris1982 (optional, not included) |
| Handball penalties reviewed by the VAR | **handball.lua** by distinghamm_joulie (optional, not included) |

Without the optional mods the mod still works: no cutscene, but you get the reviews, the replays, the
graphics, the disallowed goals and the right restarts.

---

## 3. Switching it on and off

The **VAR+GLT** row switches everything on or off together: the VAR, the goal-line replay and the
referee's goal-line errors of Goal Line Test. **Off = the normal game.** The choice is saved in
`efootball_var.ini` (`var = 1` / `0`).

| Mode | Where | Status |
|---|---|---|
| Exhibition / Local Match | Match settings > **General Settings** > VAR+GLT | confirmed in game |
| Master League | new career: **General Settings** (10th row); during the season: System > General Settings | confirmed in game |
| Become a Legend | new career: **General Settings** (7th row) | confirmed in game; in-season page not yet confirmed |
| League | new league: **General Settings** (6th row); during the season: System > General Settings | confirmed in game |
| Cup | new cup: **General Settings** (5th row) | confirmed in game; in-season page not yet confirmed |

---

## 4. Goals

### 4.1 Goal from an offside position → disallowed
**When:** the assistant keeps the flag down on a tight offside (see [section 8](#8-the-assistant-referees-flag))
and the attack ends in a goal.

**What you see:** the goal and the celebration, then the VAR check: **POSSIBLE OFFSIDE**
(VAR CHECK), the VAR room, the replay that freezes on the pass with the offside line, the players'
protests, **NO GOAL** (VAR DECISION – OFFSIDE), and the crowd reacts (see [section 11](#11-after-a-decision-score-statistics-highlights)).

Since 1.1.4 the first second after the goal is the one of a normal goal: until the VAR replay the
game's restart is the kick-off of a normal goal, and the free kick is written when the replay starts
(before, the players lined up for the free kick, running towards the halfway line, before the
celebration). The VAR cutscene ends with the full shot of the stand (about 3 s; it was cut to 1 s).

**Result:** the goal is disallowed (score, match events, statistics) and play restarts with a **free
kick from the offside spot**.

**Settings:** `offside_delay`, `offside_delay_margin_cm`, `protests_after_replay`.
**Status:** confirmed in game. The words with the reason on this graphic (POSSIBLE OFFSIDE,
VAR DECISION – OFFSIDE) are not yet confirmed in game (the tests showed CHECKING GOAL / NO GOAL).
**Status of the 1.1.4 changes:** confirmed in game on a real offside goal (28 Dec 2026): kick-off of a normal goal at the moment of the goal, nobody going towards the halfway line in the first 3 seconds (the scoring team went to celebrate), full stand shot (about 2.7 s), free kick written when the replay started, NO GOAL, the teams lined up for the free kick from the offside spot (the match then ended: time was up, so the kick itself was not taken). The restart with that free kick was also checked on a normal goal with `offside_kickoff_test = 4`. Second real offside goal (28 Dec 2026, Inter-Milan at 25'): the same, plus the crowd reaction to NO GOAL, and the free kick from the offside spot taken by the other team 7.4 s after the goal was disallowed.

### 4.2 Tight but regular goal → checked and confirmed
**When:** a regular goal where the scorer was onside by at most `offside_check_cm` (40 cm) when the
decisive pass was played.

**What you see:** **POSSIBLE OFFSIDE** (VAR CHECK), the VAR room, the replay frozen on the pass (the
moment the passer kicks the ball) with the line, then **GOAL** (VAR DECISION) about 1.5 s after the line,
kick-off. The onside margin is measured at that moment too.

**Result:** the goal stands.
**Settings:** `offside_check_cm` (0 = off).
**Status:** confirmed in game. Freeze on the kick (1.1.4; before, the replay could freeze while the passer
was still running with the ball): confirmed in game once (29 Dec 2026).

### 4.3 Attacking foul let go, then a goal
**When:** the referee lets go a light attacking foul near the goal (`light_fouls_let_go`, 50 % of the
light ones; clear fouls and fouls worth a card are always whistled) and that team scores right after.

**Result:** by default **the goal stands** (`light_foul_goal_review = 0`): the VAR checks it silently,
and a light contact is the referee's call (IFAB). With `light_foul_goal_review = 1` the VAR reviews it
at the monitor: **POSSIBLE FOUL**, then **NO GOAL** (VAR DECISION – FOUL), free kick.

**Status:** the disallowed goal (`light_foul_goal_review = 1`) is confirmed in game; the default (the
goal stands after a silent check) and the words with the reason (POSSIBLE FOUL, VAR DECISION – FOUL)
are not yet confirmed in game.

---

## 5. Goal line

### 5.1 Competitions with or without goal-line technology
Real competitions differ, and so does the mod (`glt_competitions`):

- **With goal-line technology** (default: Serie A, Coppa Italia, Supercoppa Italiana, Premier League,
  EFL Championship, FA Cup, Community Shield, Bundesliga, DFL-Supercup, Ligue 1, UEFA Champions League,
  Europa League, Super Cup, FIFA Club World Cup, World Cup, EURO, Copa América, Supercopa de España):
  the referee's watch decides at once and exactly. No ghost goals, no VAR on the goal line.
- **Without it** (LaLiga, Serie B, Eredivisie, Liga Portugal, MLS and all the others): the referee can
  give a goal with the ball still on the line, and the VAR checks it.

Phases of a competition count as the competition; friendlies use the league of the two teams.
The ids are in **COMPETITIONS.txt** (column GLT).

### 5.2 Ghost goal (given before the whole ball crossed the line) → disallowed
Only in competitions **without** goal-line technology, with Goal Line Test installed.

**When:** Goal Line Test makes the referee give the goal when the ball is still up to
`goal_line_errors_cm` (10 cm) short of crossing the line entirely.

**What you see:** **CHECKING GOAL** (VAR CHECK), the VAR room, the replay seen from above the goal line
with **NO GOAL**, then **NO GOAL** (VAR DECISION – GOAL LINE).

**Result:** the goal is disallowed and play restarts with a **goal kick** taken by the goalkeeper.
(The Laws say "dropped ball to the goalkeeper", but the game has no dropped ball: the goal kick is the
closest restart.) If the whole ball crosses the line right after the referee's decision, the goal
stands without a VAR review and gets the goal-line replay (practical rule: the VAR disallows only
goals everybody sees not going in).

**Settings:** `goal_line_review`, `goal_line_errors_cm`, `goal_line_replay`.
**Status:** confirmed in game.

**FL27 update 27.1.2.** Goal Line Test v6.1 checks the header of `FL_2027.exe` before it starts. The
exe of update 27.1.2 has one more section (`.smk`), so two header values differ (number of sections,
image size) and Goal Line Test stops with `Disabled - FL27 signature D8`, although the game code it
checks and hooks is the same (compared byte by byte on the two exes). On that exe only, and only when
all that code is the same, `efootball_var_menu.lua` shows Goal Line Test the two values of the previous
exe while the Sider modules start, and `efootball_var.lua` puts the real values back right after. The
file of Goal Line Test is not changed. The log line `GOAL LINE TEST E EXE` says what happened.

### 5.3 Goal not seen (the whole ball over the line, then back out)
**When:** the ball crosses the line entirely by less than `goal_line_missed_cm` (10 cm) and comes back
out (cleared, or held by the goalkeeper behind the line). The referee does not see it.

**What you see and result:**
- with goal-line technology: the referee's watch signals it within a second and **the goal is given**;
- without it: play goes on, then the VAR gives it: **POSSIBLE GOAL** (VAR CHECK), the VAR room, the
  goal-line replay with **GOAL**, then **GOAL** (VAR DECISION), kick-off.

A ball that goes into the net is a goal as usual.
**Scorer:** the player of the attacking team who last touched the ball before it crossed the line.
If the goalkeeper or a defender touches it only after it is already over the line (for example the
goalkeeper picks it up behind the line while the decision is held), the game would record an own goal:
since 1.1.3 the mod gives the goal to that attacking player. A ball last touched by a defender before
it crosses the line stays as the game records it.
**Settings:** `goal_line_missed_cm` (0 = off).
**Status:** confirmed in game. The scorer correction: the mechanism is confirmed in game (see 11), this
exact case not yet.

### 5.4 Close goal → goal-line technology replay
**When:** a goal where the whole ball crossed the line by at most `goal_line_close_cm` (10 cm, at most
30). Goals further in have the normal replay.

**What you see:** in the goal replay, a freeze on the line and a clean **3D graphic** of the goal with
the real match ball (path of the ball, view along the line, view from above), with
**GOAL-LINE: GOAL**. No VAR, as with the real technology.

**Settings:** `goal_line_close_cm`, `goal_line_graphic` (0 = the game's frozen replay from above).
**Status:** confirmed in game.

### 5.5 Save on the line → GOAL-LINE: NO GOAL
Only in competitions **with** goal-line technology.

**When:** a ball saved or cleared on the line that came within `goal_line_save_cm` (11 cm) of crossing
it entirely, inside the goal mouth (a ball over the crossbar or wide of the post is never a save).

**What you see:** in the game's next replay of that chance (if the game shows one within 25 seconds),
the freeze on the line and the goal-line graphic with **GOAL-LINE: NO GOAL**.

**Status:** confirmed in game in test mode (every chance treated as a save); a real save that close to
the line has not happened yet in the tests.

---

## 6. Penalties

The mod follows this rule:

| Foul by a defender in his penalty area | What happens |
|---|---|
| Light contact | The referee's call: never reviewed |
| Plain foul (no card) | Given at once, or missed by the referee with a chance of `penalty_missed_pct` (30 %) and given by the VAR |
| Foul worth a yellow or a red card | Always given at once, never reviewed |

**Scorer of a penalty:** a penalty that goes in off the goalkeeper or a post is the penalty taker's
goal, as in real football. The game alone counts it as an own goal of the goalkeeper when he touches
the ball last. Since 1.1.3 the mod gives it to the taker (or to the attacking player who touched the
ball last after the kick, for example on a rebound), up to 4 seconds after that touch. A goal the game
already gives to a player of the attacking team is never changed.
**Status:** the mechanism is confirmed in game (see 11); a penalty that goes in off the goalkeeper has
not been seen yet.

### 6.1 Penalty missed by the referee → given by the VAR
**What you see:** play goes on for a few seconds (at most about 7 s, or until the ball goes out or the
other team wins it), then the referee stops the game. **POSSIBLE PENALTY** (VAR CHECK), the referee at
the pitch-side monitor (or the VAR room), **PENALTY** (VAR DECISION), with the card the game gives
(+ YELLOW CARD / RED CARD / SECOND YELLOW).

If the fouled team scores in the meantime, the goal stands (advantage).
**Settings:** `penalty_review`, `penalty_missed_pct`.
**Status:** confirmed in game (also with the yellow card scene).

### 6.2 Penalty given → the referee confirms it at the monitor
**When:** after a penalty the referee gives, with a chance of `penalty_confirm_pct` (30 %).

**What you see:** **ON-FIELD REVIEW – PENALTY**, the referee at the pitch-side monitor, **PENALTY**
(VAR DECISION), the penalty is taken.
**Status:** confirmed in game.

### 6.3 Foul near the penalty-area line → place corrected
**When:** a foul by a defender within 1 m of his penalty-area line (plain or worse), with a chance of
`penalty_line_error_pct` (30 %). The referee gets the place wrong:

- foul **inside** given as a free kick → the VAR gives the **PENALTY**;
- foul **outside** given as a penalty → the VAR gives **NO PENALTY** (VAR DECISION – FREE KICK).

Where a foul was is a matter of fact, so this review is always in the VAR room.
**Status:** not yet confirmed in game.

### 6.4 Handball penalties (with handball.lua)
**When:** handball.lua (by distinghamm_joulie) creates a handball penalty and the referee misses it
live, with a chance of `handball_missed_pct` (50 %): play goes on, then the VAR reviews it at the
monitor: **POSSIBLE HANDBALL**, **PENALTY**.

Without handball.lua nothing changes.
**Status:** not yet confirmed in game (handball.lua was not installed in the tests).

---

## 7. Red cards and second yellow cards

Following the IFAB rules, the VAR can only step in for straight red cards and for a clearly wrong
second yellow card (`card_review = 1`).

| Case | What the VAR does | Status |
|---|---|---|
| Red card for denying an obvious goal-scoring opportunity, missed by the referee | **POSSIBLE RED CARD**, monitor, **RED CARD** | confirmed in game |
| Red card given without a reason | **POSSIBLE RED CARD**, monitor, **NO CARD** (red card taken back) | not yet confirmed in game |
| Clearly wrong second yellow card | **POSSIBLE SECOND YELLOW**, monitor, **NO CARD** | confirmed in game |
| Borderline red card or second yellow | with a chance of `card_confirm_pct` (50 %) the referee goes to the monitor and **confirms** his card; the clear ones get a silent check | not yet confirmed in game |
| Missed second yellow card | only with `var_gives_second_yellow = 1` (not allowed by the IFAB rules, off by default) | — |

With MatchCinematics, a red card given by the VAR uses its scene with the referee at the monitor:
the check graphic appears when the referee reaches the monitor, the decision with the card.

**Without the VAR scenes** (VAR.zip not found, or FoulScenes.lua loaded before the mod, see INSTALL.md
section 5) the decision is still corrected, but no scene is added: the game shows the final card once,
with the CHECK and DECISION graphics. Before 1.1.3 the scene meant for the VAR room was left to the
game, which played its card animation instead, so the card was shown up to three times in a row.

---

## 8. The assistant referee's flag

Real assistants keep the flag down on tight offsides and let play go on, so that the VAR can check a
goal. The mod does the same (`offside_delay`):

- `1` (default): the flag stays down only on **tight** offsides (attacker within
  `offside_delay_margin_cm`, 100 cm, of the line when the ball is played); clear ones are flagged at
  once.
- `2`: every offside is delayed.
- `0`: never (the game's normal flag).

If the attack does not end in a goal, the offside is whistled at the end of the action.
If the defending team wins the ball and counter-attacks while the flag is down, play goes on
(not yet confirmed in game).

---

## 9. VAR room or pitch-side monitor

The mod follows the IFAB split (`var_monitor_ifab = 1`):

| Decision | Scene |
|---|---|
| **Factual**: offside, goal line, goal not seen, where a foul was | **VAR room** (Scenes & VAR): the referee and two match officials at the desk, the screens with frames of the action |
| **Judgement**: penalties, handballs, cards, fouls before a goal | **Referee at the pitch-side monitor** (MatchCinematics) |

- Without MatchCinematics the VAR room is used for everything; without Scenes & VAR there is no
  cutscene, only graphics and replays.
- `var_monitor_ifab = 0`: the monitor comes up at random (`var_monitor_scene`, 50 %) for judgement
  calls; `var_monitor_factual = 1` lets it come up for factual decisions too.
- When the goal celebration has several shots, the mod uses a one-shot celebration for the VAR
  cutscene (a cutscene after a long celebration could crash the game).

The VAR room (with Scenes & VAR) can be customised: wall panel and screens per competition, extra
officials, a longer desk with a fourth monitor, a console with buttons, keyboards, mice and headsets
(see [section 13](#13-settings-efootball_varini) and `content\efootball_var\room\template\`). The mod
never changes the files of Scenes & VAR: it writes its own copies in `content\efootball_var\room\`.

---

## 10. Graphics

- **Every VAR graphic is in the style of the competition**: the same themes as the in-match FL xG
  graphics, with the competition name, its colours and the **menu font the game is using**
  (the font_server font if you use font_server). This covers goals, penalties, cards, handballs,
  confirmations and the goal-line technology.
- The graphics appear at the bottom left, drawn by ReShade (`var_overlay.addon64` + `VarOverlay.fx`).
  Position, size and animation: ReShade overlay, effect **VarOverlay**.
- **Words**: `SiderAddons\content\efootball_var\overlay\goal_line.ini`, section `[text]`
  (CHECKING GOAL, POSSIBLE OFFSIDE, PENALTY, VAR DECISION...). Colours and competition names: the
  numbered sections of the same file.
- **PNG files** in `reshade-var\Textures\` (same style, made with the Inter typeface) are used in the
  first seconds before the game's font is ready, and always with `var_theme_graphics = 0`.
- **Test without a VAR review**: open the Sider overlay, go to the efootball_var page and press **P**:
  CHECKING GOAL, then DECISION NO GOAL, then hidden.
- The game's interface is kept out of the anti-aliasing filter (FXAA, SMAA...) when one of those
  effects runs in ReShade before VarOverlay.

Details: `SiderAddons\content\efootball_var\overlay\README_VAR_graphics.txt`.

---

## 11. After a decision: score, statistics, highlights

- **Disallowed goals** leave the score, the match events and the goal statistics. They are listed
  with "(Disallowed)" in **Match Events** (pause menu) and in the scorers banner at half time and full
  time.
- **Player Results** (League, Master League) do not count disallowed goals and assists
  (confirmed in game in League).
- The **STATISTICS** screen shows the scorers and, in red, the disallowed goals under the score
  (see [Known limits](#15-known-limits)).
- In the **highlights**, the clip of a disallowed goal is shown as a shot, with the DECISION NO GOAL
  graphic. Since 1.1.4 this follows the clip by its minute, so the goals after it keep their
  "Goal Scorer" caption also when the highlights list is full (before, in long matches, later goals
  could become "Shot Taken").
- **Restarts**: free kick from the offside spot, free kick after a foul, goal kick after a ghost goal,
  penalty, kick-off after a confirmed or awarded goal.
- **Crowd** (1.1.4): when **NO GOAL** (or GOAL-LINE: NO GOAL) appears, the fans of the team that
  scored whistle and the fans of the other team cheer, and the chants for the scorer stop. When the VAR
  confirms a goal, the fans of the scoring team sing the goal again (if the game is already playing
  their goal chant, it is kept) and the other fans whistle. The mod can only replace crowd sounds that
  the game asks for: the reaction uses the next ones in the 25 seconds after the decision, until 3
  seconds after play restarts (in the tests the first came 1.1 seconds after DECISION: GOAL; on a
  disallowed offside goal two crowd sounds were replaced, home and away). If the game asks for none,
  there is no reaction.
- **Scorer** (1.1.3): a penalty that goes in off the goalkeeper or a post counts for the taker, and a
  goal given after a "goal not seen" counts for the attacking player who last touched the ball before
  it crossed the line, instead of an own goal. The mod writes the scorer before the game records the
  goal, so the score banner, Match Events, the highlights and the player statistics all show the same
  player. Confirmed in game with `scorer_fix_test` (every goal given to the team-mate who touched the
  ball before the scorer: the score banner and the highlights showed that player).

---

## 12. Free camera in the VAR replay

During the first shot of the VAR replay, press **L3 + R3** together on the gamepad: the replay stays
frozen and you get a free camera (left stick move, right stick look, RT / LT up and down, RB / LB zoom).
L3 + R3 again, or START, ends it.

---

## 13. Settings: efootball_var.ini

File: `SiderAddons\modules\efootball_var.ini`.

- **Change it with the game closed.** The mod rewrites the file when you change VAR+GLT in the game,
  and adds any missing setting with its default value at the next start.
- Each setting is also explained in the file itself.
- Settings marked *(next start)* need a restart of the game.

### General

| Setting | Default | Meaning |
|---|---|---|
| `var` | 1 | 1 = VAR+GLT On, 0 = Off. Same as the VAR+GLT row in the game. |
| `debug_logs` | 0 | 1 = detailed logs and dumps for bug reports (large files) *(next start)*. See BUG_REPORT.md. |

### Offside

| Setting | Default | Meaning |
|---|---|---|
| `offside_delay` | 1 | 1 = flag kept down only on tight offsides, 2 = on every offside, 0 = never |
| `offside_delay_margin_cm` | 100 | how tight an offside must be (cm) to keep the flag down |
| `offside_check_cm` | 40 | regular goals with the scorer onside by at most this many cm get a VAR check that confirms them. 0 = off |
| `protests_after_replay` | 1 | 1 = players' protests after the offside replay, 0 = inside the VAR cutscene, before the replay *(next start)* |

### Fouls before a goal

| Setting | Default | Meaning |
|---|---|---|
| `light_fouls_let_go` | 50 | light attacking fouls near the goal (35 m) let go by the referee, in percent. 0 = all whistled |
| `light_foul_goal_review` | 0 | 0 = a goal right after a light foul let go stands (IFAB), 1 = the VAR disallows it |

### Goal line

| Setting | Default | Meaning |
|---|---|---|
| `glt_competitions` | list | ids of the competitions with goal-line technology (comma separated, no spaces). `none` = no competition, `all` = every competition |
| `goal_line_errors_cm` | 10 | Goal Line Test: the referee gives the goal when the ball is this many cm short of crossing entirely; the VAR checks it. 0 = the mod leaves Goal Line Test as it is (its own keys in the Sider overlay) |
| `goal_line_review` | 1 | the VAR checks goals given before the whole ball crossed the line. 0 = off |
| `goal_line_missed_cm` | 10 | a ball over the line by less than this many cm that comes back out is not seen by the referee, then given by the watch or the VAR. 0 = off |
| `goal_line_close_cm` | 10 | goals over the line by at most this many cm get the goal-line technology replay. 0 = off, max 30 |
| `goal_line_save_cm` | 11 | saves within this many cm of a goal, inside the goal mouth, get GOAL-LINE: NO GOAL in the next replay (competitions with goal-line technology). 0 = off |
| `goal_line_replay` | 1 | replay frozen on the goal line after a goal-line check |
| `goal_line_graphic` | 1 | 1 = clean 3D graphic of the goal and the ball, 0 = the game's frozen replay from above |

### Penalties

| Setting | Default | Meaning |
|---|---|---|
| `penalty_review` | 1 | the VAR gives a penalty the referee missed. 0 = off |
| `penalty_missed_pct` | 30 | chance that the referee misses a plain foul in the penalty area |
| `penalty_confirm_pct` | 30 | chance that the referee confirms a penalty at the monitor. 0 = off |
| `penalty_line_error_pct` | 30 | chance that the referee gets wrong the place of a foul near the penalty-area line. 0 = off |
| `handball_missed_pct` | 50 | with handball.lua: chance that a handball penalty is missed live and given by the VAR |

### Cards

| Setting | Default | Meaning |
|---|---|---|
| `card_review` | 1 | the VAR checks red cards and second yellow cards. 0 = off |
| `card_confirm_pct` | 50 | chance that a borderline red card or second yellow is confirmed at the monitor. 0 = never |
| `var_gives_second_yellow` | 0 | 1 = the VAR also gives a missed second yellow card (not allowed by the IFAB rules) |

### Scenes

| Setting | Default | Meaning |
|---|---|---|
| `var_monitor_ifab` | 1 | judgement calls always at the pitch-side monitor (MatchCinematics), factual ones in the VAR room. 0 = random with `var_monitor_scene` |
| `var_monitor_scene` | 50 | chance (0-100) of the monitor instead of the VAR room. 0 = always the VAR room |
| `var_monitor_factual` | 0 | 1 = the monitor can come up for offside and goal-line reviews too |

### VAR room (needs Scenes & VAR)

| Setting | Default | Meaning |
|---|---|---|
| `second_referee` | 1 | a second official on the free chair of the room |
| `second_referee_type` | 23 | 23 = assistant referee 1, 24 = assistant referee 2, 25 = fourth official *(next start)* |
| `second_referee_flag` | 0 | 0 = assistants' flags hidden in the room, 1 = flag in hand |
| `third_referee` | 1 | a third official on a third chair, left of the referee *(next start)* |
| `third_referee_type` | 0 | 0 = automatic (the assistant who is not the second one), 23 / 24 / 25 as above *(next start)* |
| `screens_action` | 1 | frames of the action on the room's screens, 0 = images only |
| `screens_zoom` | 2.2 | zoom of the action on the desk monitors, 1 (whole frame) to 4 |
| `room_long_desk` | 1 | longer desk |
| `room_buttons` | 1 | console with a green and a red button on the desk (colours: `room\buttons.png`) |
| `room_fourth_screen` | 1 | fourth monitor on the desk (needs `room_long_desk = 1`) |
| `room_desk_items` | 1 | keyboard, mouse and headset in front of each desk monitor |

### Graphics

| Setting | Default | Meaning |
|---|---|---|
| `var_theme_graphics` | 1 | graphics drawn with the competition's theme and the game's menu font. 0 = the PNG files |

### Testing only (keep them at 0 to play)

These settings make a case happen at every chance, so that you can see it or reproduce a bug alone.

| Setting | What it does |
|---|---|
| `card_review_test` | 1 = every whistled foul becomes a red card after the VAR check; 2 = every second yellow is cancelled; 3 = the VAR gives a second yellow to every booked player who fouls; 4 = every whistled foul becomes a red card that the referee confirms at the monitor |
| `penalty_review_test` | 1 = every foul by a defender in his area is missed and given by the VAR; 2 = the same with a yellow card; 3 = with a red card |
| `penalty_line_test` | 1 = every foul within 3 m of the penalty-area line is a place error corrected by the VAR |
| `offside_check_test` | 1 = every regular goal after a pass by a team-mate gets the offside check |
| `goal_line_missed_test` | 1 = every goal is first not seen (300 cm): it comes from the watch or the VAR |
| `goal_line_test` | 1 = the next goal is not given (the ball is in the net, the referee gives a goal kick or a corner); then back to 0 by itself |
| `goal_line_save_cm` = 300 | every chance near the goal, inside the goal mouth, is treated as a save on the line |
| `penalty_confirm_test` | not written in the file, add it by hand: 1 = every foul becomes a penalty that the referee confirms at the monitor (COM vs COM matches) |
| `scorer_fix_test` | not written in the file, add it by hand: 1 = every goal is given to the team-mate who touched the ball before the scorer (to see that the scorer written by the mod reaches the banner, Match Events and statistics) |
| `var_scenes_test_off` | not written in the file, add it by hand: 1 = card and penalty reviews behave as if the VAR scenes were missing (graphics only, the game's scene once) |
| `offside_kickoff_test` | not written in the file, add it by hand: 1 = offside goals as before 1.1.4 (the free kick from the moment of the goal); 2 = alternate (1st goal new, 2nd old...) to compare; 3 = on normal goals, a free kick written in the restart for 3 s one frame after every other goal (the test that showed the first second is decided at the goal); 4 = on normal goals, the free kick written when the replay starts, as for a disallowed offside goal (play restarts with that free kick). The log (`CALCIO D'INIZIO AL GOL`) has the average positions of the teams in the first 3 s |

To see many cases quickly: a COM vs COM match on Superstar difficulty, with one of these settings at 1.

---

## 14. Other files you can edit

| File | What |
|---|---|
| `SiderAddons\content\efootball_var\overlay\goal_line.ini` | words of all the graphics (`[text]`), competition names and colours (`[0]` ... `[79]`) |
| `SiderAddons\content\efootball_var\overlay\competitions.txt` | which graphics set (and VAR room panel) each competition uses. Readable list: **COMPETITIONS.txt** |
| `reshade-var\Textures\var_goal_line_N.png` | theme backgrounds of the graphics, one per set |
| `reshade-var\Textures\var_check_N.png`, `var_decision_N.png` and the `_0` files | PNG graphics (used before the font is ready and with `var_theme_graphics = 0`) |
| `SiderAddons\content\efootball_var\room\panel_N.png`, `room\screens_N\screen_1.png ... screen_7.png` | VAR room wall and screens per competition (included: wall panels for Serie A, Premier League, LaLiga, Bundesliga and generic screens). Templates and instructions in `room\template\` |

Restart the game after a change. The mod converts new or changed room PNGs at the start of a match
(about a second).

---

## 15. Known limits

- Tested by the author on one PC (Windows, SP Football Life 2027, Sider 7.3.3, ReShade 6.9.0).
  Other setups may behave differently: please report problems (BUG_REPORT.md).
- **Sider 7.4.x**: supported since 1.1, checked on the code of Sider 7.4.1; not tested by the author in
  a match (a user's screenshot shows Sider 7.4.3 reading the score). The log says which Sider version is running (`SIDER: versione ...`).
- The mod runs without LuaJIT's compiler (this avoids a crash of LuaJIT inside Sider), so you may notice
  **short hitches**, mostly in the menu before the first match and when a VAR graphic is prepared.
- The scorer of a goal given after a "goal not seen" is the last attacking player on the ball when it
  crossed the line (1.1.3). If a defender touched it last before the line, it stays an own goal, as the
  game records it.
- After a ghost goal the restart is a goal kick, not a dropped ball (the game has none).
- The crowd reaction to a VAR decision replaces the crowd sounds the game asks for in the next 25
  seconds; it cannot add a sound on its own, so sometimes only one of the two crowds reacts, or none.
- The offside check of regular goals reads the possession changes recorded by the game, not every
  touch: some decisive passes are not found, and then there is no check.
- **STATISTICS screen**: scorer positions calibrated for Serie A, Serie BKT (SPFL graphics), LaLiga and
  Premier League; provisional for UEFA Champions League, Brasileirão, Ligue 1 and the Serie B
  promotion play-off; other competitions: no scorer list.
- When a goal is disallowed, a few team statistics counted between the pass and the goal (shots,
  passes) can go back with it.
- The log and the mod's page in the Sider overlay are in **Italian** (the author's language), except
  the warning shown when Goal Line Test is not loaded.
- The game's code is found by patterns, not fixed addresses: after an update of SP Football Life a
  feature whose code is no longer found switches itself off (the log says so) and the rest keeps
  working.
