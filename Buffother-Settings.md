## Description
Casts the spells in one of your waggle sets on another player. Use it when playing by hand, for example to buff a friend before a hunt. It can walk to the room they're in first.

###### It doesn't check whether you know each spell, whether it can be cast on someone else, or whether they already have it. It casts every spell in the set, every time.
###### When it stops, it releases any mana you were holding.

## Settings
### YAML Settings
#### Waggle sets
```yaml
waggle_sets:
  friend:
    Centering:
      mana: 20
    Manifest Force:
      mana: 20
      cambrinth:
      - 20
waggle_force_cambrinth: true
```
| Setting                | Default | Purpose |
|------------------------|---------|---------|
| waggle_sets            |         | The set named on the command line holds the spells to cast. Each spell is set up as in any [waggle set](https://github.com/elanthia-online/dr-scripts/wiki/Waggle-Sets); its `cast` and `recast` values are replaced, so every spell is cast at your target. |
| waggle_force_cambrinth | true    | Always charge cambrinth for spells that list it. |

* It waits for at least 40 mana before each spell. The waggle mana and concentration thresholds aren't used.
* **A set name you don't have does nothing, without a message.**
* Spells only: a Thief's khri list or a Barbarian's ability list can't be used.

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| recipient  | Required. The player to buff. |
| set        | Required. The waggle set to cast on them. |
| _room id_  | Optional. Walk to this room first ("Tracking down _name_ in room #_id_!"). |

If the player isn't in the room, it says "_Name_ not found in room. Exiting..." and stops.

## Usage
`;buffother bobafett friend`: buff them in the room you're in.

`;buffother bobafett friend 1234`: walk to room 1234, then buff them.
