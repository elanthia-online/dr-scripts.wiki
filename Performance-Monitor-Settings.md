## Description
Shows how well your weapons are doing. It opens a window with a line for each weapon in `performance_monitor_weapons`, giving its average roundtime and its average damage per second of roundtime. Damage counts each hit by how hard it lands, from 1 for "a light hit" up to 23 for "an apocalyptic strike".

###### It needs Ruby GTK: "error: ruby-gtk bindings are not installed or failed to load".
###### It starts Textsubs, if it isn't running. The window remembers its size and place.

## Settings
### YAML Settings
```yaml
performance_monitor_weapons:
- scimitar
- spear
```
| Setting                     | Default | Purpose |
|-----------------------------|---------|---------|
| performance_monitor_weapons |         | **Required.** The weapons to track, as they show in your attack messages. |

### Argument Settings
None.

## Usage
`;performance-monitor`
