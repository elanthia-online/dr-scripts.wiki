## Description
Turns raw wood into lumber. It takes every stick, log, branch and limb of the wood you name from your source container, plus any deeds of it (TAPping them to get the wood out), CUTs each with your saw and SCRAPEs it with your drawknife, then combines the lumber with what's already in your storage container.

## Settings
### YAML Settings
```yaml
crafting_container: backpack
crafting_items_in_container:
- saw
- drawknife
shaping_belt:
```
| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| crafting_container          | backpack | Where your saw and drawknife are. |
| crafting_items_in_container |          | Which crafting tools are kept in the container. |
| shaping_belt                |          | A toolbelt for the saw and drawknife. Without it, your `engineering_belt`. |

### Argument Settings
| Argument  | Purpose |
|-----------|---------|
| _wood_    | **Required.** The kind of wood, e.g. `maple`. |
| _source_  | **Required.** The container the wood is in. |
| _storage_ | **Required.** Where the lumber goes. |

## Usage
`;clean-lumber maple backpack rucksack`
