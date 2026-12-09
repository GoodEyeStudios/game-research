# Baseball Stars (NES, 1989): what's inside the cartridge

Findings from the GoodEye video **Baseball Stars' Luck Has a Bug??**: https://www.youtube.com/watch?v=GWYuaYCwJZ8

We read the NES game's code, then tested what we found in the running game in an emulator, frame by frame, with
scripted button presses so every test can be repeated exactly.

**Tested** = seen in the running game. **From code** = read in the code, not tested separately. **Worked out** =
counted from the code's own tables (every case, not a sample).

## The short version

- **Two secret teams.** The super team code builds every player with about +9 on every rating; a normal team gets +2 at
  best. A second riddle gives the WREN team new faces and sprites, same ratings. *Tested.*
- **Batting decides how far the ball flies.** On the same perfect swing, the ball leaves the park from Batting 8. Over
  2,000 plate appearances at Batting 5 or lower: no home runs. From Batting 10 up: about 1 in 10. *Tested.*
- **Luck only works with runners on, and bases loaded is a bug.** It rolls an 8-sided die for a boost to Hitting and
  Batting. Two runners (or a runner on 3rd) gets the big boost; bases loaded reads the wrong table and gets the same
  small boost as one runner. *From code; tested.*
- **Every player has a hidden ceiling (MAX)**, rolled the day the team is made, and it never changes. In 64 made
  teams, no player could ever reach a perfect 90. *Tested.*
- **You only get paid for winning.** How much depends on who you beat and on prestige. *From code; tested.*
- **The save check.** Every power-on, the game checks the save. One wrong byte in its check pattern erases every team;
  a changed rating deletes that team. **The money is never checked**: one changed digit turned $33,000 into $733,000.
  *Tested.*
- **Lefty vs righty is just a mirror image**, but it still matters: same-side matchups hit .400, opposite side .278.
  *Tested.*
- **American Dreams are the best team by a mile**: 94% of 1,400 computer-vs-computer games. *Tested.*

## Files

| File | What it is |
|---|---|
| [`csv/baseball_stars_player_ratings.csv`](csv/baseball_stars_player_ratings.csv) | Every built-in player: ratings, hand, pitching style, prestige, and the AVG/HR/ERA on his card |
| [`csv/team_power_rankings.csv`](csv/team_power_rankings.csv) | The 8 built-in teams ranked two ways: 1,400 played games, and every game the game's own simulator can produce |
| [`csv/team_head_to_head.csv`](csv/team_head_to_head.csv) | The same, team against team |
| [`csv/max_by_slot.csv`](csv/max_by_slot.csv) | MAX (the hidden ceiling) by roster slot over 64 made teams, normal and secret |
| [`csv/home_runs_by_batting_all.csv`](csv/home_runs_by_batting_all.csv) | Home runs by Batting 0-15 (Hitting 10) |
| [`csv/home_runs_by_batting.csv`](csv/home_runs_by_batting.csv) | The low-Batting home-run count (Batting 0-8, 3,040 plate appearances) |
| [`csv/luck_boost_by_rating.csv`](csv/luck_boost_by_rating.csv) | The Luck boost for every Luck rating and runner set-up, from the game's tables (every die roll) |
| [`csv/luck_boost_measured.csv`](csv/luck_boost_measured.csv) | The Luck boost measured in game, next to the exact numbers |
| [`csv/pitch_speed_by_rating.csv`](csv/pitch_speed_by_rating.csv) | Pitch speed (the mph the game shows, and frames to the plate) for every Speed rating |
| [`csv/curve_break_by_rating.csv`](csv/curve_break_by_rating.csv) | How far a curve breaks for every curve rating, at different speeds |
| [`csv/handedness_matchups.csv`](csv/handedness_matchups.csv) | 250 at-bats for every lefty/righty matchup, straight pitches and curves |
| [`charts/`](charts) | The power rankings, and the low-Batting home runs |

## 1. The secret teams

- **Super team.** On Make Team's SELECT STRENGTH screen, press **Down, Right, Left, Down, Down, Right**. The default
  name becomes "WHEN / ISNT IT?". Name the team **"WHEN" / "IT IS."** and the game builds it with the top strength on
  every rating. *Tested.*
- When you make a team, every rating gets a random bonus. Normal strengths add on average +0.25 to +2.75 per rating;
  the secret team adds +8.75. *From code.* Measured, one team each: normal teams average 17-27 points a player (all six
  ratings added up); the secret team about 66. *Tested.*
- The secret team's players have no names, just their positions (PIT-A1, SS-1...), and you can rename every one of
  them: View Team, a player, Right to CHANGE NAME. Only made teams can be renamed. *Tested.*
- **The WREN team.** The game only counts one thing: how many times the cursor lands on VETERANS. Exactly 4 times, any
  way you like, and the default name becomes "WHAT IS / A WREN?". Name it "A BIRD." and the team gets special faces and
  batting forms. Same ratings. *From code, and tested.*

## 2. Batting: how far the ball flies

- Every hitter has six ratings, 0-15. **Batting is power**: it sets how fast the ball leaves the bat, from 62.5% at
  Batting 0 to 100% at 15. *From code.*
- **Same swing, Batting 0 to 15.** With a fixed perfect swing on a slow straight pitch (Speed 3), pulled, the ball
  stays in the park up to Batting 7 and leaves it at Batting 8. The same perfect contact hit straight over second base
  to the 400 sign: only Batting 15 is a home run (14 is caught at the wall). A second dead-centre swing needed 14; to
  left-centre, 9 was enough. *Tested.*
- How fast a home run has to be depends on where the ball goes: pulled down the line, much less speed is enough than to
  centre. *Tested.*
- **Low Batting** (`csv/home_runs_by_batting.csv`, `charts/02_home_runs_low_batting.png`). Batting 0, 3, 4 and 5: **0
  home runs in 2,060 plate appearances**. Batting 6: 1 in 348. Batting 7: 5 in 260. Batting 8: 14 in 1,046 (about 1 in
  75). *Tested.* (A home run here = the batter scored on his own hit; the HOME RUN screen was checked on examples at
  6, 7 and 8. Two inside-the-park runs at Batting 0 are not counted.)
- **Batting 10 and up: about 1 in 10** (7.9% to 13.6%, `csv/home_runs_by_batting_all.csv`). From Batting 13 a perfect
  hit is already at the game's top speed. *Tested.*

## 3. Luck (and its bug)

- Luck does nothing with the bases empty. With runners on, when the batter steps in, the game rolls an 8-sided die
  (0-7) twice: one boost for Hitting, one for Batting, for that one at-bat (capped at 15). *From code.*
- More runners, bigger boost: **two runners, or a runner on 3rd**, uses the big table. A Luck 15 hitter gets up to +7
  there, +5 with one runner. *From code; tested.*
- **The bug:** with the bases loaded the game reads past the end of its table and lands in the one-runner table. Bases
  loaded gets the same small boost as a runner on 1st. *From code; tested.*
- Average boost (from the game's tables, every die roll; `csv/luck_boost_by_rating.csv`):

| Runners | Luck 6 | Luck 9 | Luck 12 | Luck 15 |
|---|---|---|---|---|
| one runner (1st or 2nd) | 0 | +0.66 | +1.17 | +2.58 |
| two runners, or a runner on 3rd | +0.72 | +2.20 | +3.08 | **+5.08** |
| **bases loaded** | 0 | +0.66 | +1.17 | **+2.58** |

- Luck 0, 1 and 2 never do anything, and the ratings come in pairs that act the same (3 = 4, 5 = 6 ... 13 = 14).
  *From code.*
- The luckiest player is KATAYA (Japan Robins): Luck 15, Hitting 2, Batting 1. On his best roll his Batting goes from 1
  to 8. *From code; tested.*

## 4. MAX: how good a player can ever get

- Every made player has a MAX on his page: the highest his points (all six ratings added up) can ever go. It's set
  the day you make the team and never changes. *From code; tested.*
- MAX = a base for his slot in the batting order, plus a random -5 to +9, never above 90. The cleanup hitter's base is
  80 (MAX up to 89); the number 2 hitter's is 50 (MAX at most 59). In 64 made teams, no player's MAX was 90
  (`csv/max_by_slot.csv`). *From code; tested.*
- **Power Up** costs the player's salary. The game takes the money, then rolls the bonus points (1-6). At MAX the POWER
  UP option disappears. *From code; tested.*
- **The secret team:** on average more than half of its players already start at their MAX, so they can never be
  powered up. *Tested, 64 teams.*
- **The only way to a perfect 90:** hire the best STAR (84 points, $2,980,000) and hope his MAX rolls 90: 15 of 64
  rolls (about 1 in 4). *From code; tested (hired one with MAX 90).*

## 5. Money

- Only a winning human-controlled made team earns money. Against a computer team the prize depends on who you beat
  (American Dreams $100,000 down to SNK Crushers $6,000), **plus your own team's total prestige / 4, in thousands**. In
  a league, the whole prize is both teams' prestige / 4. A 2-player game against a human pays nothing. *From code.*
- **Tested:** a made team (total prestige 68) beat the SNK Crushers: +$23,000 ($6,000 + $17,000). Beat the American
  Dreams: **+$117,000**, as the end screen says ($100,000 + $17,000).
- A new team starts with $31,000-$38,000. *From code.*

## 6. The save check, and why you hold RESET

- The teams live in battery-backed memory in the cartridge, and the game never switches on that memory's write lock.
  *From code.*
- **Every power-on the game checks the save.** *Tested, each one:*
  - The first 256 bytes must read 0, 1, 2 ... 255. One wrong byte and every made team is erased.
  - Each team has a check number (kept twice). Change one rating on one player and that team is deleted. Damage just
    one of the two copies and the team survives.
  - **The money isn't checked.** One changed digit turned a team's $33,000 into $733,000, and after RESET the game
    showed $733,000 with the team still there.
- **Why hold RESET when you power off:** as the power dies, the NES's CPU can keep running for a moment and write
  garbage, and some of it can land in that memory. Holding RESET stops the CPU, so nothing gets written. That's how the
  NES works in general; we didn't measure a power-off ourselves.

## 7. Pitching

- **The change-up** (hold Up through the windup) is a dice roll on the pitcher's R CURVE rating: 2% at R CURVE 0, 44%
  at 8, 78% at 15. When it works the computer swings and misses most of the time (63-71% in full games); when it fails
  it's just a slow pitch (0-2%). *From code; tested.*
- **The computer never learns.** Its swing reads only the current pitch; nothing remembers earlier pitches. *From
  code.* Change-ups all game gave up about the same runs as normal pitching. *Tested (8 full games per set-up).*
- **Curves:** every frame you hold the pad the ball gets a push; higher rating, bigger push. The slower the pitch, the
  more it bends (`csv/curve_break_by_rating.csv`). *Tested.*
- **Speed:** about 1 mph per rating point on the game's own readout, 66 mph at Speed 0 to 86 at 15
  (`csv/pitch_speed_by_rating.csv`). *Tested.*
- **DROP does nothing in a game you play.** It's only read by the simulator, for games you don't watch. *From code;
  tested.*

## 8. Lefty vs righty

- There's no lefty/righty rule. A lefty is a mirror image: he stands on the other side of the plate. *From code.*
- But the ball comes off the bat like a bounce, so the angle of the pitch matters. 250 at-bats per matchup, same
  batter ratings, same pitches (`csv/handedness_matchups.csv`). *Tested:*
  - Straight pitches: pitcher and batter on the **same side .400**, opposite side **.278**.
  - Right-handed batters outhit lefties overall, .386 to .292.
  - A curve breaks the same way whichever arm throws it, so it always breaks in on a lefty: lefties hit about .15-.20
    against it, righties about .29.
- All of this is against the computer's swing timing.

## 9. Which built-in team is best?

Two ways, both in the running game (`csv/team_power_rankings.csv`, `charts/01_power_rankings_played.png`):

| Rank | Played (1,400 games) | Won | The game's simulator (every possible game) | Won |
|---|---|---|---|---|
| 1 | American Dreams | 94% | American Dreams | 98% |
| 2 | Ninja Blacksox | 72% | Brave Warriors | 69% |
| 3 | Ghastly Monsters | 65% | Ninja Blacksox | 65% |
| 4 | Japan Robins | 61% | Japan Robins | 62% |
| 5 | Brave Warriors | 43% | World Powers | 37% |
| 6 | World Powers | 36% | Lovely Ladies | 34% |
| 7 | SNK Crushers | 15% | Ghastly Monsters | 29% |
| 8 | Lovely Ladies | 13% | SNK Crushers | 4% |

- **Played:** every pair of teams 50 times, 25 at each park, the computer playing both sides. *Tested.*
- **Simulator** (the game's "don't watch" path): it only has **64 possible games per matchup**, so we ran all of them,
  3,584 games: these numbers are exact. Below American Dreams the two ways disagree; the played games are the real
  game. *From code; tested.*
- Both use each team's rested number-1 starter, as VS mode does.

## 10. Quick hits

- **10-run rule:** a 10-run lead ends the game after any half-inning before the 9th. *Tested.*
- **100 runs** ends the game at once: the score has two digits, so it shows 00. *Tested (score set to 99).*
- **Tied after 18 innings:** NO GAME, nobody wins. *Tested (inning count set).*
- **Attendance** comes from both teams' total prestige: 43,000 for two great teams, 7,000 for two bad ones, and the
  crowd drawn in the stands changes with it. *From code; tested over 10 pairings.*
- The scoreboard clock is how long you've been playing, in minutes. *Tested.*
- **Trade Player** appears once you've made two teams, and needs both controllers: only controller 2 can pick the
  second player. *Tested.*
- **Win a league with your own team and you get a victory parade.** *Tested.*
- **Two portraits** in the cartridge are never given to any player. *From code.*
- **Hire a player as FEMALE** (a hidden fourth row on the hire screen): same ratings and price, different portrait and
  sprite. *Tested.*
- A leftover "SYSTEM ERROR!" message sits in the substitution announcer. *Tested (forced; it prints broken).*

## How we tested

Everything is the NES game (USA) running in the Mesen emulator, with scripted button presses so each test can be
repeated exactly. Where we changed something in memory, it's listed here; everything else is real play.

- **Same-swing tests (Batting 0-15):** the same pitch, swung at on the same frame, with the dice set to the same
  starting point; only the Batting rating changed. The fielders were handed to the computer 3 frames after contact
  (otherwise your fielders stand still), so nobody touched the pitch in flight.
- **Running and Defense tests:** the same, with the fielders handed to the computer just after the pitch left the hand.
  That also let the computer steer those pitches a little in flight; both sides of each comparison got the same
  pitches.
- **Home-run counts:** computer vs computer at-bats with the batter's ratings set; nothing frozen during play.
- **Luck:** the runners were set before the batter stepped in (bases loaded this way), then real play.
- **Lefty vs righty:** the hand was set on the same batter and pitcher; same pitches, 250 at-bats each.
- **Money ($117,000):** the score was kept 15 runs ahead so the 10-run rule ended the game, and two outs were set once
  in the 1st. Team control and the money code were untouched.
- **Save check and $733,000:** one byte (one digit for the money) changed in the save, then RESET. Nothing frozen.
- **100 runs / 18 innings / attendance extremes:** the score, the inning count or the prestige totals were set once.
- **Power rankings:** real computer-vs-computer games from the first batter, each with its own random start. For the
  simulator, the game was switched into its own "don't watch" path the same way a league does it, and each of the 64
  starts was run.
- **Real play, nothing changed:** the secret team codes, renaming, MAX in 64 made teams, Power Up, hiring the 90 star,
  the change-up games, Trade Player, the parade.

The game itself is not included here and never will be: **no ROMs, no game code, no game graphics.** Only our own
notes, measurements and charts.

Found something wrong, or something new? Open an issue.

The other games are on the [main page](../README.md).

---

Not affiliated with SNK. Game names and trademarks belong to their owners.
