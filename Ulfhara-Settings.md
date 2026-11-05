## Description
Does Zukir's tasks in Ulf'hara Keep. Plain `;ulfhara` walks to Zukir, hands in a finished task, runs `;tendme`, and asks for a new task, which it then does: resupplying allies, opening combination locks, healing the wounded, hunting the invaders, finding missing people, disarming traps, or recovering treasure. Name a task to do just that one.

###### For hunting tasks it pauses and unpauses Combat Trainer, or Stabbity for Thieves.
###### Boxes are disarmed and picked at your `picklevel`, using your `pick` settings' thresholds. Empaths heal with the Heal or Regenerate in their `healing` waggle set.
###### Loot on your `ignoreloot` list is left behind; rare gems go in your `raregemcontainer`.

## Settings
### YAML Settings
```yaml
ulfhara:
  picklevel: careful
  raregemcontainer: laundry bag
  ignoreloot:
  - chanfron
  - saddlebag
```
| Setting          | Default | Purpose |
|------------------|---------|---------|
| picklevel        | careful | How to disarm and pick boxes, e.g. `quick`, `normal` or `careful`. |
| raregemcontainer |         | Where to put rare gems. |
| ignoreloot       |         | Loot to leave behind. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| task     | Hand in and get a task (what it does without an argument). |
| supply   | The ally resupply task. |
| combo    | The combination lock task. |
| healing  | The healing task. |
| hunting  | The hunting task (or `kill`). |
| missing  | The missing person task (or `person`). |
| disarm   | The trap disarm task (or `trap`, `pick`). |
| recovery | The treasure recovery task (or `treasure`, `search`). |

## Usage
`;ulfhara`

`;ulfhara combo`
