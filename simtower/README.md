# SimTower (PC, 1994)

Findings from the GoodEye video **SimTower: $1 Million Hidden in the Dirt**: https://www.youtube.com/watch?v=iw-dmZJ8dY8

What we found by reading the program and testing it in the running game. **Confirmed** means seen in the running game. **From code** means read in the program, not seen happen.

Tested mostly on version 1.1b (from a 1997 disc), on Windows 11 through winevdm. Things checked on an original version 1.0 disc (1995) say so.

## Buried treasure is not luck

It depends only on how wide the basement is, to the exact column.

| Stars | Floor | Column that pays | Money | Status |
|---|---|---|---|---|
| 1 | Basement 3 | 26th | $200,000 | Confirmed (1.1b and 1.0) |
| 2 | Basement 4 | 51st | $300,000 | Confirmed (1.1b) |
| 3 | Basement 5 | 76th | $500,000 | Confirmed (1.1b) |

- One column less gives nothing: 25, 50 and 75 columns were each checked just before the click that paid.
- Dig too early and it is lost. At 1 star we dug basement 4 to 54 columns: nothing. After the 2nd star we went on to 57: still nothing.
- The lobby has to be at least as wide as the basement.

## The $4 million start

New tower, before building anything: lobby tool, bottom floor (B10), far-left column. $2,000,000 becomes $4,000,000. It works once. Confirmed on 1.1b and 1.0. It's an official cheat, printed in the README on the CD.

## The bomb and the fire are on a calendar

| Event | First time | Then | Needs | Price |
|---|---|---|---|---|
| Bomb | Day 59 (Confirmed) | every 60 days (From code) | 2 to 4 stars and a security office | $200,000 at 2 stars, $300,000 at 3 |
| Fire | Day 83 (Confirmed) | every 84 days (From code) | 3 stars or more | $500,000 for the fire crew |

- Same 2-star tower, same day, played twice: with no security office nothing happened; with one ($100,000), the ransom note came the next morning. The office can't be removed, and the 3rd star needs one.
- First days were also checked on 1.0, at 3 stars.
- In one fire with no crew, the tower went from 964 people to 940. Four rented offices burned, at 6 workers each, which is exactly those 24. The game says no one was injured, so they were most likely just displaced.

## The movies that silence the game (1.1b only)

- Show "Big Wave" or "Western Sheriff" in the theater and the game goes silent. Loading a save doesn't fix it; restarting the game does. Also seen on Windows 95 in a virtual machine.
- Why: those soundtracks are damaged. Parts of the game's own README text sit where the sound should be, so the file won't open. The game has already reserved a sound channel for it, never gives it back, and keeps asking for that same channel.
- "Samurai Cop" is damaged too: it plays noise, but doesn't silence the game.
- Version 1.0 has none of this: all three soundtracks play normally there.
- Some sounds can still be heard afterwards (dragging out floors, for example).
- The damaged Big Wave and Western Sheriff files in the 1.1 disc were also described earlier by wyldcard: https://www.wyldcard.io/blog/simtower-remake-playable-in-browser/

## What the magazines printed

| Claim | Magazine | In the game |
|---|---|---|
| You start with $500,000 | Strategy Plus, February 1995 (written before release) | $2,000,000, also in the manual |
| A regular elevator covers 15 floors | MacUser, September 1995 | 30 floors, basements included (Confirmed, 1.1b and 1.0) |
| Runs on a 286 | PC Zone, July 1995 | The quick start guide says 386 or better, and the program uses 386-only instructions (From code) |

MacUser and Strategy Plus reviewed the Mac version, which we haven't tested; our numbers are from the Windows version.

## Not tested

Windows 3.1, a physical 1990s PC, the Mac version, and other pressings of the disc.
