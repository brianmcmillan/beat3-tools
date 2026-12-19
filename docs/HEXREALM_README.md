# HEXREALM

A hex map generator for tabletop expeditions. One HTML file, no install, no
network. This describes version 1.15.3.

**1.15.3** the first line of the header box reads `H E X R E A L M - A BEAT3 TOOL`.

**1.15.2** adds a light, dark or green screen: the `[ SCREEN ]` key at the end of the bottom row cycles them, or type `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`. Light is plain black on white. The choice is the one thing the file remembers between visits, in this browser only, and it is shared by every Beat3 tool: pick green here and the others open green too.

**1.15.1** spells everything the American way (FLAVOR, RECOGNIZED, LABELED) and reads saves and tables written with the old spelling, so nothing you have saved breaks. Nothing it deals or draws has changed.

You can draw a hexcrawl map in advance, but then you are committed to it, and
most of it never gets used. This draws the country as the party walks into it.
Start on one hex, push the border where they go, and the land arrives already
in proportion — the ratio you set is kept whether the realm is seven tiles or
a hundred and sixty-nine.

## Opening it

Double-click `HEXREALM_1.15.3.html`. It runs in any browser, offline, and
talks to nothing. Nothing is stored between visits: if a map is worth keeping,
`SAVE` it before you close the tab.

You begin on a single hex, a town, with fog on every side. Press `[ CAMP ]`
and it is a band's camp instead.

## Reading a tile

```
     full (14 cols)              compact (8 cols)
      __________                    ______
     /          \                  /      \
    /  /\ /\ /\  \                 \ FOR  /
    \  || || ||  /                  ------
     \  FOREST  /
      ----------
```

A full tile carries two rows of art and the terrain's name. The compact tile
is a third the width and carries only a three-letter tag, which is why tags
default to three letters — a small map stays readable without a key beside it.
`SMALL` switches between them, and `FIT` switches between scaling the map to
the window and drawing it at full size.

A `?` is fog: an unmapped hex that borders something you have mapped.

## Laying a realm

Type a number. `37` lays a fresh realm of thirty-seven hexes; so does
`lay 37`, if you prefer words. The realm is the mapped land — see *The
horizon* below, which is drawn on top of it.

`ROLL` shuffles the land again at the same size. `+` pushes the border out by
one tile, `-` lays the realm again one tile smaller.

Sizes of 1, 7, 19, 37, 61, 91, 127 and 169 come out as complete hexagons. Any
other number is the size you asked for with a ragged outer edge, which is
usually what you want anyway.

The parchment holds 169 mapped hexes. That is the limit on the realm; what
stands beyond the frontier is drawn outside that count.

### Where the map begins

Out of the box, the first hex of every realm is a **TOWN**: the hex you begin on, the middle
of every realm you lay with a number, `ROLL`, `+` or `-`. Every adventure
starts in a town, so the map starts where the party does, and the country is
laid out around it.

The town counts in the ratio like any other tile, so the rest of the realm is
dealt around it and the proportions still hold. A realm of 24 (one full set of
the shares) still has exactly two towns, the one you start on and one more.

Which terrain the map begins on is the START column in the terrain table (see
below). It is TOWN out of the box. Tick another terrain to begin there instead,
or untick them all to deal the first hex like any other, which is how every
version before 1.14 behaved. You can still right-click the first hex and make
it something else by hand.

### Beginning on a camp

A band's adventure starts in its camp, not in a town. So the table has a
**CAMP**, a tent and a fire:

```
  /\   ,
 /__\ (*)
```

CAMP has a share of 0: the dealer never lays one. It is only ever the first
hex, when the map begins on it, or one you set down by hand.

`[ CAMP ]`, by the map, begins the map on the camp. So does typing `START`,
or `START CAMP`. The key then reads `[ TOWN ]`, and pressing it goes back.

- **The map you have keeps its shape.** If its first hex is the old start,
  that one hex is struck and the new one set in its place; everything round
  it stays. `ROLL` deals the country afresh round the camp.
- **If the first hex is something else**, because you reshaped it by
  hand, it is left alone, and the next realm you lay begins on the camp.
- **The country round a camp is the same country.** Towns are still dealt,
  at their share, so a band has somewhere to trade and a round to pass by.
  The camp is benched, so it is not counted in the ratio: the land round
  it is dealt at the table's proportions.
- **It travels.** The START tick is part of the table, so it goes into a
  saved map and an exported table, and comes back with them.

`START` with another terrain's name begins on that one instead, the same as
ticking it in the console. A table that calls its camp YURTS or TENTS, or
its town VILLAGE, switches just the same.

## Growing the map

Three ways, in increasing order of patience.

**Click a `?`** and that one hex is surveyed.

**Click a frontier tile** and all six sides of it are mapped at once — you
walked its border.

**`GROW`** surveys every unmapped slot around the whole realm at once.

Each new tile goes to whichever terrain sits furthest below its share, so the
proportions hold as the map grows rather than drifting. Ten forests in a row
will not happen unless you asked for a table that does that.

## The horizon

Some terrain is not somewhere you have walked. Mountains are the plain case:
you see them across country you have not crossed, and the tile draws them as
peaks on a skyline. Drawn into the map they read as a range you are standing
in, which is a different and much rarer thing.

So MOUNTAINS ships standing entirely beyond the frontier — one or two empty
hexes clear of the mapped land, each with fog on every side. They are real
hexes: they count in the odds, they draw their own ring of fog, and you can
walk to one if you push the border far enough.

`GROW` leaves them alone. It pushes the border of the land you are standing on
and will not walk around a peak you have not reached — otherwise it would draw
a realm of its own about the mountain and quietly join the two. You can still
step into that fog deliberately by clicking it.

Grow far enough and the map arrives beside a peak, and from then on it is
ordinary ground. New ones appear further out as the border moves.

## Shaping it by hand

Right-click any hex — or ctrl-click, or long-press on a touch screen — to
choose its terrain yourself, or to remove it. Removing a mapped hex turns it
back into a `?` you can survey again.

A hand-placed tile counts like any other, so the dealer compensates afterwards.
Force three deserts and it will withhold desert until the ratio catches up.
That is deliberate: you can put a town where the story needs one without the
rest of the map drifting away from the table you set.

## The terrain table

`ADMIN` opens the console. Nothing takes effect until you press `APPLY`, with
one exception: importing a file goes straight into play.

The default ten, and what they come to:

| terrain | share | far | start | odds |
|---|---|---|---|---|
| FOREST | 5 | | | 18.5% |
| PASTURE | 4 | | | 14.8% |
| HILLS | 4 | | | 14.8% |
| FIELDS | 3 | | | 11.1% |
| MOUNTAINS | 0 | 3 | | 11.1% |
| WILDERNESS | 3 | | | 11.1% |
| TOWN | 2 | | YES | 7.4% |
| CAMP | 0 | | | — |
| WATER | 2 | | | 7.4% |
| DESERT | 1 | | | 3.7% |

Each terrain has:

**NAME** — up to ten characters, printed on the full tile. Rename freely; a
terrain keeps its tiles, and they are redrawn in place.

**SHARE** — how much of the mapped land this terrain takes, as a ratio against
the others, not a percentage. A share of 0 benches it: it keeps the tiles it
has and can still be placed by hand, but is never dealt.

**BEYOND — FAR and GAP** — how much of it stands past the frontier. FAR is its
share out there, counted alongside SHARE, so MOUNTAINS at `SHARE 0 / FAR 3`
is 3/27 of the country and all of it distant. GAP is how many empty hexes lie
between a far tile and the map, as `1-2` or as a single `2`.

Two is as far as the fog reaches. Set a tile further out and it has its own
ring of `?` but nothing joining it to the map, so it is drawn adrift in the
black with a hole between — which reads as a gap punched in the country rather
than a peak on the horizon.

**START** — the terrain the first hex is laid as, whenever a realm is laid.
One terrain at most: ticking one unticks the others, and a file that ticks two
keeps the first and says so. TOWN ships ticked; CAMP is the other one worth
ticking (see *Beginning on a camp*). A benched START (share 0) is still laid
as the first hex, and is dealt nowhere else.

A table or saved map written before 1.14 has no START lines at all. It begins
on its town: the first terrain whose name has TOWN, CITY, VILLAGE, KEEP,
HAMLET or PORT in it, which is the same family ENCOUNTERS reads as a town. A
file from 1.14 on writes `START YES` or `START NO` on every terrain, so a
table with no start at all stays that way.

**ART — TOP and BODY** — the two rows of the full tile, eight and ten
characters. Spaces are part of the picture, which is why the file keeps them
in brackets. The tile preview at the left of each row updates as you type.

**SMALL TILE** — the tag on the compact tile, up to six characters. Leave it
blank and it takes the first three letters of the name.

`[+ TERRAIN]` adds a row and `[X]` removes one. Deleting a terrain returns its
tiles to fog, ready to be surveyed again.

## Saving and loading

`SAVE` writes the map to a text file. The picture comes first — it prints, it
reads, it goes in a folder with your session notes — and underneath it the
whole board is recorded in comment lines:

```
HEXREALM v1.15.0
8 TILES  2026-09-16
MONOSPACE FONT, WRAPPING OFF
   ...
# EVERYTHING BELOW IS A COMMENT. IMPORT THIS FILE TO CARRY ON FROM
# THIS BOARD: THE TERRAIN TABLE AND EVERY HEX ARE RECORDED IN IT.
#
# === HEXREALM SAVE DATA ===
# CELLS 0,0=0 -1,1=0 0,1=5 1,0=2 1,-1=1 0,-1=3
```

So the file is complete. `LOAD` it and you get the map back exactly, terrain
table and all — a map saved before you changed the table still opens.

`EXPORT` writes just the terrain table, and `IMPORT` reads either kind back;
the file says which it is. You can also drop a file onto the console. It takes
`.txt`, `.cfg` and `.hexrealm`.

The config is plain text, one block per terrain, meant to be hand-edited:

```
TERRAIN
  NAME   MOUNTAINS
  SHARE  0
  FAR    3
  GAP    1-2
  START  NO
  TOP    [ /\  /\ ]
  BODY   [ /##\/##\ ]
  TAG    MTN
```

A blank field is written as its key alone. Lines starting with `#` are ignored,
and the file carries a legend of what each field takes.

## Working with ENCOUNTERS

`ENCOUNTERS_0.13.3.html` in this folder rolls wandering encounters. It reads
terrain names from a HEXREALM config or a saved map, so load one there and its
keys become your terrain rather than the defaults.

Names are matched by family, not spelling — a map calling its woodland OLDWOOD
or its water MARSH still lands somewhere sensible, and terrain bends both the
odds and the scale of what you meet.

## Commands

Type these, or use the keys. Case does not matter.

| command | also | does |
|---|---|---|
| *a number* | `LAY 37`, `SIZE 37` | lay a fresh realm of that many tiles (1–169) |
| `ROLL` | `R`, `RESHUFFLE` | shuffle the land again at the same size |
| `GROW` | `EXPAND`, `EXPLORE`, `RING` | survey every unmapped slot at once |
| `+` | `MORE`, `N` | push the border out by one tile |
| `-` | `LESS`, `S` | lay the realm again with one tile fewer |
| `START` | `START CAMP`, `START TOWN` | begin the map on a camp instead of a town, or back again |
| `SAVE` | `CARVE` | carve the map into a text file, board and all |
| `LOAD` | `OPEN`, `RESTORE`, `CONTINUE` | open a saved map and carry on |
| `ADMIN` | `CONFIG`, `SETUP` | open the terrain and share configuration |
| `EXPORT` | `SAVECFG` | write the terrain table to a text file |
| `IMPORT` | `LOADCFG` | read a table or a saved map back in |
| `FIT` | `ZOOM`, `SCALE` | fit-to-screen, or full size |
| `SMALL` | `COMPACT`, `LARGE` | full tiles, or shorthand tiles |
| `LEGEND` | `LOOK`, `L` | recite the current counts into the journal |
| `CLEAR` | `CLS` | wipe the journal |
| `HELP` | `?`, `H` | the command list |
| `SCREEN` | `THEME`, `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN` | switch the screen; `SCREEN` alone cycles |

One undocumented command, `SELFTEST`, runs the file's own checks and prints a
pass/fail list. If something looks wrong after you have edited a table, run it.
A couple of other words get answers too; you will find them.

There are 51 checks as of 1.15.0. Five are new: the default table has a camp
that is never dealt; a camp start begins the map and the country round it
keeps the ratio, towns and all; START swaps town and camp in place and
leaves a hand-shaped first hex alone; a camp start travels in a save; and
the key says where it would take you. Six breaks were each caught: the
camp given a share, the swap not made, the swap made over a hand-shaped
hex, the key's label backwards, two terrains left starting, and the start
ignored when a realm is laid.

## A few things worth knowing

Nothing persists across a reload. `SAVE` before you close the tab.

A number you type is hexes of mapped land. The horizon is drawn on top, so a
realm of 61 saves as rather more than 61 hexes — the extra are the peaks.

The map is one picture: every hex and every `?` joins up. If you ever see
something drawn adrift in the black, a terrain's GAP has been set past 2.

On a phone the keys work by tap and a long press opens the terrain picker. The
screen respects a reduced-motion setting if you have one.

## See also

`ENCOUNTERS_0.13.3.html` and `ENCOUNTERS_README.md` in this folder. `TOWN_0.1.3.html`
draws the town you start in, `CAMP_0.1.3.html` the band's camp, and
`ADVENTURE_0.7.5.html` deals what it needs done. Older versions are in `_old/`.

**In ADVENTURE**, `IMPORT` a saved map and every road on a card is a real
walk across it. The town in the middle hex is where a card sets out from,
and each day of the road is a hex to roll ENCOUNTERS in. In a passage the
map carries more:
- the band's grounds are hexes of the families its kind lives on (grass
  for herders, forest for foragers, hills for pilgrims), never FARM, TOWN
  or WATER;
- WATER is a ford and MOUNTAIN a pass, each costed by the season, and a
  winter pass is shut;
- the town hex is the settled land the band must pass or go round, and a
  HILL or MOUNTAIN on the road is the ridge an UNDERGROUND sheet goes
  under.

The campaign keeps the hex where the band last stopped, so the next
passage, or the next defense of the camp, is measured from there. Before
that, a map begun on a CAMP puts the band on the camp hex; without one, a
first passage sets out from a ground near the town.

ENCOUNTERS has no camp family. A CAMP loaded there is a terrain that
matches no place family, so it rolls only subjects that are not tied to a
kind of place.
