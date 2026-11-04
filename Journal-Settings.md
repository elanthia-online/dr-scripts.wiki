## Description
Writes in your journal once a day. It takes off the journal, WRITEs in it and wears it again. If it's been less than 24 hours since it last wrote, it does nothing, so it's safe to run often.

###### Without a journal it says "No journal, exiting."
###### The time of the last entry is saved between runs. It only counts a run that got "You write" from the game.

## Settings
### YAML Settings
```yaml
journal_noun: journal
```
| Setting      | Default | Purpose |
|--------------|---------|---------|
| journal_noun | journal | Your journal's noun. |

### Argument Settings
None.

## Usage
`;journal`

#### T2
Run it at the start of a session:
```yaml
t2_before_startup:
- journal
```
