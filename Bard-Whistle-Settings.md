## Description
For Bards: trains Bardic Lore in the background with WHISTLE PIERCING. Every 30 seconds it whistles, unless your Bardic Lore mindstate is 32 or more, or Hunting Buddy or Combat Trainer is running.

###### It only runs for Bards of 18th circle or higher with fewer than 1750 ranks of Bardic Lore. For anyone else it stops at once.
###### `;kill all` doesn't stop it. Use `;kill bard-whistle`.

## Settings
### YAML Settings
None.

### Argument Settings
None.

## Usage
`;bard-whistle`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - bard-whistle
```
