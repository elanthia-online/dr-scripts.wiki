## Description
Trains Engineering by braiding grass or vines. It forages the material, braids it until a braid takes 8 seconds or more, or Engineering reaches 30 mindstates, then pulls the braid and throws it away. It was written for Mechanical Lore, which is no longer in the game.

###### It puts on your `standard` gear set, empties your hands, takes off and stows your `hand_armor`, and releases invisibility. At the end, it empties your hands and puts your hand armor back on.

## Settings
### YAML Settings
```yaml
braid_item:
hand_armor: gloves
crafting_training_spells:
  Augmentation:
    abbrev: ease
    mana: 5
```
| Setting                           | Default | Purpose |
|-----------------------------------|---------|---------|
| braid_item                        |         | What to forage and braid. Without it, grass below 110 Outdoorsmanship ranks, then vine. |
| hand_armor                        | gloves  | What to take off your hands before braiding. |
| crafting_training_spells          |         | Spells to cast while it braids, the same as the crafting scripts. When it's done, it releases your spell, mana and symbiosis. |
| worn_trashcan, worn_trashcan_verb |         | A worn trash container, for the braid and leftovers. |

* When it needs more material, it forages again, and stops if it can't find any.
* If you're in no condition to braid, it throws the material away and runs `;safe-room`.

### Argument Settings
None.

## Usage
`;mech-lore`

#### T2
```yaml
- skill: Engineering
  start: 25
  scripts:
  - mech-lore
```
