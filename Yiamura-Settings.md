## Description
Uses your yiamura and remembers when you last did each thing with it, so other scripts know when it's ready. With no argument, it shows when you last raised, pointed, observed and invoked it, and the room you raised it in.

###### When it can't be pointed yet, the game says until when; it records that, so [Mining Buddy](https://github.com/elanthia-online/dr-scripts/wiki/Mining-Buddy-Settings) knows to wait. Pointing has a 2-hour wait.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| raise    | RAISE your yiamura. |
| point    | POINT it, as [Mine](https://github.com/elanthia-online/dr-scripts/wiki/Mine-Settings) does when mining with it. |
| observe  | OBSERVE it. |
| invoke   | INVOKE it. |
| reset    | Forget all the times it remembers. |

## Usage
`;yiamura`

`;yiamura point`
