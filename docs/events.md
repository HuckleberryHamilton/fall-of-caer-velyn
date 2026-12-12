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

## 2. The War Below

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
   biggest feel payoff.
2. **The War Below, first version.** The "hates everyone" rule is the one tricky piece, so prove it with
   one skeleton type first.
3. Swarmlings, fire spreading, and the crypt boss once the first versions feel right in playtests.
