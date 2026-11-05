## Description
Adds rooms to your Lich map. Give it a list of moves; it makes each one, creating the new room if the map doesn't have it, and records the way from each room to the next.

###### It only records the way forward, not the way back.
###### Unless you add `manual`, it runs `;repository checkout-mapdb` first and `;repository upload-mapdb` afterwards.
###### If a move fails: "move failed, sorry. stopping"

## Settings
### YAML Settings
None.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _moves_  | **Required.** The moves, separated by commas, in quotes: `"north, go door"`. |
| manual   | Don't check out or upload the map. |
| debug    | Show debug messages. `;vars set add_room_debug=true` does the same every time. |

## Usage
`;addroom "north, east, go door" manual`
