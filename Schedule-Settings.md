## Description
Runs commands at most once every so many minutes. Give a label for the timer, the minutes, then what [Multi](https://github.com/elanthia-online/dr-scripts/wiki/Multi-Settings) takes: a count and the commands. If the label's time isn't up yet, it skips them: "Action for timer label _label_ will be skipped until _time_".

###### Handy in hunting and training lists, for things you only want now and then.
###### The timer starts when the commands start, whether or not they work.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| _label_    | The timer's name. |
| _minutes_  | How long to wait before running them again. |
| _count_    | How many times to run the commands, as in `;multi`. |
| _commands_ | The commands, separated by commas. Scripts start with `;` or `:`. |
| help       | Show where the usage is documented. |

## Usage
`;schedule tithe, 240, 1, ;tithe`

#### Hunting Buddy
Run it after a hunt:
```yaml
hunting_info:
- :zone: rock_trolls
  :duration: 30
  after:
  - schedule repair, 360, 1, ;crossing-repair
```
