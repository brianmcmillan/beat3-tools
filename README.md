<p align="center">
  <img src="images/beat3.png" alt="Beat3" width="320">
</p>

# Beat3 Game Master Tools

Six single-file tools for running Beat3, or any other tabletop RPG, without the prep. Each tool is one HTML file. Double-click it and it opens in a browser on your computer or phone. There's nothing to install, it needs no internet connection, and it doesn't track you.

Beat3 is a deliberately simple ruleset: roll a skill's die and beat a 3 to succeed. The tools give you the parts the rules leave out: a story, a place to start, people to meet, country to cross and things that turn up on the road.

<p align="center">
  <img src="images/a-clearance.png" alt="An ADVENTURE card on the green screen" width="640">
</p>

## Download

The current release is **Beat3-Tools_20260929** (29 September 2026).

- Zip: [`releases/Beat3-Tools_20260929.zip`](releases/Beat3-Tools_20260929.zip)
- Unpacked: [`releases/Beat3-Tools_20260929/`](releases/Beat3-Tools_20260929/)

Unzip it anywhere and open `GETTING_STARTED.pdf`.

### What's in the release

```
Beat3-Tools_20260929/
├── GETTING_STARTED.pdf        a 7-page tour of the tools and a first session
├── rules/
│   ├── BEAT3_RULES.pdf        the Beat3 rules
│   └── CHARACTER.txt          a character sheet to print
└── tools/
    ├── ADVENTURE_0.7.5.html
    ├── CAMP_0.1.3.html
    ├── ENCOUNTERS_0.13.3.html
    ├── HEXREALM_1.15.3.html
    ├── TOWN_0.1.3.html
    └── UNDERGROUND_0.2.3.html
```

## The tools

They answer five questions:

| Question | Tool | Version | What you get |
|---|---|---|---|
| What's the story? | **ADVENTURE** | 0.7.5 | a job: a patron, a road and three beats |
| Where do we start? | **TOWN** or **CAMP** | 0.1.3 / 0.1.3 | a town plan, or the camp of a band on the move |
| Who do we meet? | **TOWN** or **CAMP** | | a keeper for every building or household |
| Where do we go? | **HEXREALM**, **UNDERGROUND** | 1.15.3 / 0.2.3 | the country around you, and a place to go into |
| What do we encounter? | **ENCOUNTERS** | 0.13.3 | what turns up on the road, and the Danger Die to face it |

- **HEXREALM** draws a hex map as the party walks into it. You start on one hex with fog all around and click a `?` to map outward. Terrain keeps the ratio you set, whether the realm has 7 tiles or 169.
- **TOWN** lays out a street and puts buildings on it. The kind of town (trading, livestock, mining, timber, farming or outpost) decides which buildings appear, and every building has a keeper.
- **CAMP** is TOWN for a band that moves: herding, caravan, pilgrim or foraging households, pitched in a line, a lee or a circle.
- **UNDERGROUND** surveys a mine, cave, dungeon or crypt: the squares, the ways between them, the doors and the exits.
- **ENCOUNTERS** rolls the whole situation for a terrain: what it is, how many, what it's doing, how near it is, and the starting Danger Die (d4, d6 or d8).
- **ADVENTURE** deals a card from a starting place (a town or a camp) and a scenario: a recovery, defense, escort, passage, rescue, search, hunt or clearance. A card is three beats, and each missed beat raises the Stakes Die. Finished cards go into a campaign that remembers who trusts you, who doesn't, and the loose ends `FOLLOW` turns into the next job. `ASK THE ORACLE` gives a yes or no when the table needs one.

They work for a GM planning a campaign, a GM running a table, or one person playing solo.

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

ADVENTURE reads the saved files of HEXREALM, TOWN, CAMP and UNDERGROUND. ENCOUNTERS reads only HEXREALM's terrain names. Neither needs them: each fills any gap with a stand-in, so you can start with nothing. Nothing passes between the tools automatically. When a card says to roll an encounter, you open ENCOUNTERS and press the terrain key.

## Using them

All six behave the same way, so what you learn in one carries over.

| Command | What it does |
|---|---|
| `HELP` | lists the commands; the on-screen keys are shortcuts for them |
| `SAVE` | writes a text file: the picture on top, and everything needed to rebuild it underneath as comments |
| `IMPORT` | reads a saved file back (or drop the file on the screen) |
| `ADMIN` | shows the table the tool builds from (buildings, hazards, kinds of adventure) |
| `EXPORT` | saves your table edits to a text file, to `IMPORT` next time |
| `SCREEN` | switches between dark, light and green; the choice is shared by every tool |
| `SELFTEST` | runs the file's own checks |

Nothing is stored between visits except your screen choice. If you want to keep something, `SAVE` it. Saved files are plain text and you can edit them.

## A first session

1. Open **ADVENTURE**. Select A TOWN, then A RECOVERY. You have a job, and nothing else has to exist yet.
2. Open **HEXREALM**, type `6`, and press `ROLL` until it looks like somewhere. `SAVE`.
3. Open **TOWN** (or **CAMP**), pick a kind, `SAVE`. Add **UNDERGROUND** if you want a place to go into.
4. Back in **ADVENTURE**, drop the saved files on the screen together and select a town and a scenario again. The card now names your buildings, your hexes and your survey.
5. Play the beats. For each day on the road, open **ENCOUNTERS** and press the terrain key. Press `BEAT COMPLETE` or `MISS A BEAT` as play goes on.

## The rules in one paragraph

Every skill (Physical, Mental, Social, Spiritual) has a die, d6 to d12. Roll it; more than 3 succeeds. An encounter is a race: the party needs 3 successes, and each failure lets the GM roll the Danger Die against you, which gets bigger every time. Wounds, gear stress and supplies are boxes you fill in. There are no hit points, armor class, initiative or damage rolls. The full rules are in `rules/BEAT3_RULES.pdf`, and `rules/CHARACTER.txt` is a character sheet to print.

## Limits

The tools stop at the card. They don't roll for the players or enforce the rules. If a card says something you don't like, deal again or edit the table it came from.

## Why these exist

I played AD&D and Traveller with friends in the 1980s, and dreaming up adventures was never the hard part. Somewhere along the way it got hard. Then my son started telling me about Beat3, a ruleset he was working on, and I liked it right away because it's simple. Simple rules don't close an imagination gap, though. The best games I remember never needed detailed maps. They needed the outline of a story, so I built these tools to provide one.

Each tool has a longer README in [`docs/`](docs/) with its version history and details.
