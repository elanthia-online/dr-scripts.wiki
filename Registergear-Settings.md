## Description
Registers your gear with the registrar, so it can be identified as yours. It walks to the registrar (room 14670) and goes through the curtain, then for each item in one of your gear sets it TAPs it, takes it off, REGISTERs it (twice, to confirm) and wears it again.

###### Registering costs Kronars. Without enough: "Not enough Kronars to register _item_. Skipping."
###### It skips items that are already registered, that hold or have something attached, or that can't be tapped (locked or animated).

## Settings
### YAML Settings
```yaml
gear_sets:
  standard:
  - leather gloves
  - chain shirt
  - target shield
set_name: standard
```
| Setting   | Default  | Purpose |
|-----------|----------|---------|
| gear_sets |          | **Required.** Your gear sets, the same ones [Weararmor](https://github.com/elanthia-online/dr-scripts/wiki/Weararmor-Settings) uses. |
| set_name  | standard | Which gear set to register. |

### Argument Settings
None.

## Usage
`;registergear`
