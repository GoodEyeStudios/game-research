# Double Dribble (NES, 1987): the shot you can't miss

Findings from the GoodEye video **Double Dribble: The Shot You Can't Miss**: https://www.youtube.com/watch?v=duMauA2bNos

We read the NES game's code to find out how a jump shot is decided, then tested it in the running game in an
emulator, frame by frame, and with a shot-by-shot copy of the game's shooting rules that gives the same result as the
game on all 7,722 test shots at each basket (3,861 floor spots, each let go on an even and an odd frame).

**Tested** = seen in the running game. **From code** = read in the code, not tested separately. **Worked out** =
calculated with the shot-by-shot copy (it matches the game wherever we checked).

## The short version

- **There are no dice.** A jump shot uses no random number, no player rating, no team rating, no difficulty level and
  no defender. The same spot always does the same thing. *From code, and tested (the corner test below).*
- **The money line.** Stand level with the basket (a line 4 pixels wide, straight up and down the screen) and the aim
  is dead on. From the corners at either end of that line it's a three, and it goes in. *Tested: 758 of 758.*
- **The top corner is drawn out of bounds.** Dribble onto the line up there and you lose the ball. Stop short, jump
  toward the basket and float onto the line: out of bounds doesn't count in the air. *Tested.*
- **Once the ball leaves your hand, nothing touches it.** *Tested: 27 of 60 open and 27 of 60 with all five defenders
  packed around the shooter, the same spots.*
- **Hold the button too long and you get blocked.** Let go at the top of the jump and you don't: 0 blocks in 625
  drives. *Tested.*
- **You can't block the computer's jump shot.** Your swipe doesn't reach high enough. *From code, and tested from 12
  spots.*
- **Bonus bugs:** the computer's long shots from its own half sometimes only count two; a dunk from behind the
  baseline plays the whole dunk, then gets called out of bounds for zero points; and on level 3, from the second
  period on, the computer never misses a free throw. *Tested.*

## Files

| File | What it is |
|---|---|
| [`csv/make_share_by_distance.csv`](csv/make_share_by_distance.csv) | Every in-court floor spot at the left basket, grouped by distance: how many go in |
| [`csv/shot_map_every_spot.csv`](csv/shot_map_every_spot.csv) | Every floor spot we tested at both baskets, each let go on an even and an odd frame: does an open jump shot from there go in, and is it a three |
| [`csv/money_line_by_depth.csv`](csv/money_line_by_depth.csv) | Every pixel of both money lines (4 pixels wide, level with each basket): in or not, and the points |
| [`tests/corner_test_758.csv`](tests/corner_test_758.csv) | The 758 corner shots, one row each: basket, shooter, both teams, release spot and height, result |
| [`tests/corner_test_by_group.csv`](tests/corner_test_by_group.csv) | The same 758 shots counted by basket, shooter, team and difficulty setting |
| [`charts/`](charts) | Share of spots that go in by distance, the money line depth by depth, and the corner test |

**Court units.** Positions are in the game's own pixels: `x` across the screen (0-511 over the whole court), `depth`
up the screen (the court's bottom sideline is near 23, the top one near 144, both hoops at 88; the money line
runs on past both sidelines). The court is about 4.4 pixels per
foot across the screen and 2.4 pixels per foot up and down.

## 1. No dice

Other basketball games roll dice when you shoot (Tecmo NBA Basketball and NBA Live 95 both do: see their folders).
Double Dribble doesn't.

- When you let go, the game works out the direction from the ball to the hoop and sends the ball that way, one pixel
  a frame. Nothing else goes into a jump shot: no random number, no player or team ratings, no difficulty level and
  no defender. *From code.*
- The only thing besides the spot that can matter is the release height, for a shot let go before the top of the
  jump. *From code.*
- The difficulty level does change other things: how often the computer steals the ball (5 steals at level 1, 28 at
  level 3, in the same 60,000 frames of play), and how the computer takes free throws (below). It doesn't touch a
  jump shot. *Tested.*

## 2. How it aims, and why the good spots look like spokes

- The game can't aim in every direction. It has a set list of directions, **32 per quarter turn, about 2.8 degrees
  apart**, and it snaps your shot to one of them, always rounding toward straight up and down the screen. *From code.*
- So most shots are a tiny bit off. Up close it doesn't matter. From far out that tiny bit is enough to miss. A shot
  goes in only when the ball reaches the hoop within about 2 pixels of dead centre. That leaves thin "spokes" of good
  spots out from the hoop, where your direction lands right on one of the game's. *From code and worked out.*
- Share of in-court floor spots where an open jump shot goes in (left basket, `csv/make_share_by_distance.csv`).
  *Worked out:*

| Distance | Goes in |
|---|---|
| under 8 ft | 99% |
| 8-12 ft | 89% |
| 12-16 ft | 80% |
| 16-20 ft | 65% |
| 20-24 ft | 56% |
| 24-28 ft | 45% |
| 28-32 ft | 38% |
| 32-36 ft | 33% |
| 36-40 ft | 28% |
| 40-44 ft | 24% |

- Unlike NBA Live 95's octagon, Double Dribble measures the real straight-line distance. It uses it only for the
  shot's arc, never for your odds. *From code.*

## 3. The money line

- One direction is exact: **straight up and down the screen.** Stand level with the basket and the aim error is zero.
  That's a column 4 pixels wide at each basket. *From code and tested.*
- From almost anywhere on that line the shot goes in: 539 of 596 pixels at the right basket, 570 of 596 at the left
  (`csv/money_line_by_depth.csv`, `charts/02_money_line_by_depth.png`). *Worked out; the rim spots below tested.*
- The exceptions: a few single depths in the middle and at the far bottom (depths 5, 33, 45, 57 and 61, at both
  baskets) bounce off the rim, and so do a few depths right at the hoop (85, 87, 89 and 91 at both baskets) and a
  stretch just above it on the screen at the right basket (92-110). The ball moves in little steps, and from those spots the steps drop it onto the rim a
  frame too early instead of in. *Worked out; depths 5, 33, 45, 57 and 61 tested.*
- At both ends of the line, in the corners, you're outside the 3-point line, so it's three points. *From code and
  tested.*
- **The corner test (tested):** we played long games with random button presses (all 16 team pairings at level 1, 4
  at level 3, and two 2-player games), and moved every jump shot, at the moment of release, onto a corner spot on the
  line. **758 of 758 went in, all for 3.** That covered 10 different shooters, every team on both sides, levels 1 and
  3 across periods 1-3, and shots by player 1, player 2 and the computer. 77 of them were let go before the top of the
  jump and still went in (`tests/corner_test_758.csv`, `tests/corner_test_by_group.csv`).
- **Real play (tested):** with plain button presses, nothing moved, player 1 and player 2 both scored from the bottom
  corners (dribble onto the line, stop, shoot) and from the top corners (the float, next).
- **Neither team switches ends.** Player 1 always shoots at the right basket, the computer (or player 2) always at the
  left, for the whole game. So two of the four corners are yours all game. *Tested across halftime.*
- The bottom-corner money spot is about 22.5 ft from the basket; the top one about 18.8 ft. *Worked out from the court
  scale.*

## 4. The catch: the top corner is out of bounds

- The baseline is drawn slanted, so at the top of the court it crosses the money line. Dribble onto the line up there
  and the ball goes out of bounds: turnover. *Tested.*
- The way round it: stop a little short, jump while holding toward the basket, and float onto the line in the air.
  Out of bounds doesn't count while you're in the air. Player 1 and player 2 both scored +3 this way. *Tested.*
- It has to be almost exact: float 1 pixel short (player 1) or 2 pixels past (player 2) and it bounces off the rim.
  *Tested.*
- Floating out of bounds at the bottom corner works too. *Tested.*

## 5. Defense

- **Once the ball leaves your hand, nothing touches it.** A shot in flight only checks the rim and the backboard. Test:
  60 random spots, shot open and then again with all five defenders placed tight around the shooter at the release.
  The same 27 went in both times. *From code and tested.*
- **The only chance is before you let go.** The computer defender marking you jumps the moment you jump, from any
  distance, but his jump is lower than yours. He can only take the ball early in your jump, or if you hold the button
  so long that you come back down still holding it. *From code and tested.*
  - Hold B about a third to a half of a second (20-30 frames) and you let go at the top. Hold longer and you come
    down with the ball and let go lower; hold 56 frames or more and there's no shot at all. *Tested.*
  - Released at the top: **0 blocks in 625 scripted drives** (225 + 400). Held too long (47-50 frames): 26 of 240
    drives blocked in one emulator, 24 of 24 in the other. *Tested.*
  - In ordinary play with random button presses, computer defenders blocked 2 of 31 of player 1's jump shots. *Tested.*
- **The block only checks left-right.** It checks that the defender lines up with the ball across the screen, not how
  far away he is up or down. With the shooter coming down holding the ball, the defender moved about 40 ft up the
  court (but level with the ball left-right) still blocked it. Moved about 5 ft to the side instead, at his own
  depth: no block. *From code; tested with a lab move (below).*
- **You can't block the computer's jump shot.** Your swipe (A) only reaches about 17 pixels up, and a jump shooter's
  ball is at 34 or higher from the first frame of his jump. Your computer teammates blocked 0 of 124 computer jump
  shots in ordinary play. *From code and tested:* with your player put right under the shooter, pressing A, at 12
  different spots, the computer released and scored all 12 times; the ball was never taken.

## 6. Bonus bugs

- **The computer's long threes.** Every shot from your own half of the court should count as three. At your basket
  (player 1, shooting right) it does. At the computer's basket the game forgets that check and only tests the 3-point
  arc, so some of the computer's long shots from its own half only count two. Since the teams never switch ends, in a
  1-player game the bug only ever hurts the computer (in a 2-player game, player 2). *From code; tested: a 50 ft shot
  at the left basket went in for +2.*
- **The dunk from behind the baseline.** Run past the basket behind the baseline and dunk: the game plays the whole
  dunk, then calls it out of bounds. Zero points. *Tested, real button presses.*
- **Free throws.** The meter swings up and down, and only the very top goes in, for you and for the computer. It's up
  there for 2 frames a swing (1/30 of a second). On level 3, from the second period on, the computer waits for it
  every time, so it never misses. *From code and tested: the computer 6 of 6 at that setting; a person, 4 of 4 at the
  top and 0 of 44 anywhere else.*

## How we tested

Everything is the NES game (USA) running in emulators (Mesen and BizHawk). Moves and button presses were scripted so
every test can be repeated exactly.

What was changed, and where:
- **Corner test:** each jump shot (by whoever took it, in real random play) was moved, ball and shooter, onto a corner
  spot on the line at the moment of release. Nothing else was changed. The code reads only the release spot (and the
  height for an early release), so the move doesn't change how the shot is aimed.
- **Packed defenders:** the five defenders were placed around the shooter at the release, then the shot played out.
- **Shots along the line in the video's montage:** the computer's jump shot was moved to the line at each depth.
- **"40 ft up the court" and "5 ft to the side":** at the jump, the defender was moved; nothing was frozen afterwards.
- **"You can't block":** your defender was placed right under the shooter's ball; nothing was frozen.
- **Human free throws:** there were no fouls on a human team in hours of random play, so the test was staged on a real
  computer free throw, switched to be taken with controller 2's button.
- **Real play, nothing moved:** the four corner threes, the top-corner float, the 1-2 pixel misses, held-too-long
  blocks, the 625 drives, the dunk from behind the baseline, and the random-play games (blocks, steals).

One thing to know about BizHawk: it draws the left hoop's tiles wrong (stair-stepped). Mesen and the game's own
memory draw it clean; our BizHawk clips load the clean tiles. It's only the picture, not the game.

The game itself is not included here and never will be: **no ROMs, no game code, no game graphics.** Only our own
notes, measurements and charts.

Found something wrong, or something new? Open an issue.

The other games are on the [main page](../README.md).

---

Not affiliated with Konami. Game names and trademarks belong to their owners.
