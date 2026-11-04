## Description
Releases every cyclic spell you have up. It checks your active spells against the cyclic spells in `base-spells.yaml` and RELEASEs each one.

## Settings
### YAML Settings
None.

### Argument Settings
None.

## Usage
`;release_cyclic`

#### Hunting Buddy
Run it after a hunt:
```yaml
hunting_info:
- :zone: rock_trolls
  :duration: 30
  after:
  - release_cyclic
```
