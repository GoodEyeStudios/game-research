# NBA Jam (Sega Genesis, 1994): the hidden rules

Findings from the GoodEye video **NBA Jam: Hidden Rules - 30 Years Later**: https://www.youtube.com/watch?v=tSk6_vqfNjk

We read the code of the Genesis version, checked what the manual, the official guide and the magazines said in 1994, and
tested it in the running game.

**Tested** = seen in the running game. **From code** = read in the code, not tested separately. **Worked out** =
calculated from tested and code numbers. **Our guess** = just that. Everything is the first Genesis release (USA). The
arcade, Super NES and later Genesis versions weren't tested.

## The short version

- **The hidden steal rating works backwards.** The game rolls 0 to 99, and the steal works if the roll is *at or above*
  your rating. John Stockton (46, tied for the highest) gets it 54% of the time per roll; Horace Grant (36, the lowest) 64%.
  *Tested: 144 of 144 rolls.*
- **Everybody gets the good dunks.** Your dunk rating doesn't limit which dunks you do until you catch fire. *Tested.*
- **The backboard isn't luck.** 4th quarter, 7 dunks already, a dunk rating of 9 or 10, and one of 23 dunks. Let go of turbo
  and you get one of them every time. *Tested.*
- **The score is in every jump shot:** +4% for every point you're behind, -4% for every point you're ahead. *Tested: 1,207 of
  1,207 shots fit the formula.*
- **There's a last-second rule that never runs**, because it looks for the quarter in the wrong place. *Tested.*
- **Releasing at the top of your jump doesn't make the shot better.** *Tested.* It does get blocked a little less.

## Files

| File | What it is |
|---|---|
| [`csv/player_ratings.csv`](csv/player_ratings.csv) | All 54 regular players: speed, dunk, DEF and the two hidden ratings (shooting and steal), with each player's steal chance per roll |
| [`tests/shots_1207.csv`](tests/shots_1207.csv) | Every logged shot from 32 simulated games: score, distance, the game's value and whether the game decided it goes in (before blocks and bounces) |
| [`tests/steals_144.csv`](tests/steals_144.csv) | Every steal roll from the same games |
| [`tests/backboard_conditions.csv`](tests/backboard_conditions.csv) | The backboard with one condition changed at a time |
| [`tests/corner_vs_straight_on.csv`](tests/corner_vs_straight_on.csv) | 100 open threes from the corner and 100 from straight on |
| [`tests/release_timing.csv`](tests/release_timing.csv) | The same shot let go early, at the top and late, open and guarded |
| [`tests/half_court_at_the_buzzer.csv`](tests/half_court_at_the_buzzer.csv) | Half-court heaves at three scores |
| [`tests/tip_off_taps.csv`](tests/tip_off_taps.csv) | The tip-off by number of taps |
| [`tests/shoves.csv`](tests/shoves.csv) | Shoves at three scores: who fell and who kept the ball |

## Steals

- The rating isn't on the select screen. It runs from 36 to 46. *From code.*
- A roll below the rating fails, so a better rating is worse. That it's a mistake is *our guess*, but the top of the list
  is Stockton, Price and Thomas: real-life ball thieves.
- One swipe gives two rolls at most, and usually one. Mashing doesn't add more. Holding the button makes the second a
  bit more likely (17 times out of 52 failed first rolls, against 11 with a quick tap). *Tested.*
- The score isn't in the steal roll. *From code.*

## Dunks

- The game has 69 rim moves: 8 layups and 61 dunks, two of them the same animation, so **60 different dunks**. Four are
  never picked. *From code; all 69 play when forced.*
- Not on fire, everyone picks from the best dunk list, even a player rated 0. On fire, the game uses your own rating, so
  a poor dunker gets a *shorter* list. *Tested: about 1,400 dunk choices.*
- The rating still decides how far out a dunk can start and who can break the glass. *From code.*

## Breaking the backboard

All of these, and then it's certain. *Tested* (`tests/backboard_conditions.csv`):

1. The 4th quarter. Not overtime.
2. That player already has 7 dunks that reached the rim. Misses count, layups don't.
3. A dunk rating of 9 or 10: Barkley, Drexler, Mutombo, Olajuwon, Malone, Larry Johnson, Ewing (9); Kemp, Wilkins,
   Pippen, Miner (10).
4. One of 23 dunks.

- **How to do it on purpose:** come in from the bottom half of the screen *without turbo* and shoot before you get to the
  rim. From more than 80 units out you always get the same dunk, and it's on the list. *Tested: 108 of 108 that reached
  the rim, plus 9 of 9 in untouched games.*
- It happened in 26 of 64 full, untouched games; 21 of those were the computer. A bot that attacks the rim all game was
  playing, so you'll see it less often.
- **You can break the glass and miss the dunk.** The miss is rolled afterwards. *Tested, twice in untouched games.*
- Once per game. New glass appears after the camera passes half court. *Tested; the trigger from code.*

## The shot

*From code; the formula matched the game's own number on 1,207 of 1,207 shots* (*tested*). The value is out of 1000:

1. Start from the hidden shooting rating (910 to 1150; Mullin is the best). Close in: +250. 300 units or more: -990.
2. Defenders nearby take some off.
3. **-2 for every unit of distance.** Distance = the longer side plus three-eighths of the shorter one (the same octagon
   as [NBA Hangtime](../nba-hangtime-n64)).
4. Tied or ahead: about 9% of shots drop to a 5% chance.
5. On fire: +750, unless you're very far out.
6. **+40 for every point behind, -40 for every point ahead.** Never below 50.
7. Layups are 900.

**The corner three.** It's about half as far from the hoop as straight on (120 units against 237), and still worth 3. Pippen,
open, 100 each: **84 from the corner, 49 from straight on.** *Tested.*

**Half court, last second.** Pippen, 108 each: 6 went in tied, 25 when 3 behind, **53 when 10 behind**. *Tested.*

**Difficulty** adds fake points to how far behind the computer players think they are: -20, -10, 0, +10, +20. Your own
computer teammate gets the same. Turning Computer Assistance off doesn't remove it. *Tested.* Share of shots the game
decided go in:

| Difficulty | Computer opponents | Your computer teammate |
|---|---|---|
| 1 (easiest) | 17% of 113 | 30% of 151 |
| 2 | 18% of 33 | 19% of 43 |
| 3 (default) | 48% of 184 | 51% of 190 |
| 4 | 64% of 78 | 74% of 74 |
| 5 (hardest) | 81% of 31 | 90% of 20 |

**4th quarter:** after a basket, the losing team's computer players get +40%, and +40% more in the last 45 seconds. *From
code; the boosts were seen in the shot logs.*

**The rule that never runs.** In the last 4 seconds of the 4th, a tied shot should drop to 5%, and a shot to tie the game
should be at least 80%. The game checks the quarter in a spot nothing ever writes to, so it always reads zero. *Tested.*
With that spot set by hand, same dice: tied shots went from 19 of 33 to 4 of 33, and threes to tie from 11 of 32 to 26 of 32.

**Bulls vs Pistons.** The story that the Bulls miss last shots against Detroit is about the arcade game. On the Genesis the
shot code never looks at the team. Pippen's last-second jumpers: 73 of 136 (54%) against Detroit, 105 of 192 (55%) against
New York. *Tested.*

## Everything else

- **Tip-off:** the game counts taps of Shoot after the players jump. Two beats the computer every time; holding doesn't
  count. *Tested.* Against a friend, more taps wins. *From code.*
- **Fire:** 3 baskets in a row with no basket by the other team. It ends when they score; there's no limit in the code, and
  our player was still on fire at 60 points. *Tested.* You never run out of turbo, but you don't get faster. *Tested.*
- **Speed rating:** about 1% between the fastest and the slowest. *From code.* Turbo is about 22%. *Tested.*
- **Goaltending:** if the ball is on the way down, a coin flip decides the call. *From code.*
- **Secret characters** are new heads on the player they replace. All 12, picked with Phoenix, had Barkley's ratings. *Tested.*
- **Shoves:** a player whose team is behind falls more often, but keeps the ball more often too. *Tested.*

## What they printed in 1994

| Claim | Source | In the game |
|---|---|---|
| Release at the top of the jump for accuracy | Manual p.8, official guide p.5, the game's own tips screen | **No.** Same chance at every release (`tests/release_timing.csv`). The top is blocked less: 1.2% against 2.1% |
| The corner three goes in more | Official guide p.64, Sega Visions Apr/May 1994 | **Yes** |
| "Occasionally, the computer cheats enormously" | GamePro, March 1994 | **Half right.** It's every shot, and it helps whoever is behind, you too |
| Fire goes out by itself | Manual p.7 | **No** |
| Fire goes out after around 30 points | Sega Visions Apr/May 1994 | **No.** Still on fire at 60 |
| Keep dunking and you can shatter the backboard | EGM 55 | **Half right.** Also the 4th quarter, the rating and the right dunk |
| Blast the backboard in the 4th quarter | Sega Visions Apr/May 1994 | **Half right** |
| The dunk you get depends on your dunk rating | Manual p.11, Sega Pro 29 | **Only on fire** |

## How we tested

In the BizHawk emulator, with scripts that press the pad and log what the game works out.

- **The 32 simulated games** (1,207 shots, 144 steals): one player pressing random buttons, three computer players. Before
  each game the difficulty and the random seed were set; nothing was changed during play. Most stopped before the 4th quarter.
- **The 64 backboard games:** untouched, a bot on the pad.
- **Lab tests:** the corner threes, release timing, half-court shots, shoves, last-second shots, tip-offs, single-condition
  backboard tests and turbo speed start from a set-up moment (score, clock, quarter or player positions set first). For the
  60-point fire run the fire was lit by us, the clock was topped up, and the other team's baskets were kept from counting
  against it.

## Thanks

The secret characters, button codes and the arcade's own score rule were documented before us, at
https://github.com/maxxthunder/nbajam. We aren't claiming those as new.

The game itself is not included here and never will be: **no ROMs, no game code, no game graphics.** Only our own notes
and measurements.

Found something wrong, or something new? Open an issue.

The other games are on the [main page](../README.md).

---

Not affiliated with Acclaim, Midway, Iguana, Sega, the NBA or the NBPA. Game, team and player names belong to their owners.
