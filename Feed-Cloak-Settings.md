## Description
Feeds your living vine cloak. It tries FEED MY CLOAK where you are; if there's nothing for it to eat there, it tries your `feed_cloak_room`, then your `safe_room`. It waits until the cloak has finished eating, which can take a few minutes.

###### Without a cloak that can be fed: "You aren't wearing a cloak that can be fed." If none of the rooms work: "Unable to find a room to feed your cloak. Check your config."

## Settings
### YAML Settings
```yaml
feed_cloak_room: 1234
safe_room: 851
```
| Setting         | Default | Purpose |
|-----------------|---------|---------|
| feed_cloak_room |         | A room where your cloak can feed. |
| safe_room       | 851     | Where to try next. |

### Argument Settings
None.

## Usage
`;feed-cloak`
