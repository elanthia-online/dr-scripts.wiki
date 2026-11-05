## Description
Finds an NPC that wanders around town. It walks the rooms listed for the town in `base-town.yaml`, starting from where you are, until the NPC is in the room. With `follow`, it then stays with them: when they move, it searches the rooms next door.

###### Some NPCs have their own search area, and town: Ozursus (the Crossing academy), the shaman (Dirge), the theurgist and Unshoba (Shard), the monk and Orliss (Boar Clan), and Crow (the Riverhaven Thieves' guild). Anyone else is searched for in Crossing, unless you name a town.
###### If it isn't found: "\*\*\*STATUS\*\*\* Failed to find an NPC named '_npc_', there might be a room missing from the search path"
###### Other scripts use it to find NPCs, e.g. [Favor](https://github.com/elanthia-online/dr-scripts/wiki/Favor-Settings) for the primer seller.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _town_   | Where to look: `crossing`, `dirge`, `shard`, `boar` or `riverhaven`. |
| _npc_    | **Required.** The NPC's name or noun. |
| follow   | Keep following them until you stop it. |

## Usage
`;find shaman`

`;find shard theurgist follow`
