# Event Levels: Specials Built From the Game We Already Have

Event levels are limited-time "specials" that sit beside the normal retreat. Each one keeps almost
everything a player already knows (the knight, the flick roll, Shield Bash, the three weapons, Valor
Boons, refugees, the horde, the Book of Fates) and bends one or two rules so the run feels new.

The rule of thumb: **reuse 80%, add 20%.** If an idea needs a brand new engine, it waits.

---

## Why specials are worth it

- **They give a reason to come back.** "Market Siege is on this weekend" is a reason to open the game
  that the main run can't give twice.
- **They teach the main game.** Every special leans hard on one skill (crowd control, reading danger,
  herding refugees). Players come back to the retreat better at it.
- **They are cheap content.** Same models, same sounds, same boons, new rules. That's the cheapest
  "new level" a single-file game can buy.
- **They grow the story.** Each special can write its own pages in the Book of Fates, so the fall of
  Caer Velyn gets bigger without a new ending screen.

---

## 1. Market Siege

> **Status: first version is in the game.** Tap **🔥 Event · Market Siege** on the title screen.
> Five waves, eight stalls that burn and fall in, townsfolk to save, a kill streak, and two new
> Fates (*The Market Holds* for winning, *Ash in the Market* for falling). The knobs to tune it are
> `SIEGE_WAVES` and the `SIEGE_` numbers near the top of the game's script.
>
> The two stall rows stand further apart than they first did (far row 6.5 from the middle of the
> street, near row 5.4; both were 5), so there's more open street to fight in. The far row moves out
> more because a tall phone's screen has more room on that side.

> *The Market Quarter is burning, the gates behind it are shut, and the stalls are full of people who
> didn't run in time. You are not retreating tonight. You are holding.*

### What it is
A **stand-and-hold** level in the Market Quarter. The street stops scrolling. Waves of the horde pour
in from the north in growing numbers while the market burns around you. Refugees break out of burning
shops and stalls, and you have to get them to the south edge before the fire or the horde gets them.

### How a run plays
1. **Calm before:** a few seconds to look at the square. Stalls and shops line both sides.
2. **Waves:** each wave is bigger than the last. Between waves there's a short breather, and a Valor
   Boon if you leveled.
3. **Fires spread:** every wave, a few more stalls catch. A burning stall drops fire on the ground
   around it and, after a while, collapses.
4. **Refugees break out:** when a shop catches, its people run out in a panic. Herd them south with the
   same "walk beside / behind / ahead" rules as the main game.
5. **The end:** survive the last wave (the Horde Tide) and the gate opens behind you. Or fall, and the
   Book of Fates writes how.

### What's fun about it
- **Aggro farming.** The horde chases the closest target. So you can drag a huge tail of gorblings in a
  loop, then flick-roll through them and turn around with the greatsword. Doing that with 40 enemies
  on screen is the power fantasy the main run never quite lets you have.
- **Use the fire.** Lead a crowd through a burning stall, or bash a troll into a collapsing shopfront.
  The danger is also your weapon.
- **The constant choice.** Do you go save the family from the cloth stall that just caught, or keep
  farming the pack you've built up? Leave the pack and it spreads out. Leave the family and they burn.
- **Massive numbers feel great.** Kill counts in the hundreds, a combo counter, big cleave sounds.

### Reused from the game today
| Piece | How it's reused |
|---|---|
| Market Quarter district | The map, fog, colors and stall props, with scrolling turned off |
| Hold rings (door, chapel, orphanage) | The "stop the retreat while you stand here" rule, now for the whole level |
| Refugees and herding | Exactly as now: green cloaks, nudge, hurry, halt |
| Fire pits from catapult fire-pots | Ground fire under a burning stall |
| Building collapse (the Miner's Charge) | A stall or shop falling in when it has burned long enough |
| Gorblings, archers, sappers, trolls | The waves |
| Valor XP and Boons | Unchanged; there are just a lot more kills to earn them with |
| Book of Fates | New Fates for this level (see below) |

### What's new
- **Wave director:** a simple list that says "wave 3: 25 gorblings, 3 archers, 1 sapper". Easy to tune
  by hand.
- **Swarmlings:** a cheaper, weaker gorbling (one hit kills, simpler model, smaller shadow) so the screen
  can hold 50+ without the phone choking. They make the "massive numbers" possible.
- **Burning stalls:** each stall has a fire timer. Fire spreads to its neighbor after a while.
  When it collapses, it blocks part of the square (the map changes as you play).
- **Kill streak counter:** a number that climbs while you keep killing and drops if you stop.
  Pure feel-good.
- **Wave Boon:** surviving a wave without losing a refugee gives a bonus boon choice.

### New Fates for the Book
- *The Market Holds* (built): held all five waves.
- *Ash in the Market* (built): fell during the siege.
- *Trampled at the Fish Stalls*: fell to a swarm of 30 or more at once.
- *The Last Customer*: died inside a collapsing shop.
- *Market Day*: saved every refugee in the siege (a good Fate, for bragging).

### Cheapest first version
1. Market Quarter with scrolling off.
2. Five hand-made waves of gorblings and archers that get bigger.
3. Three stalls on a fixed timer that catch fire, drop fire on the ground, and release 3 refugees each.
4. Win screen after wave five.

Everything in that list already exists in the code except the wave list and the timer on the stalls.
Swarmlings and fire spreading come in version two, once it feels right.

---

## 2. Foundry Siege

> **Status: first version is in the game.** It takes turns with the Market Siege as the title
> screen's featured event (see *Taking turns* below). Five waves, a crucible of molten iron you pour
> across the street, forge hands to save, and two new Fates (*The Foundry Holds* for winning, *Cast
> in Iron* for falling). The knobs are `FOUNDRY_WAVES` and the `FOUNDRY_` numbers near the top of the
> game's script.

> *The founders of Caer Velyn cast its bells, its gates and its swords. Tonight the crucible is full
> and the horde is in the alley. Pour it.*

### What it is
A **stand-and-hold** level in Foundry Alley (its colours and light). A stone channel runs across the
street, with the foundry's crucible hanging over its far end. The crucible fills with molten iron over
about 12 seconds. When it's full, stand in the lever ring for a moment and it tips: iron runs the length
of the channel, burning everything in it, and the channel stays molten for a few seconds after.

### The twist
The Market Siege's fire spreads on its own and you make use of it. In the Foundry Siege **you choose
when the fire falls.** The whole level is a timing puzzle:
- **Lure, then pour.** The horde comes from the north and has to cross the channel to reach you. Wait
  until the pack is in it.
- **Keep the forge hands out.** Twice a wave the workshop north of the channel bursts open and forge
  hands run south, across the channel. Pour while they're in it and they burn. Once the channel is
  molten they wait at its edge until it cools.
- **Don't stand in it yourself.** The pour hurts the knight too.

### Reused from the game today
| Piece | How it's reused |
|---|---|
| Market Siege | Waves, wave director, breathers, kill streak, wave boon, banner, records |
| Foundry Alley district | Colours, fog and grading |
| Dragon's line of fire | The pour: a line that sweeps along and burns what it reaches |
| Burning stalls | The molten channel: hurts whatever stands in it every half second |
| Hold rings | The lever ring |
| Event facades (the Barred Door) | The forge hands' workshop |
| Refugees and herding | The forge hands, unchanged |

### What's new
- The channel, crucible and lever (built from boxes and cylinders, no new assets).
- Refugees halt at the edge of a molten channel instead of walking into it.
- *The Foundry Holds* and *Cast in Iron* in the Book of Fates. *Cast in Iron* has its own story if the
  knight dies in their own pour.

### Taking turns
`SIEGE_KINDS` lists the event levels and `SIEGE_ROTATION` their order (Market Siege, Foundry Siege,
Roof Run). The title screen's big event button shows today's event, which changes at local midnight;
small links under it play the other two now, tomorrow's first. Each event keeps its own best record. Add a new event by giving it an entry in `SIEGE_KINDS`, a
build and update method like the foundry's, and a place in `SIEGE_ROTATION`.

---

## 3. Roof Run

> **Status: first version is in the game.** The third event in the rotation, and the only one with no
> win: like the main retreat, it's how long you last. Two new Fates (*The Roof Gave Way* if a roof comes
> down under you, *The Last Arrow* if the horde gets you). The knobs are the `ROOF_` numbers near the
> top of the game's script.

> *An elf of the Greywood came to Caer Velyn to sell arrows, and stayed to use them.*

### What it is
You're an elf archer on the rooftops of the Temple Steps. Six houses stand in a ring, and the road the
refugees run down passes through the gaps and across the middle. **Tap a roof to leap to it** (or press
1 to 6 on a keyboard). The bow fires on its own, about twice as fast as the knight's.

- **Cover the refugees.** Small groups of townsfolk run in from the north, through the ring and out to
  the south. Foes in the street chase any refugee close by (leerlaffers from much farther off). Refugees
  run a little faster and take a few more blows than in the main game.
- **Arrows hit hardest up close.** Full power (1.6x) within 3.5 m, falling to 0.35x at the edge of the
  archer's 10 m reach. Leaping to the roof nearest the refugees is how to keep them covered.
- **The horde climbs.** Foes with nobody to chase make for your roof and climb its walls (a gorbling
  takes about 3 seconds, a leerlaffer 2, a troll 4). Shoot them off the wall, Bash them off the roof, or
  leap away: anyone left on a roof you've left jumps down and comes after you.
- **The stones come.** A catapult marks a roof, and about 3 seconds later the stone lands. A roof that's
  hit is gone for good, along with everything on it or climbing it. About a third of the stones miss and
  land in the street. The stones come faster as the run goes on.
- **No way out.** Fewer roofs means fewer places to leap. When the roof under you is hit, or the horde
  pulls you down, the run is over. The record is time lasted, with refugees saved and foes felled
  beside it. In testing, runs last about one and a half to two and a half minutes and save about half
  the refugees.

### Archer boons
The Roof Run offers its own boons: ten for the archer only (*Quick Draw*, *Broadhead Arrows*, *Hawk's
Sight*, *Wind Step*, *Greywood Leathers*, *Split Shot*, *Greywood Ivy*, *Rooftop Kick*, *Warden's Arrow*,
*Feather Fall*), plus eight of the knight's that still make sense up there (*Keen Edge*, *Reaver's
Hunger*, *Field Dressing*, *Shepherd of Caer Velyn*, *Oath of the Titan-Bane*, *Warden's Ward*, *Rally
Cry*, *Fletcher's Quiver*). They're `ARCHER_ONLY` and `ARCHER_SHARED` in the script.

### Reused from the game today
| Piece | How it's reused |
|---|---|
| The knight's rig | Re-painted as the elf: green leathers and hood, pointed ears |
| The bow | Quicker, stronger up close, with arrows that drop from the roof to their mark |
| Refugees and herding | Groups running down the road through the ring |
| Catapult stones | Same reticle and boulder, aimed at roofs |
| Temple Steps district | Colours, fog and grading |
| Horde, boons, kill streak, Book of Fates | Unchanged |

### What's new
- Six houses in a ring with walkable roofs, tap-to-leap, and a held camera so every roof stays on screen.
- Climbing: foes walk round the houses to the foot of your roof, climb, and fight you on top.
- Archer boons, and a best record by time lasted, then foes felled.

---

## 4. The War Below

> *The horde didn't only come over the walls. It came up from under them. Gorbling sappers dug through
> the old catacombs beneath Caer Velyn, and in the deepest one they built a shrine on top of something
> that should have stayed asleep.*

### The story hook
A previous rearguard (or you, in a past run) went down into the tunnels to destroy the gorbling shrine
before the horde could use it. They succeeded, and died doing it. Breaking the shrine cracked the seal on
an **ancient necromancer's crypt** beneath it, and the dead of Caer Velyn's long history began to rise.

So now there are three sides underground:
- **You**, trying to get out (or finish the job).
- **The horde**, still pouring through its tunnels.
- **The risen dead**, who hate everything that's alive and don't care whose side it's on.

**Tie-in:** destroying the shrine is a new **Fate** in the main game's Book of Fates
(*"The Shrine Breaker"*). Writing that Fate is what unlocks The War Below. It tells players a story
across two modes: your death in one causes the next.

### How a run plays
- The same top-down retreat, but through **narrow tunnels and crypt halls** instead of a wide street.
  Darker, lit by your torch and wall braziers.
- The horde comes from behind like usual. The dead **rise out of the floor and walls ahead and to the
  sides**, often right in the middle of a gorbling pack.
- The dead attack whoever is closest. Gorblings fight back. **Lure a gorbling pack into a crypt hall and
  let the dead chew on them.** Then clean up the winners.
- Refugees become **lost townsfolk** hiding in side chambers (cellars, wine vaults). Same herding.
- The run ends at the **Necromancer's Crypt**: a boss room where the dead keep rising until you smash
  the bone altars (a twist on the Miner's Charge: hold the ring while it cracks).

### What's fun about it
- **Three-way fights are a toy box.** You stop being the only target, so positioning matters more than
  damage. The best players will barely swing, they'll just steer the two armies into each other.
- **Tension from the dark.** Tunnels mean you can't see what's around the corner. The dead rising
  from the floor under your feet is a real jump.
- **The roll matters more.** Narrow halls and enemies on all sides make the single-flick roll the star.
- **It changes the main game's story.** Players learn the horde is not the worst thing in the city.

### Reused from the game today
| Piece | How it's reused |
|---|---|
| Scrolling retreat | Same, the "street" is just a tunnel |
| Fog, color grading, torch lighting | Dark tunnel palette, more torches, less sky |
| Gorblings, sappers, trolls | The horde, unchanged |
| Collapsing belltowers and falling masonry | Cave-ins and falling ceiling stones |
| Hold rings | Smashing the bone altars in the final crypt |
| Refugees | Lost townsfolk in side chambers |
| Book of Fates | New Fates, plus the Shrine Breaker unlock |

### What's new
- **The dead:** skeleton versions of existing models (a gorbling skeleton, a knight skeleton, a troll
  skeleton). Same bones underneath, new colors and a rattle sound. They rise slowly from a glow on the
  ground, so you have a moment to react.
- **"Hates everyone" targeting:** right now monsters only look for you and refugees. The dead look for
  whatever living thing is closest, and gorblings fight back. This is the one real code change, and it's
  what makes the whole level.
- **Tunnel layout:** narrower walls and side chambers in place of the street and shopfronts.
- **Necromancer's Crypt finale:** bone altars to break while the dead keep coming.

### New Fates for the Book
- *The Shrine Breaker*: (main game) die destroying the gorbling shrine. Unlocks The War Below.
- *Among Old Bones*: dragged down by the risen dead.
- *Let Them Fight*: the dead kill 50 gorblings in one run (a good Fate, for the clever).

### Cheapest first version
1. Reuse the main run with a dark tunnel color palette and narrower walls.
2. One new enemy: the skeleton gorbling (a recolor), rising from glowing spots in the floor.
3. The "attack whoever is closest" rule for skeletons only, and gorblings fight back.
4. A plain end after a set time. Leave the crypt boss for version two.

The three-way fight is the whole idea, so that's the one thing that has to be in the first version.

---

## More specials for later (just seeds)

- **Raid on the Granary:** steal supplies from a horde camp instead of saving people. Same escort rules,
  but you're herding carts.
- **The Long Night:** the main retreat in near-total darkness. Only your torch and the fires light the
  way.
- **Dragon's Hour:** the dragon makes passes all run long. Roll-dodging fire is the whole game.

## Suggested order to build

1. **Market Siege, first version.** Smallest change (scrolling off, waves, burning stalls) and the
   biggest feel payoff. *(Built.)*
2. **Foundry Siege, first version.** A second stand-and-hold built on the Market Siege. *(Built.)*
3. **Roof Run, first version.** Endless rooftop archery built on the same event framework. *(Built.)*
4. **The War Below, first version.** The "hates everyone" rule is the one tricky piece, so prove it with
   one skeleton type first.
5. Swarmlings, fire spreading, and the crypt boss once the first versions feel right in playtests.
