# TOWN

A town plan generator. One HTML file, no install, no network. This
describes version 0.1.3.

**0.1.3** the first line of the header box reads `T O W N - A BEAT3 TOOL`.

**0.1.2** adds a light, dark or green screen: the `[ SCREEN ]` key at the end of the bottom row cycles them, or type `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`. Light is plain black on white. The choice is the one thing the file remembers between visits, in this browser only, and it is shared by every Beat3 tool: pick green here and the others open green too.

**0.1.1** spells everything the American way (CENTER, HARBOR, COLOR, HONORED) and reads saves and tables written with the old spelling, so nothing you have saved breaks. Nothing it deals or draws has changed.

0.0.1 to 0.0.4 were layout spikes: they existed to answer questions
about the layout before the machinery around it got built. 0.0.5 is the
first version that is not. The layout was proved on three axes and left
alone; what arrives here is the table it was always meant to deal
from.

- **0.0.1**: does this read as a town? It does.
- **0.0.2**: with nothing to stop it, a town of thirty came out with
  three wells and four mills. The answer was `MAX`, below.
- **0.0.3**: is *a spine and its ribs* an abstraction, or is it a river
  town wearing one? Answered by laying a second axis -- a crossroads
  town, with no water anywhere -- and finding that not one of the six
  placement bands needed a case for it.
- **0.0.4**: the third and last axis, a town curved round a lake shore.
  With it, the last thing still being read off the map rather than
  asked of the skeleton -- how far a plot is from the water, which was
  a row number -- became a flood outward from the water itself.
- **0.0.5**: five kinds of town out of one table of buildings. Which
  turned up a third thing a skeleton can run out of: a town of huts
  needs as much street as a town of barns and a quarter of the ground.
- **0.0.6**: a sixth kind, TRADING, and a fourth thing to run out of --
  the middle of town. The kind and the water became keys.
- **0.0.7**: a long town grows a second street behind its first, rather
  than growing longer. A town of sixty fits the page at full size.
- **0.1.0**: parity with the rest of the folder. `SAVE` and `LOAD` a
  town; open the building table in `ADMIN`, edit it, `EXPORT` it to a
  text file and `IMPORT` it again.

A realm is dealt; a cave is chained. A town is **dealt**. A smithy next
to a tavern says nothing about the next plot, so there is no CLING and
no KIN in here. What there is instead is a street skeleton laid first,
and every building dealt onto a plot that fronts it.

## Opening it

Double-click `TOWN_0.1.3.html`. It runs in any browser, offline, and
talks to nothing. Nothing is stored between visits: a town you want to
keep is `SAVE`d to a text file, and `LOAD` brings it back.

You start with a town of fourteen buildings.

## What it knows

**Six kinds of town**, each laid on the water it could plausibly have.
They are the top row of keys; press one to lay this town again as it.

| kind | why it is there | water |
|---|---|---|
| `FARMING` | fields all round it and a mill to grind what they grow | river, lake, inland |
| `LIVESTOCK` | a drove road, a day's drive from the last one | river, lake, inland |
| `MINING` | a seam worth following, everything else carted in | inland, river |
| `TIMBER` | standing timber and water to float it out on | river, lake |
| `OUTPOST` | somebody decided this road needed watching | inland, river, lake |
| `TRADING` | goods change hands here and everything else followed | river, lake, inland |

**Three ways to lay one**, and the kind decides which are open to it:

- **On a river.** A strip along the bank. `RIVER`.
- **On a lake.** A curve round the shore, with still water: a bank to
  build on and no current. `LAKE`.
- **Inland, at a crossroads.** Two to four roads meeting, and no water
  at all. `INLAND`.

A timber town is on the water that floated its logs, so it is never
laid inland; a mine is wherever the seam was, so it is never laid on a
lake shore. Ask for one of those and the file says so rather than
drawing it.

## Reading the plan

```
    ~~    ~~    ~~    ~~    ~~    ~~    ~~    ~~    ~~    ~~
    ~~ << DOWNSTREAM  ~~    ~~    ~~    ~~    ~~ UPSTREAM  ~
    ~~    ~~ +--------------+.............................+
               |  -|-  -|-   |   x     x       x     x     :
               |     MILL     |        MARKET SQUARE        :
               +------  ------.............................:

                 .    .    .   BRIDGE STREET   .    .    .

               +------  ------+ .    .    .  +------  ------+
               |   _[####]_   |              |     /__\     |
               |    SMITHY    | .    .    .  |    HOUSE     |
               +--------------+ .    .    .  +--------------+
```

The river runs along the top and says which way it flows, because
upstream and downstream are where some of the placement rules point.
The main street follows the bank two squares back from it and carries
its name. The lanes are the columns of dots running inland.

A building is one box over its whole footprint, with its door punched in
the wall that faces its street. **Open ground** is marked out in dots
rather than walled: a well, a market square. The street runs straight
into those, so they have no door.

`SMALL` switches to shorthand squares and `FIT` switches between
scaling the plan to the window and drawing it at full size, exactly as
in MINE.

Hover over a building to read it. Click one to write it into the
journal. Nothing can be edited by hand yet.

## How a town is laid

**Streets first.** A river town runs *parallel* to its river, because
frontage on the water is what everybody wants. So the main street is
laid along the bank, and lanes run inland off it five squares apart, the
middle one longest: a town is thickest where it started. The main street
is laid as an ordered list, upstream end first, and its index is the
upstream/downstream axis. There is no model of the current anywhere
else in the file.

**A crossroads town has no river to follow**, so it has nothing to be
a strip along. What it has instead is a reason for the roads to meet
where they do:

```
                     |  TO THE HILLS
                  ---+---
           ----------+----------  THE OLD ROAD
                  ---+---
                     |  TO THE FORD
```

Two to four roads leave the crossroads. Two of them are a road passing
through, so they are always opposite ends of one road and never an
elbow; three are a T; four are a crossroads proper. Each road carries
short lanes off it every few squares, and each one says where it goes
on its last square, because on an inland town that signpost is the only
thing saying what the place is *for*.

That is the same spine and the same ribs said differently: the arms
**are** spines, all starting at the same square, and their lanes are
ribs.

**A lake town is the river town curved round.** The shore road holds a
bank's depth from the water the whole way along, and the lanes run
inland off it exactly as they do on a river -- except that "inland" is
now a direction that changes as you walk.

```
      ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    ~~~~~~~~~~ THE LAKE ~~~~~~~~~~~~~~
  ~~~~~~~~                    ~~~~~~~~~
 +--------+                     +--------+
 | TAVERN |  . QUAY STREET .    | SMITHY |
```

The road is not laid as a circle. It is taken **from the water**: every
square that is exactly a bank's depth from it, in the same flood the
WATERFRONT band is measured in. Laid at a fixed radius instead -- which
is how this was written first -- it wandered three to five squares from
the shore, because a radius is measured across the diagonal and a flood
is not. A rounded shore also steps diagonally here and there, and a road
you cannot walk along is not a road, so an elbow goes in; an elbow is
the one square of the road that stands a square further out than the
rest.

**A long town grows a street behind, not a longer street.** A strip
along the water gets longer as the town gets bigger, and past a point it
stops being a town you can see at once and becomes a road with houses on
it. Real towns answer that the same way every time: the land along the
water is taken, so the next street goes in *behind* the first, a block
further back. So a main street is laid up to sixteen squares and no
further, and whatever the town still wants goes behind it:

```
  ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~   the river
  ======= FORD ROAD ===================   the main street, capped
       |          |          |            the lanes, now cross streets
       ======= BACK LANE =====
                  |                        and on inland past it
```

On a lake the same thing happens the same way -- the street behind is
the shore road again, a block further from the water, which on a lake is
a wider curve round the same shore. Up to three streets can go behind.
The journal names them:

```
THE TOWN HAS OUTGROWN ONE STREET: FIELD LANE AND CROSS STREET RUN BEHIND IT.
```

A back street is a **through street** -- it runs the length of the town
-- so the middle of it counts as the middle of town, and the middle of a
town with two streets is the block between them, not a point on the
first one. It is not the *main* street, though, so a house wanting to be
off the main street is happy on it. A crossroads town does not split:
its roads already run four ways.

**Then the buildings.** The whole town is dealt at once, by HEXREALM's
largest remainder with a cap on it -- see *One of each* below. Each
building is then handed a plot: a square of land against a
street, with the footprint lying flat along that street. The door is
that square. Every building fronting a street is therefore true by
construction, and the selftest checks it anyway.

**Then the streets are trimmed.** A lane that runs further inland than
the town did, or a main street running on past the last house, leads to
nobody's door. Dead ends are taken up a square at a time until every one
left has a door on it.

The street is laid with room to spare. If a building still finds nowhere
at all to stand, the street is laid longer and the town tried again.

## Where a building stands

Every building asks for one **PLACE**, and every place is a band:

| place | means |
|---|---|
| WATERFRONT | on the bank, one square from the water |
| UPSTREAM | the upstream third of the main street |
| DOWNSTREAM | the downstream third |
| CENTRAL | in the middle half of town, on a through street -- the main street, or a street behind it -- not up a lane |
| EDGE | the outskirts |
| INTERIOR | back off the main street, on a lane |

Three of those want water and a town without any is never dealt them at
all -- benched exactly as a feed mill is in a town with no river,
rather than placed and then apologized for. Two of those three want a
*current*, so a lake is not dealt them either: still water has a bank
but no up or down of it.

None of the six reads a coordinate. **How far along** comes from the
skeleton, which numbers its own squares as it lays them, upstream end
first. **How far from the water** is a flood outward from the water,
which is a row number on a river and has to be a flood on a curved
shore. **How far from the middle** is measured from wherever the
skeleton says its middle is -- the middle of a main street, the middle
of a shore, or the crossroads itself. That is why the same six
functions place a town on all three axes with no cases in them.

The scarcest bands choose first: waterfront, then up and downstream,
then central, edge, interior. Within a band, **what a town has one of
chooses before what it has many of** -- a trading town's one wharf
before its fifteen warehouses, or it never reaches the bank -- and then
the biggest footprints first, while there is still room for them.

A building inside its band is happy. One that finds no room there
**spills**: it takes the plot nearest its band rather than being
dropped. The share ratio is a promise the table makes; placement is a
preference. Every town says how that went:

```
11 OF 14 STAND WHERE THEY ASKED. SPILLED: 2 x HOUSE (INTERIOR).
```

A spilled building is drawn exactly like any other. Its tooltip says it
wanted somewhere else.

## One of each

A town has *a* smithy, *a* reeve, *a* market square. What it has more
than one of is houses. So every building carries a **MAX**, it defaults
to **one**, and the repeatable buildings are the ones marked otherwise:
HOUSE, STORAGE SHED, BARN and FARMSTEAD, which are set to 0, no limit.

That changes what SHARE means, and it is worth being clear about
because the column has not moved and the number in it now answers a
different question.

- On a **repeatable** building, SHARE is what it always was: how much of
  the town is this. Houses at 8 against barns at 4 means two houses for
  every barn, out of whatever is left once the rest have had their one.
- On a **capped** building, SHARE is **how early it turns up**. A well
  can only ever be one well, so its 5 does not buy it more of the town;
  it buys it a place in the first handful of buildings. Which building
  a town of five has, and which a town of thirty has finally got round
  to, is the whole of what share decides there.

The dealer is HEXREALM's largest remainder with one rule added: a row
that has had its MAX drops out, and its share of what is left goes to
the rows that can still take it. The surplus becomes houses. Handing
the remainder out *with* replacement was tried first and is wrong -- it
deals a fourth granary now and then for no reason the table can account
for -- so a row takes at most one from the remainder, as in HEXREALM.

## One table, six towns

There is one list of buildings, not five. Nine of them are **COMMON** --
every town has a tavern, a smithy, houses -- and the rest belong to a
kind. A row answers to the town it finds itself in three ways:

**LEANS** is its share in a town of another kind. A barn is a farming
town's at 4 and a livestock town's at 2; a cooperage is a timber town's
at 2 and turns up in a livestock town at 1, because somebody has to make
the barrels. Unlisted means the ordinary answer: a common building has
its share everywhere, and a kind's own building has nothing anywhere
else.

> Note the sense of it, which is **not** ENCOUNTERS'. There a lean
> multiplies a base rate. Here it *is* the share, in a town of that
> kind, because that is how the brief's table was written -- and because
> a multiplier cannot say "four at home, two next door" in whole
> numbers.

**REPLACES** is one building standing in for another where both would be
dealt. A company store *is* the general store of a mining town, and a
trading post is an outpost's, so those towns are dealt one store and not
two. It is written on the newcomer, so the common row never has to know
about it.

**VARIANT** is what a building is instead, where the town's water will
not support what it usually is. The **mill** is the one that needed it.
A town calls the place it grinds its grain a mill whichever way the mill
turns, so the name does not change -- but the picture and the opinion
do. On a current it is drawn with its wheel and wants the race; away
from one it is drawn with its sails and wants the wind, which is the
outskirts and not the bank. So a variant carries `PLACE` as well as the
name, the tag and the art. One building, two pictures, two ideas about
where to stand -- not a second building.

Without it a lake town had nobody at all who wanted its shore.

The **warehouse** is the second row to use it, and uses it for less:
goods come off the water where there is water and off the road where
there is not, so inland it wants a back lane instead of the bank. A
warehouse looks like a warehouse either way, so its variant carries
only a place. That is the variant doing the one thing it needs to.

## The table

The common buildings and FARMING's own, from the design brief, with its
proposed shares. The footprints are this file's call, because the brief
gave none. The brief had CHAPEL as "edge/central" and a building can only
ask for one band, so it asks for EDGE.

Measured with `MEASURE 30`, over a hundred towns of thirty buildings:

| building | share | max | size | place | each town | in band |
|---|---|---|---|---|---|---|
| WELL | 5 | 1 | 1x1 open | CENTRAL | 1.0 | 100% |
| GENERAL STORE | 4 | 1 | 2x1 | CENTRAL | 1.0 | 100% |
| TAVERN | 4 | 1 | 2x1 | CENTRAL | 1.0 | 100% |
| SMITHY | 3 | 1 | 1x1 | CENTRAL | 1.0 | 100% |
| CHAPEL | 2 | 1 | 1x2 | EDGE | 1.0 | 100% |
| REEVE'S HOUSE | 2 | 1 | 2x1 | CENTRAL | 1.0 | 100% |
| STABLES | 3 | 1 | 2x1 | EDGE | 1.0 | 100% |
| HOUSE | 8 | — | 1x1 | INTERIOR | 8.9 | 100% |
| STORAGE SHED | 3 | — | 1x1 | INTERIOR | 2.3 | 100% |
| GRANARY | 5 | 1 | 2x2 | CENTRAL | 1.0 | 100% |
| BARN | 4 | — | 2x2 | INTERIOR | 4.3 | 100% |
| MILL | 3 | 1 | 2x1 | WATERFRONT (EDGE off a current) | 1.0 | 100% |
| FARMSTEAD | 4 | — | 2x2 | EDGE | 4.4 | 100% |
| MARKET SQUARE | 3 | 1 | 2x2 open | CENTRAL | 1.0 | 100% |

One of each, houses 30% of the town, and **every building standing
where it asked**. At sixty it is the same story: one of each, and
houses, sheds, barns and farmsteads divide the other forty-nine in
their own ratio.

This is what the caps bought, and it is worth seeing what it fixed. In
0.0.1 the same table gave 2.7 wells, 2.3 general stores, 1.7 market
squares and four mills side by side on the bank, and only 77% of
buildings stood in the band they asked for -- because seven of the
fourteen buildings ask for the middle of the main street, and at 2.7
wells apiece that was half the town wanting a quarter of the frontage.
Capped at one each, the middle is no longer oversubscribed and nothing
has to spill. The shares themselves were left exactly as the brief
proposed. They did not need tuning; they needed a ceiling.

## The other five kinds

| kind | its own buildings |
|---|---|
| LIVESTOCK | stockyards, auction ring, drover's inn, dairy barn, feed mill, tannery, slaughterhouse |
| MINING | mine mouth, assay office, smelter, company store, bunkhouse, powder house |
| TIMBER | sawmill, log pond, lumberyard, cooperage, charcoal kiln |
| OUTPOST | watchtower, garrison, trading post, waystation |
| TRADING | warehouse, wharf, caravan yard, counting house, guild hall, toll house |

Plus whatever leans their way: a mining town gets charcoal kilns and a
watchtower, a timber town and an outpost both get bunkhouses, a
livestock town gets barns and a market square at a lower rate than a
farming one -- and a trading town gets the market square at a
*higher* one, because a market town's market is its largest single
feature. Warehouses lean into timber and mining towns; a toll house and
a caravan yard lean into outposts, which collect tolls on the same
roads.

A trading town keeps the general store *and* has a counting house:
they are different trades. The wharf is benched inland -- no water, no
wharf -- and the caravan yard is what an inland trading town has
instead. The toll house stands at the edge, on the way in, which is
where a toll is actually collected.

Two of them want a current and are simply not dealt without one: the
tannery and the slaughterhouse stand **downstream**, which still water
has no notion of. The feed mill wants a race, like the mill, but has no
variant of its own, so a lake livestock town has no feed mill. Whether
it should turn by wind too is the kind of question `MEASURE` and a look
at the plan will answer better than an argument.

## Measured, every kind on every water it claims

`MEASURE`, reading the percentage that stood in the band they asked for,
and how wide the widest of the towns of sixty came out, in squares:

| | 30 | 60 | widest at 60 |
|---|---|---|---|
| FARMING, river | 100% | 100% | 18 |
| FARMING, lake | 100% | 100% | 23 |
| FARMING, inland | 99% | 100% | 27 |
| LIVESTOCK, river | 100% | 100% | 17 |
| LIVESTOCK, lake | 100% | 100% | 21 |
| LIVESTOCK, inland | 99% | 100% | 20 |
| MINING, inland | 100% | 100% | 17 |
| MINING, river | 98% | 98% | 18 |
| TIMBER, river | 97% | 99% | 19 |
| TIMBER, lake | 100% | 100% | 19 |
| OUTPOST, inland | 100% | 100% | 15 |
| OUTPOST, river | 100% | 100% | 18 |
| OUTPOST, lake | 97% | 100% | 20 |
| TRADING, river | 100% | 88% | 19 |
| TRADING, lake | 100% | 86% | 21 |
| TRADING, inland | 98% | 100% | 20 |

**A trading town of sixty on water is the one that spills, and it is
only ever warehouses.** Fifteen of them want the bank, and a quay the
width of the page holds about seven; the rest stand on the street
behind, which is what warehouses behind a quay look like. Everything
else -- the wharf, the counting house, the well -- stands where it
asked.

The bands hold on all three axes with the same six functions and no
special cases. **What is different is the street.** A straight main
street is the shortest way to front a town; a shore has to bend round
the water and a crossroads has to reach the far end of every road, so
they lay more street for the same buildings. That is what those towns
look like from above, so nothing tries to prevent it.

**What a skeleton can run out of, and it is four things.** The streets
are laid with room to spare and grown until they will take the
buildings -- but "take" turned out to mean four different tests, each
found by a kind of town that failed it:

- **ground**, against the footprints. A town of barns needs four times
  the land a town of huts does.
- **frontage**, against the number of buildings. And exactly the same
  amount of street. Sizing on ground alone laid mining and outpost
  towns too short, and they spilled at 65--84%.
- **lane frontage**, against what wants to be off the main street. Most
  of a shore road's frontage *is* the shore road, so a lake town could
  pass the first two and still have its houses standing on the front.
- **the middle**, against what wants to be central. A trading town
  wants a counting house and a guild hall in a middle that already
  holds seven common buildings.

The first three make a town **long**, and a long town splits. The middle
does not: it may lengthen a main street up to where a town would split,
and no further. A village has as many buildings wanting the middle as a
town does -- seven common ones -- and it is not long; letting its well
split it onto a back street was the first thing the second street did
wrong. But once a town *is* long, the middle is honored in full, and
the streets behind keep growing until the block between them will hold
what wants it.

## Wide towns

**Every river and lake town now fits the page at full size**, up to
sixty buildings, because none of them is more than about twenty squares
wide. Before the second street a river town of sixty was thirty-six
squares wide and did not fit at any size FIT would draw -- which had
been true since 0.0.1, and nobody saw it because the fit test only ever
tried thirty.

A **crossroads town** of sixty can still reach twenty-seven squares:
its roads run four ways, and the second street was asked for long towns,
which a crossroads is not. `SMALL` fits every kind on every water at
sixty, which a selftest holds, and if a town is too wide for full size
the journal says so and says `SMALL`.

**A village is the exception, and is meant to be.** At fourteen
buildings, 78% stand in their band; at five, 57%. A village's lanes are
a square or two long, so its houses stand on the main street. That is
what a village looks like, so nothing tries to prevent it -- and the
journal says so every time:

```
11 OF 14 STAND WHERE THEY ASKED. SPILLED: 2 x HOUSE (INTERIOR).
```

## Saving a town

`SAVE` writes a text file named for the town --
`town-farming-river-30.txt`. The top of it is the plan itself, drawn
exactly as it is on the screen, so it prints and reads in any text
editor with a monospace font and wrapping off. In SMALL mode it adds a
key of the tags.

Underneath the picture, in comment lines, is **everything needed to have
the same town back**: the building table it was dealt from, what kind of
town it is and on what water, every square of water and street, every
street's name, where each road out goes, how far along the river or
shore each street square is, and every lot. A lot is one line and says
what it is:

```
# LOT 13 AT 14,-1 SIZE 2x2 DOOR 14,-1 W  (MARKET SQUARE)
```

Squares are written as runs along a row -- `0..15,3` is sixteen squares
of row 3 -- because a lake is a couple of hundred squares. What can be
worked out again (the distance from the water, the middle of town, the
signposts) is not written; it is worked out again by the code that
worked it out the first time.

`LOAD`, or a file dropped anywhere on the screen, puts the town and its
table back **exactly** -- the selftest compares the picture character
for character, on all three axes. Every lot is checked on the way in
against the rules a dealt town is held to: it stands on land, overlaps
nothing, and its door opens onto a street. A lot that fails is left off
and the journal says how many and why, rather than drawing it through a
wall. A file that turns out to hold no town at all is refused, and the
town you had is left untouched.

A save from MINE, CAVE or HEXREALM is recognized and named rather than
refused as gibberish -- it simply belongs to another file.

## The ADMIN console

`ADMIN` opens the building table: one row per building, every column
built from the schema, so a field added to the table appears in the
console without any markup. Each row shows its square at full size and
in shorthand as you type.

| column | fields |
|---|---|
| NAME / SMALL TAG | the name, and the tag drawn in SMALL mode |
| SHARE / MAX | the ratio, and how many one town may have (0 = no limit) |
| FORM / SIZE / TYPE | walled or open, footprint `2x1`, whose building it is |
| PLACE / WATER | the band it asks for, and the water it needs |
| ART | the two rows of picture, 14 wide |
| HERE | how much of **this** town -- this kind, on this water -- the row would be |
| MORE | the fold: REPLACES, LEANS, and what it is on other water |

**HERE** is not the share read back. It is the row's share against every
other row that would be dealt with it in the town on the screen, and
when a row would not be dealt at all it shows `--`, with the reason on
hover: *not a farming building*, *needs a river*, *no waterfront
inland*, *the company store stands in for it*. Press a kind or a water
key with the console open and the column follows. A selftest checks that
what HERE calls dealt is exactly what the dealer deals, for every kind
on every water.

The three fields most rows leave empty fold away under `[+]`, which
reads `[+*]` when there is something in the fold:

- **REPLACES** -- the building this one stands in for.
- **LEANS** -- typed as you would write it: `LIVESTOCK 2, TRADING 5`.
- **Other water** -- a small grid, one line each for RIVER, LAKE and
  INLAND, with NAME, TAG, PLACE, TOP and BODY. A blank is the row's own.
  This is where the mill becomes a windmill.

**APPLY keeps your town.** It re-draws the plan from the new table, so a
new name, picture or tag appears in place. A town is dealt whole, so
shares, leans, footprints and places are for the **next** town -- `ROLL`
deals one -- and APPLY says so rather than quietly re-dealing the town you
were looking at. Deleting a row takes its buildings off the plan and the
lanes that only led to them. APPLY refuses, and changes nothing, if a row
has no name, two rows share a name (REPLACES finds a building by name),
a row stands in for itself, or nothing in the table would be dealt in
the kind of town on the screen.

`DEFAULTS` puts the shipped table back in the console. The kinds of
town, and the water each can have, are built into the file and are not
in the table: the table says which buildings each kind deals.

### The table as a text file

`EXPORT` writes `town-admin_0.1.3.cfg`; `IMPORT`, or a dropped file,
reads a table or a saved town -- the file says which it is. One block per
building, one field per line, art in brackets so its spaces survive:

```
BUILDING
  NAME     MILL
  SHARE    3
  MAX      1
  FORM     BUILDING
  SIZE     2x1
  PLACE    WATERFRONT
  TYPE     FARMING
  LEANS    LIVESTOCK 1
  REPLACES
  WATER    ANY
  VARIANT  LAKE PLACE EDGE
  VARIANT  LAKE TOP [   \  |  /   ]
  VARIANT  LAKE BODY [    [=====]   ]
  VARIANT  INLAND PLACE EDGE
  ...
  TOP      [   -|-  -|-   ]
  BODY     [   _|_  _|_   ]
  TAG      MILL
```

A VARIANT line names a water and the one field it changes, as many
lines as it needs. The reader is forgiving about what a person types --
`name: ferry house`, `leans livestock:2 trading=5`, lower case, `GROUND`
for `BUILDING` -- and says which lines it skipped and why.

## Commands

**The kind of town and the water it stands on are keys**, in two rows
above the prompt -- they are the two biggest choices in the file and
they should not be something to find in HELP. The one this town already
is reads as pressed. A water its kind would not plausibly have is
dimmed, and pressing it says why rather than doing nothing.

| command | also | does |
|---|---|---|
| *a kind* | `FARMING`, `MINING`, … | lay this town again as a town of that kind |
| `KINDS` | `TYPE`, `TYPES` | list the kinds and the water each can have |
| `RIVER` | `WATER`, `LINEAR` | lay this town again on a river |
| `LAKE` | `SHORE`, `ARC` | lay it again on a lake shore |
| `INLAND` | `NONE`, `CROSSROADS`, `DRY` | lay it again inland, where two roads cross |
| *a number* | `TOWN 30`, `BUILD 30` | lay out a fresh town of that many buildings (1–60) |
| `ROLL` | `R`, `REROLL` | a different town of the same size |
| `+` | `MORE`, `BIGGER` | lay it out again with one more building |
| `-` | `LESS`, `SMALLER` | lay it out again with one fewer |
| `LEGEND` | `LOOK`, `L` | the buildings, and which stand where they asked |
| `MEASURE` | `MEASURE 40`, `ODDS` | roll a hundred towns and report the mix |
| `TEXT` | `COPY` | copy the plan to the clipboard as plain text |
| `SAVE` | `INK`, `KEEP` | write the plan and the town to a text file |
| `LOAD` | `OPEN`, `RESTORE` | open a saved town (or drop one on the screen) |
| `ADMIN` | `CONFIG`, `TABLE` | open the building table |
| `EXPORT` | | write the building table to a text file |
| `IMPORT` | | read a table or a saved town back in |
| `FIT` | `ZOOM`, `SCALE` | fit-to-screen, or full size |
| `SMALL` | `COMPACT`, `LARGE` | full squares, or shorthand squares |
| `CLEAR` | `CLS` | wipe the journal |
| `HELP` | `?`, `H` | the command list |
| `SCREEN` | `THEME`, `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN` | switch the screen; `SCREEN` alone cycles |

A number means **buildings**, not squares. That is a deliberate
difference from CAVE and MINE, where `DIG 40` is forty squares. A GM
thinks of a town in buildings, and the squares fall out of the
footprints.

A town is laid whole, so `+` and `-` lay out a new town rather than
adding to or taking from the one you have.

`SELFTEST` is undocumented and runs the file's own checks: 61 of them,
all passing as shipped, in about twelve seconds. It puts any unapplied
ADMIN edits aside while it runs and hands them back afterwards. **Every test starts from the same town** -- a
farming town on a river -- whatever the page was showing when you typed
it; a test that wants another kind of town says so. Two tests used to
read whatever water the page had been left on, and three more read
whatever kind: they passed or failed by what you had pressed last. **Every shape test runs on all three axes**,
because the claim these versions rest on is that the layout does not
know which one it is laying, and a test that only ever saw a river
would not notice it was wrong.

Most read the town back as a picture rather than
counting it, because HEXREALM learned four times that counts don't catch
shape. They check that every building fronts a street, nothing overlaps,
nothing stands in the street or the river, the streets are one network,
the town is one place, no street runs to nowhere, the waterfront is never
further from the water than the interior, that a shore road holds its
distance from the water and can be walked end to end, that a lake is
given a bank and no current, that distance from the water is flooded
rather than assumed (and that on a river the flood agrees exactly with
the row number it replaced), that a crossroads town really does meet at
a crossroads, that an inland town is never dealt a waterfront building,
that every road out is signed, that each kind of town deals its own
buildings and no other kind's, that the keys agree with the town they
are showing, that goods come off the water or off the road, that a long
town takes a second street and a village does not, that a split town is
narrow enough to read, that the middle of a two-street town is between
its streets, that a town's one wharf chooses before its warehouses, that
a long town fits in small squares, that a building lent to another kind
keeps the share it is lent at, that one building takes another's place
only where it stands, that a mill is drawn for the water it has and
still stands where there is no current, while a feed mill is simply not
dealt, that every kind holds on
every water it claims, that nothing capped is ever dealt twice, that the surplus goes to the buildings a town has more than
one of, and that a spilled building still stands.

0.1.0 adds thirteen: that the table reads back from its own file field
for field, that a table typed by hand still comes in and the reader
says what it skipped, that a saved town comes back exactly on all three
axes -- every lot, its door, whether it spilled, the middle of town and
the picture character for character -- that a save which is no town
changes nothing, that a lot which cannot stand is left off and counted,
that another program's save is named and not read, that the console
gives the right reason a row is not dealt, that what the console calls
dealt is what the dealer deals on every kind and water, that APPLY
keeps the town and re-draws it, that a row taken away takes its
buildings and the lanes to them, that a refused APPLY changes nothing,
that the console holds the table row for row, and that SAVE, LOAD and
ADMIN are keys and in the help. The ones guarding load, APPLY and the
console's reasons were each checked by breaking the code they guard and
watching them fail -- which is how the save's SPILLED flag was found to
be untested until the round trip was made to set one. Test seeds come from each test's name,
as in CAVE and MINE.

## What is not in here, and why

**Standing apart.** The brief wants a powder store and a charcoal kiln
"isolated" -- away from everything, for the obvious reasons. There is no
band for that, so both ask for EDGE and get the outskirts without the
elbow room. A band that asks for *distance from other buildings* rather
than from the middle would do it, and nothing in the layout objects to
the idea.

**A bridge town.** The brief's river crossing, with a cross-axis at the
bridge. The skeleton has no notion of two spines meeting yet.

**Hand editing.** Right-click to rebuild or remove a building, as MINE
does with a square. The picture is right and the town can now be saved,
so this is the obvious next thing; it is not in 0.1.0.

**The kinds of town in the config.** The six kinds and the water each
may have are built into the file, as the brief asked. The table says
what each kind deals; a new kind of town is still a code change.

## See also

`MINE_0.2.1.html` (now in `_old/`, merged into UNDERGROUND) is where the character canvas, the square geometry,
the one-box building, the door, fit-and-measure, the journal, the command
table and the selftest runner were lifted from, unchanged or nearly.
`HEXREALM_1.15.3.html` is where the dealer came from, and its FAR gap
band is what PLACE generalizes. Neither was forked; this is a new file,
the way CAVE 0.1.0 was.

`CAMP_0.1.3.html` is a fork of this file: a band's camp laid on the same
three skeletons, with households for buildings.

**In ADVENTURE** (`ADVENTURE_0.7.5.html`), `IMPORT` a TOWN save and it is the
town that cards are dealt from: its kind leans which kind of adventure it
sends, every NPC keeps one of its buildings, and the building hit first
in a defense is read off this plan. In a passage the same town is the
**settled place** a band must pass or go round. Its reeve speaks for it,
and a building's PASSING line in ADVENTURE's table says what it is to a
band (the smithy mends, the chapel lets the band bury its dead). The
people met from the band's side are the same people you meet in town, and
a debt run up passing through waits there until you are back.
