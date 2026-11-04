## Description
Binds your own wounds: every bleeder, lodged arrow or bolt, and parasite you're able to tend, worst first. Ammunition it pulls out is thrown away. With `monitor`, it then keeps running and tends anything new as it happens.

###### It pauses your other scripts while it tends. If it can't pause them yet, it tries again every 30 seconds.
###### If both your hands are full, it lowers what's in your left hand first, and picks it up again after.

## Settings
### YAML Settings
```yaml
worn_trashcan:
worn_trashcan_verb:
```
| Setting                           | Default | Purpose |
|-----------------------------------|---------|---------|
| worn_trashcan, worn_trashcan_verb |         | A worn trash container, for the ammunition it pulls out. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| monitor  | Keep running, and tend wounds that start bleeding again, new lodged ammunition and parasites. |
| train    | With `monitor`: while First Aid is below 30, unwrap and rebind wounds when the game says it's a good time to change the bandages, for more First Aid experience. |

## Usage
`;tendme`

`;tendme monitor`

`;tendme monitor train`

[Safe Room](https://github.com/elanthia-online/dr-scripts/wiki/Safe-Room-Settings) runs it while you wait for an NPC healer.
