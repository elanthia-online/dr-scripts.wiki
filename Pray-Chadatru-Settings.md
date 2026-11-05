## Description
For Paladins: prays to Chadatru at your hometown's altar, at most once an hour. It walks to the altar, kneels and PRAYs CHADATRU.

###### **The very first time you run it, it only starts the hour;** it prays from then on. It shares its timer with [Tithe](https://github.com/elanthia-online/dr-scripts/wiki/Tithe-Settings) and Crossing Training's `pray_to_chadatru`, so if either has prayed for you before, it works straight away.
###### Only Crossing and Shard have an altar listed. Anywhere else it stops: "\*\*\*CHADATRU PRAYER SUPPORT NOT YET IMPLEMENTED IN _town_, REMOVING CHADATRU PRAYER\*\*\*"
###### For anyone else, it does nothing.

## Settings
### YAML Settings
```yaml
hometown: Crossing
```
| Setting  | Default  | Purpose |
|----------|----------|---------|
| hometown | Crossing | Whose altar to pray at. |

### Argument Settings
None.

## Usage
`;pray-chadatru`

#### Hunting Buddy
Run it before a hunt:
```yaml
hunting_info:
- :zone: rock_trolls
  :duration: 30
  before:
  - pray-chadatru
```
