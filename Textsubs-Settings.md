## Description
Rewrites game text as it arrives, to tell you more. Among more than a thousand substitutions, it:
* adds a number scale to graded messages, such as item quality, appraisals, damage, encumbrance and craft prestige;
* adds what you'd want to know for your guild, such as Soul State for Paladins, inner fire levels for Barbarians, how wild a room is for Rangers, or how much power an Osrel Meraud orb holds for Clerics;
* puts commas in coin amounts, and the spellbook on spell scrolls.

###### `;kill all` and `;pause all` don't touch it.
###### With `textsubs_spell_links`, start it after Spellmonitor, or Buff Watcher stops seeing your active spells. To fix that, `;kill textsubs` and start it again, or make it the last of your autostarts.

## Settings
### YAML Settings
```yaml
private_textsubs:
  Bob: Bob (friend)
herb_textsubs: false
textsubs_use_plat_grouping: false
integrate_shit_list_with_textsubs: false
textsubs_spell_links: false
```
| Setting                           | Default | Purpose |
|-----------------------------------|---------|---------|
| private_textsubs                  |         | Your own substitutions: text, and what to show instead. |
| herb_textsubs                     | false   | Show what each herb heals, e.g. `nilos (abdo-EW)`. |
| textsubs_use_plat_grouping        | false   | Group coin amounts by platinum. |
| integrate_shit_list_with_textsubs | false   | Mark the players on your [Shit List](https://github.com/elanthia-online/dr-scripts/wiki/Shit-List-Settings) with `(SL)`. |
| textsubs_spell_links              | false   | Link spells and spellbooks to Elanthipedia, in spell lists and the Active Spells window. |

### Argument Settings
None.

## Usage
`;textsubs`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - textsubs
```
