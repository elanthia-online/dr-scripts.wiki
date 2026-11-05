## Description
Does the fir talisman quest, for up to 3 talismans at a time. It gets a silver vial (stealing it with 231 or more Thievery, otherwise buying it) and fills it with holy water, pulls fir bark from the tree, walks to the temple near Shard, gets through the wall's tests if it's closed, trades the bark to the old man for talismans, then rubs and carves each talisman.

###### You need a carving knife: "\*\*\*\* You need a carving knife! \*\*\*\*".
###### It empties your hands first.

## Settings
### YAML Settings
```yaml
crafting_container: backpack
crafting_items_in_container:
- carving knife
shaping_belt:
```
| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| crafting_container          | backpack | Where your carving knife is. |
| crafting_items_in_container |          | Which crafting tools are kept in the container. |
| shaping_belt                |          | A toolbelt for the knife. Without it, your `engineering_belt`. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _number_ | How many talismans to make, 1 to 3. Without it, 1. More than 3: "\*\*\*\*Cannot get more than 3 at a time!\*\*\*\*". |

## Usage
`;fir`

`;fir 3`
