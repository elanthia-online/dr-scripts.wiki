## Description
Repairs your gear and tools, at a repair shop or yourself. Name what to repair, or leave it to do everything in your `gear`. It can drop items off now and pick them up later: pick-up goes back to the town you dropped them off in.

* With nothing named, it repairs all your `gear` (except items marked `skip_repair`), but no more often than `repair_timer`.
* Name a crafting discipline (`forging`, `tinkering`, `carving`, `shaping`, `outfitting`, `alchemy`, `enchanting` or `engineering`) to repair that discipline's `<discipline>_tools`. Name anything else to repair that item.

###### At the shop, it gives each item to the repairer and keeps the tickets. When it collects, it waits until each ticket is ready.
###### Fang Cove's repairers aren't there in the evening or at night: "Fang Cove repair personnel are sleeping off their latest hangover, ..."
###### Items it can't find: "Missing _item_, skipping", with a list and a beep at the end.

## Settings
### YAML Settings
```yaml
repair_town:
repair_timer: 600
repair_withdrawal_amount: 10000
sort_auto_head: true
crafting_container: backpack
forging_tools:
- bellow
- diagonal-peen hammer
- shovel
- tong
forging_belt:
```
| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| repair_town                 |          | The town to repair in. Without it, your `hometown`. |
| repair_timer                | 600      | With nothing named: the fewest seconds between full repairs. Pass `force_repair` to ignore it. |
| repair_withdrawal_amount    | 10000    | Copper to have on you before repairing. |
| sort_auto_head              | true     | SORT AUTO HEAD afterwards, so your gear sits in the right order. |
| crafting_container          | backpack | Where your tools are, and your oil and wire brush for self repair. |
| crafting_items_in_container |          | Which crafting tools are kept in the container. |
| _discipline_\_tools         |          | Each discipline's tools, e.g. `forging_tools`. |
| _discipline_\_belt          |          | Each discipline's toolbelt, e.g. `forging_belt`, to get the tools from. |

#### Repairing yourself
With `self_repair`, it RUBs each item with your wire brush and POURs oil on it until it isn't damaged enough to need more. It buys oil and wire brushes at your town's forging supply shop first if you'll run short. It's slow: lots of roundtime. If your oil still runs out partway, the script stops with an error.

### Argument Settings
| Argument                 | Purpose |
|--------------------------|---------|
| _items_ or _disciplines_ | What to repair. Put names with spaces in quotes, e.g. `"iron bracer"`. |
| _town_                   | Repair in this town. |
| drop_off                 | Only drop off, and collect later with `pick_up`. |
| pick_up                  | Only collect, from the town you last dropped off in. |
| self_repair              | Repair them yourself. |
| force_repair             | Ignore `repair_timer`. |
| reset_town               | Forget the town you last dropped off in, then stop. |

## Usage
`;repair` repairs all your gear in your hometown.

`;repair forging` drops off and collects your forging tools.

`;repair forging self_repair` repairs your forging tools yourself.

`;repair shield "iron bracer" forging shard drop_off` drops those off in Shard, to collect later with `;repair pick_up`.
