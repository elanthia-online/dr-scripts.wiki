## Description
Mines the room you're in until it's worked out. It gets your shovel or pick, casts your `mining` waggle set, PROSPECTs, and MINEs, picking up the ores you want. When the vein runs out it PROSPECTs CAREFUL for more, and keeps going while it finds them. [Mining Buddy](https://github.com/elanthia-online/dr-scripts/wiki/Mining-Buddy-Settings) runs it room by room.

###### How many times it mines depends on how much is left: 5 times (4 with a pick, 20 with a yiamura) for each level, from 1 for a scattering to 6 for an enormous amount.
###### When the mine turns dangerous (rumbling, a bitter smell, the floor shuddering), it PROSPECTs DANGER up to 10 times to make it safe, or else says "Couldn't clear danger, exiting this node for safety." and stops.
###### **If a wall of rock comes crashing down on you, it logs you out of the game.** If you're pinned, it waits until you're free. If you're bleeding, it runs `;safe-room` and comes back.
###### Traders of circle 65 and up SPECULATE LUCK first.

## Settings
### YAML Settings
```yaml
mining_implement: shovel
adjustable_tongs: false
mining_buddy_vein_list:
- Covellite
- Lead
- Silver
mine_use_packet: true
mining_ignored_stone_sizes:
- pebble
mining_ignored_deed_sizes:
- pebble
mining_attempt_timer: 0
forging_belt:
crafting_container: backpack
```
| Setting                     | Default   | Purpose |
|-----------------------------|-----------|---------|
| mining_implement            | shovel    | What you mine with: a shovel, a pick, or adjustable tongs. |
| adjustable_tongs            | false     | Your tongs can be adjusted into a shovel. Without this, a `mining_implement` of tongs is treated as a shovel. |
| mining_buddy_vein_list      | (37 ores) | The ores to pick up. The default is the common and precious metals and stones; your own list replaces it. |
| mine_use_packet             | true      | Put ore straight into a deed with your deed packet, instead of carrying it. |
| mining_ignored_stone_sizes  | pebble    | Sizes to leave on the ground. |
| mining_ignored_deed_sizes   | pebble    | Sizes to carry rather than deed. |
| mining_attempt_timer        | 0         | Seconds to wait after each MINE. |
| forging_belt                |           | A toolbelt for your mining implement. |
| crafting_container          | backpack  | Where your mining implement is kept. |
| crafting_items_in_container |           | Which crafting tools are kept in the container. |
| waggle_sets: mining         |           | Buffs to cast first. |

#### With a yiamura
```yaml
mining_yiamura_resource_minimum: 4
forage_item: rock
```
| Setting                         | Default | Purpose |
|---------------------------------|---------|---------|
| mining_yiamura_resource_minimum | 4       | Only use the yiamura where at least this much is left, on the game's 0 to 5 scale: with 4, a substantial (4/5) amount or more. |
| forage_item                     | rock    | What to COLLECT while the yiamura gathers. |

With `yiamura`, it points your yiamura here with `;yiamura point`, then COLLECTs (retreating first) until the yiamura has worked the vein, PROSPECTs again, and stops when the yiamura's 10 minutes are up.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| yiamura  | Mine with your yiamura gatherer instead. |

## Usage
`;mine`

`;mine yiamura`
