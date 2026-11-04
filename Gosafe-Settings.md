## Description
Walks to your `safe_room`. First it empties your hands and picks up anything at your feet. Use it in the `before` and `after` lists of your hunts, or in T2, where a YAML anchor for the room doesn't work.

## Settings
### YAML Settings
```yaml
safe_room: 851
```
| Setting   | Default | Purpose |
|-----------|---------|---------|
| safe_room | 851     | Where to go. |

### Argument Settings
None.

## Usage
`;gosafe`

#### T2
```yaml
t2_after_shutdown:
- gosafe
- sell-loot
- gosafe
```
That's T2's default.
