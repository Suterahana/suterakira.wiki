# General Notes

**(FC)** - Future Content

**(FFC)** - Far Future Content

## Gameplay Loop

### Exploration

- Get n of anitimatter (hyperpsace fuel) every k hours (example: 1 every 160 minutes for total of 9 a day, initially caps at 12 but the cap can be later increased by the player account level - Singularity Index - SI)
- rare Warp Cores can be used to instantly replenish some antimatter
- Use antimatter to make jumps to neighboring systems
- Simple galaxy/system layout, with f.e. cartesian coords
  - IDEA: galaxy can be divided into sectors each containing 15-20 systems, travelling from sector to sector takes more antimatter ? and can be done only via specific systems, sector denoted by letter, therefore example coordinates could be: A.3.5, B.0.0, C.2.8 etc, let's for now say 6 sectors x 15-20 systems
- systems have predetermined stuff like planets and space stations / initial [faction](#factions) control, but most events are generated randomly
- Each system contains 3-6 [interactions](#star-systems):
  - automatic: will show up on entering or on leaving a system
  - manual: player is given a list of options and chooses from them, most events can be done in any order, with only very specific rare ones having some kind of time or N interactions limits
- Same galaxy shared with all the players - entering system with another player presents some options for interaction (simple trade, non-lethal pvp battle to steal some resources, lethal pvp duel requiring agreement from the other player)
  - Each system has associated danger level and a controlling faction
- Most [interactions](#star-systems) are individual to players encountering them with some rare ones being timed and "first come first served"
  - IDEA: encountering certain space stations gives information on all the nearby timed shared events - players can "race" for them that way

### Combat

Details in [Battles](Battles)

Should be complex but fully automatic, damages on spaceship and components can be lasting and need spending resources to fix them.

Other than some pvp duels and some of the "dungeon" type events, battle lost = game over, you start again with a new ship, crew and in random place

only SI (Player account level - Singularity Index) carries over, with stuff like better starting options and certain traits/talents/passives, like increasing antimatter cap

Different combat rules for squad combat (3v3 f.e.) and boss fights (huge ships divided into different segments that have to be defeated separatedly)

**(FFC)** Turn based [crew](spaceships#crew) missions combat

### Progression

- Get better [spaceships](#spaceships)
- Upgrade [spaceship modules](spaceships#ship-modules)
- Find and recruit better [crew](spaceships#crew)
- **(FC)** Level crew up
- Loot better [spaceship components](spaceships#ship-components) (weapons/shields/drones)
- Level up SI (Singularity Index)
- **(FC)** Gain reputation with [factions](#factions) (unlock more quests, trade discounts, etc.)
- Influence galaxy via events and faction donations
  - Example scenario: there's a star system controlled by faction X building a military space station. Next to it are the star systems controlled by hostiles, let's say current "crisis" The Swarm. Players may donate to this military station to help build it, if enough players donate in time, it will be built before The Swarm attack, battle event will be available and after some time another event will take the entire station to the hostile systems, allowing players to battle to regain control over them and collect even points, by killing hostiles and doing mini-events, for rewards when the event ends. If the players fail to donate enough for the military station (for example over tho course of week or two) all X faction assets in their system will be destroyed and the system will be overtaken by The Swarm.
- A seasonal reset (full galaxy reset) every 1-3 months with new content updates and a new season "theme" (usually just the crisis type and associated events / rewards to them)
- **(FFC)** player owned home system space stations
- LEADERBOARDS:
  - PvP
  - Events - for example top x players participating in the same event spanning the entire sector will get the most reward, invasion scores etc
  - Crisis research contribution
  - **(FC)** Astral Tears (randomly generated small multiplayer dungeon instances - sort of like temporary L-Clusters)

## Star Systems

- 3-6 interactions per system, some show up automatically (for example a pirate attack) while others will be a list of stuff for player to do, including some timed ones and ones shared for all players (first come first served)

### Planets

- colonized: owned by a [faction](#factions), usually with options to trade, repair ship and get/turn-in a simple quest
- **(FC)** hostile: taken over by a crisis, who tf knows yet, probably the same as barren for now
- barren: perform a planet scan to have a chance to gain some resources / components, chance and the rewards may be improved by upgrading Probe module.

### Stations

Same as colonized planets but with less options, also allow you to get information about neighboring systems and potential timed events

### Anomalies

Anomalies may show up as a result of another interaction or be available from the get-go - ratio of about 80% positive 20% negative results, couple of choices with different risk/reward, some may require a payment in resource / component / crew member

### Encounters

Encounter with a space ship, may be either automatic on f.e. entering a system, or initiated by the player - can be stuff like trade, pirate attack, us attacking another vessel for resources (possible rep loss) etc.

Example ship types:

- empire ships
  - military
  - civilians
- pirates
- crisis/hostiles
- **(FC)** sentient/organic ? (space amoebas etc)
- other players (pvp or trading)

### Beacons

Distress signal: either a pirate trap, an anomaly, ship graveyard with some free resources, or an opportunity to help a stranded vessel for a lot of SI exp

### Events

Timed events shared between the players, stuff like a faction preparing to invade another system, a dungeon-like multiplayer instance, defending a station from waves of enemies etc. Highest rewards here.
May span multiple systems or the entire sector as timed passive events, f.e. special event currency dropping from enemies.

## Resources

- general:
  - credits: main currency
  - antimatter: fuel for jumping between systems, effectively time-gated "stamina"
  - **(FC)** scrap: no idea yet lol, most likely for fixing/refilling drones, maybe also for makeshift upgrades/repairs at scavenger and pirate stations? stuff like that? TBD
- consumables:
  - warp core: gain a lot at first, then quite rare, restores x antimatter on use
  - **(FC)** beacons: needed to complete certain events or to force random encounters, TBD
  - **(FC)** quantum anchor: "teleport" to the capital of the current sector, maybe also used to temporarily group players together for some "wormhole/extradimensional" dungeon-like instance, TBD
  - grey goo: "medkits": quick repair hull and components out of combat
  - IDEA: Emergency FTL Engine - extremely rare single use token to "respawn" after lost battle instead of dying
- trade goods: those do nothing and are only used for selling - different types have different values per system/faction
  - minerals
  - trinkets
  - medicine
  - contraband (not allowed by certain faction, low risk of military faction vessel encounter and loss of rep, bought for cheap in legal regions and sold at much higher price in illegal ones)
- research: these are basically a turn-in currency at resarch stations for rare upgrades and components, couple of types per season, for example:
  - voidstrands (extradimensional crisis)
  - synthcores (AI crisis)
  - bioessence (swarm crisis)

**(FC)** IDEA: resources category specifically for crafting

- level 1: Scrap
- level 2: Alloys
- level 3: Superconductors
- level 4: S-Matter (strange matter)

**(FC)** Could be used with certain crafting modules, at specific space stations that accept those as a currency and for repairing/"refilling" of damaged drones and (TBD) torpedoes (ammo, but not sure if I'll go with it)

## Spaceships

[Detailed spaceship notes](Spaceships)

*(OOC - out of combat)*

- IDEA: tiers D C B A S X determining the ship's quality and cost
- SCRAPPED: ship "classes" such as hauler, destroyer, ranger etc.
  - better quality has more systems, more component slots, better base stats
- active crew of 3
- OOC swappable components and their slot (weapons, shields, drones)
- upgradable modules (f.e. generator, hyperdrive, scanner)
- relic slots (special OOC swappable upgrades)

## Factions

[Faction descriptions](Factions)

(ALL NAMES ARE PLACEHOLDERS AND TBD)

### Organizations

- **Friendly**:
  - Singularity Nexus
  - **(FC)** USDL (United Stellar Defense Legion)
- **Neutral**:
  - Scrappers' Guild: special upgrades & quests, repairs, trade-in "scrap" currency maybe?
  - **(FFC)** Shroud Conclaves - endgame weird and hard quests and events, faction used for specific timed seasonal events with their own currency and tech tree
- **Unfriendly**:
  - pirates: "semi-neutral" pirate group with their own Pirate's Bays and reputation

### Empires

4-5 similar to stellaris empires

### Hostiles

Similar to Stellaris crises

- Voidborne (extradimensional)
- Pestilent (swarm)
- Rogue AI
- **(FC)** Imperium
- **(FC)** Ravagers

## TODOs and Suggestions

- Figure out if any of the modules would make sense to be changed to components
