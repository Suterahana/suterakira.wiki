# Notes

**(FC)** - Future Content
**(FFC)** - Far Future Content

## Gameplay Loop

### Exploration

- Get n of anitimatter (hyperpsace fuel) every k hours (example: 2 every 8 hours, initially caps at 8 but the cap can be later increased by player account level - PAL, name TBD)
- PAL NAME SUGGESTION: Unirenown or Astral Renown (AR)
- Use antimatter to make jumps to neighboring systems
- Simple galaxy/system layout, with f.e. cardinal coords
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

Should be complex but fully automatic, damages on spaceship and components can be lasting and need spending resources to fix them.

Other than some pvp duels and some of the "dungeon" type events, battle lost = game over, you start again with a new ship, crew and in random place

only PAL (Player Account Level, name TBD) carries over, with stuff like better starting options and certain traits/talents/passives, like increasing antimatter cap

Different combat rules for squad combat (3v3 f.e.) and boss fights (huge ships divided into different segments that have to be defeated separatedly)

**(FFC)** Turn based [crew](#crew) missions combat

### Progression

- Get better [spaceships](#spaceships)
- Upgrade [spaceship systems](#ship-systems)
- Get better [crew](#crew)
- **(FC)** Level crew up
- Get better [spaceship components](#ship-components) (weapons/shields/drones)
- Level up PAL (astral renown / unirenown)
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
- barren: perform a planet scan to have a chance to gain some resources / components, chance and the rewards may be improved by upgrading Surface Probe system.

### Stations

Same as colonized planets but with less options, also allow you to get information about neighboring systems and potential timed events

### Anomalies

Anomalies may show up as a result of another interaction or be available from the get-go - ratio of about 80% positive 20% negative results, couple of choices with different risk/reward, some may require a payment in resource / component / crew member

### Encounters

Encounter with a space ship, may be either automatic on f.e. system enter, or initiated by the player - can be stuff like trade, pirate attack, us attacking another vessel for resources (possible rep loss) etc.

Example ship types:

- faction
  - military
  - civilians
- pirates
- crisis
- **(FC)** sentient/organic ? (space amoebas and shit)
- other players

### Beacons

Distress signal: either a pirate trap, an anomaly, ship graveyard with some free resources, or an opportunity to help a stranded vessel for a lot of PAL exp

### Events

Timed events shared between the players, stuff like a faction preparing to invade another system, a dungeon-like multiplayer instance, defending a station from waves of enemies etc. Highest rewards here.
May span multiple systems or the entire sector as timed passive events, f.e. special event currency dropping from enemies.

## Resources

- general:
  - credits: main currency
  - antimatter: fuel for jumping between systems, effectively time-gated "stamina"
  - **(FC)** scrap: no idea yet lol, most likely for fixing/refilling drones, maybe also for makeshift upgrades/repairs at scavenger and pirate stations? stuff like that? TBD
- consumables:
  - beacons: needed to complete certain events or to force random encounters, TBD
  - **(FC)** astral anchor: "teleport" to the capital of the current sector, maybe also used to temporarily group players together for some "wormhole/extradimensional" dungeon-like instance, TBD
  - grey goo: "medkits": quick repair hull and components out of combat
  - IDEA: Emergency FTL Engine - extremely rare single use respawn after lost battle token
- trade goods: those do nothing and are only used for selling - different types have different values per system/faction
  - minerals
  - trinkets
  - medicine
  - contraband (not allowed by certain faction, low risk of military faction vessel encounter and loss of rep, bought for cheap in legal regions and sold at much higher price in illegal ones)
- research: these are basically a turn-in currency at resarch stations for rare upgrades and components, couple of types per season, for example:
  - voidstrands (extradimensional crisis)
  - synthcores (AI crisis)
  - bioessence (swarm crisis)

## Spaceships

IDEA: Tiers - D C B A S X, basically how good and expensive the spaceship is
IDEA: CLasses - not sure about that, as maybe it would be better to design spaceships completely freely, but if there were classes then perhaps something like:
    - hauler (focus on cargo and shields)
    - destroyer (weapons and hull)
    - ranger (stealth and speed)
    - command (drones)
    - pirate (upgrade slots, some stats extremely good while others extremely bad, random with unique passives)
    - exotic (special with ship-specific abilities)

Spaceships determine base stats, number of component and relic slots as well as starting systems and their capacity (how many upgrades they can have)

### Crew

Always max 3 crew members active on the ship
Each crew member has a species and classes - both of these provide buffs to the ship
Some buffs stack while others dont (f.e. might be worth having 2 engineers but not 2 pilots)
Additional N crew members may be "stored" for swapping out of combat in cryostasis
    - **(FC)** should allow utilizing these hybernated members for special crew missions or leaving them to steward player-owned space stations (TBD)
    - **(FFC)** manual turn based combat for crew missions

### Ship Components

Components can be traded, looted and freely swapped out of combat

- Weapon:
  - normal and **(FC)** artillery slots
  - weapon types (TBD, IDEAS ONLY SO FAR)
    - kinetic
    - ion
    - thermal
    - nuclear (combination of previous 3)
    - void ?
    - psi ?
- Shields
  - point defense (vs missiles)
  - plating
  - forcefield
- **(FC)** Drones (basically summons, some have special abilities, other will just tank a lil bit of damage while dealing their own)
- Relics (rare passive items, go into special upgrade slots, can be freely swapped in and out)

### Ship Systems

Systems cannot be looted, but can be upgraded or swapped out at a cost in certain locations, like some specific stations
Per-system relic slots for system-specific relics, the ship itself should also have relic slots for "generic" relics
Example systems:

- navigation
- combat AI (better energy in combat - basically "luck")
- **(FC)** hacking
- **(FC)** stealth
- **(FC)** drone control
- cargo (max loot, but also resource loss protection, better hiding of contraband etc)
- generator
- hyperdrive
- subspace drive
- ship scanner (determining the danger level and possible loot before engaing a ship)
- surface probe (scanning planets and certain anomalies rewards)

## Factions

(ALL NAMES ARE PLACEHOLDERS AND TBD)
While all of these are technically "factions", the term will usually refer to the "stellaris mpire-like" ones that own planets and systems, the rest are either hostiles or organizations

### Allied

- Research Association: stations to turn-in crisis currency, offer upgrades, events, quests and leaderboard rewards
- Ranger Front: the organization players belong to, their stations will offer free goodies and repairs based on reputation, as well as host some events like planned system invasions/defenses with f.e. free teleport from their stationto those systems etc.
- **(FC)** USDL (United Stellar Defense Legion): combined militaries of other friendly factions, relevant for endgame content

### Friendly

- Couple of factions akin to stellaris empires, some multi-species some single species, probably like 3-5 in total, each control some systems
- Scrappers' Guild - special upgrades / quests

### Neutral

not sure yet tho, maybe pirates?
**(FC)** maybe some shroud/psi/void related mysterious faction with weird and hard but highly rewarding quests

### Unfriendly

**(FC)** Ravagers aka worse pirates?

### Hostile (crisises)

- Voidborne (extradimensional)
- Pestilent (swarm)
- Rogue AI
- **(FC)** "Empire"? (human supremacist xenophobic empire cuz why not)

Current idea is that each season will have story and events focusing on a single crisis, but some rare singular systems or encounters utilizing other hostile factions should also exist

## TODOs and Suggestions

- Settle on the name for PAL
- Come up with a different name for either star system or ship system to disambiguate the two without having to use 2 words each time
  - example: ship system -> ship module? in that case we would have "hot" swappable components (weapons, shields, drones) and semi-permament modules (piloting module, generator module, etc.)
- Figure out if any of the modules would make sense to be changed to components
- flesh out factions, figure out naming to disambiguate stellaris-like empires (basically big country-like factions) and the rest like organizations and hostiles
  - the first make sense to be called factions and the rest organizations and hostiles but it would be nice to also have a name encompassing all of these
  - or maybe give the stellaris-like stuff a different name, not empires though
