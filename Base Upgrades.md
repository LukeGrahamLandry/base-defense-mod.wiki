As you collect materials, you can level up your base to unlock new crafting recipes. 

## Data Pack Format 

Each tier of base has its own json file in the `basetiers` folder of data packs.

Currently the name of the json file doesn't matter and its defines its position in the hierarchy of tiers. I plan to move that to a list in the config file so mod pack authors can have better compatibility between data packs. 

Object Structure:

- `tier`: a number that defines its position in the order of tiers. 
- `cost`: a MaterialCollection for the price to upgrade to this tier. 
- `unlockedCraftableItems`: a list of resource locations of items (like `minecraft:stick`) that are unlocked for crafting at this tier. Any items unlocked at a tier above a player's current tier may not be crafted (the result just won't show in the table as though the recipe did not exist). 
