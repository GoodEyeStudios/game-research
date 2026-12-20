# Advanced Dungeons & Dragons: Treasure of Tarmin (Intellivision, 1983)

Findings from the GoodEye video **Treasure of Tarmin: 40 Years Later**: https://www.youtube.com/watch?v=Rn9gqRbAVXE

**Zoom into every maze:** https://goodeyestudios.github.io/tarmin-mazes/ (all 65,536 in one picture, from all of them at once down to a single wall)

We read the game's code to find out how it works, then tested it in the running game in an emulator, and
played it on a real Intellivision with our own cartridge.

**Tested** = seen in the running game. **From code** = read in the code, not tested on its own.
Some tests set something up by hand to get there faster (for example the level number, or an item put in the hand).
Each test below says what was set up, and none of those set-ups touch the thing being measured.

## The short version

- **65,536 mazes from 16 pieces.** Every maze is four quarters, and each quarter is one of 16 patterns stored in the
  cartridge. 16 x 16 x 16 x 16 = 65,536 possible mazes. *From code; the maze maps here are drawn from it and match the
  real game wall for wall on the two mazes we checked.*
- **Easiest always starts in the same maze.** Easiest's first maze is the same every game (patterns 16, 15, 14 and 9).
  The other skill levels pick a new one each game, and every ladder builds a new maze. *Tested.*
- **The dice come from you.** The Intellivision has no clock. While the title screen is up, the machine keeps changing
  one number 60 times a second, and the moment you press a key picks your game. *From code, and tested: starting at
  three different moments gave three different games (except on Easiest's first maze).*
- **The Minotaur army.** The "real" Minotaur waits on one level: 2, 4, 8 or 12 (Easiest, Easy, Medium, Hard). But from
  level 16 down, about half of all monster rolls land on four monsters: the three magic doors and the Minotaur. So
  deep down there are Minotaurs everywhere, and every one of them drops the Tarmin Treasure. *Tested, with no cheats:
  see the walk-down below.*
- **The strongest weapons break the most.** Bows, crossbows and spell books break 1 time in 64 shots. The best
  crossbow (power 99) and the best spell book (power 65) break 1 time in 8. *From code, and tested: 400 shots each.*
- **One clock for all timed magic.** The invisibility potion, the better-containers potion and the vision book share one
  timer. The vision book never runs out, and reading it again restarts the timer, so you can stay invisible as long
  as you like. *Tested.*
- **Seeing through walls doesn't remove them.** The vision book just draws monsters and items in front of the walls.
  The teleport book steps you one square forward through anything except a monster. *From code; teleport tested.*
- **A bag bribes anything, even the Minotaur.** Throw a container at a monster and it stops fighting and lets you
  walk past. *Tested on a real Minotaur.*
- **Magic doors are monsters.** OPEN won't work on them. Kill one and it drops one of the special books, so the
  useful books aren't only in containers. *Tested.*
- **The score runs out of digits.** It only has room for 99,990. Past that it shows punctuation, then letters, and past
  327,670 it goes negative and prints garbage. Display only. *Tested, with the score set by hand.*
- **256 levels, then back to the top.** Take a ladder on level 256 and you're on level 1 again, and the Minotaur is
  back on level 2. *Tested.*
- **The 1981 version has a hidden credit.** Hold both bottom side buttons and push the disc to the left and a little bit
  up while you turn it on, and "Mattel Electronics presents" changes to "TJL Games presents" with a tune. The
  version that was sold doesn't have it. *Tested.*

## Files

| File | What it is |
|---|---|
| [`maps/all_65536_mazes_zoomable.png`](maps/all_65536_mazes_zoomable.png) | Every possible maze, all 65,536, in one picture (13,340 x 7,490 pixels, about 4 MB). Open it and zoom in: every wall, door and hidden door is there. Easiest's first maze is in the middle. For a sharper, smoother zoom in your browser, use the [zoom page](https://goodeyestudios.github.io/tarmin-mazes/). |
| [`maps/the_16_maze_patterns.png`](maps/the_16_maze_patterns.png) | The 16 quarter patterns every maze is built from |
| [`maps/easiest_first_maze_four_quarters.png`](maps/easiest_first_maze_four_quarters.png) | Easiest's first maze, split into its four quarters (patterns 16, 15, 14 and 9) |
| [`maps/easiest_first_maze_hidden_doors.png`](maps/easiest_first_maze_hidden_doors.png) | Easiest's first maze from above: blue = doors, pink = hidden doors |
| [`tests/weapon_breakage_400_shots.csv`](tests/weapon_breakage_400_shots.csv) | 400 shots with each weapon: how many times it broke |
| [`tests/minotaurs_per_maze_medium.csv`](tests/minotaurs_per_maze_medium.csv) | Minotaurs counted in mazes from level 2 to 256 (Medium, 4 mazes per level) |
| [`tests/minotaurs_walkdown_no_cheats.csv`](tests/minotaurs_walkdown_no_cheats.csv) | Two games played down the ladders with the controller only, nothing changed: Minotaurs on each level |

The maze pictures are our own drawings of the game's wall data (our colours, our layout), not pictures taken from the
game.

## Mazes

A maze is 12 x 12 squares. The game doesn't store whole mazes: it stores 16 patterns, each one a quarter of a maze, and
puts four of them together. The four choices are one 16-bit number, so there are 65,536 possible mazes, and every one
of them is at least a little bit different.

On Easiest, the first maze is always the same one (patterns 16, 15, 14 and 9) and you always start in the same column
on the castle map. On Easy, Medium and Hard, the first maze changes from game to game, and on every skill level each
ladder (and each gate) gives you a new maze.

We drew every maze from a copy of the game's maze builder and checked it against the real game: on two mazes, all 576
wall sides matched.

## Where the dice come from

The Intellivision has no clock, so it can't use the time of day. While the title screen is up, the machine keeps
scrambling one number, 60 times a second. When you press the key that starts the game, that number is used for
everything that follows. Press a little earlier or later and you get a different castle, different mazes and
different monsters.

## The Minotaur army

The game puts the "real" Minotaur, the one guarding the Tarmin Treasure, on exactly one level: 2 on Easiest, 4 on Easy,
8 on Medium, 12 on Hard.

Every other monster comes from a dice roll, and the dice are loaded: about half of all rolls are pushed onto four
monsters, the three magic doors and the Minotaur. The Minotaur isn't allowed above level 16, but from there on down
he turns up everywhere. Every Minotaur drops the Tarmin Treasure, and picking it up wins the game.

**Walk-down with no cheats.** A bot played Easiest from power-on with the controller only, nothing changed in the game,
and counted the Minotaurs on each level:

| Run | Level 2 | Levels 3-15 | Level 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|
| A | 1 | 0 | 0 | 2 | 3 | 5 | 4 |
| B | 1 | 0 | 2 | 2 | 1 | | |

**Count on Medium.** Four mazes on each of 16 levels from 2 to 256 (level number set by hand, then a real ladder):
exactly one Minotaur on level 8, none on levels 9 to 15, and from level 16 down usually 1 to 4 per maze (now and then
none), once 6 of the 8 monsters in a maze. See [`tests/minotaurs_per_maze_medium.csv`](tests/minotaurs_per_maze_medium.csv).

**Kill and win.** On level 17, a Minotaur killed behind a door dropped the yellow chest, and picking it up showed the
victory screen. Set up by hand: the level number, and strong stats and a strong weapon for the fight.

## Weapons that break

After every shot, the game rolls to see if the weapon breaks. Bows, crossbows, scrolls and spell books break when the
roll comes up 1 in 64. The best crossbow (power 99, the highest in the game) and the best spell book (power 65) use a
smaller die: 1 in 8. Super power, eight times as fragile. Thrown weapons (knives, axes, darts, spears) and fireballs
are always used up.

400 shots with each weapon, in one long battle:

| Weapon | Broke | The code says |
|---|---|---|
| White crossbow (power 99) | 60 times (1 in 6.7) | 1 in 8 |
| Purple spell book (power 65) | 47 times (1 in 8.5) | 1 in 8 |
| Tan bow, two other crossbows, the next-best spell book | 17 times in 1,600 shots (about 1 in 94) | 1 in 64 |

Set up by hand: the monster kept at full strength so the battle never ended, the player's strength and arrows topped
up, and the weapon put back in the hand after it broke. None of that touches the break roll. (A bow with no arrows
doesn't fire at all, so it can't break either.)

## Magic

- **One clock.** The small pink potion (better things in containers), the small purple potion (invisible) and the
  vision book all set the same timer, a random length each time. When it runs out, all of them end at once.
- **Stay invisible.** The vision book never runs out, and reading it restarts that timer without turning the other
  effects off. Keep reading it and you stay invisible. *Tested: three re-reads, still invisible every time. The timer
  was set low by hand to save waiting.* Each re-read rolls a new length, so it can also shorten the effect.
- **Invisible** means monsters can't attack you, you can't attack them, and you can walk through their squares. Not
  the Minotaur.
- **The vision book** doesn't remove walls: it draws monsters and items in front of them.
- **The teleport book** moves you one square forward, through walls and doors. It stops at the edge of the maze, and at
  monsters unless you're invisible. It never steps onto the Minotaur.
- **Large potions:** blue raises your war strength, pink your spiritual strength, and purple swaps the two.

## Magic doors and bribes

- **Magic doors are monsters.** OPEN is refused. Attack through the doorway and it dies (2 hits with a spell book), leaving
  a plain door and one of the special books (teleport, vision or Midas). Invisible, the door isn't drawn, OPEN works,
  and you walk in with no fight. *Tested on Easiest, level 3 and 4. Set up by hand: the weapon or potion in hand.*
- **Bribes.** Attack with a container (a bag, box, pack or chest) in your hand and you throw it. The monster keeps it,
  stops fighting and lets you walk through its square. *Tested twice, once on a real Minotaur on level 17.*

## Strength

- Your two strengths are your two lives: war strength against regular weapons, spiritual strength against magic.
  Either one at zero and you're dead. Both are also added to your attacks and your defense.
- Without books, growing through fights stops at 49 war and 24 spiritual. The war and spiritual books raise those
  limits (up to 199 and 99).
- In a fight, armor counts double, and your weapon counts for at least double what the screen shows.

## Breaking it

- **Score:** the game keeps your treasure score divided by 10 and prints it in 4 digits, then draws a "0" after it. So
  the most it can show is 99,990. Above that the first digit turns into punctuation, then letters (A = 170,000 and so
  on), and from 327,680 the number turns negative and the game prints a minus sign and random tiles. Display only.
  *Tested with the score set by hand.* Dying sets the score back to zero.
- **Level 256:** the level counter has 256 values. The ladder on level 256 goes to level 1, and level 2 has its guardian
  Minotaur again. *Tested; set up by hand: the level number, and strong stats for the fights.*

## The 1981 version

An earlier version of the game, from 1981, was called Minotaur. It has a hidden credit: hold both bottom side buttons
and push the disc to the left and a little bit up while you turn the console on, and the title says "TJL Games
presents" instead of "Mattel Electronics presents", and plays a tune. The programmer was Tom Loughry. The version
that was sold doesn't have this.

Other differences in 1981: no Minotaur army (the Minotaur came up about 1 time in 52), no magic doors, and the mazes
were put together from 8 hand-made pieces.

## Checked and correct

- Food and arrows stop at 99.
- Weapon power tops out at 99 (war) and 65 (spiritual), as the manual says.
- Treasure values match the manual.
- The Midas book turns weapons, armor and treasure into the platinum version.

One manual mix-up: it calls orange "greater power" and blue "fair power", but in the game blue is stronger than orange.
