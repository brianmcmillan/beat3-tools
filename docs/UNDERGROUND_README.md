# UNDERGROUND

A survey generator for four kinds of place underground: mines, caves,
dungeons and crypts. One HTML file, no install, no network. This describes
version 0.2.3.

**0.2.3** the first line of the header box reads `U N D E R G R O U N D - A BEAT3 TOOL`.

**0.2.2** adds a light, dark or green screen: the `[ SCREEN ]` key at the end of the bottom row cycles them, or type `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`. Light is plain black on white. The choice is the one thing the file remembers between visits, in this browser only, and it is shared by every Beat3 tool: pick green here and the others open green too.

**0.2.1** spells everything the American way (ARMORY, NEIGHBORS, FAVORED) and reads saves and tables written with the old spelling, so nothing you have saved breaks. Nothing it deals or draws has changed.

UNDERGROUND replaces three files: MINE 0.2.1, CAVE 0.8.1 and CRYPT 0.2.1.
Those three were already one program underneath. MINE was a fork of CAVE,
and CRYPT was a fork of MINE. What set them apart was a handful of numbers,
a few words, one drawing and a ground table. Here those become four
**kinds** of one sheet, chosen the way TOWN chooses its kind of town.

For the same seed, each kind draws exactly the sheet its old file drew:
square for square, way for way, exit for exit and door for door. That was
checked against all three old files (see *How it was checked*).

**0.2.0** adds one command, `THROUGH`. It opens a way to the surface at
each end of the longest walk a sheet has, so that ADVENTURE's A PASSAGE
can take a band **under** a ridge rather than into a site. Nothing else
changed: every seed draws the same sheet as it did in 0.1.0.

## Opening it

Double-click `UNDERGROUND_0.2.3.html`. It runs in any browser, offline,
and talks to nothing. Nothing is stored between visits: `SAVE` a survey
worth keeping before you close the tab.

You start with a mine of nine squares and an adit.

## The four kinds

Above the command keys is a kind row:

```
    KIND   [ MINE ] [ CAVE ] [ DUNGEON ] [ CRYPT ]
    [ PUSH ]  [ ROLL ]  [ + ]  [ - ]  [ THROUGH ]  [ SAVE ] ...
```

The highlighted key is what this sheet is now. Press another, or type
`MINE`, `CAVE`, `DUNGEON` or `CRYPT`, and the sheet is laid again as that
kind at the same size. It keeps its letter and its arrival. `KINDS` lists
the four.

A kind decides four things.

### How the carver runs

| | MINE | CAVE | DUNGEON | CRYPT |
|---|---|---|---|---|
| straight on, against a turn | 9 | 3 | 6 | 6 |
| squares a heading is held before it may turn | 3 | — | 2 | 2 |
| chance of branching to an older lead | 12% | 28% | 15% | 15% |
| chance a new square also joins its neighbors | 3% | 8% | 5% | 5% |
| a corridor goes somewhere (pull toward a room) | — | — | 1.5 a square | 1.5 a square |
| steps that carry straight on, measured | 84% | 63% | 75% | 75% |

- **A cave** is dissolved. Water takes the easy line, so a passage turns
  whenever it likes, branches often and comes back on itself.
- **A mine** is driven. A heading is held three squares before it may
  turn, so drifts run long and meet at square junctions, and the
  chambers are where the ore happened to be.
- **A dungeon or a crypt** is built. Corridors are short. The further one
  runs, the likelier the next square is a room: that is *the corridor's
  call*. The sheet comes out as rooms strung on short corridors.

### What is dealt

One table serves all four kinds, and every row has a **TYPE**:

| type | dealt in |
|---|---|
| `MINE`, `CAVE`, `DUNGEON`, `CRYPT` | that kind only |
| `BUILT` | a dungeon and a crypt |
| `COMMON` | every kind |

**LEANS** lends a row to a kind its type doesn't cover, or keeps it out of
one with `0`. `DUNGEON 1` means a share of 1 in a dungeon. As in TOWN, a
lean *is* the share in that kind, not a multiplier on it.

`BUILT` is the one type TOWN doesn't have. A dungeon and a crypt share
corridors, halls and traps, and saying so once is better than lending
every one of them to the other kind.

### Doors

A dungeon and a crypt hang doors; a mine and a cave are laid with none.

| way into a room | DUNGEON | CRYPT |
|---|---|---|
| door `[]` / `=` | 45% | 40% |
| locked `##` / `#` | 25% | 12% |
| secret `S` | 4% | 10% |
| open arch | 26% | 38% |
| a loop is secret | 30% | 50% |

A dungeon locks more of its doors, and a crypt hides more of them. Between
two passages, doors are rare in both. In any kind you can right-click a
square and step each way out of it through ARCH > DOOR > LOCKED > SECRET, so
a mine can have a ventilation door if you want one. `DOORS` rehangs the
whole sheet from the kind's odds; in a mine or a cave, that means none.

A secret door leaves the wall standing, with an S in it. It is still a way
through for everything else in the tool.

### The exits

| | way to the surface | way down | drawn |
|---|---|---|---|
| MINE | ADIT | WINZE | a shaft |
| CAVE | WAY OUT | PIT | a shaft |
| DUNGEON | GATE | STAIR | stairs |
| CRYPT | GATE | STAIR | stairs |

```
    a mine or a cave                  a dungeon or a crypt

    +--------------+  +--------------+    +--------------+  +--------------+
    |\ WINZE A04 / |  |   /______\   |    |v STAIR A04 v |  |  |=|=|=|=|   |
    |   \______/   |  | / FROM A04 \ |    |  |=|=|=|=|   |  |^ UP TO A04 ^ |
    |    DRIFT     |  |     WALK     |    |   CORRIDOR   |  |   CATACOMB   |
    +--------------+  +--------------+    +--------------+  +--------------+
       this sheet      the sheet below       this sheet      the sheet below
```

A way to the surface is drawn as arrows out through the wall, with its
word and code beside them. The words run through the whole journal and
menu: "ONE ADIT TO THE SURFACE", "SINK A PIT", "OPEN A GATE". Only the words
change; inside the tool an exit is always a way out or a way down.

How many of each a sheet is laid with also comes from the kind:

| | MINE | CAVE | DUNGEON / CRYPT |
|---|---|---|---|
| one way to the surface | 60% | 45% | 75% |
| two | 28% | 35% | 20% |
| three or four | 12% | 20% | 5% |
| ways down laid | 1 a 33 squares | 1 a 33 squares | 1 a 40 squares |
| surface found while pushing | 3% a square | 3% | 1.5% |
| way down found while pushing | 4% a square | 4% | 3% |

## A way through

Every other kind of adventure goes into a sheet for something. A band on
the move only passes it. ADVENTURE reads a sheet two ways for that:

- **with one way to the surface**, it is a SHELTER: the band waits out
  the weather in the biggest room near it;
- **with two or more**, it is a way THROUGH: in by one, and out by
  whichever is furthest from it along the sheet's own ways.

`THROUGH` makes a sheet the best case of the second reading. It finds the
longest walk on the sheet between two squares a way to the surface could
open from, and opens both ends:

```
> THROUGH
A WAY THROUGH: IN BY WAY OUT A01, OUT BY WAY OUT A02, 14 SQUARES APART
ALONG THE SHEET'S OWN WAYS. NO WALK ON THIS SHEET IS LONGER.
```

- **The walk is counted along the ways through**, never across the grid.
  Two passages side by side with rock between them are as far apart as
  the long way round makes them.
- **It closes nothing and renames nothing.** A way to the surface already
  standing at an end is kept, code and all, and one that isn't at an end
  stays open. The journal names the ones left over: a band may come in by
  one of them, and still goes out by the one furthest from where it came
  in. Right-click one and close it to keep the way through to the two
  ends.
- **It never ends on a way down**, or on the square the sheet arrives at,
  which is the foot of a stair. It may end on a square you finished with
  SEAL: a way out is somewhere the passage leads after all.
- **Four ways to the surface is still the most.** If a sheet already has
  four and opening both ends would make a fifth, THROUGH takes the
  longest walk it can open without one, and says how long the longer one
  is.

`THROUGH 18` surveys a fresh sheet of eighteen squares with no ways to
the surface but its two ends. Nobody has written the dice's codes down
yet, so there is nothing to keep. `PASSAGE` is the same command.

`examples/cave-through-18.txt` is one: a cave of eighteen squares, in by
a breakdown, along a stream and a crawl into a large room, and out past
water. Imported into ADVENTURE, a passage reads it like this:

```
ON DAY 4: THE WAY UNDER THE RIDGE, THROUGH THE CAVE ON MAP A. IN BY WAY
OUT A01, OUT BY WAY OUT A02, 14 SQUARES. ON THE WAY: A STREAM TO CROSS:
CARRY THE YOUNG (PHYSICAL). THEN THE LARGE ROOM IS SOMEBODY'S: ASK
LEAVE. THE PIT A03 GOES ON DOWN. IT IS NOT THE BAND'S WAY.
```

A sheet without THROUGH still works in a passage: one with a single way
out is a shelter, and one with several is a way through between whichever
two ADVENTURE finds furthest apart.

## Levels, across kinds

One sheet is one level, as before: `MAP B`, then `FROM A04`. The level
below doesn't have to be the same kind. A mine's winze can come down into
a cave, or a crypt's stair into the old workings under it. Set the new
sheet's kind, `MAP` letter and `FROM` code, in any order.

The arrival square is drawn in the new sheet's style, and the journal
names the code without a kind's word ("YOU COME DOWN FROM A04"), since the
tool has never seen the other sheet. Giving every sheet its own letter is
still the one thing it can't check for you.

## The ground table

41 rows, in three runs. Each run is exactly its old file's table, in the
same order: CAVE's, then MINE's, then CRYPT's. Two changes were made on
the way in:

- **NATURAL.** MINE and CRYPT each had a NATURAL row at share 0, for the
  square where the workings or the masons broke into a cave. Now there is
  one, COMMON, with LEANS `CAVE 0`. In a cave everything is natural, and
  WALK already says so.
- **BUILT.** CRYPT's COMMON rows (CORRIDOR, NARROW WAY, COLLAPSED, TRAPPED,
  PILLARED HALL) are now BUILT, so a mine or a cave doesn't deal them.

The ODDS HERE column in ADMIN is worked out for the current kind. A `--`
means the row isn't dealt here; hover over it for the reason. The last
four columns below are what each kind comes out as.

| ground | type | leans | share | form | width | size | cling | mine | cave | dungeon | crypt |
|---|---|---|---|---|---|---|---|---|---|---|---|
| WALK | cave |  | 6 | passage | wide | 1x1 | 6 | — | 24.5% | — | — |
| CRAWL | cave |  | 4 | passage | narrow | 1x1 | 5 | — | 13.2% | — | — |
| SLOPE DOWN | cave |  | 3 | passage | wide | 1x1 | 4 | — | 10.1% | — | — |
| BREAKDOWN | cave |  | 2 | passage | narrow | 1x1 | 4 | — | 5.3% | — | — |
| WATER | cave |  | 2 | passage | wide | 1x1 | 5 | — | 5.9% | — | — |
| STREAM | cave |  | 3 | passage | narrow | 1x1 | 12 | — | 11.8% | — | — |
| SMALL ROOM | cave |  | 3 | room | wide | 1x1 | 0 | — | 3.4% | — | — |
| MEDIUM ROOM | cave |  | 2 | room | wide | 2x2 | 0 | — | 9.0% | — | — |
| LARGE ROOM | cave |  | 1 | room | wide | 3x2 | 0 | — | 6.8% | — | — |
| HUGE ROOM | cave |  | 1 | room | wide | 3x3 | 0 | — | 10.1% | — | — |
| DRIFT | mine |  | 6 | passage | wide | 1x1 | 9 | 28.2% | — | — | — |
| CROSSCUT | mine |  | 4 | passage | wide | 1x1 | 6 | 14.8% | — | — | — |
| HAULAGE | mine |  | 3 | passage | wide | 1x1 | 12 | 10.8% | — | — | — |
| TIMBERED | mine |  | 3 | passage | wide | 1x1 | 6 | 10.8% | — | — | — |
| WORKED OUT | mine |  | 2 | passage | narrow | 1x1 | 5 | 3.7% | — | — | — |
| ORE PASS | mine |  | 2 | passage | narrow | 1x1 | 3 | 3.3% | — | — | — |
| RAISE | mine |  | 1 | passage | narrow | 1x1 | 2 | 1.6% | — | — | — |
| NATURAL | common | CAVE 0 | 0 | passage | wide | 1x1 | 6 | — | — | — | — |
| STATION | mine |  | 2 | room | wide | 1x1 | 0 | 1.8% | — | — | — |
| STOPE | mine |  | 3 | room | wide | 2x2 | 0 | 11.1% | — | — | — |
| LARGE STOPE | mine |  | 1 | room | wide | 3x2 | 0 | 5.5% | — | — | — |
| OPEN STOPE | mine |  | 1 | room | wide | 3x3 | 0 | 8.3% | — | — | — |
| CORRIDOR | built |  | 6 | passage | wide | 1x1 | 6 | — | — | 24.7% | 21.8% |
| CATACOMB | crypt |  | 3 | passage | wide | 1x1 | 12 | — | — | — | 10.9% |
| SEWER | dungeon |  | 2 | passage | narrow | 1x1 | 8 | — | — | 7.0% | — |
| NARROW WAY | built |  | 2 | passage | narrow | 1x1 | 4 | — | — | 6.1% | 4.4% |
| COLLAPSED | built |  | 1 | passage | narrow | 1x1 | 2 | — | — | 2.8% | 2.0% |
| TRAPPED | built | CRYPT 2 | 1 | passage | wide | 1x1 | 0 | — | — | 3.2% | 5.5% |
| TOMB | crypt |  | 3 | room | wide | 1x1 | 0 | — | — | — | 4.4% |
| OSSUARY | crypt |  | 2 | room | wide | 2x1 | 0 | — | — | — | 5.8% |
| BURIAL VAULT | crypt |  | 2 | room | wide | 2x2 | 0 | — | — | — | 11.6% |
| CHAPEL | crypt | DUNGEON 1 | 1 | room | wide | 2x2 | 0 | — | — | 5.8% | 5.8% |
| ROYAL TOMB | crypt |  | 1 | room | wide | 3x3 | 0 | — | — | — | 13.1% |
| CELL | dungeon |  | 3 | room | wide | 1x1 | 0 | — | — | 4.3% | — |
| OUBLIETTE | dungeon |  | 1 | room | wide | 1x1 | 0 | — | — | 1.4% | — |
| STOREROOM | dungeon |  | 2 | room | wide | 1x1 | 0 | — | — | 2.9% | — |
| ARMORY | dungeon |  | 1 | room | wide | 2x1 | 0 | — | — | 2.9% | — |
| GUARDROOM | dungeon | CRYPT 1 | 2 | room | wide | 2x2 | 0 | — | — | 11.5% | 5.8% |
| BARRACKS | dungeon |  | 1 | room | wide | 2x2 | 0 | — | — | 5.8% | — |
| GREAT HALL | dungeon |  | 1 | room | wide | 3x3 | 0 | — | — | 13.0% | — |
| PILLARED HALL | built |  | 1 | room | wide | 3x2 | 0 | — | — | 8.6% | 8.7% |

A mine deals 11 rows, a cave 10, a dungeon 14 and a crypt 12.

Everything is editable in `ADMIN`. **TYPE** is under SHARE and **LEANS** is
under NAME. With 41 rows the console is long; ODDS HERE shows what matters
for the kind you're on. `APPLY` refuses a table that deals nothing in the
current kind, and pressing a kind that the table deals nothing in is
refused the same way. Neither changes anything.

Two constraints on art:
- A cave is dissolved and its art has curves. Everything else was cut or
  built and is drawn with a straight edge; a test holds that for every
  row that isn't CAVE.
- A room bigger than one square tiles its art across its floor, so that
  art must not use `|`, `-` or `+`, or it reads as a wall inside the room.

## Saving and loading

A save is the picture with the data under it in comment lines. It names
its kind (`# KIND CAVE`) and carries the whole table, TYPE and LEANS
included. Loading a save switches the sheet to its kind. A save with no
kind, or one this file doesn't draw, loads as a MINE and says so.

`SAVE` writes `mine-<n>.txt`, `cave-<n>.txt`, `dungeon-<n>.txt` or
`crypt-<n>.txt`. `EXPORT` writes `underground-admin_0.2.3.cfg`.

**Old saves are not read.** A save from MINE, CAVE, CRYPT or TOWN is
recognized and named:

```
THAT IS A SAVE FROM THE OLD MINE FILE. UNDERGROUND DOES NOT READ THOSE: ITS
TABLE AND ITS SAVES ARE ITS OWN. DRAW THE SHEET AGAIN HERE, OR OPEN IT IN MINE.
```

A ground table is GROUND blocks and nothing else. Any line `IMPORT` doesn't
understand is reported, and the blocks around it still load.

## Commands

| command | also | does |
|---|---|---|
| `MINE` / `CAVE` / `DUNGEON` / `CRYPT` | the KIND keys | lay this sheet again as that kind |
| `KINDS` | `KIND`, `TYPES` | list the kinds and what each one deals |
| *a number* | `DIG 40`, `SIZE 40` | survey a fresh sheet of that many squares (1–120) |
| `PUSH` | `GROW`, `EXPLORE`, `SURVEY` | push every lead at once |
| `ROLL` | `R`, `REROLL` | survey a different sheet at the same size |
| `+` | `MORE`, `DEEPER`, `IN` | take the survey one square further |
| `-` | `LESS`, `BACK`, `OUT` | survey it again one square smaller |
| `DOORS` | `DOOR`, `HANG`, `REHANG` | hang every door again from the kind's odds |
| `EXITS` | `CODES`, `LIST` | list every exit with its code |
| `MAP B` | `LETTER`, `SHEET`, `CALL` | name this sheet and code its exits from it |
| `FROM A04` | `ARRIVE`, `UNDER`, `STARTAT` | start a fresh sheet below that way down |
| `PORTALS` | `GATES`, `ENTRANCES`, `MOUTHS` | find the ways to the surface again |
| `THROUGH` | `PASSAGE`, `PASS`, the THROUGH key | open a way to the surface at each end of the longest walk |
| `THROUGH 18` | `PASSAGE 18` | survey a fresh sheet of that many squares with only its two ends open |
| `SEAL` | `FINISH`, `DONE` | finish every square still offering somewhere to go |
| `UNSEAL` | `REOPEN`, `UNFINISH` | open every finished square back up |
| `SAVE` | `INK`, `CARVE` | ink the survey into a text file |
| `LOAD` | `OPEN`, `RESTORE`, `CONTINUE` | open a saved survey and carry on |
| `ADMIN` | `CONFIG`, `SETUP` | open the ground and share configuration |
| `EXPORT` | `SAVECFG` | write the ground table to a text file |
| `IMPORT` | `LOADCFG` | read a table or a saved survey back in |
| `FIT` | `ZOOM`, `SCALE` | fit-to-screen, or full size |
| `SMALL` | `COMPACT`, `LARGE` | full squares, or shorthand squares |
| `LEGEND` | `LOOK`, `L` | counts, with doors where the kind hangs them |
| `CLEAR` | `CLS` | wipe the journal |
| `HELP` | `?`, `H` | the command list and the key to the doors |
| `SCREEN` | `THEME`, `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN` | switch the screen; `SCREEN` alone cycles |

Everything else (leads, junctions, wedged ends, digging onward, finishing
a passage, multi-square rooms) works exactly as it did in the three old
files. Their READMEs, now in `_old/`, are still the long explanation.

## How it was checked

**0.2.0.** THROUGH changes nothing it isn't asked to. The same seeded
sheets were drawn in 0.1.0 and 0.2.0, in every kind at 1 to 120 squares:
240 of 240 came out identical, exits included. Eight checks were added,
so SELFTEST now runs 107:

- THROUGH opens both ends of the longest walk, in every kind at 9, 40
  and 90 squares. The longest walk is counted in the test from the links
  themselves, not with THROUGH's own walk, and each new way out faces out
  of the sheet;
- it closes nothing and renames nothing, and makes only what it says it
  made;
- with four ways out already, it takes the longest walk it can open, and
  says a longer one waits;
- it never ends on a way down or on the arrival square;
- one square has no way through;
- `THROUGH 18` lays a sheet with only its two ends open;
- a way through survives SAVE and LOAD;
- the THROUGH key is there, and THROUGH is in the help.

Eleven deliberate breaks of the new code each turned a test red. And in
ADVENTURE 0.3.0, 64 THROUGH sheets across the four kinds were read 384
times: every one was a way THROUGH, and on every two-gate sheet the walk
ADVENTURE counted was the one THROUGH reported.

**0.1.0.**

- **Against the old files.** For each kind, seeded sheets at 1, 5, 9, 40,
  90 and 120 squares were drawn in UNDERGROUND and in the file that kind
  came from: MINE 0.2.1, CAVE 0.8.1, or CRYPT 0.2.1 for both dungeon and
  crypt. Each sheet was then pushed out two rounds, with exits found along
  the way. Every square, ground, way through, exit, code, door and room
  came out identical: 192 of 192 sheets. The pictures were identical too,
  in full and small squares with leads and an arrival: 100 of 100.

  That's why a kind without doors rolls no dice for them. If a mine
  rolled for doors it would never hang, the rest of its sheet would come
  out different from MINE's.
- **SELFTEST.** It runs 99 checks, all passing as shipped, and every test
  starts in a crypt. The checks that were CRYPT's now run in every kind
  they apply to. New ones cover:
  - each kind's exit words and drawings, full and small;
  - the kinds' straightness coming out in order: a cave under 70%, a mine
    over 78%, dungeon and crypt between;
  - the stickiest ground of each kind running on (STREAM, HAULAGE, DRIFT,
    SEWER, CATACOMB);
  - each kind reading its own numbers, and a test's pinned number always
    being put back;
  - BUILT reaching a dungeon and a crypt only;
  - all four kind keys.
- **Mutation checks.** Sixteen deliberate breaks of the new code, and
  every earlier one from CRYPT that still applies. Each turns a test red.
  One didn't at first: the exit test was checking the drawing against
  itself. It now holds the shapes to strings written out in the test.
- **In a browser.** In each kind, SAVE → ROLL → LOAD gave the picture back
  exactly, and the right-click menu used the kind's words. Old MINE and
  CRYPT saves were named and refused. At phone width there is no sideways
  scroll, and the kind row wraps.

## The old files

`MINE_0.2.1.html`, `CAVE_0.8.1.html` and `CRYPT_0.2.1.html` have been
retired to `_old/` with their READMEs, untouched. They are the only way to
open saves made with them. Everything they draw, UNDERGROUND draws the same
from the same seed.

## See also

`ADVENTURE_0.7.5.html` imports a sheet as the site of an adventure, or as
the way under the ridge in A PASSAGE (see *A way through*).
`TOWN_0.1.3.html`, whose kind row and TYPE/LEANS table this follows.
`HEXREALM_1.15.3.html` draws the country overhead, and
`ENCOUNTERS_0.13.3.html` rolls what you meet down here. Its CAVE place
covers a mine, and its RUIN place covers a crypt or a barrow.
