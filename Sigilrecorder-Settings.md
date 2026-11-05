## Description
Records which sigils are where, for [SigilHarvest](https://github.com/elanthia-online/dr-scripts/wiki/Documentation-for-sigilharvest.lic). In the area you're in (Crossing, Riverhaven or Shard, and the country around them), it walks to each room it doesn't yet know two sigils for, PERCEIVEs SIGIL until it finds two, and saves them for the current season in `data/base-sigils.yaml`. Then it walks back to where you started.

###### It skips hunting areas, and adds rooms it can't reach, rooms with creatures, and rooms with no sigils to a no-go list in the same file.
###### It casts your `outdoors` waggle set as it goes, since Outdoorsmanship governs finding sigils.
###### **What it records is saved in a data file, which an update of your data files may replace.**
###### Elsewhere it stops: "Unsupported area. Sigilrecorder only supports areas where the associated map image file references Crossing, Shard, Riverhaven..."

## Settings
### YAML Settings
```yaml
waggle_sets:
  outdoors:
    Instinct:
      abbrev: instinct
      mana: 5
```
| Setting               | Default | Purpose |
|-----------------------|---------|---------|
| waggle_sets: outdoors |         | Buffs for Outdoorsmanship. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| debug    | Show debug messages. |

## Usage
`;sigilrecorder`
