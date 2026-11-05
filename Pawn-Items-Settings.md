## Description
Sells the items in one of your containers at a pawnshop: everything, or only items with the noun you give. It uses the pawnshop you're standing in, if it's the nearest one, or else the one in your `sell_loot_town`, your `hometown` or the town you name. Items the pawnbroker won't take are put back in the container at the end. For gems, bundles and other loot, use [Sell Loot](https://github.com/elanthia-online/dr-scripts/wiki/Sell-Loot-Settings) instead.

**Item loss may occur.** Before it starts, it warns you and pauses: unpause it with `;unpause pawn-items` to go on, or kill it. When selling everything, it shows what's in the container and asks a second time. It isn't unpaused by `;unpause all`.

###### In a town with no pawnshop: "Pawning not supported in _town_."
###### Lich must know which room you're in, or it stops.

## Settings
### YAML Settings
```yaml
sell_loot_town:
hometown: Crossing
```
| Setting        | Default  | Purpose |
|----------------|----------|---------|
| sell_loot_town |          | The town to pawn in. |
| hometown       | Crossing | The town to pawn in, without `sell_loot_town`. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _source_ | **Required.** The container to sell from. |
| _town_   | Pawn in this town. |
| _noun_   | Only sell items with this noun. |

## Usage
`;pawn-items haversack`

`;pawn-items haversack shard sword`
