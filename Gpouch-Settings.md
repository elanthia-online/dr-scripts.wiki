## Description
Has another player sell your gem pouches for you, usually a Trader running [Accept Sell](https://github.com/elanthia-online/dr-scripts/wiki/Accept-Sell-Settings). For each pouch in your container, it gives it to them, waits for them to accept it and tip you the money, ACCEPTs the TIP, then takes the empty pouch back and throws it away. It empties your hands first.

###### If they decline a pouch or the offer runs out, it stows that pouch and stops.

## Settings
### YAML Settings
```yaml
worn_trashcan:
worn_trashcan_verb:
```
| Setting                           | Default | Purpose |
|-----------------------------------|---------|---------|
| worn_trashcan, worn_trashcan_verb |         | A worn trash container, for the empty pouches. |

### Argument Settings
| Argument    | Purpose |
|-------------|---------|
| _container_ | **Required.** Where the pouches are. |
| _player_    | **Required.** Who to give them to. |
| sell        | Sell the pouches to them outright: don't take the empty pouches back. Use it with Accept Sell's `buy`. |

## Usage
`;gpouch backpack Someone`

`;gpouch backpack Someone sell`
