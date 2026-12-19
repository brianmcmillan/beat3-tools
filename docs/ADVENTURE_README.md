# ADVENTURE

An adventure dealer for Beat3. One HTML file, no install, no network. This
describes version 0.7.5.

The rest of the folder draws the places: HEXREALM the country, TOWN the town,
UNDERGROUND what is under it, and ENCOUNTERS what you meet on the way. None
of them says why the party is doing anything. ADVENTURE deals that from your
saved files. Five kinds start in a town: the patron keeps a building your
town has, and everything the card names is on your town plan or your survey
sheet. Three more start in a band on the move, with the town only somewhere
it passes, if anywhere at all: **A PASSAGE**, **A HUNT** for one or more
animals, and **A SEARCH** for one of the band who has not come back.

- **0.0.1** asked whether a dealt card reads as an adventure. It had one
  kind, **A RECOVERY**: go out and get something back.
- **0.0.2** asks whether the card survives a kind that goes nowhere.
  **A DEFENSE** is a recovery turned round. The threat comes to the town,
  the town plan is the map, and the Stakes Die is the threat getting closer.
  It needs no file 0.0.1 didn't already read, and it's the kind most likely
  to break three beats and a Stakes Die. It didn't break them. The town's
  kind now also decides which kind of adventure you're dealt.
- **0.0.3** reads a HEXREALM map. Since HEXREALM 1.14 the middle hex of a
  map is a town, so there is somewhere to set out from. The road is now a
  real walk across the hexes you have mapped, one day a hex, and a defense
  comes from a hex on the map. Without a map, every card is exactly the
  card 0.0.2 dealt.
- **0.0.4** adds **AN ESCORT**, the kind the road was built for: see
  something, or somebody, safe to another town. The road is the whole
  adventure, and with a map the other town is a real town on it.
- **0.0.5** adds **A RESCUE** and **A CLEARANCE**. Both go out to a sheet
  the way a recovery does, and share its road, its way in and its room at
  the heart, so a recovery is dealt exactly as before.
- **0.1.0** remembers. Every card lists **the NPCs it needs**. A card that
  ends goes in **the campaign** with everybody on it. A lost card leaves a
  **loose end**, and a later card picks it up. Known people come back. The
  tables can be written out with `EXPORT`, edited, and read back in with
  `IMPORT`. With nobody in the campaign yet, a seed deals exactly the card
  0.0.5 dealt, and the NPCs besides.
- **0.1.1** says what the Stakes Die means at the table. The keys are
  `BEAT COMPLETE` and `MISS A BEAT`. The card's last line says what a miss
  would make the die, and where the fights in beats 2 and 3 start now. A
  miss tells you that you are still on the same beat.
- **0.1.2** drops the tier's note under the Stakes Die badge. The badge
  says LESSER, STANDARD or ELITE, and that's enough.
- **0.1.3** gets the table ready for an ADMIN console:
  - A table with a `{NAME}` its kind can't fill is refused, and the journal
    says which line. So is one whose parts disagree, such as cargo sent from
    a building nobody keeps.
  - Text is read in capitals.
  - How often a loose end is picked up, and how much known faces are
    favored, are now in the table.
  - A prisoner taken on the road is brought back, not home.
- **0.2.0** adds the **ADMIN console**: the whole table, one tab per part,
  edited on the screen. APPLY checks exactly what IMPORT checks.
- **0.3.0** adds **A PASSAGE**, the first kind with no town at its center
  (see *A passage*). The party belongs to a band on its seasonal round, the
  land has other people on it with as good a claim, the underground is a way
  through or a shelter, and what is wanted is everyone arriving together.
  - FOLK in a passage are met in a **parley** first, a rule now in
    `BEAT3_RULES.md`.
  - A new standing, **YOU OWE THEM**, is the mirror of OWES YOU. A debt is a
    loose end in the creditor's own town, and it waits there for you.
  - The band is a book of its own, and it goes where the party goes, so the
    campaign now travels with the party.
  - A passage has a share of 0, so no town deals one. Every town deals
    exactly the card 0.2.0 dealt.
- **0.4.0** lets a camp deal **A DEFENSE** and **A RESCUE** as well (see
  *A defense and a rescue at a camp*). The camp is held, or one of the band
  is taken, and the people are the band's own households. A CAMP save's plan
  is read now: the household hit first is the one standing out on the side
  they come from. The band's keys have a row of their own, under the
  town's. Every town card and every passage is dealt exactly as 0.3.0
  dealt it.
- **0.4.1** closes two gaps in the campaign. A twist about the town a band
  passed, turned over, now waits in that town's book as a loose end, and a
  recovery dealt from the town picks it up. And a second debt to somebody
  you already owe grows the loose end you have instead of opening another.
  Every card is dealt exactly as 0.4.0 dealt it.
- **0.5.0** adds **A HUNT** (see *A hunt*), the band's fourth kind: one or
  more animals, or somebody else with a claim on the same ground. It has no
  town at its center, the way a passage has none, so a town never deals one
  either. Every town card, every passage, and every camp's defense and
  rescue are dealt exactly as 0.4.1 dealt them.
- **0.5.1** makes every hunt a hunt. In 0.5.0 whoever stood in the way
  (a warden, another band, the weather) replaced the animal, so more than
  a quarter of hunts were after nothing, and their twists and loose ends
  talked about a warden as if it were game. Now a hunt is always after an
  animal, and when something else stands in the way the card names both.
  People who turn the band back are met again on the next hunt; the
  settled place's claim on the ground brings its neighbors to the camp.
  The season is on the card, and with a map the ground is 1 to 3 hexes
  from the camp, not the far edge of the map. Nothing but a hunt changes.
- **0.5.2** takes wolves off the hunt. Wolves taking from the herd are
  something to drive off, not meat to bring home, and a camp's defense
  already has them: A PACK OF WOLVES comes for the pens. A hunt is now
  after a stag, a boar, a herd of deer, wildfowl or a bear. Nothing else
  changes.
- **0.5.3** says what ENCOUNTERS is to it: a tool of its own, not
  something ADVENTURE is waiting on. Importing an encounter table says to
  load it in ENCOUNTERS. Every card is dealt exactly as 0.5.2 dealt it.
- **0.5.4** gives a lake town a landward side. With a map, a defense comes
  across the lake only when they come from the lake's side of town;
  from anywhere else they come overland, and try the building furthest
  from the water first. Without a map, and in every other kind of town,
  every card is dealt exactly as 0.5.3 dealt it.
- **0.6.0** adds **A SEARCH** (see *A search*), the band's fifth kind: one
  of its own is hurt, lost, or has run away. Its last beat is **THE WAY
  BACK**, the first return that is played rather than said: the road home
  on the map, what the one you found costs you on it, how long the band
  waits, and whatever follows you. Every card that isn't a search is dealt
  exactly as 0.5.4 dealt it.
- **0.6.1** reads a map that begins on the band's **CAMP** (HEXREALM
  1.15). The band's cards set out from the camp hex, and a town's from the
  nearest town. On a map with no camp on it, every card is dealt exactly
  as 0.6.0 dealt it.
- **0.6.2** makes the campaign easier to read. A save heads the section
  "THE CAMPAIGN SO FAR, BEFORE No. n" and lists the card in hand as IN PLAY,
  because a card joins the campaign only when it ends. A deal that follows
  a card from another town or band says the campaign is being carried on,
  and that `NEWCAMPAIGN` starts again at No. 1. Cards are unchanged.
- **0.7.5** the first line of the header box reads `A D V E N T U R E - A BEAT3 TOOL`.

**0.7.4** shares the screen setting with the other Beat3 tools: pick green
  in one and they all open green.
- **0.7.3** the empty card reads SELECT A STARTING LOCATION FOR AN ADVENTURE.
- **0.7.2** makes the light screen plain black on white, with no scanlines,
  flicker or glow.
- **0.7.1** adds a light, dark or green screen: the `[ SCREEN ]` key in the
  bottom row cycles them, or type `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`.
  It is the one thing ADVENTURE remembers between visits, in this browser only.
- **0.7.0** restructures the deal keys: SELECT A STARTING LOCATION (A TOWN,
  A CAMP), then SELECT A SCENARIO. Pairs not yet written are dimmed. `START`,
  `SCENARIO`, `DEAL TOWN …` and `DEAL CAMP …` are new; every old `DEAL`
  command still works. Cards, saves and tables are unchanged.
- **0.6.4** renames IS IT SO? to ASK THE ORACLE (the old words still work as a command).
- **0.6.3** spells it the American way: DEFENSE, FAVOR, NEIGHBORS and the
  rest, and the banner reads "WHAT NEEDS TO BE DONE, AND WHAT IS IN THE WAY".
  Saves and tables written before it, with DEFENCE or FAVOUR in them, still
  import, and typing `DEAL DEFENCE` still works. Cards are unchanged.

ENCOUNTERS is a random-encounter tool of its own, not tied to an
adventure. A card's road says when to roll it; who is against you is
ADVENTURE's own list.

## Opening it

Double-click `ADVENTURE_0.7.5.html`. It runs in any browser, offline, and
talks to nothing. Nothing is stored between visits except which screen you
like: `[ SCREEN ]` switches between dark, light and green, and the browser
remembers the choice, for every Beat3 tool at once. `SAVE` writes the card
and the whole campaign; `IMPORT` that file next time to carry on.

`IMPORT` a TOWN save, a CAMP save, and an UNDERGROUND save and a HEXREALM
map if you have them, or drop them on the screen together. Then choose where
the adventure starts, and what it is:

```
SELECT A STARTING LOCATION
[ A TOWN ] [ A CAMP ]

SELECT A SCENARIO
[ ANY ] [ A RECOVERY ] [ A DEFENSE ] [ AN ESCORT ] [ A PASSAGE ]
[ A RESCUE ] [ A SEARCH ] [ A HUNT ] [ A CLEARANCE ]
```

Pressing a location only selects it; it is lit while it is selected. A
scenario key deals the card from there. **ANY** lets the kind of town or
band decide, by the odds in the next section.

A scenario is written for the place it starts from, so not every pair
exists. The ones that don't are dimmed, and pressing one says where that
scenario can be had instead:

| scenario | from a town | from a camp |
|---|---|---|
| A RECOVERY | yes | not yet |
| A DEFENSE | yes | yes |
| AN ESCORT | yes | not yet |
| A PASSAGE | no | yes |
| A RESCUE | yes | yes |
| A SEARCH | not yet | yes |
| A HUNT | not yet | yes |
| A CLEARANCE | yes | not yet |

A DEFENSE and A RESCUE exist at both, and they are different cards: the
town's is held by the reeve with the town's buildings, and the camp's by
the elder with the band's households. A passage is a band moving to its
next ground, and a town does not move, so it stays a camp's.

A typed `DEAL` moves the selected location to wherever that card was dealt
from, so the keys always show where you are.

With nothing loaded, dealing still works: a plain town or a plain herding
band stands in, nothing underground is named, and the road is days and a
direction.

## Which kind the town sends you on

The kinds are dealt the way TOWN deals buildings. Each kind has a share,
and a lean for each kind of town. As in TOWN, a lean *is* the share in a
town of that kind, not a multiplier on it.

| town | RECOVERY | DEFENSE | ESCORT | RESCUE | CLEARANCE |
|---|---|---|---|---|---|
| TRADING | 5 (31%) | 2 (12%) | 5 (31%) | 2 (12%) | 2 (12%) |
| LIVESTOCK | 4 (25%) | 3 (19%) | 4 (25%) | 2 (12%) | 3 (19%) |
| MINING | 3 (18%) | 2 (12%) | 3 (18%) | 4 (24%) | 5 (29%) |
| TIMBER | 3 (20%) | 3 (20%) | 3 (20%) | 3 (20%) | 3 (20%) |
| FARMING | 2 (14%) | 4 (29%) | 2 (14%) | 3 (21%) | 3 (21%) |
| OUTPOST | 2 (12%) | 5 (29%) | 3 (18%) | 4 (24%) | 3 (18%) |
| a plain town | 3 (20%) | 3 (20%) | 3 (20%) | 3 (20%) | 3 (20%) |

A passage, a hunt and a search have a share of 0 and no lean for any kind
of town, so a town never sends you on one. A band deals only what leans its way: a
kind with no lean for the band's kind is never dealt from that band. The
kinds of band are HERDING, CARAVAN, PILGRIM and FORAGING. None of them
shares a name with a kind of town, so a LEAN line can only ever mean one of
them.

| band | PASSAGE | DEFENSE | RESCUE | HUNT | SEARCH |
|---|---|---|---|---|---|
| HERDING | 6 (38%) | 2 (13%) | 2 (13%) | 3 (19%) | 3 (19%) |
| CARAVAN | 5 (36%) | 3 (21%) | 2 (14%) | 2 (14%) | 2 (14%) |
| PILGRIM | 6 (46%) | 1 (8%) | 2 (15%) | 1 (8%) | 3 (23%) |
| FORAGING | 5 (26%) | 2 (11%) | 3 (16%) | 6 (32%) | 3 (16%) |

A caravan carries what raiders want. Pilgrims are left alone more than
most, and hunt least of all: there's little time for it between shrines.
Foragers spread out over the country and are taken more often, and hunt
more than they do anything else. Pilgrims lose people more than most: to
the road, and to other lives they see on it. Recovery, escort and clearance have no
band lean, and a band never deals them.

A trading town is robbed and sends caravans; an outpost is attacked; a
mining town loses people and workings underground. `KINDS` prints the odds
for the town you have loaded.

## A recovery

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

That is `DEAL RECOVERY 2024`, dealt from `examples/town-trading-river-20.txt`
and `examples/crypt-35.txt`. `examples/adventure-2024.txt` is that card,
saved before play.

| line | source |
|---|---|
| THE CARAVAN MASTER | a building in the town save. Each building has a keeper (the smithy has the smith, the reeve's house the reeve). A well and a storage shed are nobody's, so they never send anyone anywhere. About one time in three, the reeve, the sergeant, the guildmaster or the watch captain asks on the keeper's behalf, if the town has one. |
| THE ROUTE BOOK | something that building would have |
| A HIRED BLADE | a list for the kind of place underground: claim-jumpers only in a mine, grave robbers only in a crypt |
| 3 DAYS DOWNSTREAM | a d4 of days, and the direction the town gives: a crossroads town's own roads out (a mine is reached by the road TO THE MINES if the town has one), upstream or downstream on a river, round the lake on a lake |
| GATE A01 | a way to the surface on the sheet, in the sheet's own word (ADIT, WAY OUT, GATE). With none, the foot of the stair the sheet arrived by. |
| A TRAPPED PASSAGE | the first thing on the path that slows you: a locked or secret door, or ground such as TRAPPED, COLLAPSED, CRAWL, WATER or NARROW WAY. The skill in brackets is a suggestion. Under Beat3 the GM names the skill. |
| THE ROYAL TOMB | the biggest room the path goes through. With no room on the way, something waits halfway in, counted in squares. |
| THE CHAPEL, 20 SQUARES IN | a room in the far third of the sheet, likelier the deeper it is. It is never the room you come in by. If the guardian and the prize share a name, the prize is THE FAR one. |
| THE STAIR A02 | the way down nearest the prize, if the sheet has one |

## A defense

```
+--------------------------------------------------------------------------+
| A DEFENSE                                               SEED 2035  No. 2 |
+--------------------------------------------------------------------------+

  THE REEVE WANTS THE TOWN HELD.                     STAKES d6  STANDARD
  THEY ARE AFTER THE CHAPEL.
  THE DEAD ARE COMING UP OUT OF THE CRYPT ON MAP A, BY GATE A01. ROLL d6
  × 2 ONCE FOR HOW MANY.

  [>] 1  THE WARNING      THEY ARE 5 DAYS OUT. GET 3 SUCCESSES READYING
                          THE TOWN BEFORE THEY COME: RALLY (SOCIAL),
                          BUILD (ENGINEERING), SCOUT (STEALTH). ONE TRY
                          EACH A DAY.
  [ ] 2  THE FIRST NIGHT  THEY TRY THE MILL FIRST, ON THE EAST SIDE OF
                          TOWN, WHERE THE ROAD TO THE CAPITAL COMES IN.
                          HOLD IT.
  [ ] 3  THE ASSAULT      THEY COME FOR THE CHAPEL. THE TWIST LIES FACE
                          DOWN.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS (d8).
  THE FIRST NIGHT AND THE ASSAULT ARE FOUGHT AT THE STAKES DIE. THOSE
  FIGHTS START THEIR DANGER DIE AT d6. PAYS 50C.
```

That is `DEAL DEFENSE 2035`, dealt from `examples/town-farming-inland-14.txt`
and `examples/crypt-35.txt`. `examples/adventure-2035.txt` is the same card
saved one beat in, after two misses.

| line | source |
|---|---|
| THE REEVE | the town's authority (the reeve, the sergeant, the guildmaster or the watch captain), two times in three, if the town has one. Otherwise, whoever keeps the building they're after. |
| THE CHAPEL | the first building on this threat's list that your town has. Raiders want the granary or the warehouse, a warband the garrison, a hungry pack the stockyards or the barns, the dead the chapel. |
| THE DEAD, UP OUT OF THE CRYPT | with a sheet loaded, half the time the threat comes up out of it, and it is what lives in that kind of place: something from the workings, whatever lives in the cave, what was locked in the dungeon, the dead. It comes out by one of the sheet's ways to the surface. Otherwise it's raiders, a warband, bandits, a pack, deserters or a rival crew, coming by one of the town's roads, from upstream or downstream, or across the lake or overland to a lake town. |
| 5 DAYS OUT | 1 + d4 days of warning |
| THE MILL, ON THE EAST SIDE | **read off the town plan.** The building attacked first is the one standing furthest out on the side they come from. On a crossroads town that's the end of the road they come down; on a river town, the upstream or downstream end; on a lake town, the shore if they come across the lake, or the building furthest from the water if they come overland. With a map, a lake town is come at across the lake only from the lake's side of it: within a quarter turn of the way the water lies, read off the town plan. From anywhere else it's OVERLAND FROM THE SOUTH-EAST, say. Without a map it's always the lake. Something from underground arrives by the road that leads to that kind of place (the road to the mines, for a mine) if the town has one, and never across the lake. The target itself is never the first building hit, and neither is the well. |

The three beats:

1. **THE WARNING.** The days before are a race, the same shape as a fight.
   Each player gets one try a day to ready the town: rally it (Social),
   build (Engineering) or scout (Stealth). Three successes before the last
   day and the beat is seen through; otherwise it's a miss.
2. **THE FIRST NIGHT.** They try the edge building. It's a fight whose
   Danger Die starts at the Stakes Die.
3. **THE ASSAULT.** They come for the target, again at the Stakes Die. The
   twist turns over as it begins.

If a defense is lost, the target falls: "LOST. THE STAKES DIE HAD NOWHERE
LEFT TO CLIMB. THE CHAPEL FALLS."

What they get done while you get it wrong includes: they burn the edge
building, cut another road out ("NOBODY LEAVES, AND NO HELP COMES"), take a
hostage from the edge, foul the well (only if there is one), or get somebody
inside the target. The twists include a feint at another building in town,
the patron knowing they were coming, and some of them being from this town.
When the threat came up from a sheet with a way down, one twist says
something drove them up from it.

## An escort

```
+--------------------------------------------------------------------------+
| AN ESCORT                                               SEED 2024  No. 1 |
+--------------------------------------------------------------------------+

  THE CARAVAN MASTER WANTS IT SEEN SAFE TO THE TOWN 4 DAYS WEST.
                                                       STAKES d6  STANDARD
  THE CARAVAN, FROM THE CARAVAN YARD.
  BANDITS WHO KNOW WHAT IT IS WORTH WILL TRY FOR IT ON THE ROAD. ROLL d6
  ONCE FOR HOW MANY.

  [>] 1  THE ROAD OUT  LEAVE UPSTREAM. DAYS 1-2 OF 4: NW FIELDS, NW
                       FIELDS. ROLL AN ENCOUNTER EACH DAY AND MARK A BOX
                       OF FOOD.
  [ ] 2  THE AMBUSH    ON DAY 3, SW INTO THE PASTURE, THEY TRY FOR IT.
                       HOLD ON TO IT.
  [ ] 3  THE ARRIVAL   DAY 4: SW INTO THE TOWN 4 DAYS WEST. SEE IT
                       HANDED OVER. THE TWIST LIES FACE DOWN.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS (d8).
  THE AMBUSH IS FOUGHT AT THE STAKES DIE, AND SO IS ANYTHING WAITING AT
  THE END. THOSE FIGHTS START THEIR DANGER DIE AT d6. PAYS 50C.
```

That is `DEAL ESCORT 2024`, dealt from `examples/town-trading-river-20.txt`
and `examples/hexrealm-61.txt`. An escort needs no sheet.

| line | source |
|---|---|
| THE CARAVAN | something a building in your town would send, and whether it's a person, animals or goods: a pilgrim from the chapel, a prisoner from the garrison, a drove from the stockyards, the ingots from the smelter, the caravan from the caravan yard. Its keeper asks, or now and then the town's authority. |
| THE TOWN 4 DAYS WEST | with a map, another town on it, three days or more away by road: a town under three days off is barely a journey. Likelier further off, up to six days. A town that covers several hexes is one town, reached at its hex nearest by road, and the hexes joined to the town you set out from are that same town, not somewhere to go. If every other town on the map is under three days off, the town it's going to is off the map, and the journal says so. On a crossroads town it's named by the road that points that way, so the road TO THE CAPITAL goes to THE CAPITAL. With no other town on the map, or none far enough, the road runs to the edge and on into unmapped country: at least one day past the edge, and three days or more in all. Without a map, it's a town three to six days down one of the town's roads, or upstream or downstream. |
| BANDITS WHO KNOW WHAT IT IS WORTH | who will try for it: bandits, a rival, raiders, deserters, a toll-gang, a hired blade, and for animals only, something hungry that follows the road at night |
| NW FIELDS, NW FIELDS | the days of the road, one hex each, as in a recovery. People and animals eat, so the card says to mark a box of food for them too. Goods don't. |
| ON DAY 3, SW INTO THE PASTURE | the ambush: the worst country on the way, nearest the middle of the trip, by ENCOUNTERS' own danger numbers (mountains, ruins, desert and scrub over forest and hills, and those over pasture and fields). Never the last day, which is the arrival, and on a road of three days or more never the first, so the road out is a real road. Without a map, it's on the second day or later, and never the last. |

The three beats:

1. **THE ROAD OUT.** The days before the ambush, an encounter each: at
   least one, since an escort goes three days or more. Only on a map with
   nowhere to go but the next hex would they try for it on the first day,
   and then this beat is setting out: what you take, and who knows you're
   going.
2. **THE AMBUSH.** A fight whose Danger Die starts at the Stakes Die.
3. **THE ARRIVAL.** The days after it, and the handing over. The twist
   turns as it begins: the envoy isn't who the patron said, nobody at the
   other town is expecting it, a rival in your own town paid them.

What they get done while you get it wrong includes: a wheel or a leg goes
and you lose a day, a person wants to turn back, a herd scatters in the
night, you lose some of the goods, word goes ahead that you're coming.
Lines about a person, a herd or goods are only dealt when that's what
you're escorting. If an escort is lost, "THE CARAVAN NEVER ARRIVES."

## A rescue

```
  THE CARAVAN MASTER WANTS THEIR PARTNER BROUGHT HOME.
                                                       STAKES d6  STANDARD
  THE CARAVAN MASTER'S PARTNER, TAKEN FROM THE CARAVAN YARD.
  A RIVAL CREW HOLD THE CARAVAN MASTER'S PARTNER IN THE CRYPT ON MAP A,
  TO MAKE A POINT. ROLL d6 ONCE FOR HOW MANY.

  [>] 1  THE ROAD     LEAVE UPSTREAM. 4 DAYS WEST TO THE CRYPT ON MAP A,
                      IN THE HILLS: NW FIELDS, NW FIELDS, NW WILDERNESS,
                      SW HILLS. ...
  [ ] 2  THE WAY IN   IN BY GATE A01. ON THE WAY: A TRAPPED PASSAGE
                      (MENTAL). THEN THE ROYAL TOMB, AND IT IS HELD.
  [ ] 3  THE WAY OUT  THE CHAPEL, 20 SQUARES IN. THE CARAVAN MASTER'S
                      PARTNER IS HELD THERE. BRING THEM OUT THE WAY YOU
                      CAME, BY GATE A01. ...
```

That is `DEAL RESCUE 2024`, dealt from `examples/town-trading-river-20.txt`,
`examples/crypt-35.txt` and `examples/hexrealm-61.txt`.

A recovery with a person in it. Who is taken is somebody of a building in
your town: two times in three one of the keeper's own (an apprentice, a
sister, a brother, a partner, an old father, a cousin, never a child), and
then the keeper asks. One time in three it's the keeper, and then the
town's authority asks, or failing that someone else in town.

The third beat is **THE WAY OUT**: the room they're held in, and the way to
the surface nearest it on the sheet. If that's the way you came, the card
says so. Otherwise it names the other one and how far it is. Who holds them
suits the place: bandits holding them for ransom, kidnappers, a rival crew
anywhere; a cult in a crypt or a dungeon; the dead in a crypt; something
that drags people down, or a fall of rock and something else down there,
in a mine or a cave.

The stakes include moving them deeper, hurting them so they have to be
carried out, a demand the patron wants to pay, and somebody from town going
in after them alone. Lost: "YOU ARE TOO LATE FOR THE CARAVAN MASTER'S
PARTNER."

## A clearance

```
  THE PRIEST WANTS THE CRYPT CLEARED.                STAKES d6  STANDARD
  THE DEAD WILL NOT LIE STILL, AND NOBODY CAN BE BURIED.
  SOMETHING THAT FEEDS ON THE DEAD HAS GOT INTO THE CRYPT ON MAP A. JUST
  THE ONE.

  [ ] 3  THE HEART   THE CHAPEL, 20 SQUARES IN. THE HEART OF IT IS
                     THERE. CLEAR THAT, AND THE REST GOES WITH IT. ...
```

That is `DEAL CLEARANCE 2024` from the same three files.

Something has got into the place, and the town wants it out. The place is
the problem, so the patron is whoever it matters to: the mine captain for a
mine, the sergeant for a dungeon and the priest for a crypt, if the town has
one. Otherwise the town's authority asks, or failing that anybody. The
second line is what it costs the town while it goes on:

| place | what it costs |
|---|---|
| a mine | work has stopped, and nobody in town is being paid |
| a cave | something comes out of it at night, and things go missing |
| a dungeon | it has become a hiding place, and the roads aren't safe |
| a crypt | the dead won't lie still, and nobody can be buried |

What's in there suits the place: something nested in the workings or
claim-jumpers in a mine; a nest or a beast in a cave; brigands or something
let out of the cells in a dungeon; the restless dead or something that
feeds on them in a crypt. The third beat is **THE HEART**: clear that room,
and the rest goes with it. Lost: "THE CRYPT ON MAP A IS LOST, AND THE TOWN
LIVES WITH WHAT COMES OUT OF IT."

## A passage

```
+--------------------------------------------------------------------------+
| A PASSAGE                                               SEED 3107  No. 1 |
+--------------------------------------------------------------------------+

  THE ELDER WANTS EVERYONE THERE TOGETHER.           STAKES d6  STANDARD
  THE BAND, 9 HOUSEHOLDS AND THE HERD, FROM THE SPRING GROUND TO THE
  SUMMER GROUND, 5 DAYS EAST.
  THIEVES HAVE BEEN FOLLOWING THE BAND SINCE THE SPRING GROUND. ROLL d6
  ONCE FOR HOW MANY.

  [>] 1  THE LEAVING   BREAK CAMP IN 3 DAYS. GET 3 SUCCESSES MAKING
                       READY: RALLY (SOCIAL), PACK (ENGINEERING), READ
                       THE WEATHER (NATURE). ONE TRY EACH A DAY. LEAVE
                       THE SPRING GROUND AS YOU FOUND IT.
  [ ] 2  THE CROSSING  DAYS 1-2 OF 5: NE FIELDS, SE FIELDS. ROLL AN
                       ENCOUNTER AND MARK A BOX OF FOOD EACH DAY. ON DAY
                       3, SE INTO THE TOWN: THE OLD TRACK THROUGH THE
                       TOWN ON THE RIVER. ASK LEAVE OF THE GUILDMASTER.
                       THE STOREKEEPER, AT THE GENERAL STORE, WILL TRADE
                       FOR SALT AND CLOTH. OR GO ROUND BY THE PASTURE: 2
                       DAYS MORE.
  [ ] 3  THE ARRIVAL   DAYS 4-5: SE WILDERNESS, SE HILLS. THE SUMMER
                       GROUND, IN THE HILLS. IS ANYBODY ON IT? ASK. THE
                       TWIST LIES FACE DOWN.

  NPCS
  JOAN     THE ELDER, AT THE ELDER'S TENT. ASKS. SUPERSTITIOUS.
  ROWAN    THE FIRE-KEEPER, AT THE HEARTH. CARRIES THE FIRE. FLATTERING.
  GODWIN   THE GUILDMASTER, AT THE GUILD HALL, IN THE TOWN ON THE RIVER.
           SPEAKS FOR THEM. NERVOUS.
  SABINE   THE STOREKEEPER, AT THE GENERAL STORE, IN THE TOWN ON THE
           RIVER. WILL TRADE FOR SALT AND CLOTH. SUPERSTITIOUS.
  MARGERY  THE SINGER, AT THE SINGER'S TENT. IN THE BAND. GENTLE.
  GUNNAR   LEADS THIEVES. FOUGHT AT THE STAKES DIE. CAREFUL.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS (d8).
  THE CROSSING AND THE ARRIVAL ARE MET AT THE STAKES DIE, AS A PARLEY OR
  A FIGHT. THEY START THEIR DANGER DIE AT d6. PAYS A SEASON'S KEEP AND A
  GIFT AT d6.
```

That is `DEAL PASSAGE 3107`, dealt from `examples/town-trading-river-20.txt`
and `examples/hexrealm-61.txt` with no camp loaded, so a plain herding band
stands in. `examples/adventure-3107.txt` is that card, saved before play.

The other five kinds share one shape: a town that owns the ground sends
somebody out to a hostile place to bring something back. A passage keeps
the machinery and turns that shape round:

- **Nobody hires the party.** They belong to the band, and whoever holds it
  together asks: the elder, or the way-keeper of a pilgrim band, two times
  in three.
- **The land has other people on it**, with as good a claim. Their lines
  say what they want, and a twist can show the band was in the wrong.
- **The underground is a way through, a shelter or somebody's dead.** It is
  never a prize.
- **Success is everyone arriving together**, and it pays in keep and gifts,
  not coin.

| line | source |
|---|---|
| THE ELDER | a household of the band. A band's households are what a town's buildings are: the elder's tent, the hearth, the healer's, the weaver's, the singer's, the herd-reader's, the trade wagons, the smith's wagon, the shrine cart and the tracker's tent. A family tent, the pens and the drying racks are nobody's. |
| 9 HOUSEHOLDS AND THE HERD | how many households the camp has, not counting the hearth, the pens or the racks, and what the band drives: THE HERD, THE PACK TRAIN or THE PACK BEASTS. A foraging band drives nothing, and a line asking for `{HERD}` is not dealt for one. |
| THE SPRING GROUND, THE SUMMER GROUND | the ground left is this season's, and the ground reached is the next one's. The season is dealt the first time. After that it is the campaign's (see *The round*). |
| 5 DAYS EAST | 3 to 6 days and a direction without a map. With one, it is a real walk. |
| THIEVES | the passage's own list of who is against you, below |
| THE OLD TRACK THROUGH THE TOWN ON THE RIVER | the crossing (see *The crossing*) |
| THE GUILDMASTER | who speaks for the settled place: its authority if it has one, or a keeper. They are the town's people, looked up in the town's own book. |
| THE STOREKEEPER ... WILL TRADE FOR SALT AND CLOTH | somebody in the town of use to a band: a keeper whose building has a PASSING line (see *The tables as a text file*) |
| OR GO ROUND BY THE PASTURE: 2 DAYS MORE | the road walked again with the crossing barred, the whole town for a settled place. The difference is what going round costs. |

The three beats:

1. **THE LEAVING.** Making ready, a race shaped like a defense's warning: 3
   successes before the day the band must go (1 + d4 days), one try each a
   day. Rally (Social), pack (Engineering), read the weather (Nature). Leave
   the ground as you found it.
2. **THE CROSSING.** The days before it, an encounter and a box of food
   each, and then the hardest place on the way. It is met at the Stakes Die.
3. **THE ARRIVAL.** The days after, and the ground. Somebody may be on it.
   The twist turns as it begins.

**Parley or fight.** In a passage, FOLK marked PARLEY are met in a parley
first. It is the same race as a fight, but the Danger Die costs a
concession, not a wound: A HEAD OF STOCK, A DAY, A GIFT or A PROMISE, >3
one and 6+ two. A promise is a debt. `BEAT3_RULES.md` has it in full. A
village across the track is spoken for: `THE GUILDMASTER SPEAKS FOR THEM`.

**What it pays.** A season's keep refills Food & Water. At STANDARD it adds
a gift, one piece of gear at d6, and at ELITE at d8. LESSER is the keep
alone. There is no coin.

Lost: `THE BAND DOES NOT ARRIVE WHOLE. THE SINGER GOES ANOTHER WAY.`

### The crossing

| crossing | when | the card says |
|---|---|---|
| a ford | the road crosses water | THE FORD ACROSS THE WATER. GET EVERYONE ACROSS, AND THE HERD, BEFORE THE LIGHT GOES. |
| a pass | the road crosses mountains | THE PASS OVER THE MOUNTAINS. GET EVERYONE OVER BEFORE THE WEATHER TURNS. |
| settled land | the road passes the town, or the hexes next to it | THE OLD TRACK THROUGH (OR PAST) THE TOWN. ASK LEAVE OF whoever speaks for it. |
| the sheet | a sheet is loaded, and a ridge on the way can hold it | a way through it, or a shelter in it (below) |
| the worst of the road | nothing else is on the way | THE HILLS, THE WORST OF THE ROAD, picked the way an escort's ambush is |

Without a map, the crossing is dealt from the band's kind: a ford or a pass
by name (THE FORD AT THE ALDERS), settled land if a town is loaded, or the
sheet if one is. With a map it is a real hex, never the first day or the
last, weighted by the band's kind:

| band | ford | pass | settled |
|---|---|---|---|
| HERDING | 3 | 2 | 3 |
| CARAVAN | 2 | 1 | 4 |
| PILGRIM | 2 | 3 | 2 |
| FORAGING | 3 | 1 | 2 |

**A line tied to a crossing comes only with it.** `{FORD}`, `{SETTLED}` and
`{SITE}` name the crossing, and a line asking for one of them is dealt only
when the crossing is that one, and three times likelier then. THE RIVER IS
UP only comes at a ford, and A VILLAGE HAS FENCED THE OLD TRACK only at
settled land.

**A season.** A line can say which seasons it comes in: AN EARLY SNOW comes
only in autumn and winter.

### The road

With a HEXREALM map loaded:

- **Where the band sets out.** Wherever the round left it. Before that,
  the CAMP hex, if the map has one (see *A map that begins on the camp*).
  With no camp on the map, a ground 1 to 3 hexes from the town in the
  middle.
- **What a ground is**, by the band's kind:

  | band | grounds, likeliest first |
  |---|---|
  | HERDING | grass, then hills, then scrub |
  | CARAVAN | grass, then scrub and desert |
  | PILGRIM | hills and mountains, then ruins |
  | FORAGING | forest, then grass beside water |

  Fields are never a ground: they are somebody's. Nor is the town, or
  water, or a camp.
- **The next ground.** 3 to 6 days on, on the far side of the town, so the
  round passes the settled land the way real rounds do. Failing that, any
  side. Failing that, nearer, and the journal says so.
- **What a hex costs** depends on the season. A frozen river is easy and a
  winter pass is shut:

  | | SPRING | SUMMER | AUTUMN | WINTER |
  |---|---|---|---|---|
  | water | 3 | 2 | 2 | 1 |
  | mountains | 2 | 1 | 2 | shut |
  | anything else | 1 | 1 | 1 | 1 |
  | unmapped | 2 | 2 | 2 | 2 |

  The cost is how much the road avoids a hex. A day is still a hex. Every
  other kind keeps its road exactly as it was: water is still a wall to an
  escort.

### The sheet: a way through, or a shelter

The sheet is never a place to go in for something. The band only passes
it:

- **THROUGH**, with two ways to the surface or more: in by one, out by the
  one furthest from it along the sheet's own ways. `THE WAY UNDER THE
  HILLS, THROUGH THE CAVE ON MAP A. IN BY WAY OUT A01, OUT BY WAY OUT A02, 6
  SQUARES.`
- **SHELTER**, with one: the biggest room within 10 squares of it holds the
  band until the weather passes. `THE WEATHER TURNS BY THE CRYPT ON MAP A.
  SHELTER IN THE ROYAL TOMB, 5 SQUARES IN BY GATE A01, UNTIL IT PASSES.`

UNDERGROUND 0.2.0's `THROUGH` command opens a way to the surface at each
end of a sheet's longest walk, and `THROUGH 18` surveys a fresh sheet with
only those two open; `examples/cave-through-18.txt` is one.

Either way, the biggest room on the way is somebody's: ASK LEAVE. A way
down within 3 squares is named, and `IT IS NOT THE BAND'S WAY`. A sheet
with no way to the surface is no use to a band, and the journal says so.

The herd is what makes the ground matter:

| ground | the card says | skill |
|---|---|---|
| CRAWL, NARROW WAY, ORE PASS | THE HERD WILL NOT GO THROUGH. UNLOAD, AND COAX THEM | NATURE |
| RAISE | THE HERD CANNOT CLIMB IT | NATURE |
| WATER, STREAM | CARRY THE YOUNG | PHYSICAL |
| COLLAPSED, BREAKDOWN | CLEAR IT, AND LEAVE IT AS SAFE AS YOU FOUND IT | ENGINEERING |
| TRAPPED | SOMEBODY DID NOT WANT THIS WAY USED | MENTAL |

With a map, the sheet stands under a ridge on the road: a hill, a mountain
or underground country for a cave or a mine, and ruins or a hill for a
dungeon or a crypt. The road goes by way of it. With no such hex on the
way, the card is dealt without the sheet, and the journal says why. What
the kind of place means: a cave is a natural way through; a mine is old
workings under the ridge, left by people who moved on; a dungeon is
somebody's built place, where the band goes as guests or not at all; a
crypt is somebody's dead, passed only with the proper words.

### Who is against a band

| who | what they do | met |
|---|---|---|
| AN EARLY SNOW | IS COMING DOWN OFF THE HIGH GROUND | autumn and winter |
| THE RIVER | IS UP, AND THE FORD IS GONE | at a ford, in spring |
| A FEVER | IS GOING THROUGH THE CAMP | any time |
| A VILLAGE | HAS FENCED THE OLD TRACK THROUGH THE TOWN | at settled land, in a parley |
| ANOTHER BAND | IS ALREADY ON THE NEXT GROUND, WITH AS GOOD A CLAIM TO IT | at the arrival, in a parley |
| THIEVES | HAVE BEEN FOLLOWING THE BAND | a fight |
| WOLVES | HAVE FOLLOWED THE HERD | a fight, and not for a foraging band |
| WHAT LIVES UNDER THE RIDGE | WILL SHARE THE CAVE WITH THE BAND, FOR A PRICE THAT IS NOT MONEY | a cave or a mine, in a parley |
| WHOEVER HOLDS IT NOW | WILL LET THE BAND IN AS GUESTS OR NOT AT ALL | a dungeon, in a parley |
| THE DEAD | OF THE CRYPT WILL SUFFER THE BAND AMONG THEM ONLY WITH THE PROPER WORDS | a crypt, in a parley |

When a beat goes wrong, the band frays: a household falls behind, the herd
scatters, the fire goes out and whoever carries it will not say so, word
goes ahead, somebody takes what is not theirs. The twists include the
settled place remembering the last time the band came through, another band
on the ground that turns out to be kin, and the dead in the crypt being the
band's own.

## A defense and a rescue at a camp

A band's camp is held the way a town is, and one of its own is taken and
brought back the way a townsman is. The shape of the card doesn't change:
the same three beats, the same Stakes Die. What changes is whose it is.

```
+--------------------------------------------------------------------------+
| A DEFENSE                                               SEED 4031  No. 1 |
+--------------------------------------------------------------------------+

  THE ELDER WANTS THE CAMP HELD.                        STAKES d8  ELITE
  THEY ARE AFTER THE TRADE WAGONS.
  NEIGHBORS FROM THE TOWN ON THE RIVER ARE COMING FROM UPWIND, AND THE
  DOGS SMELL THEM COMING, SAYING THE BAND TOOK WHAT WAS NOT ITS OWN.
  ROLL d6 ONCE FOR HOW MANY. THEY ARE MET IN A PARLEY FIRST.

  [>] 1  THE WARNING      THEY ARE 4 DAYS OUT, IN THE PASTURE TO THE
                          SOUTH-EAST (SE DESERT, SE WILDERNESS, SE
                          PASTURE, SE PASTURE). GET 3 SUCCESSES READYING
                          THE CAMP BEFORE THEY COME: RALLY (SOCIAL),
                          BRING IN THE PACK TRAIN (NATURE), RING THE
                          CAMP WITH CARTS AND THORN (ENGINEERING). ONE
                          TRY EACH A DAY. OR STRIKE CAMP AND GO: THEN
                          THEY CATCH THE BAND ON THE ROAD, WITH NO EDGE
                          TO HOLD.
  [ ] 2  THE FIRST NIGHT  THEY COME TO THE ELDER'S TENT FIRST, AT THE
                          UPWIND END OF THE CAMP, AND CALL FOR WHOEVER
                          SPEAKS FOR THE BAND.
  [ ] 3  THE ASSAULT      THEY COME FOR THE TRADE WAGONS. THE TWIST LIES
                          FACE DOWN.

  NPCS
  COLL  THE ELDER, AT THE ELDER'S TENT. ASKS. POMPOUS.
  NELL  THE TRADE-CAPTAIN, AT THE TRADE WAGONS. KEEPS WHAT THEY COME
        FOR. IN THE BAND. KINDLY.
  JUDD  LEADS NEIGHBORS. MET IN A PARLEY AT THE STAKES DIE. GENTLE.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS
  (d10). THE FIRST NIGHT AND THE ASSAULT ARE MET AT THE STAKES DIE, AS A
  PARLEY OR A FIGHT. THEY START THEIR DANGER DIE AT d8. PAYS A SEASON'S
  KEEP AND A GIFT AT d8.
```

That is `DEAL BAND DEFENSE 4031`, dealt from
`examples/camp-caravan-line-9.txt`, `examples/town-trading-river-20.txt` and
`examples/hexrealm-37.txt`. `examples/adventure-4031.txt` is the card, saved.

**A defense of the camp:**

| line | source |
|---|---|
| THE ELDER | whoever holds the band together, half the time. Otherwise, whoever keeps the household they're after, or, if that's the pens, whoever raised the alarm. |
| THE TRADE WAGONS | the first household on this threat's list that the camp has. Raiders want the pens or the wagons, wolves the pens or the drying racks, bandits the wagons or the shrine cart, a lord's riders the elder, the dead the singer, who knows the words. |
| NEIGHBORS, MET IN A PARLEY | people who come with a claim, not only a blade, are met in a parley first: a lord's riders come to move the band on or tax it, neighbors say the band took what wasn't its own, and another band comes for the ground. Neighbors come only when there's a settled place near, and they come from it by name. A line asking for the herd is only dealt to a band that has one. |
| FROM UPWIND | **read off the camp's plan.** In a circle it's a path in. In a line it's either end of the track, or across it, or over the open ground behind: from upwind the dogs smell them coming, and from downwind they don't. In a lee it's down off the hill. Something from underground comes by the path to the hills, if the circle has one. |
| THE ELDER'S TENT | the household standing furthest out on that side, tried first. Never the target, and never the hearth. |
| 4 DAYS OUT | with a map, from the camp: where the band's round left it, or, before it has one, the CAMP hex on the map, or, with none, the ground near the town where a first passage would set out |

The warning is the town's race, with the camp's own tries: rally the band,
bring in the herd (or scout, with no herd), and ring the camp with carts and
thorn. And the band has one answer a town never has: **strike camp and
go.** Then they catch the band on the road, and there is no edge to hold.

**A rescue of one of the band:**

```
  THE HEALER WANTS THEIR SWORN FRIEND BROUGHT BACK TO THE BAND.
                                                         STAKES d4  LESSER
  THE HEALER'S SWORN FRIEND, TAKEN FROM THE HEALER'S TENT.
  NEIGHBORS FROM THE TOWN ON THE RIVER HOLD THE HEALER'S SWORN FRIEND
  IN THE CRYPT ON MAP A, FOR WHAT THEY SAY THE BAND OWES. ROLL d6 ONCE
  FOR HOW MANY. THEY ARE MET IN A PARLEY FIRST.

  [>] 1  THE ROAD     LEAVE BY THE OPEN SIDE OF THE LEE. 2 DAYS
                      NORTH-EAST TO THE CRYPT ON MAP A, ...
  [ ] 3  THE WAY OUT  THE OSSUARY, 17 SQUARES IN. THE HEALER'S SWORN
                      FRIEND IS HELD THERE. BRING THEM OUT THE WAY YOU
                      CAME, BY GATE A01. THE BAND WAITS FOR YOU, BUT NOT
                      FOR EVER. ...
```

Who is taken is somebody of a household: its keeper, or one of theirs (a
sister, a brother, a partner, an old mother, a cousin, a sworn friend). The
road leaves the camp by its own paths, or along the track, or out of the
lee. The band waits for you, but not for ever. One stake says so outright:
the grass is gone, and the band moves on in two days, with you or without
you.

**What they leave behind.** A band pays as a passage does: a season's keep,
and a gift at the higher tiers, never coin. People met in a parley who are
seen off go away **SQUARE** with the band. A lost defense or rescue leaves a
loose end in the band's own book: they come again. Only the band picks it up,
as another defense of the camp, and a town never does. A hand-written camp
with no plan in it still deals. It has no sides, so any household but the
target and the hearth is tried first.

## A hunt

The other kind with no town at its center. A band goes out after one or
more animals, for the meat and the hide. A hunt is always after an animal.
Often something stands in the way of it as well: somebody else with a
claim on the same ground, the weather, or the ground itself. Then the card
names both.

```
+----------------------------------------------------------------------------+
| A HUNT                                                      SEED 29  No. 1 |
+----------------------------------------------------------------------------+

  THE ELDER WANTS MEAT FOR THE BAND.                   STAKES d6  STANDARD  
  IN SPRING, A HUNTING PARTY FROM THE BAND, OUT 2 DAYS NORTH-WEST TO
  PASTURE, AFTER A STAG.
  A LORD'S WARDEN SAYS THE GAME AT PASTURE IS NOT THE BAND'S TO TAKE. JUST
  THE ONE. THEY ARE MET IN A PARLEY FIRST.

  [>] 1  THE SIGN   READ THE SIGN. GET 2 SUCCESSES: TRACK (NATURE), OR ASK
                    ROUND THE CAMP (SOCIAL) FOR WHO SAW IT LAST. ONE TRY
                    EACH DAY, TO A LIMIT OF 2 DAYS.
  [ ] 2  THE STALK  LEAVE BY THE PATH TO THE WATER. 2 DAYS NORTH-WEST TO
                    PASTURE: NW PASTURE, NW PASTURE. ROLL AN ENCOUNTER IN
                    EACH. CLOSE ON IT WITHOUT BEING MARKED: STALK
                    (STEALTH), OR READ THE WIND (NATURE).
  [ ] 3  THE KILL   TAKE THE SHOT, OR MAKE THE CLOSE KILL. BUTCHER WHAT
                    YOU CAN CARRY, AND BRING IT BACK: 2 DAYS THE WAY YOU
                    CAME. THE CAMP IS GLAD OF IT. THE TWIST LIES FACE
                    DOWN.

  NPCS
  NOLL   THE ELDER, AT THE ELDER'S TENT. ASKS. POMPOUS.
  EMMOT  THE FIRE-KEEPER, AT THE HEARTH. CARRIES THE FIRE. GENTLE.
  PIERS  THE WEAVER, AT THE WEAVER'S TENT. IN THE BAND. PROUD.
  SIBBE  A LORD'S WARDEN. MET IN A PARLEY AT THE STAKES DIE. KINDLY.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS (d8).
  THE STALK AND THE KILL ARE MET AT THE STAKES DIE, AS A PARLEY OR A
  FIGHT. THEY START THEIR DANGER DIE AT d6. PAYS A SEASON'S KEEP AND A
  GIFT AT d6.
```

That is `DEAL HUNT 29`, dealt from `examples/camp-hunt-circle.txt` and
`examples/hexrealm-hunt-line.txt`, with no town loaded.
`examples/adventure-29.txt` is that card, saved before play.

| line | source |
|---|---|
| THE ELDER | whoever holds the band together, half the time; otherwise any household |
| MEAT FOR THE BAND | a hunt's WANTS, always the same |
| IN SPRING | the round's season once the band has one; dealt before that. It decides whether an early snow can come. |
| 2 DAYS NORTH-WEST TO PASTURE | the ground, and the trip to it. With a map, a hex 1 to 3 hexes from where the band is, further likelier; with none, 1 + d2 days, a direction and a name. The map moves the ground and the road, and nothing else on the card. |
| AFTER A STAG | the animal, named here only when something else stands in the way. When the animal itself is what's met, the line below names it. |
| A LORD'S WARDEN ... IN A PARLEY FIRST | what is met at the Stakes Die: the animal, or whoever or whatever stands in the way of it |
| EMMOT, CARRIES THE FIRE | whoever carries the fire, if the band has a household for it |
| PIERS, IN THE BAND | somebody else of the band, along for it |

The three beats:

1. **THE SIGN.** Read it: 2 successes, track (Nature) or ask round the camp
   (Social) for who saw it, or them, last. One try a day, to a limit of two
   days.
2. **THE STALK.** The trip out, an encounter in each hex on the way, then
   closing on it (or them) unmarked: stalk (Stealth) or read the wind
   (Nature).
3. **THE KILL.** Take the shot or make the close kill, then butcher what
   you can carry and bring it back, the way you came. The twist turns as it
   begins.

**What a band hunts, and what stands in the way:**

| who | what they do | is |
|---|---|---|
| A STAG | HAS BEEN SEEN AT THE GROUND, ITS RACK WORTH THE TAKING | the animal |
| A BOAR | HAS BEEN ROOTING AT THE GROUND, AND WILL NOT BE EASILY DRIVEN OFF | the animal |
| A HERD OF DEER | IS MOVING THROUGH THE GROUND | the animals |
| WILDFOWL | HAVE COME DOWN AT THE GROUND | the animals |
| A BEAR | HAS BEEN SEEN AT THE GROUND, AND WILL NOT GO HUNGRY THIS SEASON | the animal |
| A LORD'S WARDEN | SAYS THE GAME IS NOT THE BAND'S TO TAKE | in the way, met in a parley |
| ANOTHER BAND | IS ALREADY ON THE SAME TRACK, AT THE GROUND | in the way, met in a parley |
| NEIGHBORS | SAY THE GAME HAS ALWAYS BEEN THEIRS | in the way, from the settled place, met in a parley |
| AN EARLY SNOW | COMES DOWN WHILE THE BAND IS OUT | in the way, in autumn and winter |
| THE GROUND | IS TREACHEROUS: BOG, OR SCREE, OR THIN ICE | in the way, any time |

It is one list, and the `IS` of a line decides its part: a BEAST is an
animal to hunt, FOLK and a HAZARD stand in the way. One line is drawn from
the whole list. A beast is the animal and is what's met; anything else is
what's met, and an animal is drawn as well. So the table file and the
console need nothing new, and a line changed from BEAST to FOLK in the
console changes sides. Take every beast off the table and a hunt is after
GAME.

**The twists and the stakes fit any hunt.** They speak of the game, never
of IT: SOMEBODY ELSE IS ALREADY AFTER THE SAME GAME, THE FIRST ONE YOU COME
ON IS ALREADY WOUNDED, THE WIND SHIFTS AND THE GAME CATCHES YOUR SCENT. A
warden is never wounded, and a snow never catches your scent.

**Parley or fight.** As in a passage, or a camp's own defense and rescue,
whoever is met in a parley first plays the same race as a fight, but the
Danger Die costs a concession, not a wound. The animal is never met in a
parley.

**What it pays.** A season's keep, and a gift at the higher tiers, never
coin, the same as a passage or a camp's own defense and rescue.

Lost: `THE BAND COMES BACK TO CAMP WITH NOTHING TO SHOW FOR IT, HUNGRIER
THAN WHEN IT LEFT.` What a lost hunt leaves in the band's own book depends
on what was met:

- **The animal:** `A BEAR GOT AWAY, AND WILL BE HARDER TO FIND NEXT TIME.`
  The next hunt that picks it up is after the same animal.
- **People:** `SIBBE, A LORD'S WARDEN, TURNED THE BAND BACK FROM THE GAME
  AT PASTURE, AND WILL BE IN THE WAY AGAIN.` The next hunt that picks it up
  meets the same people, and is after an animal of its own. Whoever was met
  in a parley and won it has lost faith in you, as in a passage; they did
  not get away from anybody.
- **A hazard:** nothing. An early snow or bad ground is nobody's to find
  again.

Only another hunt picks up a hunt's loose end, the way only the band picks
up a lost defense or rescue of the camp.

**The settled place's claim.** A twist about the settled place (THE TOWN
ON THE RIVER CLAIMS PASTURE FOR ITS OWN), turned over, leaves a loose end
in the band's own book, not the town's: `... THEY WILL COME TO THE CAMP
ABOUT IT.` Only the band picks it up, as a defense of the camp, and the
neighbors are the ones who come. A passage's twist about the settled
place still waits in the town, for a recovery: that one is about something
taken, and a claim on a hunting ground is nothing a recovery could bring
back.

## A search

One of the band has not come back. Nobody took them, which would be a
rescue: they are hurt, or lost, or they ran. A search is the trail, the
finding, and the way back. The way back is a beat of its own: until now
every kind's return was a sentence at the end of its last beat.

```
+----------------------------------------------------------------------------+
| A SEARCH                                                    SEED 16  No. 1 |
+----------------------------------------------------------------------------+

  THE FIRE-KEEPER WANTS THEIR OLD MOTHER FOUND AND BROUGHT BACK.
                                                         STAKES d6  STANDARD
  IN SUMMER, THE FIRE-KEEPER'S OLD MOTHER, OF THE HEARTH, HAS NOT COME
  BACK TO THE CAMP.
  WOLVES HAVE SMELLED BLOOD AT FIELDS, AND FOUND THE FIRE-KEEPER'S OLD
  MOTHER BEFORE YOU. ROLL d6 × 2 ONCE FOR HOW MANY.

  [>] 1  THE TRAIL     PICK UP THE TRAIL. GET 2 SUCCESSES: TRACK THEM
                       (NATURE), OR ASK ROUND THE CAMP WHO SAW THEM LAST
                       (SOCIAL). ONE TRY EACH DAY, TO A LIMIT OF 2 DAYS.
  [ ] 2  THE FINDING   LEAVE BY THE PATH TO THE GRAZING. 2 DAYS SOUTH-EAST
                       TO FIELDS: SE PASTURE, SE FIELDS. ROLL AN ENCOUNTER
                       IN EACH. YOU FIND THEM THERE: HURT, AND UNABLE TO
                       WALK. GET THEM FIT TO MOVE: BIND THE HURT
                       (HEALING), AND KEEP THEM WARM (NATURE).
  [ ] 3  THE WAY BACK  BACK NORTH-WEST TO THE CAMP: NW PASTURE, NW
                       PASTURE. CARRY THEM IN TURNS (PHYSICAL): EVERY DAY
                       OF ROAD TAKES TWO. 4 DAYS IN ALL. ROLL AN ENCOUNTER
                       AND MARK A BOX OF FOOD EACH DAY. THE BAND WAITS 10
                       DAYS FROM THE DAY YOU SET OUT. PAST THAT, THE BAND
                       HAS MOVED ON: 2 DAYS MORE ON ITS TRACKS. THE TWIST
                       LIES FACE DOWN.

  NPCS
  WALDEF  THE FIRE-KEEPER, AT THE HEARTH. ASKS. CARRIES THE FIRE. SLOW TO
          TRUST.
  BENNET  THE FIRE-KEEPER'S OLD MOTHER. MISSING. PIOUS.
  RAFE    THE ELDER, AT THE ELDER'S TENT. IN THE BAND. WEARY.

  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS (d8).
  THE FINDING AND THE WAY BACK ARE MET AT THE STAKES DIE, AS A PARLEY OR A
  FIGHT. THEY START THEIR DANGER DIE AT d6. PAYS A SEASON'S KEEP AND A
  GIFT AT d6.
```

That is `DEAL SEARCH 16`, dealt from `examples/camp-hunt-circle.txt` and
`examples/hexrealm-hunt-line.txt`, with no town loaded.
`examples/adventure-16.txt` is that card, saved before play.

| line | source |
|---|---|
| THE FIRE-KEEPER ... THEIR OLD MOTHER | who is missing: a household's keeper, or one of theirs, from the camp's KIN (a sister, a brother, a partner, an old mother, a cousin, a sworn friend). Whoever keeps the household asks for one of theirs; for a keeper, whoever holds the band together. |
| IN SUMMER | the round's season once the band has one; dealt before that |
| WOLVES HAVE SMELLED BLOOD | what became of them, HURT, LOST or FLED, dealt first, and a line for it from the search's list below. The band doesn't know which yet; the GM does. |
| 2 DAYS SOUTH-EAST TO FIELDS | where they are: with a map, 1 to 3 hexes from the camp; without one, 1 + d2 days, a direction and a name |
| BACK NORTH-WEST TO THE CAMP: NW PASTURE, NW PASTURE | the way back (below) |

The three beats:

1. **THE TRAIL.** Pick it up: 2 successes, track them (Nature) or ask
   round the camp who saw them last (Social). One try a day, to a limit of
   two days.
2. **THE FINDING.** The road out, an encounter in each hex, and what you
   find. It is met at the Stakes Die.
3. **THE WAY BACK.** Home, with them. It is met at the Stakes Die too, and
   the twist turns as it begins.

**What became of them:**

| | the finding | the way back | odds |
|---|---|---|---|
| HURT | HURT, AND UNABLE TO WALK. Bind the hurt (Healing) and keep them warm (Nature). | carried: every day of road takes two | 2 in 5 |
| LOST | COLD, HUNGRY AND TURNED ROUND. Feed them and find your bearings (Navigation). | weak: one day more | 2 in 5 |
| FLED | WELL ENOUGH, AND THEY DO NOT WANT TO BE FOUND. Hear out why they went (Social). | unwilling: talk them round (Social) before the last night, or they slip away in it and the beat is missed | 1 in 5 |

**Who is against a search:**

| who | what they do | when |
|---|---|---|
| A FALL | LEFT THEM AT THE FOOT OF A DROP, A LEG BROKEN | hurt |
| WOLVES | HAVE SMELLED BLOOD, AND FOUND THEM BEFORE YOU | hurt |
| A BEAR | MAULED THEM, AND IS STILL NEARBY | hurt |
| THE COLD | WILL KILL THEM IF THEY LIE OUT ANOTHER NIGHT | hurt, autumn and winter |
| A FOG | CAME DOWN WHILE THEY WERE OUT, AND HAS NOT LIFTED | lost |
| THE RIVER | ROSE BEHIND THEM, AND THEY CANNOT CROSS BACK | lost, spring |
| A SNOWFALL | HAS COVERED EVERY TRACK | lost, winter |
| ANOTHER BAND | FOUND THEM WANDERING, AND WILL NOT HAND THEM BACK FOR NOTHING | lost, in a parley |
| A DROVER'S CREW | HAS TAKEN THEM ON, FOR THE ROAD SOUTH | fled, in a parley |
| ANOTHER BAND | HAS TAKEN THEM IN, AND THEY MEAN TO STAY | fled, in a parley |
| NEIGHBORS | FROM THE SETTLED PLACE HAVE TAKEN THEM IN, AND SAY IT IS THEIR CHOICE | fled, from the settled place, in a parley |
| THE WILD | IS HARDER THAN THEY THOUGHT: THEY ARE HIDING, TOO PROUD TO COME BACK | fled |

A line's ONLY holds which of HURT, LOST and FLED it belongs to, beside
the seasons it comes in. A table is refused if an ONLY names anything
else, or if any of the three has nobody against it in some season who
needs no village and no herd. The twists turn as the way back begins, so
they bear on it: a child of another band is with them and must come too,
the band could not wait and has moved on, they saw riders heading for
the camp. The stakes are the trail, the burden, the clock and pursuit:
THE TRAIL GOES COLD, THEY ARE WORSE THAN THEY LOOKED, THE BAND MOVES ON IN
TWO DAYS, WHAT KEPT THEM OUT THERE IS BETWEEN YOU AND THE CAMP.

**Found,** they are back with the band, and whoever asked owes you. So do
they, unless they ran: a runaway brought back owes nothing either way.
**Not found:** somebody hurt is lost, for good. Somebody lost, or who
ran, is still out there: a loose end in the band's book that only another
search picks up, for the same person, gone the same way. Lost a second
time, they are lost for good. Whoever beat you in a parley has lost faith
in you, as in a passage.

### The way back

A search is the first kind whose return is played. Every card that goes
out and comes back can be built the same way, from four parts:

| part | what it is | in a search |
|---|---|---|
| the road | home, walked for real. With a map, the road from where you are to where home is, hex by hex, each an encounter; without one, the way you came. | from the ground back to the camp |
| the burden | what you bring back, and what it does to the road | carried (the days double), weak (a day more), or unwilling (talked round, or lost on the last night) |
| the clock | how long home waits, and what being late costs | the band waits the trail's two days, the road out, the way back and a day or two more; after that it has moved on, 2 days more on its tracks |
| pursuit | whatever was against you can meet you again on the way home | the footer puts the way back at the Stakes Die, and one stake says so |

A recovery, a rescue and a hunt still end with a sentence (BRING IT BACK,
THE WAY YOU CAME), and an escort doesn't come back at all. The design doc
has how each of them would take on the way back.

## The road

With a HEXREALM map loaded, the first beat of a recovery is a real journey:

```
  [>] 1  THE ROAD    CROSS THE RIVER. 2 DAYS NORTH TO THE CRYPT ON MAP
                     A, IN THE PASTURE: N FOREST, N PASTURE. ROLL AN
                     ENCOUNTER IN EACH AND MARK A BOX OF FOOD A DAY.
```

That is `DEAL RECOVERY 2024` again, with `examples/hexrealm-37.txt` loaded as
well. Everything else on the card is the same as without the map.

- **Where you set out.** The town hex in the middle of the map. A map saved
  before HEXREALM 1.14 may have something else there. Then the road sets out
  from the nearest town hex, or from the middle if the map has no town, and
  the journal says so. A map that begins on a camp sets a town's road out
  from its nearest town without remark: it was drawn that way.
- **Where the site is.** A mapped hex whose terrain suits that kind of place,
  read by family the way ENCOUNTERS reads it:

  | site | found in |
  |---|---|
  | a mine | mountains and hills most, then scrub and desert |
  | a cave | hills most, then forest, scrub and mountains |
  | a dungeon | ruins most, then scrub, hills, forest, desert, grass |
  | a crypt | ruins most, then scrub, hills, grass, farmland, forest |

  Further out is likelier, up to five days, so a site is rarely on the
  town's doorstep. It's never in the town, in a camp or on water. If nothing on your
  map suits it, the nearest land is used, and the journal says so.
- **The way there.** The shortest walk from the town, one day a hex. It
  never crosses water, and it keeps to mapped land where it can. A mine in
  the mountains on the horizon is reached across the fog. Those days read
  UNMAPPED on the card, and you survey them in HEXREALM as you go.
- **The days.** Each is a direction and a terrain: `N FOREST, N PASTURE`.
  That's the key to press in ENCOUNTERS that day, and a box of food to mark.
- **Which way out of town.** A crossroads town leaves by its own road that
  points that way ("LEAVE BY THE ROAD TO THE MILL"). A river town runs along
  the bank with the river across the top of its plan, so a road north
  crosses the river, a road south leaves inland, and east or west is
  downstream or upstream.

A defense comes from the map too. Something from underground comes from
the site's hex. Anything else comes out of the edge of what you have mapped.
The warning is as many days as it takes to walk from there, and never less
than two:

```
  [>] 1  THE WARNING      THEY ARE 2 DAYS OUT, IN THE FOREST TO THE
                          NORTH-EAST (N FOREST, NE FOREST). GET 3
                          SUCCESSES READYING THE TOWN BEFORE THEY COME:
                          RALLY (SOCIAL), BUILD (ENGINEERING), SCOUT
                          (STEALTH). ONE TRY EACH A DAY.
  [ ] 2  THE FIRST NIGHT  THEY TRY THE HOUSE FIRST, ON THE NORTH SIDE OF
                          TOWN, WHERE THE ROAD TO THE MILL COMES IN.
                          HOLD IT.
```

They arrive on the side of town facing where they came from. A crossroads
town sees them come down the road nearest that way. A river town sees them
at an end, across the water or inland. So the building hit first moves with
the map. Without the map, the same card had them on the east side at the
mill.

The map has its own stream of chance. Loading one moves where things are,
and nothing else: the same seed deals the same patron, the same thing taken,
the same people and the same twist, with a map or without.

## The Stakes Die

This is the Danger Die, one level up. A fight needs 3 successes, and every
failure makes the Danger Die bigger. An adventure needs 3 beats, and every
beat that goes wrong makes the Stakes Die bigger.

It starts at the tier on the card. The tiers are ENCOUNTERS' three,
and they lean larger: d4 about 31%, d6 54%, d8 15%. An adventure is
the story putting something in the way, which is what the rules keep the
bigger dice for.

- **`BEAT COMPLETE`**: the beat in hand is seen through. After the third, the card
  says SEEN THROUGH, the patron pays, and each player takes the rules'
  +1 XP for a major story milestone.
- **`MISS A BEAT`**: the beat went wrong. A fight was lost, the party turned back,
  a day went without food, or the warning ran out of days. The GM says
  which. The tool rolls the Stakes Die by the Danger Die's rule: **>3**,
  the other side gets one thing done; **6+**, two. Then the die goes up a
  size. What they got done is listed on the card under AHEAD OF YOU. The
  beat isn't over: you are still on it, and the journal says so.
- A miss when the die is already a **d12** is the end. It has nowhere left
  to climb: LOST.

Whatever the kind, the fights in beats two and three start their Danger Die
where the Stakes Die has got to. The card's last line always says both
numbers: what a miss would make it, and where those fights start now.

```
  3 BEATS TO SEE IT THROUGH. MISS A BEAT AND THE STAKES DIE CLIMBS
  (d10). THE WAY IN AND THE WAY OUT ARE FOUGHT AT THE STAKES DIE. THOSE
  FIGHTS START THEIR DANGER DIE AT d8. PAYS 50C.
```

At d12 it says MISS A BEAT NOW AND IT IS LOST. A miss says the same in the
journal:

```
MISSED A BEAT. STAKES d6 ROLLS 4, >3: THE CARAVAN MASTER'S PARTNER IS
HURT: THEY WILL NEED CARRYING OUT. THE STAKES DIE CLIMBS (d8).
  YOU ARE STILL ON BEAT 1, THE ROAD. THE FIGHTS IN BEATS 2 AND 3 NOW START AT d8.
``` That is the whole point of the die: beats
missed earlier make the ending harder, with no new rule. Encounters on the
road are ENCOUNTERS' own, at its own dice.

What they get done comes from a deck, not a table. A line dealt is not dealt
again in the same adventure. That is the opposite of ENCOUNTERS, and it is
deliberate. An encounter table should have no memory. A story is made of
nothing else.

Pays: 20C at LESSER, 50C at STANDARD, 100C at ELITE. At ELITE, that is one
upgrade to d8.

## The twist

The twist is dealt with the card and lies face down. It turns over as the
third beat begins, or earlier with `REVEAL`. Some twists name somebody else
in your town ("THE SMELTER-MASTER PAID THEM TO TAKE IT", "THE FARMER SENT
FOR THEM"). Sometimes there is no twist at all.

## The NPCs

Every card ends with the people the GM has to play, name first:

```
  NPCS
  ELLA    THE REEVE, AT THE REEVE'S HOUSE. ASKS. A HARD BARGAINER.
  CORA    THE CARAVAN MASTER, AT THE CARAVAN YARD. IT WAS TAKEN FROM
          THEM. SUSPICIOUS. LOST FAITH IN YOU (No. 1): SOCIAL WITH THEM
          AT DISADVANTAGE.
  ANSEL   THE MARKET WARDEN, AT THE MARKET SQUARE. IN TOWN. NERVOUS.
  TOBIAS  A HIRED BLADE. FOUGHT AT THE STAKES DIE. GENTLE. GOT AWAY
          (No. 1).
```

That is card No. 2 of a campaign, picking up a recovery lost at No. 1.

The list is:

- **who asks**;
- **whoever it was taken from**, **whose it is**, or **who sends it**;
- **who is held**, or **who you are escorting**;
- **whoever keeps what a raid is coming for**;
- **the other keeper** a twist or a stake might name;
- **the one leading the other side**;
- in a passage, **who carries the fire**, and at a settled place **who
  speaks for it** and **who there is of use**.

Each gets a name and a manner to play them by. Nobody in one campaign
shares a name with anybody else in it. The names are plain and old, and say
nothing about who is a man or a woman: the card calls everybody THEY.

Only people are named. A band of thieves has somebody leading it and a
lone thief is somebody. A nest of something has no name, and a fall of
rock is nobody at all. In Beat3 an NPC has no stat block: the other side is
a count and the Stakes Die, and anybody else is a conversation.

How somebody stands with you is on their line, in the rules' own terms:

| standing | means |
|---|---|
| OWES YOU | you saw it through for them. Social rolls with them at Advantage. |
| LOST FAITH IN YOU | you let them down. Social rolls with them at Disadvantage. |
| FOUND OUT | a twist was about them, and you turned it over. They know you know. |
| GOT AWAY | they led the other side, and you lost. |
| YOU OWE THEM | they let the band through, or shared their ground. No die changes. Refusing them is what loses their faith. |
| SQUARE | a debt was paid. Nothing is owed either way. |
| MET AT No. 1, 3 | nothing between you yet |

## The campaign

A card that ends goes in the campaign: seen through with the third
`BEAT COMPLETE`, or lost with a `MISS A BEAT` at d12. The journal says what that changed:

```
No. 1 GOES IN THE CAMPAIGN.
  CORA, THE CARAVAN MASTER, HAS LOST FAITH IN YOU.
  TOBIAS, A HIRED BLADE, GOT AWAY.
  A LOOSE END, 1: NOBODY GOT THE ROUTE BOOK BACK FROM TOBIAS, A HIRED BLADE.
```

In a save, the campaign lists the cards that have ended. The card in hand is
shown as IN PLAY and is not in the campaign until it ends, so its NPCs are not
in the cast yet. If the last card played was somewhere else, the deal says
the campaign is being carried on. `NEWCAMPAIGN` forgets it.

`examples/adventure-band-campaign.txt` is a campaign from the band's side,
to import and play on. It has three passages from
`examples/camp-herding-circle-12.txt`:
- **No. 1** crosses the town on the river, and the guildmaster, Orrin, lets
  the band through: YOU OWE THEM.
- **No. 2** is lost at a ford, and the singer's household goes another way.
- **No. 3** brings them back, and Orrin lets the band through again. That
  grows the same debt instead of opening a second one.

Then a card dealt **from the town** picks up the debt. It's a rescue for
Orrin's partner, and the card says THEY HAVE COME TO COLLECT.

**Seen through**, whoever asked owes you. So does whoever you brought home
or saw safe, and whoever it was taken from. The one leading the other side
is beaten and doesn't come back.

**Lost**, whoever asked has lost faith in you. A captive you were too late
for is gone for good: they are never dealt again. If they kept a building,
it has somebody new, and their line says so: `NEW: EDMUND WAS LOST AT
No. 1.` The leader got away. What was left undone is a loose end.

**Known people come back.** When a card picks who asks, who it was taken
from and who else is in town, somebody the campaign already knows in this
town is three times as likely as a stranger. They keep their name and
manner. The caravan master who lost faith in you at No. 1 is the one asking
at No. 4.

People and loose ends belong to a town: import a different town and you
meet its people, and the first town's are waiting when you go back.

**A band is a book of its own**, and it goes where the party goes. A
passage reads two books: the band's, for its households, and the settled
place's, for whoever speaks for it there. Each person goes back into the
book they came from. The reeve met from the road is the reeve met when you
play from that town, and the reverse is true too.

**Seen through, a passage leaves debts.** Whoever let the band through, or
the other band that shared its ground, is owed:

```
No. 1 GOES IN THE CAMPAIGN.
  KIT, THE TRAVELING SMITH, OWES YOU.
  WALDEF, THE GUILDMASTER, LET THE BAND THROUGH. YOU OWE THEM.
  A LOOSE END, 1: YOU OWE WALDEF, THE GUILDMASTER, OF THE TOWN ON THE RIVER, FOR PASSAGE.
```

The debt is a loose end in the creditor's own book, so it waits in their
town. The next card dealt there picks it up about one time in two, as any
loose end is. Whoever is owed is picked wherever that card picks somebody
from their building, and the card says so:

```
  FOLLOWS No. 1: YOU OWE WALDEF, THE GUILDMASTER, OF THE TOWN ON THE
  RIVER, FOR PASSAGE. THEY HAVE COME TO COLLECT.
```

Seen through, they are SQUARE. Lost, the debt was not paid: they have lost
faith in you, and the loose end is closed.

### The round

The campaign keeps where each band's round has got to. A passage seen
through leaves the band on the ground it reached, a season on, and the next
passage sets out from there. A lost one leaves it where it stopped, at the
crossing, in the same season: `FROM THE CAMP BY THE FORD ACROSS THE WATER`.
Before a band's first passage, the season is dealt.

### A map that begins on the camp

HEXREALM 1.15 has a CAMP tile. Press `[ CAMP ]` there, or type `START
CAMP`, and the map begins on the band's camp instead of a town, with the
country dealt round it, towns and all. Import that map here and it says
so:

```
MAP: A REALM OF 42 HEXES, BEGINNING ON THE CAMP AT ITS MIDDLE.
  A BAND'S CARDS SET OUT FROM THE CAMP; A TOWN'S FROM THE TOWN, 1 HEX
  SOUTH-WEST OF IT.
```

- **A band's cards are measured from the camp hex.** A passage leaves from
  it; a hunt's or a search's ground is 1 to 3 hexes from it; a defense or
  a rescue is measured from it. The way back of a search
  ends on it: `... N TOWN, NE CAMP.`
- **Where the round has got to still wins.** Once a passage is seen
  through, the band is on the ground it reached, and the camp tile stays
  where it was drawn, as the place the round began.
- **A town's cards set out from the nearest town**, and pass the settled
  land the way they always have. With no town on the map, a town's road
  sets out from the camp, and the journal says so.
- **Nothing is ever put in a camp**: no site, no threat, no hunting
  ground. A camp hex costs a day to cross like any other land.
- **A camp set down by hand counts.** On a town map, right-click a hex in
  HEXREALM and make it a CAMP, and the band's cards set out from there. If
  there are several, the one nearest the middle is the band's.

`examples/hexrealm-camp-37.txt` is one, begun on a camp with three towns
in the country round it.

Cards are numbered by the campaign. Dealing again without playing doesn't
use up a number.

## Loose ends

A lost card leaves one, by kind:

| lost | the loose end | picked up by |
|---|---|---|
| a recovery | NOBODY GOT THE ROUTE BOOK BACK FROM TOBIAS, A HIRED BLADE. | a recovery: the same thing, from the same building |
| an escort of goods | RAIDERS TOOK THE INGOTS ON THE ROAD TO THE CAPITAL. | a recovery of them |
| an escort of a person | DESERTERS, LED BY ADA, TOOK SABINE, THE PRISONER FOR TRIAL, ON THE ROAD TO THE TOWN 4 DAYS WEST. | a rescue of Sabine, by name |
| a defense | THE DEAD SACKED THE CHAPEL, AND CARRIED OFF WHAT WAS IN IT. | a recovery of something from the chapel |
| a rescue | KIDNAPPERS, LED BY BRAM, TOOK EDMUND, THE STOREKEEPER, AND NOBODY HAS ANSWERED FOR IT. | a defense or a clearance |
| a clearance | THE CRYPT ON MAP A IS LOST TO THE RESTLESS DEAD. | a defense, coming up out of it if that is the sheet, or a clearance of it |
| a passage | THE BAND SPLIT AT THE FORD ACROSS THE WATER. AVICE, THE SINGER, WENT NORTH WITH THEIR HOUSEHOLD. | a passage. Avice's household waits at its ground; seen through, they are back with the band. |
| a passage seen through | YOU OWE WALDEF, THE GUILDMASTER, OF THE TOWN ON THE RIVER, FOR PASSAGE. | any card in Waldef's town. Owe Waldef again before it's paid, and the same loose end grows: `..., FOR PASSAGE, AND AGAIN AT No. 3.` |
| a defense or a rescue at a camp | RAIDERS RAIDED THE CAMP AND TOOK WHAT WAS IN THE PENS. THEY WILL COME AGAIN. | another defense of the camp, and only the band picks it up |
| a hunt | A BEAR GOT AWAY, AND WILL BE HARDER TO FIND NEXT TIME. Lost to people: SIBBE, A LORD'S WARDEN, TURNED THE BAND BACK FROM THE GAME AT PASTURE, AND WILL BE IN THE WAY AGAIN. | another hunt, after the same animal or meeting the same people; only the band picks it up |
| a search for somebody lost or run away | JOAN, THE WEAVER'S SISTER, IS STILL OUT THERE, SOMEWHERE PAST FIELDS. Or: ... RAN, AND WOULD NOT COME BACK. THEY ARE OUT THERE STILL, BY CHOICE. | another search, for the same person, gone the same way; only the band picks it up. Somebody hurt and not found is lost, and leaves nothing. |
| a hunt's twist about the settled place, turned over | THE TOWN ON THE RIVER CLAIMS PASTURE FOR ITS OWN, AND HAS FOR GENERATIONS. THEY WILL COME TO THE CAMP ABOUT IT. | a defense of the camp, by the neighbors; only the band picks it up |

A rescue lost to a fall of rock leaves nothing to go after, and a hunt lost
to a hazard leaves nothing to chase: neither is anybody's to pick up again.

A **twist** that named somebody (THE CLERK PAID THEM TO TAKE IT) is a
loose end about them if you turned it over, won or lost:
`HOB, THE CLERK, PAID THEM TO TAKE IT.` Hob is found out, and the card that
picks it up has Hob in it. A twist still face down when the card was lost
was never found out.

A twist that names nobody but the town a band passed (SOMEBODY IN THE BAND
IS CARRYING SOMETHING TAKEN FROM THE TOWN ON THE RIVER) is the town's
business. Turned over, it waits in **that town's** book, not the band's:
`... THEY WANT IT BACK.` A recovery dealt from the town picks it up. The band
never does.

**Picking one up.** When the town has a loose end open, a deal picks one up
about one card in two, the newer the likelier. The card is then the kind
the loose end asks for, and says so under WHAT:

```
  FOLLOWS No. 1: NOBODY GOT THE ROUTE BOOK BACK FROM TOBIAS, A HIRED
  BLADE.
```

The same crew comes back if this kind of card has them, and so does
whoever led them, if they got away. When it has nobody like them, the card
deals its own and adds THEY ARE BEHIND THIS ONE TOO, except for a beast,
which is behind nobody.

`FOLLOW` deals a card that picks up the newest loose end that can be picked
up here: in this town, or in this band. `FOLLOW 2` picks up that one, and says why not if it can't: it is
in another town, it needs a building this town doesn't have, or it is
about a lost crypt and the sheet is a mine.

A loose end picked up and seen through is tied off. Picked up and lost, it
stays open, and lost a second time it goes cold and is closed for good. A
card that picks one up doesn't leave another behind it.

Picking up a loose end changes the card that seed would otherwise have
dealt; that's the point of it. The same seed, town, sheet, map and campaign
still deal the same card every time.

## ASK THE ORACLE

A yes-or-no question for the dice, for when neither you nor the card knows
the answer: are the guards awake, is the key still in the lock. Solo games
call this an oracle. The roll is the one Beat3 uses for everything: d6,
**>3 is yes**. `LIKELY` rolls two dice and keeps the higher, `UNLIKELY`
keeps the lower, so the odds are 75%, 50% and 25%. A 6 is "yes, and more
than you asked"; a 1 is "no, and worse". There is no second mechanic to
learn.

### How to ask

**Ask about the world, not the party.** "Are the guards awake?" is a
question for ASK THE ORACLE. "Does Fen climb the wall?" is a skill roll, because
a player is doing it. Don't ask what the card already says: if the Royal
Tomb is held, don't ask whether anybody is in it. Ask what the card left
open, such as "Are they expecting us?"

**Put the interesting answer on yes.** Ask "Is there another way in?", not
"Is the gate the only way in?". Keep it to yes or no: "How many guards?"
can't be answered, but "More than we can take?" can.

**Ask once, and keep the answer.** Asking again because you didn't like it
drains the oracle of meaning. Every answer goes in the journal, and the
journal goes in the save.

**Choosing the lean.** Given what you already know, would you bet on yes?

| key | when |
|---|---|
| `LIKELY` (75%) | the fiction points to yes. It is night and they have been drinking: are they asleep? There is a farmhouse: is there food in it? Whatever is normally true of this place. |
| `ASK` (50%) | you genuinely can't say, or the reasons point both ways. Also use it when you catch yourself deciding by what you'd like to happen. |
| `UNLIKELY` (25%) | it would be lucky, convenient or strange. Does the innkeeper know the crypt's secret way in? Is the rival crew's leader here in person? |

A rule of thumb: when a player asks hoping for yes, lean one step towards
no. When the answer would hurt them, lean one step towards yes. That stops
the oracle from simply granting wishes.

Let the card and the campaign push the lean too:

- **Standing.** An NPC who OWES YOU makes "Will she lend us her cart?"
  likely. One who has LOST FAITH IN YOU makes it unlikely. It's the same
  Advantage and Disadvantage the card gives Social rolls with them.
- **The Stakes Die.** The bigger it has got, the worse things are going.
  At d10, "Did they leave the back door unguarded?" leans unlikely.
- **AHEAD OF YOU.** A line there has settled the question already. If it
  says THEY SET A WATCH ON GATE A01, don't ask whether the gate is watched.

**Reading the ends.** A plain YES or NO is exactly that. On YES, AND MORE
THAN YOU ASKED, give something extra: they're asleep, and the key is on the
table. On NO, AND WORSE, add a complication: they're awake, and one is
already coming to look. If that's a real threat, it's a good time for an
encounter or `MISS A BEAT`.

## What keeps it consistent

This is the part an LLM spinning a tale from your files gets wrong, and the
reason the spike exists.

- **A card is a function of a seed, a town, a sheet and a map.** The same
  four deal the same card every time. The kind and seed are on the card, and
  `DEAL DEFENSE 2035` deals that card again. The kind is drawn even when you
  ask for one, so asking for the kind the town would have dealt anyway
  changes nothing.
- **Nothing is invented that the files could have said.** The keeper keeps
  a building your town has. The building attacked first is the one on that
  side of your town plan facing where they came from on your map. The road
  is hexes you mapped. The way in is an exit code on your sheet. The
  prize is a room on it, at the end of a path the sheet's own passages
  allow.
- **A line that needs a name is only dealt when the name exists.** A twist
  about the stair down is never dealt on a sheet with no stair, and nobody
  fouls a well the town doesn't have. The line is left out, the way TOWN
  leaves out a wharf inland, rather than dealt and apologized for.
- **The card is kept, not dealt again.** A saved adventure carries the card,
  the deck, the Stakes Die and every roll. Loading it doesn't need the town,
  the sheet or the map.
- **The campaign is an input, like the town.** The same seed and the same
  campaign deal the same card. With nobody in the campaign it's the card
  0.0.5 dealt: 1,200 seeds across three towns, four sheets, two maps and
  every kind, card for card. The names and the loose ends have a stream of
  their own, as the map does.

Import a new town, sheet or map while the card on the table is untouched, and
the same kind and seed are dealt again with it, so you can see what the file
changed. Once play has started on the card, it is kept, and `DEAL` makes a
new one.

## Files

`IMPORT` has one door for everything, and the file's own header says what it
is.

| file | what happens |
|---|---|
| a TOWN save | becomes the town. A passage passes it. |
| a CAMP save | becomes the band the band's row deals from. `CAMP_0.1.3.html` writes them: a `CAMP <KIND> <HOW IT IS LAID>` line, the plan (the paths out, the wind, the track or the hill), then a LOT line for each household with its door, ending with its name in brackets. `examples/camp-caravan-line-9.txt` is one. |
| an UNDERGROUND save | becomes the sheet |
| an old CRYPT, MINE or CAVE save | becomes the sheet. UNDERGROUND refuses these because their tables aren't its own. This file reads only the ground names, so it reads them. |
| a saved adventure | picked up where it was left, with its campaign. One saved before 0.1.0 has no campaign in it, so the one you have is kept. |
| an ADVENTURE table | the tables the next card deals from, whole or in part |
| a HEXREALM saved map | becomes the map. One that begins on a CAMP sets the band's cards out from it. |
| a HEXREALM terrain table | recognized: it has no hexes in it, so save a map and import that |
| an ENCOUNTERS table | recognized, and not read: load it in ENCOUNTERS, which rolls the road on its own |
| a CAMP household table | recognized: it says where each household pitches, not who keeps it, so load it in CAMP |

`SAVE` writes `adventure-<seed>.txt`. The top is the picture: the card with
its NPCs, the sources, the journal of play, then the campaign, printable.
That's every card played, every NPC with how they stand, and every loose
end. The data is under it in comment lines, like every other save in the
folder. It is one file for the whole campaign: save at the end of a
session, import it at the start of the next.

## The tables as a text file

`EXPORT` writes `adventure-table_0.7.5.cfg`: everything the deal draws from
that a table could want to change. `IMPORT`, or a dropped file, reads it
back. It is the folder's shape: one block per thing, one field per line,
text in brackets.

```
KIND
  KEY      RECOVERY
  NAME     [A RECOVERY]
  SHARE    3
  LEAN     TRADING 5
  WANTS    [WANTS IT BACK]
  BEAT     [THE ROAD]
  BEAT     [THE WAY IN]
  BEAT     [THE PRIZE]
  FOOTER   [THE WAY IN AND THE PRIZE ARE FOUGHT AT THE STAKES DIE.]
  LOST     [THEY GOT AWAY WITH IT.]
  AGAINST  [A LONE THIEF] [HAS IT, AND IS HIDING WITH IT IN {SITE}] ONE FOLK
  AGAINST  [GRAVE ROBBERS] [TOOK IT INTO {SITE} TO HIDE AMONG THE DEAD] FEW FOLK CRYPT
  TWIST    [{OTHER} PAID THEM TO TAKE IT.]
  STAKE    [THEY SET A WATCH ON {WAYIN|THE WAY IN}.]

KEEPER
  BUILDING [REEVE'S HOUSE]
  ROLE     [THE REEVE]
  THING    [THE TAX ROLL]
  PASSING  [PUT UP THE FENCE, AND TAKES THE TOLL]
  ASKS FOR OTHERS

HOUSEHOLD
  NAME     [HEARTH]
  ROLE     [THE FIRE-KEEPER]
  THING    [THE EMBER POT]
  CARRIES THE FIRE

PEOPLE
  NAME     [ADA]
  MANNER   [BLUNT]

CAMPAIGN
  PICKUP   0.5
  FAVOR   3
```

- **KIND** blocks: one for each of the eight kinds. An AGAINST line is who,
  what they do, ONE, FEW or MANY, then FOLK, BEAST or HAZARD, then PARLEY if
  they are met in a parley first, then the SEASONS they come in, then the
  kinds of place they belong to. None means anywhere, and any season. A
  LEAN names a kind of town or a kind of band. A season only means
  something in a passage, since the other kinds have none. A defense has COMING
  lines instead, with what they go for, and BELOW for the ones that come
  up out of a sheet. An escort has its CARGO, a rescue its KIN, and a
  clearance a WHY for each kind of place.
- A DEFENSE and a RESCUE also have **CAMP** lines: the same lines again, as
  a camp has them. `CAMP WANTS`, `CAMP FOOTER`, `CAMP LOST`, `CAMP TWIST`
  and `CAMP STAKE`, then for a defense `CAMP COMING` (what they go for
  names households) and for a rescue `CAMP AGAINST` and `CAMP KIN`. Either
  may end in PARLEY:

  ```
    CAMP COMING [A LORD'S RIDERS] [ARE COMING {APPROACH} TO MOVE THE BAND ON, OR TAX IT] FEW FOLK [ELDER'S TENT, TRADE WAGONS, PENS] PARLEY
  ```

  A kind with no CAMP lines keeps the camp's part it had, so a 0.3.0 table
  imports unchanged. One with some must have all of it.
- **KEEPER** blocks: a building, who keeps it, and the THINGS that can be
  taken from it. ASKS FOR OTHERS marks the reeve and the like, who ask on
  somebody else's behalf. PASSING, if there is one, is what the building is
  to a band on the road. The building names must be TOWN's.
- **HOUSEHOLD** blocks: a household of a band, who keeps it, and what they
  carry. ASKS FOR OTHERS marks whoever holds the band together, and CARRIES
  THE FIRE marks whoever carries it. HOUSEHOLD blocks, if there are any,
  replace the whole list, as KEEPER blocks do.
- **PEOPLE**: the NAMES NPCs are given and the MANNERS to play them by.
  There must be at least 8 names, because a card can need six people.
- **CAMPAIGN**: PICKUP is the chance a deal picks up a loose end, 0 to 1;
  0 means only `FOLLOW` picks them up. FAVOR is how many times likelier a
  known face is than a stranger; 1 is no favor at all.

A file may hold only some blocks, such as just a PEOPLE block of your own
names, and the rest stay as they are. KEEPER blocks, if there are any,
replace the whole keeper list. Everything is read in capitals, as the card
is printed, except a die: `add d6` comes in as `ADD d6`.

**The names a line can ask for.** A `{NAME}` is filled from the card, and
each kind has its own:

| kind | its lines can ask for |
|---|---|
| RECOVERY, CLEARANCE | `{PATRON}` `{OTHER}` `{SITE}` `{TOWN}` `{WAYIN}` `{PRIZE}` `{STAIR}` |
| RESCUE | those, and `{CAPTIVE}` |
| DEFENSE | `{PATRON}` `{OTHER}` `{SITE}` `{TOWN}` `{TARGET}` `{EDGE}` `{SECOND}` `{ROADOUT}` `{WELL}` `{STAIR}`; who is COMING only `{APPROACH}` |
| ESCORT | `{PATRON}` `{OTHER}` `{TOWN}` `{DEST}` `{IT}` `{CHARGE}` `{PERSON}` `{HERD}` `{GOODS}` |
| PASSAGE | `{PATRON}` `{OTHER}` `{CARRIER}` `{HERD}` `{FROM}` `{GROUND}` `{CROSSING}` `{SETTLED}` `{SPEAKS}` `{SITE}` `{WAYIN}` `{WAYOUT}` `{FORD}`. There is no `{TOWN}`: nothing in a passage is the town, and a line asking for it is refused. |
| DEFENSE at a camp | `{PATRON}` `{OTHER}` `{CARRIER}` `{HERD}` `{SITE}` `{TARGET}` `{EDGE}` `{SECOND}` `{ROADOUT}` `{STAIR}` `{SETTLED}`; who is COMING `{APPROACH}` `{SETTLED}` `{HERD}`. No `{TOWN}`. |
| RESCUE at a camp | `{PATRON}` `{OTHER}` `{CARRIER}` `{HERD}` `{SITE}` `{WAYIN}` `{PRIZE}` `{STAIR}` `{CAPTIVE}` `{SETTLED}`. No `{TOWN}`. |

`{WAYIN|THE WAY IN}` gives a fallback for when the card has no such name.
A line asking for one without a fallback is only dealt when the card has
it: a twist about the stair down, on a sheet with a stair. A line asking
for a name its kind never has would never be dealt at all, so a typo such
as `{PATRN}` is refused rather than silently left out:

```
THAT TABLE IS REFUSED, AND THE TABLES ARE AS THEY WERE:
  RECOVERY TWIST: [{PATRN} PAID THEM TO TAKE IT.] ASKS FOR {PATRN}, WHICH IT
  CANNOT FILL. IT CAN FILL {PATRON} {OTHER} {SITE} {TOWN} {WAYIN} {PRIZE} {STAIR}
```

**Refused whole**, leaving the tables as they were:
- a kind with the wrong number of beats, or a KEY that isn't one of the
  six;
- a passage with nobody against it, in some season, who needs no crossing,
  sheet or herd of their own, since a card could be dealt with nobody
  against it;
- a camp's defense with nobody coming who needs no village and no herd, or
  a camp's rescue with nobody who needs no village against it in some kind
  of place, for the same reason;
- CAMP lines that are only part of the camp's side of a kind;
- a kind of place, or a kind of charge, with nobody to be against you
  there;
- a name a line can't fill, or a `{` without its `}`;
- cargo sent from a building nobody keeps;
- a clearance that matters to a building nobody keeps;
- fewer than 8 names, or a name twice;
- a PICKUP outside 0 to 1, or a FAVOR under 1.

**Warned about**, and taken: a building TOWN deals that the table no longer
keeps. It still works, since WHOEVER KEEPS THE SMITHY stands in, but the
journal says so. Lines the file doesn't know are left out, and named.
`DEFAULTS` puts the shipped tables back. The kinds of place, the tiers and
the Stakes Die are built in.

A building TOWN doesn't deal (renamed in its ADMIN, say) still counts. It
is kept by WHOEVER KEEPS THE ALCHEMIST, something of value was taken from
it, and the journal says so.

## The ADMIN console

`ADMIN` opens the table under the keys. It has one tab for each kind of
adventure, one for who keeps what in a town, one for the households of a
band, and one for the people and the campaign's dials:

| tab | what you edit |
|---|---|
| RECOVERY, DEFENSE, ESCORT, RESCUE, CLEARANCE, PASSAGE, HUNT, SEARCH | the name, the share, the leans for each kind of town and each kind of band, WANTS, the three beats, the footer and LOST. Then the lists: who is AGAINST you (a defense has who is COMING), the TWISTS and the STAKES. An escort also has its CARGO and MINDAYS, a rescue its KIN, a clearance a WHY for each kind of place, and a defense FROMBELOW. A defense and a rescue then have **AT A CAMP**: their own WANTS, FOOTER and LOST, who is COMING or AGAINST YOU at a camp (with PARLEY), a rescue's KIN, and the camp's TWISTS and STAKES. A hunt's ONLY, like a passage's, reads as the SEASONS it comes in, and its BEASTS are what it can be after: FOLK and HAZARDS stand in the way. A search's ONLY also holds HURT, LOST or FLED: what became of them. |
| KEEPERS | one row per building: its name as TOWN writes it, who keeps it, the things that can be taken from it (separated by `;`), whether they ask on somebody else's behalf, and what it is to a band passing it |
| HOUSEHOLDS | one row per household of a band: its name, who keeps it, what they carry, whether they ask for everybody, and whether they carry the fire |
| PEOPLE | the names and the manners, one to a line, and the campaign's PICKUP and FAVOR |

Every list grows with its `[ + ]` key and shrinks with `[X]` on the row. A
line you empty is simply taken out when you apply. Somebody against you
with no name is refused instead: an empty row there is a mistake, not a
deletion.

Each tab's first line says which `{NAMES}` its lines can ask for. **A line
asking for one its kind never has is marked as you type**, with why under
it:

```
  2 {PATRN} PAID THEM                                              [X]
    ^ ASKS FOR {PATRN}, WHICH IT CANNOT FILL. IT CAN FILL {PATRON} {OTHER}
      {SITE} {TOWN} {WAYIN} {PRIZE} {STAIR}
```

The line at the top gives the odds in the town on the screen, worked out
from the console's shares as you type them: `IN A TRADING TOWN:
RECOVERY 31%  DEFENSE 13% ...`. Change a lean and it follows.

**Nothing takes effect until `APPLY`.** APPLY writes the console out as
the text EXPORT would write and reads it back through IMPORT. So the
console refuses exactly what a file would be refused for, in the same
words, and nothing it takes could be refused as a file. A refused APPLY
leaves the table as it was and lists everything to put right. An applied
one re-deals the card on the table, if play hasn't started on it, so you
see what changed.

- `EXPORT` writes the console as it stands, applied or not.
- `IMPORT`, or a dropped file, reads a table, applies it if it passes, and
  shows it in the console.
- `DEFAULTS` puts the shipped table in the console and waits for APPLY.
  The typed command `DEFAULTS` applies it at once.
- `CLOSE` hides the console. What you haven't applied stays in it until
  you open it again, unless you import a table or type `DEFAULTS` in the
  meantime. Either of those replaces it with the table now in use.

The selftest deals from the shipped table whatever is in the console, and
leaves the console as it found it, open or shut, with your unapplied
edits still there.

## Commands

| command | also | does |
|---|---|---|
| `SCREEN` | `THEME`, `SCREEN LIGHT`, `SCREEN DARK`, `SCREEN GREEN`, `LIGHT`, `DARK`, `GREEN` | switch the screen; `SCREEN` alone cycles |
| `START TOWN`, `START CAMP` | `FROM TOWN`, `A CAMP`, `AT CAMP` | select the starting location |
| `SCENARIO …` | `PICK …`, `S …` | deal that scenario from the starting location: `SCENARIO HUNT`, `SCENARIO ANY`, `SCENARIO RESCUE 1234` |
| `DEAL TOWN …`, `DEAL CAMP …` | | name both at once: `DEAL CAMP HUNT 29`, `DEAL TOWN` |
| `DEAL` | `D`, `NEW` | deal an adventure; the town decides the kind. `DEAL 2024` deals that seed again. |
| `DEAL RECOVERY` | `RECOVERY` | deal a recovery; `DEAL RECOVERY 2024` deals that one again |
| `DEAL DEFENSE` | `DEFENSE`, `DEFENCE` | deal a defense; `DEAL DEFENSE 2035` deals that one again |
| `DEAL ESCORT` | `ESCORT` | deal an escort; `DEAL ESCORT 2024` deals that one again |
| `DEAL RESCUE` | `RESCUE` | deal a rescue |
| `DEAL CLEARANCE` | `CLEARANCE` | deal a clearance |
| `DEAL PASSAGE` | `PASSAGE` | deal a passage, from the band; `DEAL PASSAGE 3107` deals that one again |
| `DEAL HUNT` | `HUNT` | deal a hunt, from the band; `DEAL HUNT 29` deals that one again |
| `DEAL BAND` | `BAND` | the band's kind decides which kind: a passage, a defense, a rescue, a hunt or a search |
| `DEAL BAND DEFENSE` | `BAND DEFENSE`, `BAND DEFENCE` | a defense of the camp; `DEAL BAND DEFENSE 4031` deals that one again |
| `DEAL BAND RESCUE` | `BAND RESCUE` | a rescue of one of the band |
| `DEAL SEARCH` | `SEARCH` | deal a search, from the band; `DEAL SEARCH 16` deals that one again |
| `DEAL BAND SEARCH` | `BAND SEARCH` | a search for one of the band |
| `DEAL BAND HUNT` | `BAND HUNT` | a hunt, dealt from the band's own row; `DEAL BAND HUNT 29` deals that one again |
| `BEAT COMPLETE` | `BEAT`, `COMPLETE`, `B`, `DONE`, `NEXT` | the beat in hand is seen through |
| `MISS A BEAT` | `MISS`, `M`, `FAIL`, `WRONG` | the beat went wrong: roll the Stakes Die, and it climbs |
| `REVEAL` | `TWIST`, `TURN` | turn the twist over early |
| `FOLLOW` | `F`, `PICK UP` | deal a card that picks up the newest loose end; `FOLLOW 2` picks up that one |
| `CAST` | `NPCS`, `PEOPLE`, `WHO` | every NPC in the campaign, and how they stand with you |
| `THREADS` | `LOOSE ENDS`, `LOOSE`, `ENDS` | the loose ends open. `THREADS ALL` shows the tied-off ones too. |
| `CAMPAIGN` | `PLAYED`, `HISTORY` | every card played, and how it went |
| `NEWCAMPAIGN` | `NEW CAMPAIGN` | forget the campaign and start again. Save first. |
| `ASK` | `ASK THE ORACLE`, `IS IT SO`, `ASK LIKELY`, `ASK UNLIKELY`, `LIKELY`, `UNLIKELY` | ASK THE ORACLE a yes or no from the dice |
| `KINDS` | `KIND`, `TYPES` | the kinds, their beats, and how likely this town is to send you on each |
| `IMPORT` | `LOAD`, `OPEN`, `TOWN`, `CAMP`, `SHEET`, `MAP` | read a town, a camp, a sheet, a map, a saved adventure or a table |
| `ADMIN` | `CONFIG`, `SETUP`, `TABLE`, `CONSOLE` | open or close the table console |
| `EXPORT` | `SAVECFG` | write the tables to a file you can edit and import |
| `DEFAULTS` | `SHIPPED` | put the shipped tables back |
| `SOURCES` | `FROM`, `WHERE` | what the next deal will read, and what the card was dealt from |
| `UNLOAD` | `FORGET`, `RESET` | forget the town, the camp, the sheet and the map. The campaign is kept. |
| `SAVE` | `CARVE`, `RECORD` | write the adventure and the campaign to a text file |
| `CLEAR` | `CLS` | wipe the journal |
| `HELP` | `?`, `H` | the command list |

`SELFTEST` runs the file's own checks: 124 of them, all passing as shipped.
They deal against a small town, a small crossroads town, a small sheet and
small maps written into the file, and from the shipped tables. So they
never touch what you have loaded, imported or played, and the last check
confirms exactly that. What they cover:

- **The deal.** The same inputs give the same card, and different seeds
  give different cards. Everyone on the card keeps a building the town has,
  and no line is dealt with a name it can't fill. Every card fits its
  width, wide and narrow. The town's kind leans which kind of adventure it
  sends, to within a few points of the table.
- **The sheet and the map.**
  - The path walks the sheet's own ways.
  - The road is the shortest walk and never crosses water.
  - A site stands in country that suits it.
  - Loading a map changes where things are and nothing else.
  - Threats arrive on the side of town facing where they come from, and a
    lake town is come at across the lake only from the lake's side.
- **Each kind:**
  - a defense is about buildings the town has, and the first building hit
    stands on the side they come from;
  - an escort carries something the town would send, goes three days or
    more to another town, and is waylaid in the worst country on the way;
  - a rescue is for somebody of this town and brings them out by a way the
    sheet has;
  - a clearance is asked for by whoever the place matters to.
- **Play.** The Stakes Die climbs by the Danger Die's rule, and a miss at
  d12 is lost. The stakes deck never deals a line twice. The twist turns as
  the third beat begins. ASK THE ORACLE leans 75 / 50 / 25.
- **The campaign:**
  - with nobody in it, a seed deals what it dealt without one;
  - every card lists its NPCs with no name used twice;
  - standings are set when a card ends, and known faces come back more
    often;
  - each kind's loss leaves the loose end it should, and following it
    picks up the right thing, person or place;
  - a captive lost is gone for good, and their building gets a new keeper;
  - a turned twist becomes a loose end about the person it names, and one
    about the town a band passed waits in that town, for a recovery;
  - a second debt to somebody already owed grows the same loose end;
  - a loose end is picked up about half the time, and only where it can be.
- **Files:**
  - saves, including ones from 0.0.1 and from before the campaign, come
    back exactly and play on the same;
  - the tables survive EXPORT and IMPORT;
  - every shipped line asks only for names its kind can fill;
  - a broken or self-contradicting table is refused whole, and the
    campaign's dials come from the table;
  - an encounter table is sent to ENCOUNTERS, and nothing is loaded from
    it.
- **A passage:**
  - a town never deals one, and a band deals nothing else;
  - its people are the band's, and the settled place's are their own
    town's;
  - the round goes from ground to ground, past the town, with a way round
    it costed;
  - a pass shuts in winter, and every day of the road is a step;
  - a sheet is a way through with two gates, and a shelter with one;
  - a line tied to a crossing comes only with it, and a hazard keeps to its
    season;
  - it never leaves a hole, fits its width, says a parley, and pays a keep;
  - a map moves the band's road, not who is in it;
  - a debt is collected only in its own town, and squared or refused; a
    split is picked up only by a passage; the round moves the band on;
  - it saves and comes back exactly, round and all; a camp save is read,
    and CAMP's own household table is named rather than read as this one;
  - a 0.2.0 table still imports.
- **A defense and a rescue at a camp:**
  - a town never deals a passage or a hunt, and a band deals only its own
    four; the town's defense is never the band's;
  - a camp's plan is read: its paths, its wind, its track or hill, and its
    doors;
  - a camp's defense is of its own households, pays a keep, says a parley
    when there is one, and says nothing of a town;
  - the household hit first stands out on the side they come from, on a
    path in or at an end of the track, and the night says which end;
  - with a map, they come from a hex measured from where the band is, and
    by the path facing it;
  - a camp's rescue is of one of its own, brought back to the band, with
    the band's clock on it;
  - a line needing a village or a herd is dealt only where there is one,
    and the village is named;
  - a lost defense or rescue leaves a loose end only the band picks up, and
    they come again;
  - people met in a parley go away square when the camp is held;
  - a band's defense saves as the band's, and loads as it;
  - the camp's lines read back from the table file, a 0.3.0 table keeps
    them, and part of them is refused;
  - the band's keys are a row of their own, and deal what they say;
  - the console edits a defense and a rescue at a camp.
- **A hunt:**
  - it is of the band, for one or more animals or a claim on the same
    ground, and pays a keep, never coin;
  - it is never after wolves, which come to the camp as a defense
    instead, and neighbors need a settled place;
  - a lost hunt leaves a loose end only a hunt picks up, unless it was a
    hazard;
  - with a map, the ground is a hex measured from where the band is;
  - a hunt saves as the band's, and loads as it;
  - with a map, the ground is no more than 3 hexes from the camp;
  - it is always after an animal and says which when something else is in
    the way, its stalk reads as one animal or many, the season is on the
    card, an early snow keeps to its own, and no twist or stake speaks of
    IT;
  - lost to people, they turned the band back and are met again on the
    next hunt, and people who won a parley did not get away;
  - loading a map moves the ground and the road, not the animal, the
    people, the twist or the stakes;
  - a twist about the settled place brings the neighbors to the camp, and
    leaves the town nothing to recover;
  - its own lines read back from the table file, held to its own names;
  - the console edits a hunt.
- **A search:**
  - it is for one of the band, hurt, lost or run away, and every beat of
    its card fits which: who is against it, the finding, and the burden
    on the way back; the missing are MISSING, not HELD;
  - the way back walks the road from where they are to the camp, carries
    its burden in days, and says how long the band waits;
  - found, they are back; the hurt, not found, are lost; the lost and the
    runaway are still out there, and only a search goes again, for the
    same person gone the same way, from any seed;
  - it saves as the band's and loads knowing what became of them;
  - loading a map moves its ground and road, not who or what became of
    them;
  - its lines read back from the table file, and an ONLY that is not
    HURT, LOST or FLED, or nobody for the lost in summer, is refused;
  - the console edits it, and its ONLY reads as what became of them and
    the season.
- **ADMIN:**
  - every tab draws, and applying the table unchanged changes nothing;
  - an edit applied is what the next card deals from, in every tab;
  - a line with a name its kind can't fill is marked as you type and
    refused by APPLY in IMPORT's own words;
  - rows add and delete; an empty line goes and an empty opponent is
    refused;
  - DEFAULTS waits for APPLY, and closing keeps what you haven't applied;
  - the odds follow the console's shares;
  - ADMIN is a key, a command and in the help. The console is driven the
    way a person would drive it, by typing into its fields and pressing its
    keys.

Every version has also been checked by breaking the code on purpose and
confirming a check turns red. For 0.3.0 that's 20 breaks to the passage,
the debts, the round, the sheet's readings and the table. Each one was
caught. Three at first were not, and each found a test too weak to see it:
a sheet with only two gates, a map with no ground far enough on the band's
own side, and a split tested on one seed. The tests were strengthened, not
the code.

For 0.4.0 that's 17 breaks to the camp's defense and rescue, its plan,
its loose ends, its keys, its table lines and its console. Each one was
caught. One at first was not: with a map, the path a circle is hit from
ignored the bearing and the tests didn't notice. A check now holds the path
to the one facing where they come from.

For 0.4.1, the seven breaks to the twist's loose end and the growing debt
were each caught.

For 0.5.0, three breaks to the hunt were each caught: the fallback ground
name (without a map) doubling its own article, the hazard guard on a lost
hunt's loose end, and HUNT taken out of the band's own list of kinds — the
last of those turned seven different checks red at once, from the shipped
table's own names down to the console.

For 0.5.1, ten breaks to the hunt were each caught: the animal left
unnamed when something else is in the way, the stalk's IT for a herd, the
season left off the card, an old line that speaks of IT, people who "got
away" in the loose end and again in the parley, the settled twist sent to
the town again, the fallback ground drawn only without a map, the ground
drawn from the far edge of the map, and a hunt's reach raised past 3
hexes. The last needed its check strengthened first: it had held the
ground to the same number it was checking, so raising one raised both.

For 0.5.2, putting wolves back on the hunt's list was caught. For 0.5.3,
putting back the old message about an encounter table was caught.

For 0.5.4, four breaks to the lake town were each caught: always the lake
again, the lake's bearing turned north for south, the overland side
trying the shore, and the lake's side narrowed to an eighth turn. The
second at first was not: the test town's lake lies almost due west, so
north and south mixed up made no difference there. The check now turns
the same town so its lake lies north.

For 0.6.0, thirteen breaks to the search and the way back were each
caught: the carried walking at a walker's pace, the band's clock
forgetting the burden, the way back walking the road out, a runaway who
owes you, the hurt leaving a search open, the lost given up for dead, a
second search forgetting how they went, a line for the hurt dealt to the
lost, a mistyped ONLY taken, the missing shown as HELD, a town dealing
searches, the map moving who is missing, and the save forgetting what
became of them. One at first was not: a second search checked how they
went on one seed, and a re-dealt LOST matched it by chance. The check now
follows the loose end from twenty seeds.

For 0.6.1, nine breaks to the camp on the map were each caught: the
camp ignored by the cards measured from it, the camp ignored by a
passage, a site, a threat or a hunting ground put in a camp, a town's
note shown on a camp map, a passage talking of a town's road, the
furthest camp taken for the band's, and CAMP not read as a place at
all. One at first was not: the test put a mine in a country with hills,
so the camp was never in the running. The check now uses a country
nothing suits.

**0.6.1 deals exactly the cards 0.6.0 did** on every map without a camp:
every band kind, all five, against three camps with a map and without,
and the town, lake-town and hunt checks from 0.6.0, byte for byte.

**0.5.0 to 0.6.0 deal exactly the cards 0.4.1 did**, but for a hunt, a search and a lake town with a map:
600 passages and camp defenses and rescues against three camps and none,
with a map and without, card and people and all, and a 40-card campaign
of them played out the same; and 1,800 town cards, every kind and by the
town. 0.5.0's own parity check never really ran: its script couldn't see
the file's insides, so both versions failed it the same way and that was
read as a match. It was redone properly for 0.5.1, and every later
version passes it too. A lake town (examples/town-timber-lake-14.txt)
without a map deals the same 1,200 cards in 0.5.4 as in 0.5.3; with a
map, the only cards that change are defenses that now come overland.
In 0.6.0 every hunt and every lake-town card is dealt as 0.5.4 dealt it.
Only BY THE BAND changes: a band's own kind now leans to a search too.

**0.4.1 deals exactly the cards 0.4.0 did**: the same 2,400 cards and the
80-card campaign. Only two fields the campaign reads are new.

**0.4.0 deals exactly the cards 0.3.0 did** from every town, and every
passage: 1,200 town cards and 1,200 passages across three towns, four
sheets, two maps, the four example camps and no camp at all, card and
people and all, and an 80-card campaign of wins and losses played card for
card the same.

**0.3.0 deals exactly the cards 0.2.0 did** from every town: 1,200 seeds
across three towns, four sheets, two maps and every kind, card text
included, and an 80-card campaign of wins and losses played card for card
the same.

One old fault was found and put right on the way. A saved field name of
ten letters, CHARGETYPE, was written with no space after it, so an escort's
save wrote `CHARGETYPG` and could not read it back. Field names now always
keep their space.

## Not in 0.6.1

- **The kinds of place, the tiers and the setbacks on the way in are
  built in**, as TOWN's kinds of town are. The console edits everything the
  deal draws its words from, not the machinery that places them.
- **Only a search plays its way back.** A recovery, a rescue and a hunt
  still bring it home in a sentence, and an escort still only goes one
  way. The design doc sets out how each takes on the way back.
- **The band's clock is the GM's to keep.** The way back says how long
  the band waits; the tool doesn't count the days that pass.
- **Only the camp is placed by hand.** Grounds and crossings are still
  the deal's: HEXREALM has no way to mark the summer ground or the ford,
  and a CAMP tile is not a ground the round comes back to.
- **A search never goes underground,** nor does a hunt. Neither has a sheet, the way a passage's
  crossing sometimes has one; the ground is always open country, on the
  map or off it.
- **A band doesn't go out after what was taken.** A lost defense of the
  camp leaves them coming again, not a recovery; a band has no RECOVERY,
  ESCORT or CLEARANCE. That's what a town is for.
- **Striking camp is the GM's to play.** The warning offers it, and the
  card doesn't change: the assault comes on the road, at the same die.
- **A promise made in a parley is the GM's to remember.** The tool records
  a debt when a crossing is seen through, not each concession.
- **A town's people still stay in their town** unless a band passes it. An
  escort's destination is a name, not a town you can import and find its
  people in.
- **Nothing ages.** Somebody who owes you owes you until the next card
  changes it. Loose ends don't go cold with time, only with losing them.
- **The escort only goes one way.** Nobody comes back with anything, and
  the town at the other end is a name and a hex, not a TOWN save of its own.
- **The sheet doesn't say where it is.** An UNDERGROUND save has no hex, so
  the card places it. Deal the same card again and it's in the same place,
  but a different card may put the same crypt somewhere else.
- **Who is against you is this file's own list, by design.** ENCOUNTERS
  is a random-encounter tool of its own, not tied to an adventure, and
  reading its table would let its vocabulary through.

## See also

`TOWN_0.1.3.html` and `UNDERGROUND_0.2.3.html` make the files this reads,
and `CAMP_0.1.3.html` makes the camp.
`HEXREALM_1.15.3.html` makes the map, and `ENCOUNTERS_0.13.3.html` rolls the
road. `BEAT3_RULES.md` has the Danger Die this borrows, and the Advantage
and Disadvantage the NPCs' standings use, and the parley a passage, a
hunt and a search meet their FOLK with. Older versions are in `_old/`.
