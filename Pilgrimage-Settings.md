## Description
Visits the shrines your pilgrim's badge doesn't have yet. It LOOKs at your badge to see where you've been, then walks to each of the other shrines in your town, takes off the badge, PUSHes the shrine with it and puts it back on.

###### If you don't have a badge, a Cleric buys one at the town's theurgy shop (it makes sure you carry 37,500 coppers), then kisses and wears it. Anyone else stops, since only Clerics can buy one; Paladins can ask a Cleric to get them one.
###### Shrines per town, from `base-shrines.yaml`: Ratha 16, Crossing 13, Shard 13, Hibarnhvidar 12, Therenborough 8, Riverhaven 6, Leth Deriel 5, Mer'Kresh 4, Muspar'i 3, and 1 each in Aesry, Ain Ghazal, Fang Cove, Rossman's Landing and Throne City.

## Settings
### YAML Settings
```yaml
hometown: Crossing
```
| Setting  | Default  | Purpose |
|----------|----------|---------|
| hometown | Crossing | The town whose shrines to visit. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _town_   | Visit this town's shrines instead. Give its full name, in quotes if it's two words: `;pilgrimage "Leth Deriel"`. |

## Usage
`;pilgrimage`

`;pilgrimage shard`
