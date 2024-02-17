# Battles

*[back to general Notes](Notes)*

Relevant: [Combat Stats](Combat%20Stats)

**REVISION 1 - THIS WILL MOST LIKELY BE REVISITED AND REWORKED**

## Pre-Battle

Artillery and Torpedo are fired and their first hit attempts are resolved

## Actions

All Player, NPC, Drones, Enemies and Battlefield Actions possible actions (weapons, effects) are put on a single time-based queue and resolved according to their order
TBD: conflicts can either be resolved at once or if it ends up complicating things too much, in random order

Battlefield Actions - things such as planetary/spacestation batteries, Anomaly effects, Asteroid Fields randomly hitting ships and so on

## Target Priority

- Drones and NPC ships posses "Cover %" stat - before calculating weapon action, all covers are being calculated in a random order, if cover procs, then the weapon changes its target to the proccing enemy for that turn only
- Piercing weapons: in case where a piercing weapon destroys its target and has leftover damage >=20% of original damage, if a target was enemy that procced cover, the leftover damage will be targetted towards the original enemy, otherwise a different enemy target will be randomly selected at a mulitiplicative 70% * original accuracy penalty to this weapon action (only once per shot)

AoE attacks choose targets with the following priority:

1. target ship
2. target ship's drones
3. torpedos aimed at AoE user
4. drones of other active ships
5. other active ships
6. torpedos aimed at active allies

### 1v1

- Ships will always exclusively target each other
- The exception is for weapons with Drone-Seeker tag - in that case, a drone target will be selected until destroyed, the ship will be targetted only when no drones are left

### Squadron Fights

- At the start of the battle, ships on both sides are being paired into their respective 1v1 battles randomly, player ships are prioritized
- Those ships will become "active" battle ships, if any side has leftover ships, they will become "inactive"
- Inactive ships will each choose a random target for torpedos and artillery only
- If any active battle ship is defeated and that side has inactive ships, one will randomly be selected to become a new active ship target, if there are no inactive ships on the opposite side then the victor becomes inactive
- IDEA: If active ships have inactive ships on their side and the danger level of the enemy ship is very high, they can swap out with another inactive ship that is significantly stronger then the engaged enemy ship (the swap is not instantenous and will probably be calculated based on both of the swapping ship speeds), priority of those swaps is once again random
- IDEA: Swaps as described above may also happen between 2 active ships, with a long cooldown and as long as the engaged ship is damaged to a certain degree

### Colossals Fights (Bosses)

- Colossals will never be engaged as a target as long as there are other available inactive ships on their side
- Colossals are divided into segments, each segment can be active or inactive and be engaged with another ship separately from each other
- As opposed to normal ships, a single segment can be engaged by multiple enemy ships, however inactive segments are prioritized
- If at any point enemy ship wins a battle and there are no other inactive ships on loser's side, a random ship engaged with colossal will switch target to that enemy ship
- Segments engaged with multiple ships will select targets randomly from engaged ships, prioritizing NPCs over players


## TODOs & Suggestions

- Should weapons with multiple projectiles try to ever split them between the enemies? Or should they always focus the target? Should they hit the target all at once with a chance to overkill, or should only enough projectiles to destroy the target hit with the rest seeking other targets? Right now the idea is that they probably shouldn't ever split, as this is the difference between count and AoE, but maybe there should be a weapon tag or a rare upgrade allowing for that
- hence, weapon tag for weapons with Count>1 idea - Splitter: all projectiles will attempt to evenly split among all valid targets 