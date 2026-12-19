# ENCOUNTERS

A wandering-monster table for HEXREALM hexcrawls. One HTML file, no install,
no network. This describes version 0.13.3, which reads the die the Beat3 way:
it is the encounter's starting Danger Die.

**0.13.3** the first line of the header box reads `E N C O U N T E R S - A BEAT3 TOOL`.

**0.13.2** adds a light, dark or green screen: the `[ SCREEN ]` key at the end of the bottom row cycles them, or type `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`. Light is plain black on white. The choice is the one thing the file remembers between visits, in this browser only, and it is shared by every Beat3 tool: pick green here and the others open green too.

**0.13.1** drops the line under the die that explained the scale; the tier name and die on the card say it. **0.13.0** added the camp. CAMP is a twelfth place family and an eleventh default terrain key: firelight, a watch, a night. It has its own phrase (`AT THE EDGE OF THE FIRELIGHT`), runs a little cooler than open country (risk 0.8), and every kind has subjects written only for it: company arriving at the fire, a beast drawn by the cooking, a second fire on the far ridge, dry brush and the wind rising. A few existing subjects (a small or large pack, a herd, a settlement, a rockfall) are now tagged out of camps. Tables saved before 0.13.1 still load; they have no camp leans, so a camp rolls at even odds for them until you add some.

0.12.2 spelled everything the American way (A TRAVELER, FAVOR, BEHAVIOR) and reads saves and tables written with the old spelling.

Most random encounter tables give you a creature and leave you to invent the
rest at the table, while the party waits. This one rolls the whole situation:
what it is, how much of it there is, what it is doing, and how near it has
got. You still decide what happens next.

## Opening it

Double-click `ENCOUNTERS_0.13.3.html`. It runs in any browser, offline, and
talks to nothing. Nothing is installed and nothing is stored between visits —
closing the tab loses the session and any table edits you have not exported.
See "Carrying a table between sessions" below.

## Rolling

Press a terrain key, or type its name and hit enter. Each press is one roll.
`AGAIN` rolls again in the same place.

Every roll is independent. The table has no memory, no bag, no cards removed
from a deck. Three creatures in a row in the same forest is a legitimate
outcome, not a bug — "we are due something else now" is exactly the kind of
predictability a random event is there to avoid.

## Reading a card

```
+--------------------------------------------------------------------------+
| FOREST                                                             No. 1 |
+--------------------------------------------------------------------------+

  A CREATURE                                           DANGER d4  LESSER

  SOMETHING RARELY SEEN, UNAWARE OF YOU.
  DIRECTLY IN YOUR PATH, AMONG THE TREES.

  JUST THE ONE.  3 SUCCESSES TO SEE IT THROUGH.
```

The first line is the kind and its scale. The second gives you the subject and
its state: what turned up, and how it is. The third is placement — how near,
for things that move, or whereabouts, for things that stay put — followed by a
phrase belonging to the terrain.

The last line is the only one asking anything of you. The party needs 3
successes to see the encounter through, and the Danger Die in the corner is
what the GM rolls each time someone fails. Here the creature is alone, so
there is nothing more to ask: the Danger Die already says how dangerous it is.
When the subject is a group, the card asks you to roll a d6 once, before play
starts, to size it. The size is always rolled on a d6, whatever the Danger Die:
a d4 would let a large pack come out as one animal. A crowd from the MANY list
doubles it, so a herd or a caravan is 2 to 12 and never just one:

```
  ROLL d6 ONCE FOR HOW MANY.  3 SUCCESSES TO SEE IT THROUGH.
  ROLL d6 × 2 ONCE FOR HOW MANY.  3 SUCCESSES TO SEE IT THROUGH.
```

The doubling is only for kinds that come in numbers. How far a plant has
spread, or how much ground a hazard covers, is a plain d6.

Not every card is a fight. Discoveries and plants are scenery unless the
situation turns, so their cards drop the Danger Die from the corner and say
what it would be if they did:

```
  A DISCOVERY                                                     LESSER

  A SEALED DOOR, BETTER KEPT THAN IT SHOULD BE.
  SQUARELY ACROSS YOUR WAY, DOWN IN THE DARK.

  NOT A THREAT. IF IT TURNS INTO ONE, DANGER d4.
```

Which kinds are threats is a checkbox in the table (see "Editing the
encounter table").

`JUST THE ONE` appears only for kinds that come in numbers. A hazard is not
"just the one" of anything.

## What the die is for

The die is the encounter's starting **Danger Die**. Under the Beat3 rules the
GM rolls it against the party whenever someone fails a roll: >3 is 1 wound,
6+ is 2. Then it goes up a size (d4 > d6 > d8 > d10 > d12). The card only
tells you where it starts.

It is also the scale of the encounter, and it is rolled rather than fixed. A
pack of eight in the wilds and a lone stray on a farm are the same kind of
encounter at two different sizes.

| die | tier | means |
|---|---|---|
| d4 | LESSER | fewer, or slighter, than usual |
| d6 | STANDARD | about what you would expect |
| d8 | ELITE | strong, seasoned, or well established |

The table sits on d6. Across a long session it comes up about 48% of the time,
d4 about 43%, d8 about 10%. A random encounter is filler — the country going
about its business between the things that matter — but the ordinary case
should be the ordinary die. A horde, or something with no business being here,
is a thing the story puts in front of the party, not a thing the dice hand out
on the road, so d8 stays a surprise. Earlier versions had a d10 DIRE tier; it
is gone, not merely made rare. The Danger Die still reaches d10 and d12, but
only by climbing during the fight, or when the GM places a threat on purpose.

(0.8.x read "filler" as "lean hard on d4" and put 57% of rolls on the smallest
die. That made the usual answer *less than usual*, which is a shrug rather than
an encounter.)

Scale also decides which subject list the roll draws from. A d4 usually gives
you one thing, a d8 usually gives you several. That is why the sentence never
reads "A LONE BEAST — roll d8 for how many."

Dangerous country still reaches for the bigger die. A creature in a TOWN rolls
d4 three times in five and d8 one time in thirty; in the MOUNTAINS it rolls d6
more than half the time, with d8 about one time in eight. Underground is the
hottest ground on the table at roughly d4 30% / d6 54% / d8 16%.

## The journal and the session record

Rolls accumulate in the log under the keys. `SAVE` writes the whole session to
a text file, one line per encounter, ready to paste into session notes.

`CLEAR` wipes the display only. The session record is kept, so a `SAVE` after a
`CLEAR` still writes everything you rolled.

## Terrain

Out of the box you get eleven: HEXREALM's default nine — FOREST, PASTURE, HILLS,
FIELDS, MOUNTAINS, WILDERNESS, TOWN, WATER, DESERT — plus UNDERGROUND and CAMP.

UNDERGROUND is ours rather than HEXREALM's (before 0.11.0 it was called CAVE).
The underground is somewhere the party goes rather than a tile the map deals
out, and it is the one place where a GM most wants something to turn up.

CAMP is ours too. It is where the party stops for the night, or comes upon a
band that has. The table leans toward company there rather than wildlife: a
traveler is twice as likely as anywhere else, a creature a quarter less.

To use your own map, `IMPORT` a HEXREALM config or a saved map, or drag the
file onto the screen. Both carry TERRAIN blocks with NAME lines, so one reader
handles either. Names are capitalized and cut to twelve characters. `DEFAULTS`
puts the original eleven back.

Terrain does two things to a roll: it lends the sentence a phrase, and it bends
the odds through its **risk**. Names are matched by keyword, so a map calling its woodland OLDWOOD
or its marsh SWAMPLAND still lands somewhere sensible. A name matching nothing
gets even odds and a plain phrase, and the console says so when it happens.

The twelve places a terrain can match:

| place | matches names containing | phrase | risk |
|---|---|---|---|
| FOREST | FOREST, WOOD, JUNGLE, TAIGA, THICKET | among the trees | 1.0 |
| GRASS | PASTURE, MEADOW, GRASS, STEPPE, PLAIN | out in the open grass | 0.8 |
| HILL | HILL, DOWN, MOOR, RIDGE | over the ridge | 1.0 |
| FARM | FIELD, FARM, CROP, ORCHARD, VINE | across the furrows | 0.6 |
| MOUNTAIN | MOUNTAIN, PEAK, CRAG, ALP, SUMMIT | on the high slope | 1.6 |
| SCRUB | WILD, SCRUB, WASTE, BRUSH, HEATH, BRIAR | deep in the scrub | 1.4 |
| TOWN | TOWN, CITY, VILLAGE, KEEP, HAMLET, PORT | on the road in | 0.6 |
| WATER | LAKE, RIVER, WATER, MARSH, SWAMP, FEN, BOG, COAST, SEA | at the water's edge | 1.1 |
| DESERT | DESERT, SAND, DUNE, BARREN, SALT | out on the open sand | 1.5 |
| RUIN | RUIN, BARROW, TOMB, GRAVE, CRYPT | among the old stones | 1.5 |
| UNDERGROUND | UNDERGROUND, CAVE, GROTTO, TUNNEL, MINE, CATACOMB, DELVE | down in the dark | 1.6 |
| CAMP | CAMP, BIVOUAC, HEARTH, HALT | at the edge of the firelight | 0.8 |

Risk is what shifts the scale, and so the starting Danger Die. Above 1 pushes
toward the bigger die, below 1 toward the smaller. UNDERGROUND is the most
dangerous ground on the table, and the only place where a traveler is a
surprise. RUIN reaches nothing in the defaults; it is there for maps that name
a barrow. The old stones keep first claim on their keywords, so a barrow is a
ruin rather than underground.

## The odds

`TABLE` prints the current odds. `TABLE FOREST` prints them again with a second
column showing how that terrain shifts them, and whether each kind is up or
down. Underneath, the dice spread for every kind.

The default table:

| kind | weight | share | scale d4:d6:d8 | stays put | comes in numbers | a threat |
|---|---|---|---|---|---|---|
| A CREATURE | 5 | 27.8% | 7:7:1 | no | yes | yes |
| A TRAVELER | 4 | 22.2% | 8:7:1 | no | yes | yes |
| A DISCOVERY | 3 | 16.7% | 7:7:1 | yes | no | no |
| A PLANT | 3 | 16.7% | 7:7:1 | yes | no | no |
| SOMETHING UNCANNY | 2 | 11.1% | 4:7:2 | no | no | yes |
| A HAZARD | 1 | 5.6% | 4:7:2 | yes | no | yes |

The weird and the dangerous lean larger than the ordinary kinds. They turn up
less often, and when they do there is more of it. A traveler leans the other
way: parties on the road are usually small.

## Editing the encounter table

`ADMIN` opens the console. Nothing you type there takes effect until you press
`APPLY`. Importing a file is the exception: choosing a file is decision enough,
so a table read from one goes straight into play and replaces what is in the
rows.

Each kind has:

**KIND** — its name, as the card will print it. Rename freely; a kind is
tracked by an internal id, so its terrain leans follow it.

**WEIGHT** — how often this kind comes up, as a ratio against the others, not a
percentage. The default 5:4:3:3:2:1 means a creature is five times likelier
than a hazard. Set a weight to 0 to bench a kind without deleting it, though
at least one kind has to be above zero before the table will apply.

**SCALE d4 d6 d8** — the odds of each die for this kind, before the terrain
leans them. 6:3:1 gives roughly 60/30/10. Leave them all at zero and the kind
falls back to rolling d6 every time.

**NATURE** — three checkboxes. *Stays put* decides which placement list the
roll uses: a plant is somewhere, not at some distance. *Comes in numbers*
decides whether the card can say "just the one", and whether asking "how many"
makes sense at all. *A threat* decides whether the card carries a Danger Die
and asks for 3 successes, or says it is not a threat and names the die it
would have if it turned into one.

**DIE ASKS (SEVERAL)** — the question the d6 is rolled once for when the
subject is a group, usually how many (d6 × 2 for a countable crowd from MANY). A lone subject is asked nothing; the
Danger Die already says how dangerous it is.

**SOLITARY / A FEW / MANY** — the subjects, one per line. Scale picks the list,
so keep single things out of the plural lists. A d4 draws mostly from SOLITARY;
a d8 almost always draws from one of the two plural lists, and is the only
roll that reaches MANY often.

A subject can end with the places it belongs to, in braces. The names are the
twelve place families in the terrain table, the same as a lean:

```
A HERD {NOT UNDERGROUND TOWN RUIN}               anywhere but these
A COLONY ROOSTING OVERHEAD {UNDERGROUND RUIN}    only these
```

An untagged subject goes anywhere. The tag never reaches the card. If nothing
in a kind fits the terrain, the roll takes any subject rather than none. A
terrain that matches no place family takes only subjects without an
only-these tag. `APPLY` refuses a tag naming a place that does not exist, since
a misspelt UNDERGRUOND would quietly hide the subject everywhere.

**STATES** — how the subject is, one per line. Keep condition out of the
subjects and put it here. "A tended grave" in a subject list will eventually be
paired with "abandoned for years" and contradict itself.

**TERRAIN LEAN** — one line per place, as a place name and a multiplier.
`FOREST 1.5` makes this kind half again as likely among trees; `TOWN 0.5`
halves it. Any place you do not list rolls even, and 0 means not there at all.
The places are the twelve in the table above, matched as families rather than map
names, so a lean written for FOREST applies to whatever woodland your map
happens to call it.

The line under each kind counts the combinations it can produce and summarizes
its scale and leans. `[+ KIND]` adds a row, `[X]` removes one.

## Carrying a table between sessions

Nothing persists across a reload. `EXPORT` writes the current table to
`encounters-table_0.13.3.cfg`, and `IMPORT` reads one back. Export before you
close the tab if you have made changes worth keeping.

The file is plain text in the same shape as a HEXREALM config: one block per
kind, one field per line, anything whitespace-sensitive in brackets. Lines
starting with `#` are ignored. It is meant to be hand-edited, and it keeps the
case you typed even though the screen shouts.

```
KIND
  ID      creature
  NAME    A CREATURE
  WEIGHT  5
  D4      7
  D6      7
  D8      1
  FIXED   NO
  COUNTS  YES
  THREAT  YES
  ROLL    HOW MANY
  SOLO    [A LONE BEAST]
  SOLO    [SOMETHING BLIND AND PALE {UNDERGROUND}]
  FEW     [A HANDFUL OF THEM]
  MANY    [A LARGE PACK {NOT TOWN}]
  STATE   [FEEDING]
  LEAN    [FOREST 1.5]
  LEAN    [TOWN 0.5]
```

The subject and state lines repeat rather than being delimited, so a subject
can contain any punctuation it likes.

`IMPORT` takes one door for both kinds of file. An encounter table has KIND
blocks; a HEXREALM config or saved map has TERRAIN blocks. It reads whichever
it finds. Tables written by version 0.7.0 still load — the old D10 column is
reported as an unknown field and dropped, and the rest of the table comes
through as written. Tables written by 0.9.0 load without complaint: their
SOLOROLL lines are skipped, since a lone subject no longer asks anything.
A LEAN on CAVE, from any version before 0.11.0, is read as UNDERGROUND. A
table from before 0.12.0 has no THREAT lines, so every kind in it is read as a
threat, which is how those versions played.

## Commands

Type these, or use the keys. Case does not matter.

| command | also | does |
|---|---|---|
| *terrain name* | | roll an encounter there |
| `AGAIN` | `A`, `MORE`, `RE`, `REROLL` | roll again in the same terrain |
| `TABLE` | `ODDS`, `WEIGHTS`, `CHANCES` | show the odds; `TABLE FOREST` for one terrain |
| `IMPORT` | `TERRAIN`, `LOAD`, `OPEN` | read a table, a HEXREALM config, or a saved map |
| `DEFAULTS` | `DEFAULT`, `RESET` | back to HEXREALM's default terrain |
| `ADMIN` | `EDIT`, `CONFIG`, `TABLE EDIT` | open the encounter table for editing |
| `EXPORT` | `SAVETABLE`, `TABLE SAVE` | write the encounter table to a file |
| `SAVE` | `CARVE`, `RECORD` | write this session's encounters to a text file |
| `CLEAR` | `CLS` | wipe the journal display |
| `HELP` | `?`, `H` | the command list |
| `SCREEN` | `THEME`, `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN` | switch the screen; `SCREEN` alone cycles |

`EXPORT` is the table; `SAVE` is the session. One undocumented command,
`SELFTEST`, runs the file's own checks and prints a pass/fail list. If
something looks wrong after you have edited a table, run it.

## A few things worth knowing

A terrain named after a command can only be reached by its key, not by typing
it. Commands are matched first.

The console shows names and questions in capitals while you type. That is
display only. The file keeps what you typed.

On a phone the keys work by tap and the command line stays out of your way.
The screen respects a reduced-motion setting if you have one.

## See also

`HEXREALM_1.15.3.html` in this folder generates the maps, and
`UNDERGROUND_0.2.3.html` maps what is under them. ENCOUNTERS reads its
configs and saved maps for terrain names, but does not need them — the default
ten work on their own.
