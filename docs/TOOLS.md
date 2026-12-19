# Beat3 tools

Six single-file tools for running Beat3, or any other TTRPG without the prep. The BEAT3 rules are in `rules/BEAT3_RULES.pdf` and a character sheet to print is `rules/CHARACTER.txt`. Each tool has a README with the details of that tool in the [`docs`](https://github.com/brianmcmillan/beat3-tools/tree/main/docs) directory.

## Why these exist

I played AD&D and Traveller with friends in the 1980s, and dreaming up adventures was never the hard part. Somewhere along the way that got difficult. As an adult, I find that kind of creativity hard to summon, and I don't have the patience to learn a book of rules again.

Then my son started telling me about Beat3, a ruleset he was working on. I liked it right away because it is simple. Roll a die, and beat a roll of 3 to succeed.

Simple rules don't close an imagination gap, though. The best games I remember never needed detailed maps. They needed the outline of a story. So I built these tools to answer five questions:

| Question | Tool | What you get |
|---|---|---|
| What's the story? | ADVENTURE | a job: a patron, a road and three beats |
| Where do we start? | TOWN or CAMP | a town plan, or the camp of a band on the move |
| Who do we meet? | TOWN or CAMP | a keeper for every building or household |
| Where do we go? | HEXREALM, UNDERGROUND | the country around you, and a place to go into |
| What do we encounter? | ENCOUNTERS | what turns up on the road, and the Danger Die to face it |

They work for a GM planning a campaign, a GM running a table, or one person playing alone.

## How they run

I wanted the simplest tools possible: no dependencies, no internet connection, no tracking and no App Store. Each tool is a web page in one file. Double-click it and it opens on your computer or phone.

You press a key or type a command, and the keys are shortcuts for the commands. `HELP` lists them. The six behave alike, so what you learn in one carries over.

Nothing is stored between visits except the screen you prefer: dark, light or green (`SCREEN` switches it). To keep something, `SAVE` it. You get a text file with the picture on top and, underneath as comments, everything needed to rebuild it. `IMPORT` reads it back, or you can drop the file on the screen. You can edit a saved file later.

Each tool builds from a table (buildings, hazards, kinds of adventure). `ADMIN` shows the table, `EXPORT` saves your edits to a text file and `IMPORT` loads them next time. `SELFTEST` runs the file's own checks.

## Where to start, where to go

**HEXREALM** draws the country as the party walks into it. It begins on one hex, a town, with fog on every side. Click a `?` to map outward. Terrain follows a ratio you set, and the ratio holds whether the realm has seven tiles or 169. `CAMP` starts from a band's camp instead.

```
  __________                                      __________
 /  /\  /\  \                                    / \|/ \|/  \
/  /##\/##\  \                        __________/   |   |    \__________
\ MOUNTAINS  /                       / /\ /\ /\ \   FIELDS   / %% ,, %% \
 \__________/             __________/  || || ||  \__________/  %% ,, %%  \
                         /  /\ /\   \   FOREST   / /\ /\ /\ \ WILDERNESS /
                        /   [] []    \__________/  || || ||  \__________/
                        \    TOWN    /  ~~  ~~  \   FOREST   / \|/ \|/  \
                         \__________/   ~~~~~~   \__________/   |   |    \
                         /  __  __  \   WATER    /  ~    ~  \   FIELDS   /
                        /  /  \/  \  \__________/   .  .  .  \__________/
                        \   HILLS    /  n    n  \   DESERT   /
                         \__________/  "" "" ""  \__________/
                                    \  PASTURE   /  n    n  \
                                     \__________/  "" "" ""  \
                                                \  PASTURE   /
                                                 \__________/
```

**TOWN** lays out a street, then puts buildings on plots along it. The kind of town (trading, livestock, mining, timber, farming or outpost) decides which buildings appear. A mining town tends to get a smelter and a bunkhouse, a farming town a barn and stables. Every building has a keeper, and the keepers are the patrons ADVENTURE draws on.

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

**CAMP** is TOWN for a band that moves. The kind (herding, caravan, pilgrim or foraging) sets the households, and the camp lies in a line, a lee or a circle. The households supply the people on an ADVENTURE card: the elder, the fire-keeper, the herd-reader.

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

**UNDERGROUND** surveys a place below: a mine, cave, dungeon or crypt. It draws the squares, the ways between them, the doors and the exits. This one is a mine of nine squares with two adits to the surface.

```
+--------------+--------------+--------------+
|  /  /  /  /     ----------     ----------
| /  /  /  /       --------       --------    >> ADIT A01
|    DRIFT     |   CROSSCUT   |   CROSSCUT   |
+---        ---+--------------+--------------+
|  ----------  |
|   --------   |
|   CROSSCUT   |
+---        ---+
|  /  /  /  /  |
| /  /  /  /   |
|    DRIFT     |
+---        ---+--------------+
|   :      :      :      :    |
|      :             :        |
|   :      :      :      :    |
|            STOPE            |
|   :      :      :      :    |
|      :             :        |
|   :      :      :      :    |
+------------------        ---+
                      vv
                   ADIT A02
```

## What you meet on the road

Press a terrain key and **ENCOUNTERS** tells you what turned up, how much of it, what it is doing and how near it is. It also sets the starting Danger Die: d4 for less than usual, d6 for about what you expect, d8 for more.

```
+--------------------------------------------------------------------------+
| FOREST                                                             No. 1 |
+--------------------------------------------------------------------------+

  A CREATURE                                           DANGER d4  LESSER

  SOMETHING RARELY SEEN, UNAWARE OF YOU.
  DIRECTLY IN YOUR PATH, AMONG THE TREES.

  JUST THE ONE.  3 SUCCESSES TO SEE IT THROUGH.
```

The party needs three successes, and each failure makes you roll the Danger Die. ENCOUNTERS knows twelve kinds of place, including a camp and underground, and takes its terrain names from a HEXREALM map when you have one.

## The story

**ADVENTURE** answers the first question. Pick a starting location, a town or a camp, then a scenario: a recovery, a defense, an escort, a passage, a rescue, a search, a hunt, or a clearance. Not every pair exists yet, and the ones that don't are dimmed. `ANY` lets the kind of town or band decide.

```
+--------------------------------------------------------------------------+
| A RECOVERY                                              SEED 2024  No. 1 |
+--------------------------------------------------------------------------+

  THE CARAVAN MASTER WANTS IT BACK.                  STAKES d6  STANDARD
  THE ROUTE BOOK, TAKEN FROM THE CARAVAN YARD.
  A HIRED BLADE HOLDS IT FOR SOMEBODY ELSE, IN THE CRYPT ON MAP A. JUST
  THE ONE.

  [>] 1  THE ROAD    3 DAYS DOWNSTREAM. ROLL AN ENCOUNTER AND MARK A BOX
                     OF FOOD EACH DAY.
  [ ] 2  THE WAY IN  IN BY GATE A01. ON THE WAY: A TRAPPED PASSAGE
                     (MENTAL). THEN THE ROYAL TOMB, AND IT IS HELD.
  [ ] 3  THE PRIZE   THE CHAPEL, 20 SQUARES IN. THEY ARE THERE. THE
                     STAIR A02 GOES ON DOWN, 2 SQUARES FROM IT. THE
                     TWIST LIES FACE DOWN.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS (d8).
  THE WAY IN AND THE PRIZE ARE FOUGHT AT THE STAKES DIE. THOSE FIGHTS
  START THEIR DANGER DIE AT d6. PAYS 50C.
```

The patron is a keeper from your saved town or camp. The road is real distance across your hex map, a day per hex, and the place is on your underground survey. A card is three beats, and each beat that goes wrong makes the Stakes Die bigger. When a card ends it goes into a campaign: who trusts you now, who lost faith in you, and the loose ends that `FOLLOW` turns into the next card. `ASK THE ORACLE` gives a yes or no when the table needs one.

## How they fit together

```
  HEXREALM ------+
  TOWN ----------+
  CAMP ----------+--- saved files ---> ADVENTURE ---> a card
  UNDERGROUND ---+                         :
                                           :  "roll an encounter"
                                           v
  HEXREALM ---- terrain names -------> ENCOUNTERS ---> what turns up
```

ADVENTURE reads the saved files of the three places. ENCOUNTERS reads only HEXREALM's terrain names. Neither needs them: import what you have, and each tool fills the gap with a stand-in. ADVENTURE uses a plain town, a plain herding band, nothing underground and a road counted in days. ENCOUNTERS uses eleven default terrains.

The card tells you when to roll an encounter. You open ENCOUNTERS and press the terrain key yourself; nothing passes between the two automatically.

## Start here

1. Open `ADVENTURE`. Select A TOWN, then A RECOVERY. You have a job, and nothing else has to exist yet.
2. Open `HEXREALM`, type `6`, and press `ROLL` until it looks like somewhere. `SAVE`.
3. Open `TOWN` (or `CAMP`), pick a kind, `SAVE`. Add `UNDERGROUND` if you want a place to go into.
4. Back in `ADVENTURE`, drop the saved files on the screen together and select a town and a scenario again. The card now names your buildings, your hexes and your sheet.
5. Play the beats. Each day of road, open `ENCOUNTERS` and press the terrain key. Press `BEAT COMPLETE` or `MISS A BEAT` as the play progresses.

## Limits

The tools stop at the card. They don't roll for the players or enforce the rules. If a card says something you don't like, select again or edit the table it came from.
