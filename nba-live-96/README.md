# NBA Live 96 (Sega Genesis, 1995): what's inside the cartridge

Findings from the GoodEye video **Was NBA Live 96 Just a Roster Update?**: https://www.youtube.com/watch?v=_zZyRfjU-rE

It follows the video **NBA Live 95: Ewing's Secret 69% Three** (https://www.youtube.com/watch?v=JDKg83Uzv80) and
its research in [`../nba-live-95`](../nba-live-95). This time we put NBA Live 96 right next to 95: same tests, same
players where we could (Patrick Ewing, John Starks, Hakeem Olajuwon), to see what EA really changed in one year.

**Tested** = seen in the running game. **From code** = read in the code, not tested separately. **Worked out** =
calculated from tested and code numbers. **Guess** = our reading, not proven. Everything is the Genesis version.

## The short version

- **Same engine, same formula, same dice.** A jump shot is still *how close you are x your shooter value*, one roll.
  The distance is measured with the same octagon as 95: the distance code is identical in both cartridges.
  *Tested and from code.*
- **But every jump shot got much harder.** The number for each distance is 27-47% lower. The same open, squared-up
  shooter (Field Goals 89) from 20 feet: 67% in 95, 42% in 96 (37% for the computer). *Worked out from tested
  numbers.* The player ratings barely moved (Ewing's Field Goals 92 -> 89).
- **Dunks got easier:** Dunking + 170 out of 256 instead of + 150, so anyone with Dunking 86 or more never misses.
  *Tested.*
- **So the computer plays a big-man game.** Eight computer-vs-computer games: Olajuwon or Ewing was player of the game
  every time, averaging 35 points. In 95's 20 games they scored about 14 a game. *Tested.*
- **Fixed:** Ewing's secret three (a three now always uses the 3 Points rating), the lopsided 3-point line, the
  computer's All-Star shooting bonus. *Tested / from code.*
- **Not fixed:** tired players still dunk better with Fatigue on; the step-back rule still works for long twos
  (Lee Mayberry: 35.5% -> 41.8% one step back); the catch-up switch is still there, renamed Computer Assist.
  *Tested / from code.*
- **Hidden in the cartridge:** Michael Jordan (Overall 89, the best real player in the game), Charles Barkley,
  27 legends, 22 of the game's developers, the 1995 draft class and two all-99 players named after Babylon 5. Type
  the name in Create Player and the game hands you the real player. Plus a button combo that loads the real 1995
  expansion rosters. *Tested.*

## Files

| File | What it is |
|---|---|
| [`csv/player_ratings.csv`](csv/player_ratings.csv) | All 470 player records: the 355 on teams, the hidden ones (Jordan, Barkley, legends, developers, 1995 draft class, the two all-99s) and 4 duplicate records, every rating, the new Overall, the hidden stamina, the shooting range and the real 1994-95 stats stored with each player |
| [`csv/ratings_95_vs_96.csv`](csv/ratings_95_vs_96.csv) | The 274 players in both games, every rating in 95 and 96 and the change |
| [`csv/shot_formula_95_vs_96.csv`](csv/shot_formula_95_vs_96.csv) | The shot, dunk and catch-up rules side by side, with the status of each |
| [`csv/chance_by_distance_95_vs_96.csv`](csv/chance_by_distance_95_vs_96.csv) | The distance number every 4 feet in both games, and the chance for an open Field Goals 89 shooter |
| [`csv/long_two_range_quirk.csv`](csv/long_two_range_quirk.csv) | Every player whose shooting range ends inside the 3-point line: his chance just inside and just past his range |
| [`charts/01_chance_by_distance_95_vs_96.png`](charts/01_chance_by_distance_95_vs_96.png) | The same shooter's chance by distance in 95 and 96 |
| [`charts/02_distance_numbers_96_vs_95.png`](charts/02_distance_numbers_96_vs_95.png) | How much of 95's distance number 96 keeps, every 4 feet |
| [`charts/03_dunk_chance_by_rating.png`](charts/03_dunk_chance_by_rating.png) | Dunk chance by Dunking rating, 95 vs 96 |
| [`charts/04_centers_points_95_vs_96.png`](charts/04_centers_points_95_vs_96.png) | Ewing's and Olajuwon's points a game in computer-vs-computer games, 95 vs 96 |
| [`charts/05_long_two_step_back_mayberry.png`](charts/05_long_two_step_back_mayberry.png) | Lee Mayberry's chance by distance: the jump at the end of his range |
| [`tests/same_shot_ewing_95_vs_96.csv`](tests/same_shot_ewing_95_vs_96.csv) | The same open Ewing shot, 20 times in each game |
| [`tests/rockets_at_knicks_shot_log.csv`](tests/rockets_at_knicks_shot_log.csv) | Every shot and dunk in a stretch of a real computer-vs-computer game: rating used, shooter value, distance number, chance, roll |
| [`tests/houston_at_new_york_8_games.csv`](tests/houston_at_new_york_8_games.csv) and [`tests/houston_at_new_york_8_games_box_scores.csv`](tests/houston_at_new_york_8_games_box_scores.csv) | Eight full computer-vs-computer games: scores, shooting, player of the game, and every player's points |
| [`tests/dunk_fatigue_bug_starks.csv`](tests/dunk_fatigue_bug_starks.csv) | The same Starks dunk with Fatigue off, then on at four energy levels |
| [`tests/starks_layups_fresh_vs_tired.csv`](tests/starks_layups_fresh_vs_tired.csv) | Eight Starks layups in one running game, four fresh and four worn out |
| [`tests/three_point_line_scoreboard.csv`](tests/three_point_line_scoreboard.csv) | Seven spots around the arc and what the scoreboard gave (2 or 3) |
| [`tests/mayberry_step_back.csv`](tests/mayberry_step_back.csv) | Lee Mayberry, five long twos inside his range and five one step back, with the same five dice |
| [`tests/every_dunk_jordan.csv`](tests/every_dunk_jordan.csv) and [`tests/every_dunk_miner.csv`](tests/every_dunk_miner.csv) | Michael Jordan and Harold Miner do all six dunks |
| [`tests/new_moves_one_game.csv`](tests/new_moves_one_game.csv) | The new 96 moves in one computer-vs-computer game |
| [`tests/new_moves_71_games.csv`](tests/new_moves_71_games.csv) | How often the new moves come up: 71 computer-vs-computer games, counted |

In the CSVs, **game distance** is the distance the game thinks a shot is from (the octagon distance), in feet. The
court is to scale at 8 game units a foot, so these are real feet. Names are spelled the way the game stores them.
The **1994-95 stats** are the real stats EA stored with each player (the game shows them on its stats screens).

## Round 1: the same octagon

To know how far a shooter is from the rim, NBA Live 96 does exactly what 95 did: **it takes the longer side, out from
the basket or over to the side, and adds a quarter of the shorter one.** The distance code is identical in both
cartridges. *From code.* So it's an octagon, not a circle: on a perfect diagonal the game thinks you're 12% closer
than you are, and diagonal shots get a better chance than straight-on shots from the same real distance. *Worked out;
tested in 95.* The 95 folder explains the octagon in full.

What changed is what's built on top of it.

## Round 2: every jump shot got harder

The shot is decided the same way as in 95: **chance = distance number x shooter value**, then one roll. Every logged
96 shot matched it. *Tested* (`tests/rockets_at_knicks_shot_log.csv`).

**1. The distance numbers dropped everywhere.** For every 4 game feet:

| Game distance | 95 | 96 | 96 keeps |
|---|---|---|---|
| 0-8 ft | 140 | 102 | 73% |
| 8-12 ft | 128 | 89 | 70% |
| 12-16 ft | 115 | 76 | 66% |
| 16-20 ft | 102 | 64 | 63% |
| 20-24 ft | 96 | 57 | 59% |
| 24-28 ft | 89 | 51 | 57% |
| 28-32 ft | 83 | 44 | 53% |
| 32-36 ft | 64 | 38 | 59% |

*Tested* (every logged 96 shot used this table). See `charts/02_distance_numbers_96_vs_95.png`.

**2. The shooter value**: the rating plus or minus a few things, like 95, but most of them bigger:

| | 95 | 96 | Status |
|---|---|---|---|
| Which rating for a two | Field Goals inside the shooting range, 3 Points past it | same | Tested both |
| Which rating for a three | same as a two | **always 3 Points** | Tested (96: Olajuwon's twos used Field Goals 94, his three 3 Points 68) |
| Base | +16 (Fatigue off) | +16 | Tested |
| Squared up (Starter) | +10 | **+15** | Tested |
| Off balance or moving (Starter) | -10, -5, -10, -20 | **-15, -5, -15, -25** | Tested (-15 and -25 seen) |
| A good shooter close in | | **new: Field Goals 80+ within 10 feet always counts as squared up** | Tested (Olajuwon from 10 feet) |
| One defender jumped at the shot / two or more (Starter) | -10 / -15 | **-15 / -30** | Tested |
| Rookie level | you +40, computer -10 | you +40, computer **-30** | 96 from code |
| Starter level | nothing | **computer -15** | Tested |
| All-Star level | computer **+40**, you -10 | computer 0, you **-35** | 95 tested; 96 from code |
| Bad release | value halved | same | Tested (96: Ewing 75 -> 37) |
| Hot hand (his team's last 3 baskets) | x1.25 | same | Tested (96: Olajuwon 65 -> 81) |

**What it adds up to** (`charts/01_chance_by_distance_95_vs_96.png`, `csv/chance_by_distance_95_vs_96.csv`): the
same open, squared-up shooter with Field Goals 89, good release, Starter level:

| | 95 | 96, you shooting | 96, the computer shooting |
|---|---|---|---|
| At the rim | 98% | 75% | 65% |
| 20-24 ft | 67% | 42% | 37% |
| 24-28 ft | 62% | 37% | 33% |

*Worked out from the tested numbers.* On the whole floor, Ewing's open shot is worse in 96 at every spot, by up to
33 points. *Worked out.*

**The same shot, 20 times in each game.** Ewing, open, squared up, from the same spot about 20 feet out, a good
release, you shooting: **69.1% in 95, 41.8% in 96.** *Tested* (`tests/same_shot_ewing_95_vs_96.csv`). Those 20 takes
went in 13 times in 95 and 12 times in 96: a roll that "misses" knocks the ball off line, and it can still drop.
Twenty shots is too few to show the gap; the chance the game works out is the real difference.

**In real play** (computer vs computer): Ewing from 20 feet, nobody jumping at him: 26%. With a bad release, 14.5%.
Olajuwon from 10 feet, squared up thanks to the new close-in rule: 60%. *Tested.*

**Why the ratings barely matter here:** they moved a little (Ewing Field Goals 92 -> 89, Starks 78 -> 75), but the
distance numbers dropped by a third or more. *From the cartridge data* (`csv/ratings_95_vs_96.csv`). The biggest
rating swings: Mark Price Field Goals 95 -> 71, Detlef Schrempf 3 Points 72 -> 92, Latrell Sprewell 3 Points
89 -> 70, Reggie Miller Field Goals 93 -> 85.

**96 is the first to show the numbers.** In 95, the in-game Substitution screen shows each rating as a bar. In 96 the
same screen has an Attributes page with the number for each rating (Ewing: Field Goal Rating 89) and a new Overall.
*Tested.*

## Round 3: dunks got easier

- **The dunk or layup roll:** good if a roll from 0 to 255 is under **Dunking + 170** (95: + 150). Dunking 50: 78% in
  95, 86% in 96. **Dunking 86 and up never misses** (Olajuwon, Drexler, even Starks at 89). *Tested* (the game's own
  numbers: Olajuwon 266, Drexler 256, Starks 259 out of 256). See `charts/03_dunk_chance_by_rating.png`.
- **Hot hand:** in 95 a hot player's dunk got x1.25; in 96 the game doesn't roll at all, the dunk just counts.
  *Tested.*
- **The same six dunks as 95:** two-hand slam (picked twice as often), backward slam (only from close in), double
  pump, double pump 2, one-hand slam and windmill, with the same frames, order and timing. One small detail was
  re-tuned on four of them. *From code (the two cartridges compared).*
- **What's really new are layups:** where 95 had one layup, 96 has four, off the glass from different directions.
  The Dunking rating picks dunk or layup: a layup every time under 76, half the time at 76-83, one time in
  four at 84-91, never at 92 and up. *From code; layups seen in play.*
- **Jordan vs Miner:** Michael Jordan (Dunking 98) and Harold Miner (Miami Heat #10, Dunking 95) both do all six
  dunks, and neither can miss. *Tested* (`tests/every_dunk_*.csv`; each dunk forced, see the test changes below).

## Round 4: the big-man game

We let the computer play itself: Houston at New York, Starter, Arcade, 5-minute quarters, eight full games with a
different dice seed each, nobody touching the controller. *Tested* (`tests/houston_at_new_york_8_games*.csv`).

- **Player of the game every time: Hakeem Olajuwon or Patrick Ewing**, averaging 35 points.
- Over the eight games Ewing averaged **32.0 points** (15.9 of 28.2 field goals) and Olajuwon **30.4** (15.0 of 26.8).
  The Rockets won 5 of 8; average score 56.9 to 56.4.
- 552 jump-shot rolls with an average chance of 36.9%, but 58.9% of all field goals went in: most baskets were
  dunks and close shots, which don't use the jump-shot dice.
- In 95's 20 Knicks at Rockets games the top scorer was a guard, Vernon Maxwell (16.9), and Ewing and Olajuwon got
  about 14 a game. Scoring per team went from about 62 to about 57. See `charts/04_centers_points_95_vs_96.png`.

Caveats: a year apart, different rosters (Houston has Clyde Drexler), different arena, eight games. Arcade style has
no free throws. Our reading of why: the jumpers stopped falling and the dunks can't miss, so the computer gives it to
the big man. *Guess, from the tested numbers.*

## Round 5: fixed

- **Ewing's secret three is gone.** In 95, from a few spots on the diagonal, Ewing's three used his Field Goals 92
  (69.1%). In 96 a three always uses the 3 Points rating. *Tested (the rule); worked out (no secret spot left).*
- **The 3-point line moved in and evened out.** 95: about 27 feet straight on, lopsided (closer on one side). 96:
  24.25 feet straight on, 22-24.4 feet all round, corners from 21.5 feet. *From code.* (The real NBA line was 22 feet
  from 1994 to 1997.) Checked on the scoreboard: straight on, 24.1 feet was a two and 25.8 feet a three; on the
  diagonals 22.5 feet was a two and 25.7 and 26.2 feet were threes. *Tested* (`tests/three_point_line_scoreboard.csv`).
- **But the painted line still isn't the real one:** stand right on the painted arc straight on (23.8 feet) and you
  get two. The game's line is about a foot further out. *Tested.*
- **The computer's All-Star bonus is gone.** In 95 the computer shot with +40 on All-Star. In 96 it gets nothing and
  you get -35. *95 tested; 96 from code.*

## Round 6: not fixed

- **Tired players still dunk better.** With Fatigue on, the dunk chance loses a quarter of the player's energy, so a
  fresh player loses the most. The same Starks dunk with the same roll: Fatigue off 100%, fresh 89.1%, then 91.8%,
  94.9%, worn out 97.3%. *Tested* (`tests/dunk_fatigue_bug_starks.csv`). In one running game, four fresh Starks
  layups at 89.1% and four worn-out ones at 97.3% (96 scores his layups with the same roll as dunks): all eight
  went in. *Tested* (`tests/starks_layups_fresh_vs_tired.csv`).
- **The catch-up switch is still there.** 95's Sega Assistance is called **Computer Assist** in 96, off by default,
  with the same rule: in the last 2 minutes of a quarter, the team down by 3 or more gets +32 on its shots (and +35 on
  dunks; the leading team's dunk chance is halved). *Menu tested; rule from code.*
- **The step-back rule survives, for long twos.** A two still uses the 3 Points rating past the shooter's range.
  Starks is out of it now (his range is past the line everywhere), but **53 players gain** from stepping back.
  The best: **Lee Mayberry** (Field Goals 71, 3 Points 89, range 22.5 feet). Open and squared up: 35.5% just inside
  his range, **41.8%** one step back, still a two. *Tested* (10 shots). In one running game, with the same five dice
  at both spots and a defender on every shot: 1 of 5 from inside his range, 3 of 5 from one step back. *Tested*
  (`tests/mayberry_step_back.csv`). Every player with the strip: `csv/long_two_range_quirk.csv`; see
  `charts/05_long_two_step_back_mayberry.png`. The other 250 players with a strip shoot worse past their range
  (Shaquille O'Neal's range is 11.9 feet: every jumper past that uses his 3 Points 60 instead of Field Goals 96).
  That part is the designed "range". *Worked out.*

## Round 7: what's new

- **The expansion draft is forced.** Before the first game, every mode sends you to a Toronto / Vancouver expansion
  draft, with no backing out. Automatic Draft takes one random player from each of the other 27 teams. *Tested
  (from a blank save).*
- **The real 1995 expansion rosters are hidden:** highlight Automatic Draft, then press and hold A and C together for
  about a second. The game skips the draft and loads the real June 1995 picks (Greg Anthony to Vancouver, B.J.
  Armstrong to Toronto, Anthony gone from the Knicks). It's kept in the save. *Tested (three ways, from a blank
  save, nothing changed in memory) and from code.* With a dead save battery the game forgets and asks for the draft
  at every power-on. *Tested (a blank save).*
- **New moves:** four layups off the glass, a tip-in (put-back) and a spin dribble (double-tap A while dribbling,
  needs Dribble 75+). In 71 computer-vs-computer games: spin dribbles 4-13 a game, the left and corner-side layups
  0-2 a game, **a tip-in in only one game of 71**. *Tested* (`tests/new_moves_71_games.csv`,
  `tests/new_moves_one_game.csv`; spin dribble trigger from code).
- **Moves in the cartridge that the game never uses:** a spin shot (left and right) and two tip-in slams. Nothing in
  the code picks them. Forced in, the spin shot plays cleanly; a forced tip-in slam goes up but the basket doesn't
  count. *From code (no code uses them, none seen in any game) and tested (forced).*
- **The menus were rebuilt:** create, edit and draft players, re-order rosters, a playbook with animated play
  diagrams, plays called on the fly, defensive matchups, a trivia quiz, 28/56/82-game seasons. Almost none of 95's
  menu code made it across. Trades and injuries were already in 95. *From code and seen on screen.* The default game
  is Houston at Orlando, the 1995 Finals.
- **Ratings that do something now:** Def. Rebounding and Dribbling, never read in 95, are read in 96. *From code.*
  Steals work differently: 4 x the defender's Steal rating minus the ball handler's Ball Control. *From code.*

## Round 8: hidden in the cartridge

The cartridge has 470 player records; 355 are on teams (`csv/player_ratings.csv`). *From code.* The others:

- **Michael Jordan**, #23, North Carolina, Overall 89: no real player in the cartridge is rated higher (Field Goals 96,
  Dunking 98). Not on the Bulls, not on any team.
- **Charles Barkley** (Overall 82 on screen), not on the Suns or any team.
- **27 legends** (Larry Bird, Magic Johnson, Julius Erving, Kareem Abdul-Jabbar, Wilt Chamberlain, Bill Russell, Pete
  Maravich and more), **22 of the game's developers** (names from the credits), and the **1995 draft class** (58
  rookies).
- **"Z'Ha'Dum Shadow" and "Mister Morden"**, named after Babylon 5: every rating 99. The Shadow has no picture; trade
  him onto a team and the announcer calls his name, but on the court he's a see-through silhouette. *Tested.*
- **How to get them:** go to Create Player and type the name, last name first (Jordan, then Michael). The game hands
  over the real player: face, height, school and ratings. Then he's a free agent like any created player and can be
  traded onto a team. *Tested in the running game, nothing changed in memory.*
- 4 duplicate records (Grant Hill, Scottie Pippen, Tyrone Hill, Alonzo Mourning, each with a different jersey
  number) aren't on any roster. Our guess: copies for an All-Star team, renumbered so no two share a number.
  *Guess.*

## Hidden typos?

The 95 video's John Starks oddity (better from one step back) came from his shooting range, not a typo; in 96 that
rule still works for 53 other players (Round 6). We looked for real data mistakes in 96: no jersey clashes on any
team, and the odd-looking ratings are believable (Doug Smith's short 14-foot range is the strangest). The stored
Overall isn't a plain average of the ratings: small guards get up to 2-3 points more and centers less, which looks
deliberate. *From code (the cartridge data); our reading.*

## How we tested

In the BizHawk emulator, with a script that presses the buttons, saves and reloads exact moments of a game, and logs
every shot, dunk and roll: the shooter, his distance, the rating used, every bonus, the chance and the result. The
chance the game worked out matched the formula above on every logged shot.

**Test changes** (lab tests; the video says so on screen):
- Same shot, 95 vs 96: the other players were moved off, Ewing placed on the spot once, and the shot replayed 20
  times from the same saved moment.
- Shot log and the eight-game series: the unmodified game, computer vs computer (only the dice seed was set at the
  start of each game).
- Dunk fatigue test: Fatigue switched on and Starks' energy written at the moment the dunk is checked.
- Starks layups in one running game: Fatigue switched on at the start, his energy written at each layup check, and
  his hot-hand count reset (otherwise three straight baskets skip the roll). Passes, the walk and the drive were
  real button presses; the clock and score ran the whole time.
- Hot-hand dunk: his hot-hand count was set to 3 at the dunk check.
- 3-point line scoreboard: the shooter placed once per shot and the make forced, to read the 2 or 3.
- Mayberry: placed on each spot just before the shot. In the one-game test the same five dice were set for his
  shots (and only his), so both spots could be compared.
- Every dunk (Jordan, Miner): each dunk forced in turn (the game normally picks at random); the make roll was
  real. Miner's backward slam also needed the "close in only" check switched off, because he took off too far out.
  Jordan got onto Miami through the real menus (Create Player, Trade Players).
- New moves in one game: the dice seed set at the start; the two corner-side layups forced (the only game in 71 with
  a tip-in never produced them); everything else natural.
- Hidden players, the real-rosters combo, the forced draft and the ratings screens: the unmodified game.

The game itself is not included here and never will be: **no ROMs, no game code, no game graphics.** Only our own
notes, measurements and charts.

Found something wrong, or something new? Open an issue.

The other games are on the [main page](../README.md).

---

Not affiliated with Electronic Arts, EA Sports, Sega, the NBA or the NBPA. Game, team and player names belong to
their owners.
