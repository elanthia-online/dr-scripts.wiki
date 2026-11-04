## Description
For Warrior Mages: builds up your elemental charge. It walks to your `elemental_charge_room` and summons admittance until your elemental charge is at `elemental_charge_minimum_level` or more.

## Settings
### YAML Settings
```yaml
elemental_charge_room: 1234
elemental_charge_minimum_level: 6
```
| Setting                        | Default | Purpose |
|--------------------------------|---------|---------|
| elemental_charge_room          |         | **Required.** Where to charge. Without it: "charge-elemental-charge: elemental_charge_room is not set in your YAML profile." |
| elemental_charge_minimum_level | 6       | The elemental charge level to stop at. |

### Argument Settings
None.

## Usage
`;charge-elemental-charge`

#### Hunting Buddy
Run it before a hunt:
```yaml
hunting_info:
- :zone: rock_trolls
  :duration: 30
  before:
  - charge-elemental-charge
```
