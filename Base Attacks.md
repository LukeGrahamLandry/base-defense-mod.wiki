Every night, waves of monsters will attack your teams base block or a material generator. If they destroy your base block, your team will lose their progress (materials and ownership of generators / turrets). 

Players on other teams can also attack your turrets / material generators / base block. Rather than being able to directly break the blocks, they must attack with weapons against the block's health just like monsters.  

A similar system may be configured for [capturing material generators](Material-Generators).  

## Data Pack Format

In the `attackwaves` folder of datapacks, each file represents a group of monsters that might spawn during an attack. 

- `monsters`: a list of objects
    - `entity`: The resource location of the entity type to spawn
    - `count`: How many of the entity to spawn. optional, if undefined will use a random number between min and max.
    - `min`: optional, can use `count` instead.
    - `max`: optional, can use `count` instead.
    - `weight`: optional, used when `rolls` is defined, defaults to 1. How likely this option is to be selected. 
- `rolls`: optional. If undefined, will spawn each object in the `monsters` list once. If defined, will select a random option from the `monsters` list, this many times.

You can use the `/attackwave <resource location>` command to spawn the monsters of a specific wave for testing. 

Each base tier json file has a field `attacks` that contains a list of lists of resource locations. Each night when an attack starts for a team, a random entry is selected from the outer list. This list of resource locations describes the attack that will happen. Each attack wave in that list is spawned in sequence, spread evenly throughout the night. If all monsters are killed, the next wave spawns early.  

## Config 

- `"blockHealthRegenRateTicks": 600,`
    - When a block goes x ticks without taking damage, it will start regaining half a heart every x ticks. 
