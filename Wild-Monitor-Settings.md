## Description
Deals with wild mana and mana surges. It runs in the background and waits for them.
* **Wild mana** ("Excruciating pain sets your nervous system afire!"): it pauses your other scripts and keeps harnessing mana to weaken your attunement, until it's severed, then releases the mana and lets your scripts carry on. If combat-trainer is running, it retreats first, and keeps retreating afterwards until you have 40 mana again.
* **A mana surge** (a swirling vortex of light, or something slowly making its way into the area leaving destruction in its wake): it pauses your other scripts, HARNESSes SURGE, and lets them carry on.

###### It isn't stopped by `;kill all` or paused by `;pause all`; use `;kill wild-monitor`.
###### If it can't pause your scripts within 10 seconds, it says "\*\*\* WARNING: UNABLE TO PAUSE OTHER SCRIPTS! WILD-MONITOR WILL ATTEMPT TO PROCEED \*\*\*" and goes ahead anyway.

## Settings
### YAML Settings
```yaml
wild_mana_amount: 200
```
| Setting          | Default | Purpose |
|------------------|---------|---------|
| wild_mana_amount | 200     | How much to harness at a time against wild mana. Each time a harness fails, it tries a fifth less. It only harnesses while you have 40 mana or more. |

### Argument Settings
None.

## Usage
`;wild-monitor`

#### Autostart
It's meant to run all the time. Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - wild-monitor
```
