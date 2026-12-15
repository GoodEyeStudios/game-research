# Madden NFL '94 (Sega Genesis, 1993): what's inside the cartridge

Findings for the GoodEye video on Madden NFL '94 (coming soon on the channel: https://www.youtube.com/@GoodEye-Studios).

We read the game's code to see how the computer calls plays, how a catch or a tackle is decided and what happens when
you flip a play, then tested it in the running game, play by play. Most tests are computer vs computer from the same
moment of a Bills vs Cowboys game, with the same random seed, so the only thing that changes is the one thing we're
testing.

**Tested** = seen in the running game. **From code** = read in the code, not tested separately. **Guess** = our best
reading, not proven. Everything is the Genesis version.

## The short version

- **The flip bug.** Flip a *pass* play and the computer's defense is thrown away: it plays 3-4 Wide Zone 1, a soft
  zone, every single time. All 38 flipped passes do it; flipped runs don't. Roll Out goes from -2.1 to +4.6 yards a
  play. *Tested and from code.*
- **The comeback bonus.** At every snap the team that's behind gets +1 on speed, acceleration, hands and strength for
  every 4 points it trails (down 28 = +7). Human or computer, it doesn't check. And because of a bug, *every* player on
  the trailing team gets the best possible reaction time. Quick Slant: +4.5 yards a play tied, +11.7 down 28.
  *Tested and from code.*
- **The computer keeps a grudge list.** Each team has a score for every play. When it stops you, the defense it used
  gets +1; when you gain, it gets -1. It never remembers *which* play you ran: only which of its defenses have worked
  against you. *Tested (a model of the play caller predicted 98 of 98 real calls).*
- **Every team calls plays exactly the same way.** All 80 teams have identical play-calling tendencies, and 28 of the
  80 offensive plays are never called by the computer at all (including Stop Clock: it never spikes the ball).
  *From code.*
- **A catch is a dice roll that repeats.** One roll is 30% (hands 0) to 80% (hands 15), but the game rolls again
  every 3-5 frames while the receiver is at the ball. *From code, rolls seen in a game log.*
- **Only three penalties:** Delay of Game, Offsides and Pass Interference. Pass interference is real but rare (1 call
  in 120 forced passes), only ever on the defense, and the banner names the wrong player. *Tested.*
- **No names, no injuries, but real rosters.** Every team has 32 players (jersey number and six ratings). The only
  substitution is the pause menu's second-string QB/HB switch. A hidden "player out" list that would swap anyone for
  a generic #20 is never used. *Tested.*

## Files

| File | What it is |
|---|---|
| [`csv/team_rosters.csv`](csv/team_rosters.csv) | All 80 teams (28 from 1993, All Madden, 12 all-time teams, 38 classic teams from 1966-1991), all 32 roster slots: jersey and the six ratings |
| [`csv/cpu_offense_odds_own_16_to_39.csv`](csv/cpu_offense_odds_own_16_to_39.csv), [`_red_zone`](csv/cpu_offense_odds_red_zone.csv), [`_trailing_late`](csv/cpu_offense_odds_trailing_late.csv) | What kind of play the computer calls on each down and distance, in percent, in three situations |
| [`csv/catch_and_interception_chance_by_rating.csv`](csv/catch_and_interception_chance_by_rating.csv) | The chance of one catch / interception roll for every hands rating |
| [`csv/comeback_bonus_by_deficit.csv`](csv/comeback_bonus_by_deficit.csv) | The bonus for every deficit from 0 to 35 points |
| [`charts/01_flip_bug.png`](charts/01_flip_bug.png) | Normal vs flipped, five plays |
| [`charts/02_comeback_bonus.png`](charts/02_comeback_bonus.png) | Tied vs down 28, two plays |
| [`charts/03_catch_chance_by_hands.png`](charts/03_catch_chance_by_hands.png) | One catch roll and one interception roll by hands rating |
| [`charts/04_cpu_offense_odds.png`](charts/04_cpu_offense_odds.png) | What the computer offense calls on each down and distance |
| [`tests/flip_*.csv`](tests) | 20 pairs per play, normal and flipped: the computer's defense call, the defense actually played, the gain |
| [`tests/comeback_*.csv`](tests) | 20 pairs per play, tied and down 28: gain, and the quarterback's ratings at the snap |
| [`tests/comeback_ratings_at_the_snap.csv`](tests/comeback_ratings_at_the_snap.csv) | All 22 players' ratings at the snap, tied vs down 28 |
| [`tests/same_play_every_down_weights.csv`](tests/same_play_every_down_weights.csv) | Roll Out called 30 downs in a row: every change to the computer's play scores |
| [`tests/offside_2_player.csv`](tests/offside_2_player.csv) | Six ways to jump offside, and which get flagged |
| [`tests/cpu_timeouts_4th_quarter_tied.csv`](tests/cpu_timeouts_4th_quarter_tied.csv) | When the computer called its timeouts, tied, last 70 seconds |
| [`tests/pass_interference_hunt.csv`](tests/pass_interference_hunt.csv) | 120 forced passes, and the one pass interference call |

Yards are real yards (the game counts in eighths of a yard). Ratings are 0-15, higher is better. **Reaction** is how
often a player re-aims (and, for a quarterback, how accurate he is). In the test files "trial" is the random seed:
the same trial number in two versions means the same moment and the same dice.

## Round 1: the flip bug

On the play-call screen you can FLIP a play to run it to the other side. In the cartridge a flipped play isn't the
same play mirrored on the fly: it's a separate play with its own number. And when the snap comes, the game checks:
is the offense's play a flipped play, is it a pass, and is the defense computer-controlled? If all three, **the
computer's defense call is replaced with 3-4 Wide Zone 1.** Whatever it picked. *From code; tested on every pass we
tried.*

| Play | Normal, average gain | Flipped, average gain | Defense when flipped |
|---|---|---|---|
| Pro Form Roll Out (pass) | -2.1 yd (12 of 20 lost yards, mostly sacks) | +4.6 yd | always 3-4 Wide Zone 1 |
| I Form Quick Slant (pass) | +4.5 yd | +7.7 yd | always 3-4 Wide Zone 1 |
| Shotgun Hail Mary (pass) | +4.3 yd | +6.2 yd (1 TD, 3 turnovers) | always 3-4 Wide Zone 1 |
| Far/Near HB Inside (run) | +6.0 yd | +5.7 yd | the computer's own call |
| Pro Form HB Toss (run) | +5.7 yd | +0.2 yd | the computer's own call |

*Tested: 20 pairs per play, the computer playing quarterback both times; only the offense's play was set by us.*
The flip kills the blitz, so far fewer sacks. It's not free: the deep zone puts defenders where a Hail Mary lands.
Flipped runs are never touched (the HB Toss drop is something else; not checked).

## Round 2: the comeback bonus

At every snap the game reloads every player's ratings from the roster, then adds a bonus to the team that's behind:
**points behind ÷ 4, rounded down,** to acceleration, top speed, hands and strength, each capped at 15. Down 4-7 is
+1, down 14 is +3, down 28 is +7. There's no check for human or computer. *From code, and tested: every player on
the trailing team got exactly that, the leading team nothing.*

**The bug:** reaction is stored backwards (lower is better) and the cap of 15 is applied the same way as for the
others, so any bonus at all sets it to the best possible value. Down by 4 points, your worst lineman reacts like the
best player in the league. *From code and tested.*

| Play | Tied 0-0 | Down 0-28 | Down 28 did better / worse |
|---|---|---|---|
| I Form Quick Slant | +4.5 yd a play | +11.7 yd a play | 11 / 4 |
| Far/Near HB Inside | +6.0 yd a play | +7.8 yd a play | 12 / 8 |

*Tested: 20 pairs per play, same moment, same seed, and the computer called the same defense in all 40 pairs. We set
the score once before the play call; nothing was frozen.* Example: the Bills' quarterback, #12, goes from speed 4,
hands 11, strength 3 to 11, 15, 10.

## Round 3: how the computer calls plays

**Before the play-call screen even opens,** the computer has picked its play. The box you see wandering around the
screen is for show: random fake button presses. *From code, tested.*

The pick is two steps. *From code; a copy of the play caller predicted the real calls exactly, 98 of 98.*

1. **What kind of play.** A table by field position, score, time left, down and distance gives the odds of each kind
   (runs, short passes, play action, Shotgun, Run & Shoot, Goal Line, punt, field goal, fakes). See
   `charts/04_cpu_offense_odds.png`. Before halftime, the score never changes the computer's calls. On 4th down in a
   normal spot it punts 98% of the time, even on 4th and 1.
2. **Which play of that kind.** Every play has a score that starts at 4. **After every play:** if the offense was
   stopped (a run under about a quarter yard, a pass under a quarter yard, any incompletion), the defense on the field
   gets +1 and the offense's play -1; if the offense gained (a run over 5/8 yard, a pass over a yard), the other way
   round. Scores go from 1 to 16 and last the whole game.

So **the computer remembers which of its defenses have stopped you, not which play you ran.** Call Roll Out every
down and it learns fast, because the same play keeps failing against the same defenses; but a defense that stopped
your run also gets credit when you pass. *Tested: Roll Out called 30 downs in a row, its score went 4-3-2-1, and every
defense that stopped it went up (one to 6).* A defense at 16 while the rest of its group sits at 4 goes from 1 call in
8 to 36% of that group's calls.

**Every team calls plays the same way.** All 80 teams have identical tendencies: the K-Gun Bills, the 1966 Packers
and the All Madden team pick from the same odds. Only the players differ. *From code.*

**Plays the computer never calls:** 28 of the 80 offensive plays and every flipped play, including both Stop Clock
plays: it never spikes the ball. On defense only 3-4 Wide Zone 2 is never called. *From code.*

**Timeouts.** Only in the 2nd or 4th quarter with 80 seconds or less. Tied or behind with the ball: it calls them
right away but keeps the last one until 15 seconds or less. *From code; tested once: timeouts at 0:55 and 0:47, the
last one kept.* It never checks whether the clock was already stopped (Guess: so it can waste them).

## Round 4: catches, interceptions, tackles

**Catch.** When the ball reaches a player, the game rolls for everyone there, offense or defense. A receiver catches if
the roll beats his hands rating: **30% for hands 0, up to 80% for hands 15.** A defender intercepts on about 3-9% a
roll. *From code.* But the roll is **repeated every 3-5 frames while the player stays at the ball**: in our game log
one receiver rolled a miss, a miss, then caught it on the third try. *Tested.* So an open receiver gets several tries.

**Throwing while ahead costs you.** If the passing team is leading, the game counts its passes over the last 10 plays
(newer ones count more). The more it throws, the easier it is to intercept: up to about 1.7 times as many picks.
When the passing team is not ahead, nothing changes. *From code, seen in the game log.*

**Tackle.** Every frame of contact is a roll: tackler's strength against the runner's strength. With equal strength,
about 24% a frame. **On a run within 2 yards of the line, it's 4 times harder to bring the runner down.** *From code,
not tested separately.*

**Fumbles** are rolled only after a tackle, from hands and how hard the hit was; a player who has just caught the ball
is 2-4 times as likely to fumble for half a second. *From code.*

**Speed.** A speed-15 player's top speed is about 3 times a speed-0 player's. A ball carrier slowly tires during a run
(never below speed 6; our estimate is about 2 points a second), and is fresh again at the next snap. *From code.*

## Round 5: penalties

There are only three in the whole game: **Delay of Game, Offsides, Pass Interference.** No holding, no false start, no
face mask.

- **Delay of Game:** the 40-second play clock runs out. *Tested.*
- **Offsides** has two separate checks. Bump an offensive lineman before the snap and it's flagged at once. Be across
  the line on the exact frame of the snap and it's flagged then. Jump over and get back before the snap: no flag.
  5 yards. *Tested in a 2-player game, only button presses: `tests/offside_2_player.csv`.*
- **Pass Interference:** a defender hits the receiver the ball was thrown to, hard, past the line, while the receiver
  is facing the ball, then a dice roll. Only called if the pass falls incomplete; first down at the spot. Only ever on
  the defense. *From code; tested: 1 call in 120 forced passes.* **The banner blames the wrong man:** "PASS
  INTERFERENCE ON #82" named the Bills receiver who was fouled; the defender was Cowboys #55. The game keeps the
  defender's number but only uses it as a yes/no flag.

## Round 6: rosters without names

There are no player names anywhere in the cartridge (the game had the NFL license, not the players'): the banners say
"PASS TO #82". But every team has a full **32-player roster**, each with a jersey number and six ratings: weight,
acceleration, top speed, reaction, hands and strength. *From code and tested.* See `csv/team_rosters.csv`.

- **Who plays is fixed by the formation.** Slot 0 is the starting quarterback, 2 the starting halfback, and so on.
  The only substitution in the game is the pause menu's "Substitute in Second String QB/HB", which uses slot 1
  instead of 0, or 3 instead of 2. Nothing else ever swaps a player, and the computer never uses it. *Tested.*
- **No injuries.** But there's a hidden "player out" list, one switch per roster slot: switched on, that player is
  replaced at the snap by a generic **#20 rated 5 at everything**. Nothing in the game ever switches one on (we
  watched it through more than a half of play). *Tested (never written); Guess: an injury feature that was cut.*
- **The all-time and classic teams.** The All-Time Cowboys start #22 at halfback (15 acceleration, 15 speed) with
  #33 as his backup (15, 12): Emmitt Smith starts, and Tony Dorsett only plays if you switch him in. On the 1977
  Cowboys #33 is the starter, rated 15/15/15. On the 1971 Cowboys #33 is someone else: Duane Thomas wore it then.
  (Names are our reading of the jersey numbers; the cartridge has none.)

---

Everything here was measured by GoodEye in an emulator. No ROM, game code or game graphics are included.
