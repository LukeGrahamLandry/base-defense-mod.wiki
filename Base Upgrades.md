As you collect materials, you can level up your base to unlock new crafting recipes. 

## Data Pack Format 

Each tier of base has its own json file in the `basetiers` folder of data packs.

Currently the name of the json file doesn't matter and its defines its position in the hierarchy of tiers. I plan to move that to a list in the config file so mod pack authors can have better compatibility between data packs. 

Object Structure:

- `tier`: a number that defines its position in the order of tiers. 
- `cost`: a MaterialCollection for the price to upgrade to this tier. 
- `unlockedCraftableItems`: a list of resource locations of items (like `minecraft:stick`) that are unlocked for crafting at this tier. Any items unlocked at a tier above a player's current tier may not be crafted (the result just won't show in the table as though the recipe did not exist). 
- `attacks`: a list of lists of resource locations for AttackWaves. See how these are used on [Base Attacks](Base-Attacks) page. TODO: move to being based on how many days spent in world instead. 
- `anyMonsterModifiers`: a list of AttributeModifierDef. These will be applied to any monsters spawned during an attack. 
- `monsterModifiers`: a map of resource locations to a list of AttributeModifierDef. TODO: Each resource location is an entity type. TODO: When an entity of that type is spawned during an attack, the modifiers will be applied. 

AttributeModifierDef: describes an attribute modifier to apply to an entity.

- `attribute`: the id of the attribute to modify. ex. "generic.max_health". A resource location to a modded attribute will work as well. 
- `amount`: a float representing how much to modify the attribute.
- `operation`: "ADDITION" or "MULTIPLY_BASE" or "MULTIPLY_TOTAL"
