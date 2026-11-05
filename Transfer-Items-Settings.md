## Description
Moves items from one of your containers to another, or into the trash: everything, or only items with the noun you give. It keeps going through a container too full for one LOOK to show, and coins go to your coin purse.

###### If an item won't fit, it says "Unable to put _item_ in your _container_. The container may be full or too small to hold the item.", puts it back, and goes on with the next.
###### If it can't get an item out (usually because your hands are full), it stops.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument      | Purpose |
|---------------|---------|
| _source_      | **Required.** The container to empty. |
| _destination_ | **Required.** The container to fill, or `trash` to throw things away. |
| _noun_        | Only move items with this noun. |

## Usage
`;transfer-items backpack haversack`

`;transfer-items backpack trash rock`
