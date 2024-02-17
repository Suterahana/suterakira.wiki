# Combat Stats

- *[back to general Notes](Notes)*

Relevant: [Battles](Battles)

CT - Charge Time (the cooldown before the first use)

Lots of these stats will be internal only and not available to the player for viewing

## Base Ship & Module Stats

- Hull: base health
- Plating: additional separate health (modules cannot be damaged before depleted)
- Forcefield: additional recharging health (modules and components cannot be damaged before depleted)
- Speed: used to calculate dodge chance among other things
- FTL CT: used to calculate emergency FTL chance
- Dodge: additional dodge bonus
- Cover (Drone and NPC only): the chance to tank a hit aimed for a player instead

## Weapon Stats

Obviously no weapon will use all of these stats, most simple weapons will have no overheating, not rampup, no tracking, etc.

- Component Durability: HP of the weapon (only affected on a hull hit)
- Damage
- Self-Damage: % of the damage dealt to yourself on firing (VERY RARE LOL)
- Type: Damage Type
- Count: number of separate projectiles/torpedos (can hit a single target multiple times)
- AoE: N of max targets hit at once (only benefits vs multiple targets)
  - only the single initial target can be overwritten by cover proc
- CT: Initial Charge Time
- CD: Cooldown
- Overheat: how many shots before Overheat CD and Ramp Up reset
- Overheat CD: CD after overheating
- Ramp Up Rate: how much CD decreases on each shot
- Max Ramp Up: maximum of times CD can decrease
- Accuracy: base chance to hit before calculating dodge
- Tracking: additional chance to hit post miss or enemy dodge
- Corruption (Void Type Only): chance to stun crew
- Ammo: how many times per battle can this weapon fire
- Tags
  - Piercing: if target is destroyed and the leftover damage >=20%, another target will be hit (only once)
  - Drone-Seeker: will prioritize targetting drones first
  - Artillery: can fire once in pre-battle stage, cannot fire when active in battle (more in [Battles](Battles))
  - Torpedo: can fire once in pre-battle stage
- Artillery/Torpedo Only
  - Lifespan: how many times will the torpedo re-attempt to hit on a miss (think a rocket that keeps chasing you for some time despite you dodging it)
  - Tracking Time: after what time will the torpedo re-attempt to hit on a miss
  - Dodge: how hard is torpedo to hit with point-defense
  - Torpedo Durability: Torpedo's health vs point-defense

## Shield Stats

- All Shields
  - Component Durability
- Point-Defense
  - Damage
  - Count: number of projectiles (can hit a single torpedo multiple times)
  - AoE: N of max targets hit at once (only benefits vs multiple targets)
  - Accuracy: chance to hit torpedo
  - CD: Cooldown
- Forcefield
  - Value: amount of forcefield gained
  - CD: Cooldown before the forcefield starts regenerating (resets on taking damage)
  - RegenPS: how much does the forcefield regenerate per second
    - Resonance: optional 25% reduction against a single damage type
- Plating
  - Value: amount of plating gained
  - Tags
    - Decoupled: 25% decreased Ion damage

## Damage Types

- Kinetic
  - 25% of the damage ignores forcefield
- Thermal
  - applies stacking DoT
  - 25% more damage to modules and components
  - 25% more damage to plating
- Ion
  - 25% increased damage to the forcefield
  - chance to temporarily disable certain modulesm, components and synth crew on hull hit
    - IDEA: chance = 100% * damage / durability
- Nuclear
  - Kinetic + Thermal + Ion combined
  - All additional damage reductions/increases to K/T/I apply at 25% of their value to Nuclear damage
    - Example: enemy has 40% resistance to Ion damage - they will also by default get 25% * 40% = 10% resistance to Nuclear damage
- Void
  - 50% more damage to the hull
  - chance to temporarily disable crew member bonuses on hull/plating hit
