## Description
Opens a LichScripts window in your front end that lists your running scripts, with their arguments, and keeps it up to date. Click a script's name to pause it, or to unpause it.

###### `;kill all` and `;pause all` don't touch it. Use `;kill script-watch`.

## Settings
### YAML Settings
```yaml
script_watch_display_hidden: false
script_watch_display_arguments: true
script_watch_enable_links: true
script_watch_ignored_scripts:
- dependency
- drinfomon
- spellmonitor
- events
- skill-recorder
- moonwatch
- textsubs
script_watch_cycle_time: 5
script_watch_script_prefix: "["
script_watch_script_postfix: "]"
script_watch_script_separator: " | "
script_watch_script_argument_separator: " - "
script_watch_argument_prefix: "&lt;"
script_watch_argument_postfix: "&gt;"
script_watch_argument_separator: ", "
```
| Setting                                | Default                                                                          | Purpose |
|----------------------------------------|----------------------------------------------------------------------------------|---------|
| script_watch_display_hidden            | false                                                                            | List hidden scripts too. |
| script_watch_display_arguments         | true                                                                             | Show each script's arguments. |
| script_watch_enable_links              | true                                                                             | Make the names clickable. |
| script_watch_ignored_scripts           | dependency, drinfomon, spellmonitor, events, skill-recorder, moonwatch, textsubs | Scripts to leave out. |
| script_watch_cycle_time                | 5                                                                                | Seconds between updates. |
| script_watch_script_prefix             | [                                                                                | Text before each script's name. |
| script_watch_script_postfix            | ]                                                                                | Text after each script's name. |
| script_watch_script_separator          | " &#124; "                                                                       | Text between scripts. |
| script_watch_script_argument_separator | " - "                                                                            | Text between a script and its arguments. |
| script_watch_argument_prefix           | &lt;                                                                             | Text before each argument. It's XML, so `&lt;` shows as `<`. |
| script_watch_argument_postfix          | &gt;                                                                             | Text after each argument; `&gt;` shows as `>`. |
| script_watch_argument_separator        | ", "                                                                             | Text between arguments. |

### Argument Settings
None.

## Usage
`;script-watch`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - script-watch
```
