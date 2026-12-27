
# Fall of Caer Velyn

A single-file, one-handed 3D isometric rearguard action game built with Three.js and Web Audio.

> *"There is no victory—only the retreat."*

### About the Game
The northern walls of Caer Velyn have shattered, and an endless horde of goblins, trolls, siege giants, flaming catapults, and dragons is pouring through the burning capital. Playing as the last rearguard knight, you must fall back through five districts toward the South Gate while escorting fleeing townsfolk to safety.

### Features
* **One-Handed Portrait Controls:** Drag anywhere on screen for a floating virtual thumbstick (or use `WASD`/Arrow keys) with a one-flick dodge roll, automatic greatsword cleaves and a thumb-accessible **Shield Bash** (`Space`) to stun foes and knock back rolling boulders.
* **Escort & Roguelite Progression:** Guide green-cloaked refugees across the southern threshold to heal and earn Valor XP, unlocking stackable and unique **Valor Boons** across Common, Rare, and Epic tiers.
* **Forks in the Road:** Before each new district the street splits round a building. Walk down one side to choose: a mercy road (ledge or bridge: more refugees, less room) or a blood road (lane or burning street: more foes, more Valor). Sides and road names are rolled fresh every run, and the chronicle names the roads you took. Tune them in `ROADS`.
* **Dynamic City Hazards:** Dodge incoming catapult fire, collapsing belltowers, falling masonry, and sweeping dragon breath across five escalating districts (*Market Quarter*, *Temple Steps*, *Foundry Alley*, *Grand Causeway*, and *The South Gate*).
* **4 Narrative Endings:** How and where you finally fall writes one of four distinct chronicles in ash (*The Giant's Bane*, *Inside the South Gate*, *Buried Beneath the Belltower*, or *Fallen on the Cobblestones*).
* **Event: Market Siege:** A stand-and-hold special from the title screen. The street stops, the market burns, and the horde comes in five growing waves while you pull townsfolk from the fires (see `docs/events.md`).
* **Event: Foundry Siege:** The second stand-and-hold special. A channel runs across Foundry Alley; when the crucible is full, pull the lever to pour molten iron down it. Lure the horde in, keep the forge hands out, then pour. The events take turns as the title screen's featured event (see below).
* **Event: Roof Run:** Play an elf archer on a ring of rooftops, covering refugees as they run through. Arrows hit hardest up close, so you leap from roof to roof to stay near them, while the horde climbs the walls and catapult stones bring roofs down for good. Archer-only boons. No win: last as long as you can.
* **Daily event:** The three events take turns as the title screen's featured event, one a day, and the other two are always a tap away.
* **Zero External Assets:** Procedural textures, normal maps, post-processing bloom/color grading, and synthesized Web Audio sound effects all packed into a single `index.html` file.
