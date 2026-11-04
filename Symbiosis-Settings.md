## Description
Makes sure your chosen symbiosis is the one you have. It PREPAREs SYMBIOSIS to see which one you get. If it's yours, it stops. If it's Chaos, it releases it, then RESEARCHes SYMBIOSIS with your chosen one until the research is done, which takes several minutes.

###### Research needs Gauge Flow. When the game asks for it, it casts the `gaf` set in your `waggle_sets` with `;buff gaf`.

## Settings
### YAML Settings
```yaml
symbiosis_setting: Resolve
waggle_sets:
  gaf:
    Gauge Flow:
      abbrev: gaf
      mana: 5
```
| Setting           | Default | Purpose |
|-------------------|---------|---------|
| symbiosis_setting |         | **Required.** The symbiosis you want, as the game names it (the word before "symbiosis"). |
| waggle_sets: gaf  |         | A waggle set with Gauge Flow in it. See [Waggle Sets](https://github.com/elanthia-online/dr-scripts/wiki/Waggle-Sets). |

### Argument Settings
None.

## Usage
`;symbiosis`
