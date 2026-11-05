## Description
Mines across whole mines. For each mine in your `mines_to_mine`, it walks through its rooms (from `base-mining.yaml`), PROSPECTs, and where an ore you want can be mined, runs [Mine](https://github.com/elanthia-online/dr-scripts/wiki/Mine-Settings). After each room it mines, it checks your mining tool and gets it repaired if it's worn.

###### When it starts, it makes sure you have 10,000 copper on you, buys two deed packets if you use them and don't have them, checks your tool, and casts your `mining-buddy` waggle set. Traders of circle 65 and up SPECULATE LUCK too.
###### If you're bleeding before a room, it runs `;safe-room` first.

## Settings
### YAML Settings
```yaml
mines_to_mine:
- stone_clan
- waterfall
- wicked_burrow
mining_skip_populated: true
mining_buddy_mine_every_room: false
mine_repair_own_tools: false
mining_implement: shovel
mining_buddy_vein_list:
- Covellite
- Lead
- Silver
mine_use_packet: true
```
| Setting                      | Default                              | Purpose |
|------------------------------|--------------------------------------|---------|
| mines_to_mine                | stone_clan, waterfall, wicked_burrow | The mines to visit, by their names in `base-mining.yaml`, such as `abandoned_mine`, `ice_caves`, `glass_cavern`, `sea_caves` or `kradhren_caverns`. |
| mining_skip_populated        | true                                 | Skip rooms with other players in them. With `false`, it WAVEs and mines anyway. |
| mining_buddy_mine_every_room | false                                | Mine every room, without prospecting first. |
| mine_repair_own_tools        | false                                | Repair your tool yourself, instead of at the repair shop. |
| mining_implement             | shovel                               | What you mine with. |
| mining_buddy_vein_list       | (37 ores)                            | The ores worth mining and keeping. |
| mine_use_packet              | true                                 | Put ore into deeds. It keeps two deed packets, and uses the fuller one first. |
| waggle_sets: mining-buddy    |                                      | Buffs to cast at the start and after each room. |

* Repairs: after each room it mines, it ANALYZEs your tool. If it's worn, it takes it to the metal repairer in your hometown and waits for it, or repairs it itself with `mine_repair_own_tools`.
* The rest of the mining settings are on [Mine Settings](https://github.com/elanthia-online/dr-scripts/wiki/Mine-Settings).

### Argument Settings
| Argument | Purpose |
|----------|---------|
| yiamura  | Mine with your yiamura: it runs `;mine yiamura` in each room, without buffs or repairs. It does nothing if you pointed the yiamura less than 2 hours ago. **Point it once with `;yiamura point` before you use this**, or it stops with an error. |

## Usage
`;mining-buddy`

For debug messages, `;vars set mining_debug=true`.

#### Crossing Training and Training Manager
Crossing Training runs it for Outdoorsmanship with `mine_for_outdoorsmanship: true`, and [Training Manager](https://github.com/elanthia-online/dr-scripts/wiki/Training-Manager-Settings) runs it each round with `mine_while_training: true`.
