## Description
Tithes at your town's almsbox. It withdraws exactly 5 silver, runs `;pay-debt`, then walks to the almsbox and puts the silver in. Paladins tithe at most every 4 hours and Clerics every 10 minutes; anyone else tithes every time it runs.

Then, for a Paladin with `pray_to_chadatru`, it prays to Chadatru at your hometown's altar, at most once an hour.

###### [Crossing Training](https://github.com/elanthia-online/dr-scripts/wiki/Crossing-Training-Settings) does the same between skills, and [Theurgy](https://github.com/elanthia-online/dr-scripts/wiki/Theurgy-Settings) runs it as a ritual. They all share the same timers.
###### Only Crossing, Shard and Ratha have an almsbox listed. Elsewhere, set `tithe_almsbox`, or it won't tithe.
###### Only Crossing and Shard have a Chadatru altar listed. Anywhere else: "\*\*\*CHADATRU PRAYER SUPPORT NOT YET IMPLEMENTED IN _town_, REMOVING CHADATRU PRAYER\*\*\*"

## Settings
### YAML Settings
```yaml
tithe: true
tithe_almsbox: 1234
pray_to_chadatru: true
```
| Setting          | Default | Purpose |
|------------------|---------|---------|
| tithe            | false   | **Required** to tithe. |
| tithe_almsbox    |         | The almsbox's room. Without it, your hometown's almsbox. |
| pray_to_chadatru | false   | Paladins: pray to Chadatru as well. |

It tithes in your `hometown`'s currency.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _name_   | Also load `<character>-<name>.yaml` on top of your setup file. |

## Usage
`;tithe`

#### Hunting Buddy
Run it after a hunt:
```yaml
hunting_info:
- :zone: rock_trolls
  :duration: 30
  after:
  - tithe
```
