Material generators are the heart of your progression. They produce materials that you can spend in the shop or on upgrading your base. Generators can be upgraded to increase production of materials. 

There's a keybind (M by default) to view your current storage and production of materials.  

## Data Pack Format

Each different type of material generator is its own entry in a data pack. These are defined by json files in the `materialgenerators` folder. 

A single generator type can generate multiple types of materials if you want and they types of materials can change as it levels up. 

Object Structure:

- `tiers`: a list of data for each level. 
    - `cost`: how many materials must be spent to upgrade to this level.
    - `production`: how many materials are generated at this level.
    - `minBaseLevel`: determines when a team unlocks the ability to upgrade to this tier. Optional, defaults to 0. 

Both `cost` and `production` are a `MaterialCollection`: simply a map of material type resource locations to integers representing an amount.

Currently there is no need to register the individual type of material separately. Anything that is referenced by a generator type will exist in game. This does mean that you have to be careful to spell everything correctly as you can accidentally create a new type of material. 

## Config

The global rate at which materials are generated is defined by the `materialGenerationTickInterval` config entry in `basedefense-synced.json5`. Each generator a team owns will add its `production` to their storage once per interval. It's measured in ticks (twentieths of a second).
