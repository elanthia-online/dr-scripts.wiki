## Description
SACRIFICEs a resource at your town's nexus, at most once every 6 hours. It walks to the nexus room in `base-town.yaml` and sacrifices the resource you name.

###### If you sacrificed too recently, it waits another hour before trying again. If the nexus is still intact, it waits another half hour.
###### Messages: "No resource specified. Exiting.", "No nexus room found for _town_. Exiting.", "Not enough time has passed since last nexus sacrifice."

## Settings
### YAML Settings
```yaml
nexus_town: Crossing
```
| Setting    | Default | Purpose |
|------------|---------|---------|
| nexus_town |         | The town whose nexus to use. Without it, your `fang_cove_override_town`, then your `hometown`. |

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| _resource_ | **Required.** `concentration`, `health`, `mana`, `spirit` or `fatigue`. |

## Usage
`;nexus mana`
