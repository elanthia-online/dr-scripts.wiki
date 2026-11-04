## Description
Trains Instinct by following scouting trails. It walks to a trail, SCOUTs it, follows it with GO TRAIL, then takes another trail back. Below 50 Instinct ranks it just HUNTs instead. It does one round trip each run.

###### Free accounts can't use trails: it stops when the game says so.

## Settings
### YAML Settings
```yaml
trail_override:
- 995
- 1032
scouting_buffs:
  spells:
  - abbrev: see
    mana: 10
```
| Setting        | Default | Purpose |
|----------------|---------|---------|
| trail_override |         | Two rooms: where the trail out starts, and where the trail back starts. Without it, it uses fixed trails picked by your Instinct ranks (see below). |
| scouting_buffs |         | Spells to cast first, as a list under `spells:`, each set up like a spell in a waggle set. |

Without `trail_override`:

| Instinct ranks | Trail out starts in | Trail back starts in |
|----------------|---------------------|----------------------|
| Below 50       | (HUNT instead)      |  |
| 50 to 84       | 995                 | 1032 |
| 85 to 599      | 991                 | 1378 |
| 600 and up     | 3476                | 4336 |

### Argument Settings
None.

## Usage
`;scouting`

For debug messages, `;vars set scouting_debug=true`.

#### Crossing Training
List `Instinct` in your `crossing_training`. It runs `;scouting`.

#### T2
```yaml
- skill: Instinct
  start: 25
  scripts:
  - scouting
```
