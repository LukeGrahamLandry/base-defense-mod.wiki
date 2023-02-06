TODO: Every night, waves of monsters will attack your base block. Make sure they don't destroy it!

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

Each base tier json file has a field `attacks` that contains a list of lists of resource locations. TODO: Each night when an attack starts for a team, a random entry is selected from the outer list. This list of resource locations describes the attack that will happen. Each attack wave in that list is spawned in sequence, spread evenly throughout the night. If all monsters are killed, the next wave spawns early. 
