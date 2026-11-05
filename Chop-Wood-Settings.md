## Description
Chops the trees in the room you're in. It wields your axe and CHOPs TREE until there's nothing left, picking up the lumber you want as it goes. Then it WATCHes FOREST CAREFUL for more trees and chops those too. [Forestry Buddy](https://github.com/elanthia-online/dr-scripts/wiki/Forestry-Buddy-Settings) runs it room by room.

###### When the forest turns dangerous (an unusual smell, a monotonous buzzing, a loud cracking), it WATCHes FOREST DANGER until it's safe.
###### If you're bleeding, it runs `;safe-room`, then comes back and carries on.

## Settings
### YAML Settings
```yaml
lumber_implement: axe
lumber_use_packet: true
lumber_buddy_tree_list:
- Ash
- Bamboo
- Durian
- Mahogany
```
| Setting                | Default    | Purpose |
|------------------------|------------|---------|
| lumber_implement       | axe        | What you chop with. |
| lumber_use_packet      | true       | Put lumber straight into a deed with your deed packet, instead of carrying it. |
| lumber_buddy_tree_list | (47 woods) | The woods to pick up. The default is every wood from Ash to Yew; your own list replaces it. |

### Argument Settings
None.

## Usage
`;chop-wood`
