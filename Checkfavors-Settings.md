## Description
Keeps your favors up, between other scripts. If you have fewer than your `favor_goal`:
* With no orb for your `favor_god`, it runs `;favor` to get one.
* If your orb's sacrifice is ready, it walks to your town's favor altar and puts the orb on it, then gets another orb if you're still short.
* If your orb isn't ready yet, it does nothing.

[Training Manager](https://github.com/elanthia-online/dr-scripts/wiki/Training-Manager-Settings) does the same check itself.

###### With a `favor_saver`, it uses that instead of orbs. When the saver is "strong and steady", it takes it to the favor altar, offers it and wears it again. Until then, it makes sure the saver's auto-sacrifice is on, and stops.
###### It works in your `favor_town`, `fang_cove_override_town` or `hometown`, the first one you've set. Favor altars are in Crossing, Leth Deriel, Shard, Riverhaven, Therenborough, Langenfirth, Ratha, Hibarnhvidar, Boar Clan and Muspar'i.

## Settings
### YAML Settings
```yaml
favor_goal: 30
favor_god: Hodierna
use_favor_altars: false
favor_saver: uthamar orb
favor_town: Crossing
```
| Setting          | Default  | Purpose |
|------------------|----------|---------|
| favor_goal       |          | **Required.** Keep at least this many favors. Without it, it does nothing. |
| favor_god        | Hodierna | The immortal whose orb you use. |
| use_favor_altars | false    | Get new orbs with `;favor <favor_god>`, at an altar, instead of the puzzle. See [Favor](https://github.com/elanthia-online/dr-scripts/wiki/Favor-Settings). |
| favor_saver      |          | Your favor saver, e.g. `uthamar orb`, to use instead of orbs. |
| favor_town       |          | The town to use. Without it, your `fang_cove_override_town`, then your `hometown`. |

### Argument Settings
None.

## Usage
`;checkfavors`

#### T2
```yaml
- skill: Athletics
  start: 12
  scripts:
  - checkfavors
  - burgle start
```
#### Hunting Buddy
Run it before a hunt:
```yaml
hunting_info:
- :zone: rock_trolls
  :duration: 30
  before:
  - checkfavors
```
