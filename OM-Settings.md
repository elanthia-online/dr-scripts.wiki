## Description
For Clerics: makes your Osrel Meraud orb. If you don't have a favor orb for your `osrel_favor_god`, it gets one at that immortal's altar with `;favor <god>`. Then it walks to your `safe_room`, holds the orb, and casts your `create_om` waggle set until Osrel Meraud is up. Last, it casts your `buff_om` set.

###### If Osrel Meraud is already up, it stops: "OM already active!"
###### It tries six times, then gives up: "Couldn't cast OM successfully. Try lowering the mana."
###### Without a `create_om` set: "This script uses waggle_sets, you need a create_om. It will also buff with a buff_om set."
###### Getting an orb at an altar needs a `water_holder` and money for the primer; see [Favor](https://github.com/elanthia-online/dr-scripts/wiki/Favor-Settings).

## Settings
### YAML Settings
```yaml
osrel_favor_god: Meraud
safe_room: 851
water_holder: chalice
waggle_sets:
  create_om:
    Osrel Meraud:
      abbrev: om
      mana: 100
      cast: cast orb
  buff_om:
    Persistence of Mana:
      abbrev: pom
      mana: 150
```
| Setting                | Default | Purpose |
|------------------------|---------|---------|
| osrel_favor_god        | Meraud  | The immortal whose favor orb to use. |
| safe_room              | 851     | Where to cast. |
| water_holder           |         | For getting an orb at an altar. |
| waggle_sets: create_om |         | **Required.** Osrel Meraud, cast at the orb in your hand (`cast: cast orb`). |
| waggle_sets: buff_om   |         | The spells to cast once the orb is up. |

### Argument Settings
None.

## Usage
`;om`
