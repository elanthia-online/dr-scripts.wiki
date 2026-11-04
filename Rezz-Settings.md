## Description
For Clerics: resurrects dead players. Give a name, or it finds every body in the room. For each one it PERCEIVEs them, casts Vigil if the body is decaying, and Rejuvenation until their memories are protected. Then it casts Resurrection, INFUSEs it until it finds the player's spirit in the Void, and raises them.

###### It skips anyone who's alive ("\*\*\* _name_ is already alive, dumbass! \*\*\*"), a Necromancer, or someone with no favors.
###### If it hasn't found the spirit after 15 infusions, it asks whether to keep going: `;send yes` or `;send no`. If you give up, it whispers to the player that they need more favors.
###### If the body is too badly broken to raise, it says so out loud: "_name_ still needs healing."
###### At the end it says how much mana it took to find the spirit, and how long it all took.

## Settings
### YAML Settings
```yaml
waggle_sets:
  rezz:
    Resurrection:
      abbrev: rezz
      mana: 30
    Rejuvenation:
      abbrev: rejuv
      mana: 20
osrel_no_harness: false
```
| Setting           | Default | Purpose |
|-------------------|---------|---------|
| waggle_sets: rezz |         | Your Resurrection and Rejuvenation spells. Without them it uses the spells' minimum mana from `base-spells.yaml`, and says so. |
| osrel_no_harness  | false   | Infuse without harnessing mana first. |

* It infuses less while your mana is low: all of the Resurrection spell's `mana` at 61 mana or more, down to a fifth of it below 20.
* Vigil, Soul Bonding and the quick Rejuvenation before raising use fixed mana (20, 3 and 10).

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _player_ | Who to resurrect. The start of their name is enough. Without it, every body in the room. |

## Usage
`;rezz`

`;rezz Someone`
