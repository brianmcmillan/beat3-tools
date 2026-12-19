# CAMP

A camp plan generator for a band that moves. One HTML file, no install,
no network. This describes version 0.1.3.

**0.1.3** the first line of the header box reads `C A M P - A BEAT3 TOOL`.

**0.1.2** adds a light, dark or green screen: the `[ SCREEN ]` key at the end of the bottom row cycles them, or type `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`. Light is plain black on white. The choice is the one thing the file remembers between visits, in this browser only, and it is shared by every Beat3 tool: pick green here and the others open green too.

**0.1.1** spells everything the American way (CENTER, TRAVELING, HONORED) and reads saves and tables written with the old spelling, so nothing you have saved breaks. Nothing it deals or draws has changed.

A town stays where it was built. A band's camp goes up and comes down
with the seasons, and ADVENTURE's passages move it from one ground to the
next. CAMP draws the camp itself: households around a hearth, dealt from
one table the way TOWN deals buildings. Save it, import the save in
ADVENTURE, and the passage is dealt from **this** band: its kind, and the
households whose keepers are the people on the card.

CAMP is a fork of `TOWN_0.1.3.html`, the way MINE was a fork of CAVE.
TOWN's layout was proved on three axes to be indifferent to what it lays,
and a camp puts that claim to the test. Each of TOWN's three layouts
already fits one way of pitching a camp:

| TOWN | CAMP | what it is |
|---|---|---|
| a river strip | **a LINE** | a band halted along the track, on the move |
| a lake arc | **a LEE** | a curve in the lee of a hill: the winter ground |
| a crossroads | **a CIRCLE** | paths out from the hearth on open ground: the summer ground |

The words change and almost nothing underneath does. Three things did
change, each because a camp asks more of one part of the layout than a
town ever did: see *What changed from TOWN* below.

## Opening it

Double-click `CAMP_0.1.3.html`. It runs in any browser, offline, and
talks to nothing. Nothing is stored between visits: a camp you want to
keep is `SAVE`d to a text file, and `LOAD` brings it back.

You start with a herding band of nine households, pitched in a circle.

## What it knows

**Four kinds of band.** They are the kinds ADVENTURE's passages already
use, and none of them shares a name with a kind of town. The kind sets
which households are dealt and which ways the camp can be laid. The
kinds are the top row of keys.

| kind | why it moves | laid |
|---|---|---|
| `HERDING` | a herd to graze, and grass that runs out if they stay | circle, lee, line |
| `CARAVAN` | goods to carry, and a track that goes where they are wanted | line, circle |
| `PILGRIM` | a route song, and shrines that have to be visited in order | line, circle, lee |
| `FORAGING` | what the season gives, where the season gives it | circle, lee |

A caravan does not winter under a hill: it is on the track or it is at a
halt. Foragers do not string themselves along a track. Ask for one of
those and the file says so instead of drawing it. Switching kind to one
that is never laid the current way lays the camp the first way that kind
allows, and says so.

**Three ways to lay a camp**, the second row of keys:

- **In a line.** `LINE`. Tents and wagons along the track, with the wind
  blowing down it. That gives the camp an upwind end and a downwind end,
  the way a river has an upstream and a downstream. Nobody pitches on the
  track, just as nobody builds in the river.
- **In a lee.** `LEE`. A curve under a hill, out of the weather. There is
  a side to be against and no wind to be up or down of.
- **In a circle.** `CIRCLE`. Nothing to be against. Paths run out from the
  middle, and each one says where it goes. The destinations depend on the
  kind of band: a herding band's paths go `TO THE GRAZING` and
  `TO THE HERD`, a pilgrim band's go `TO THE CAIRN` and `TO THE SHRINE`,
  and a foraging band's go `TO THE BERRIES` and `TO THE SNARES`.

## Reading the plan

```
=== === === === === === === === === === === === === === === === === === ===

== << DOWNWIND  === === === === === === === === === === === === = UPWIND ==

=== === === === === === === ==+--------------+= === === === === === === ===
                              | [==]  [==]   |
                              |  oo    oo    |
                              | [==]  [==]   |
               +--------------+ TRADE WAGONS |...............
               |     /\       | [==]  [==]   |     (**)     :
               |HEALER'S TENT |  oo    oo    |    HEARTH    :
               |     /\       | [==]  [==]   |     (**)     :
               +------  ------+------  ------+............... .    .    .

                 .    .    .    .     THE HALTING ROW    .    .    .    .

               +------  ------+ .    .    .  +---------------------  ------+
               |     /\   o   |              |    /\  /\        /\  /\     |
               |SINGER'S TENT | .    .    .  |        ELDER'S TENT         |
               |     /\   o   |              |    /\  /\        /\  /\     |
               +--------------+ .    .    .  +--------------+--------------+
```

That is a caravan of nine in a line (`examples/camp-caravan-line-9.txt`).
The track runs along the top in ruts and marks which way the wind blows.
The camp's own row runs alongside it and carries its name. The side paths
are the columns of dots. The wagons stand against the track, where they
are loaded. The elder's tent is at the upwind end, clear of the smoke.
The hearth is open ground, marked in dots rather than walled, as TOWN's
well is, because the paths run straight into it.

A lee draws its hill as a field of `^` with `THE HILL` written on it.
A circle draws nothing around it at all: it is on open ground.

Hover over a household to read it, and click one to write it into the
journal. `SMALL` and `FIT` work as they do in TOWN.

## Where a household stands

Each household asks for one **PLACE**. TOWN's six bands keep their
machinery and take a camp's names:

| place | means | TOWN's |
|---|---|---|
| HEARTH | by the fire, on a through path | CENTRAL |
| RING | among the family tents, off the main path | INTERIOR |
| OUTSIDE | the edge: the pens, the lookout | EDGE |
| UPWIND | the upwind third of a line, where smoke and smell do not go | UPSTREAM |
| DOWNWIND | the downwind third, where they do | DOWNSTREAM |
| ALONGSIDE | against the track, or the hill | WATERFRONT |

A circle has nothing to be alongside and no wind, and a lee has no wind,
so a band laid those ways is never dealt a household that must be in
those places. The default table uses a **variant** instead:

- In a lee or a circle, the elder sits by the fire.
- The herd-reader, the pens, the smith and the drying racks go outside.
- In a circle, the trade wagons draw in to the hearth.

Everything else is TOWN's, unchanged:

- The scarcest bands choose first.
- Within a band, what a camp has one of chooses before what it has many
  of.
- A household that finds no room in its band **spills** to the nearest
  place it can stand. It is never dropped.

## The table

Thirteen households. Their names are exactly the ones ADVENTURE knows,
so every tent on a CAMP plan has a keeper on an ADVENTURE card: the
elder, the fire-keeper, the herd-reader. The family tents, the pens and
the drying racks belong to nobody in particular, and ADVENTURE draws no
keeper from them.

| household | type | share | max | size | place | notes |
|---|---|---|---|---|---|---|
| HEARTH | common | 5 | 1 | 1x1 open | HEARTH | |
| ELDER'S TENT | common | 4 | 1 | 2x1 | UPWIND | by the fire in a lee or a circle |
| HEALER'S TENT | common | 3 | 1 | 1x1 | HEARTH | |
| WEAVER'S TENT | common | 3 | 1 | 1x1 | RING | |
| SINGER'S TENT | common | 2 | 1 | 1x1 | HEARTH | leans PILGRIM 4 |
| FAMILY TENT | common | 8 | any | 1x1 | RING | |
| HERD-READER'S TENT | herding | 4 | 1 | 2x1 | UPWIND | outside in a lee or a circle |
| PENS | herding | 4 | any | 3x2 open | DOWNWIND | leans CARAVAN 1, PILGRIM 1; outside in a lee or a circle |
| TRADE WAGONS | caravan | 5 | 1 | 2x1 | ALONGSIDE | by the fire in a circle |
| SMITH'S WAGON | caravan | 3 | 1 | 1x1 | DOWNWIND | leans HERDING 1; outside in a lee or a circle |
| SHRINE CART | pilgrim | 5 | 1 | 2x1 | HEARTH | |
| TRACKER'S TENT | foraging | 4 | 1 | 1x1 | OUTSIDE | |
| DRYING RACKS | foraging | 3 | any | 2x1 open | DOWNWIND | outside in a lee or a circle |

A name can be eighteen characters long, not TOWN's fourteen, so that
HERD-READER'S TENT fits. A camp is at most forty households: past that a
band splits and goes two ways, and that is ADVENTURE's business.

## Measured

`MEASURE` rolls a hundred camps and reports the mix. Here is the share of
households standing in the place they asked for, over forty camps of
each size:

| | 9 | 20 | 30 | 40 |
|---|---|---|---|---|
| herding, circle | 98% | 100% | 99% | 100% |
| herding, lee | 94% | 99% | 98% | 100% |
| herding, line | 92% | 100% | 100% | 100% |
| caravan, line | 98% | 100% | 99% | 95% |
| caravan, circle | 97% | 97% | 100% | 98% |
| pilgrim, line | 100% | 100% | 100% | 91% |
| pilgrim, circle | 95% | 98% | 99% | 97% |
| pilgrim, lee | 100% | 97% | 100% | 98% |
| foraging, circle | 98% | 92% | 100% | 97% |
| foraging, lee | 91% | 100% | 100% | 93% |

A camp of five in a line is left out. Its row is three squares long, so
everything in it is the middle, and a household counted as spilled there
is a rounding effect, not a badly laid camp.

## What changed from TOWN

**The ends of a line are sized, as the middle always was.** TOWN
lengthens a short strip until its middle holds everything that asks for
the middle. A town has little that asks to be upstream or downstream, so
TOWN never sized the ends. A camp has a lot at each end: the elder and
the herd-reader upwind, and the pens (three by two) and the smith
downwind. In a line of nine they filled the middle as well, and the fire
itself was spilled half the time. A herding line of nine stood 73% in
place. It now stands at 92%, and a pilgrim line of nine at 100%. This
applies only while the camp is short. A long camp splits onto a back
path, as a long town does, and its ends are already long enough.

**In a circle, what stands outside is counted against the side paths.**
In a circle, the outside is the far ends of the side paths, so the pens,
the smith and the tracker took the side-path frontage that the family
tents were counting on. A caravan's circle of twenty went from 92% in
place to 97%. In a line or a lee the same count split a camp of fourteen
onto a back path, so it applies to circles only.

**The middle of a lee comes back where it was.** TOWN found the middle of
a lee by taking the first back-path square it came across, and a save
does not record the order squares are found in. A camp's big households
grow a second back path far more often than a town does. One lee in four
came back from a save with its middle moved, and every band measured
from the middle moved with it. Ties now go to the square furthest from
the front path, and then to the lowest x and y, an order that no save
can change. TOWN has the same flaw and almost never shows it.

## Saving a camp

`SAVE` writes a text file named for the camp, for example
`camp-herding-circle-12.txt`. The top of it is the plan, drawn as it is on
the screen. Underneath, in comment lines, is everything needed to get the
same camp back, exactly as in TOWN, plus the two things ADVENTURE reads:

```
# CAMP CARAVAN LINE
# LOT 1 AT 4,4 SIZE 2x1 DOOR 5,4 N  (ELDER'S TENT)
```

The first line gives what kind of band it is and how it is laid. Each
LOT line ends with a household's name in brackets. ADVENTURE 0.4.0 also
reads the plan: the paths out of a circle, which way the wind blows along
a line, the track or the hill, and each household's door. A defense of the
camp needs them, because the household hit first is the one standing out
on the side they come from. A TOWN save loaded here is named, not
read: TOWN lays a town from a different table, so open it in TOWN.

**In ADVENTURE**, `IMPORT` a CAMP save and the band's row of keys deals from
that band: a passage, a defense of the camp, or a rescue of one of its own.
`BY THE BAND` lets the band's kind decide which. The card says, for
example, *A CARAVAN BAND (LINE), 5 HOUSEHOLDS*, and its keepers are the
people of those households. Every camp this file can lay has been loaded
into ADVENTURE 0.3.0: all four kinds, every way each is laid, at
sizes from 1 to 40 households, with 500 passages dealt from them. Every household had a
keeper, and every card read cleanly. The same camps in ADVENTURE 0.4.0
dealt 800 defenses and rescues, with and without a town, a sheet and a
map: every household hit first was one the camp has, and no card spoke
of a town.

## The ADMIN console

`ADMIN` opens the household table. It works exactly as TOWN's building
table does: each row shows its square as you type, **HERE** gives the
row's share of the camp on the screen (or says why it is not dealt), and
`APPLY` redraws the camp you have rather than dealing a new one.
The fold holds REPLACES, LEANS, and a grid of what the row becomes in a
line, a lee or a circle.

`EXPORT` writes `camp-admin_0.1.3.cfg`, with one `HOUSEHOLD` block per
row:

```
HOUSEHOLD
  NAME     ELDER'S TENT
  SHARE    4
  MAX      1
  FORM     TENT
  SIZE     2x1
  PLACE    UPWIND
  TYPE     COMMON
  LEANS
  REPLACES
  LAID     ANY
  VARIANT  LEE PLACE HEARTH
  VARIANT  CIRCLE PLACE HEARTH
  TOP      [    /\  /\    ]
  BODY     [   /__\/__\   ]
  TAG      ELDER
```

**LAID** is TOWN's WATER field. It can be `ANY`, `SIDED` (a line or a
lee, not a circle), `LINE`, or `LEE`. A household that needs a line is
not dealt in a camp laid any other way.

A table typed in TOWN's words still comes in: `WATERFRONT`, `EDGE`,
`RIVER`, `LAKE`, `INLAND` and `BUILDING` are read as their camp
equivalents, so a TOWN table can be adapted to a camp one without
retyping it.

CAMP's table and ADVENTURE's both use HOUSEHOLD blocks, but they are
different tables. CAMP's says where each household pitches, and
ADVENTURE's says who keeps it and what they carry. ADVENTURE recognizes
CAMP's table and says so rather than trying to read it.

## Commands

| command | also | does |
|---|---|---|
| *a kind* | `HERDING`, `CARAVAN`, `PILGRIM`, `FORAGING` | lay this camp again as a band of that kind |
| `KINDS` | `BANDS`, `TYPES` | list the kinds and the ways each is laid |
| `LINE` | `TRACK`, `RIVER` | lay it again in a line along the track |
| `LEE` | `HILL`, `SHELTER`, `LAKE` | lay it again in the lee of a hill |
| `CIRCLE` | `ROUND`, `SUMMER`, `INLAND` | lay it again in a circle on open ground |
| *a number* | `CAMP 20`, `PITCH 20` | lay a fresh camp of that many households (1–40) |
| `ROLL` | `R`, `REROLL` | a different camp of the same size |
| `+` / `-` | `MORE` / `LESS` | lay it again with one more or one fewer |
| `LEGEND` | `LOOK`, `L` | the households, and which stand where they asked |
| `MEASURE` | `MEASURE 30`, `ODDS` | roll a hundred camps and report the mix |
| `TEXT` | `COPY` | copy the plan to the clipboard |
| `SAVE` | `INK`, `KEEP` | write the plan and the camp to a text file |
| `LOAD` | `OPEN`, `RESTORE` | open a saved camp (or drop one on the screen) |
| `ADMIN` | `CONFIG`, `TABLE` | open the household table |
| `EXPORT` / `IMPORT` | | write the table out, or read a table or a camp in |
| `FIT`, `SMALL`, `CLEAR`, `HELP` | | as in TOWN |
| `SCREEN` | `THEME`, `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN` | switch the screen; `SCREEN` alone cycles |

TOWN's words for the three layouts still work, so `RIVER`, `LAKE` and
`INLAND` lay a line, a lee and a circle.

`SELFTEST` runs 65 checks, all passing as shipped, in about fourteen
seconds. They are TOWN's 61, rewritten for the camp's table where they
depended on TOWN's (the elder moves to the fire where there is no wind,
the wagons stand along the track, a household that needs a line is not
dealt without one, and so on), plus four new ones:

- a small line has room at both ends of the wind and in the middle;
- a circle leaves its side paths to the ring;
- a lee's middle comes back where it was after a save;
- a circle's paths go where its band goes.

Each of the new checks, and the ones guarding TOWN's words in a typed
table, was tested by deliberately breaking the code it guards and
watching the check fail.

## What is not in here, and why

**The camp moving.** CAMP draws one camp, and ADVENTURE moves the band.
A passage carries the band from one ground to the next and tracks the
season, and a camp at the new ground is simply a camp laid there.

**Seasons on the plan.** A lee is the winter ground and a circle the
summer ground, but only by convention. Nothing here stops a summer lee.

## See also

`TOWN_0.1.3.html` is the file this one was forked from, and its README
explains the layout in full: paths first, plots after, and every place a
band on numbers the skeleton measures. `ADVENTURE_0.7.5.html` reads CAMP
saves and deals a passage, a defense or a rescue from them. `BEAT3_RULES.md` has the parley and
the costs a passage runs on.
