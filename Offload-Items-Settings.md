## Description
Moves items from one of your containers to somewhere that isn't yours: in, on, under or behind something in the room, or into the trash. It moves everything, or only items with the noun you give. To move things between your own containers, use [Transfer Items](https://github.com/elanthia-online/dr-scripts/wiki/Transfer-Items-Settings) instead.

**Item loss may occur.** Before it starts, it warns you and pauses: unpause it with `;unpause offload-items` to go on, or kill it. When moving everything, it shows what's in the container and asks a second time. It isn't unpaused by `;unpause all`.

###### If an item won't go where you asked, it says "Unable to offload _item_ to _where_. It may not accept items, or you may need to change the preposition (e.g. 'on' vs. 'in')", puts it back, and stops.

## Settings
### YAML Settings
None.

### Argument Settings
`;offload-items <source> <preposition> <destination> [noun]`

| Argument      | Purpose |
|---------------|---------|
| _source_      | **Required.** Your container to empty. |
| _preposition_ | **Required.** `in`, `on`, `under` or `behind`. |
| _destination_ | **Required.** Where to put things, or `trash` to throw them away. |
| _noun_        | Only move items with this noun. |

## Usage
`;offload-items backpack on table`

`;offload-items backpack in trash rock`
