## Description
Keeps a list of who's online, for other scripts to use. Every minute it sends WHO FULL, hides the reply from your screen, and saves the names in `UserVars.players_online`. [Status Monitor](https://github.com/elanthia-online/dr-scripts/wiki/Status-Monitor-Settings) uses the list.

###### `;kill all` and `;pause all` don't touch it. Use `;kill playermonitor`.

## Settings
### YAML Settings
None.

### Argument Settings
None.

## Usage
`;playermonitor`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - playermonitor
```
