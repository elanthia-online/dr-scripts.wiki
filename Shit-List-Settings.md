## Description
Keeps your own list of players to steer clear of, with a note on each. The list is a file, `<character>_shit.list`, in your Lich folder.

###### **Add someone first.** Until the file exists, listing, finding and removing fail with an error.
###### With `integrate_shit_list_with_textsubs: true`, adding a name restarts Textsubs, so it picks the name up.

## Settings
### YAML Settings
```yaml
integrate_shit_list_with_textsubs: false
```
| Setting                           | Default | Purpose |
|-----------------------------------|---------|---------|
| integrate_shit_list_with_textsubs | false   | Restart Textsubs when you add a name. |

### Argument Settings
| Argument              | Purpose |
|-----------------------|---------|
| add _name_ "_reason_" | Add a player, with your reason in quotes. |
| find _name_           | Show players whose name has this in it, with your notes. |
| rem _name_            | Take a player off the list. |
| clear confirm         | Empty the list. |

With no arguments, it shows the whole list.

## Usage
`;shit-list`

`;shit-list add Bob "steals kills"`

`;shit-list rem Bob`
