## Description
Binds another player's bleeding wounds, and keeps them bound. It LOOKs at the player's wounds and tends each one that's bleeding, then keeps watching: whenever their bandages come loose or fall apart, it tends that wound again. It keeps running until you stop it.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _player_ | **Required.** Who to tend. The start of their name is enough, if they're in the room. |

## Usage
`;tendother Someone`

[First Aid](https://github.com/elanthia-online/dr-scripts/wiki/First-Aid-Settings) runs it for 10 seconds on your `bleed_bot`.
