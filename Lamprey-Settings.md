## Description
For Hollow Eve: plays the lamprey trough. It bites a lamprey out of the trough and sorts what it gets: junk on your `hollow_eve_junk` list goes in the trash, and everything else into your `hollow_eve_loot_container`. It plays again until it gets a lamprey or a prize, then stops, since you then have to wait 10 minutes.

###### If you played too recently: "\*\*\* You will need to wait 10 minutes to play again! \*\*\*"
###### If an item won't fit, it beeps and stops.

## Settings
### YAML Settings
```yaml
hollow_eve_loot_container:
- backpack
hollow_eve_junk:
- apple
- cake
worn_trashcan: bin
worn_trashcan_verb: put
```
| Setting                   | Default                       | Purpose |
|---------------------------|-------------------------------|---------|
| hollow_eve_loot_container | backpack                      | Where to keep your winnings: a container, or a list to try in turn. |
| hollow_eve_junk           | a long list (see `base.yaml`) | What to throw away. Your list replaces the default. |
| worn_trashcan             |                               | A trash container you wear. |
| worn_trashcan_verb        |                               | The verb for your worn trash container. |

### Argument Settings
None.

## Usage
`;lamprey`
