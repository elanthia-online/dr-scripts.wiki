## Description
Trains First Aid by studying the anatomy charts in your compendium or textbook. It studies the hardest charts your Scholarship allows, and stops when First Aid reaches 32 mindstates. It can train Scholarship instead, or both.

###### Unless you play a held `instrument`, it starts `;performance noclean` while it studies, and stops it at the end.
###### When it stops, it empties your hands.

## Settings
### YAML Settings
#### Your book
```yaml
compendium_type: compendium
textbook: false
textbook_type: textbook
number_of_firstaid_charts: 25
firstaid_scholarship_modifier:
performance_pause: 3
```
| Setting                       | Default    | Purpose |
|-------------------------------|------------|---------|
| compendium_type               | compendium | Your compendium's noun. |
| textbook                      | false      | Study a textbook instead of a compendium. |
| textbook_type                 | textbook   | Your textbook's noun. |
| number_of_firstaid_charts     | 25         | The most charts to study in one run. |
| firstaid_scholarship_modifier |            | Changes which charts it thinks you can read: your Scholarship ranks minus this number. Without it, your Scholarship ranks up to 100, and above 100, your ranks divided by 1.6. |
| performance_pause             | 3          | Seconds to wait before starting `;performance`, so one that was just stopped can finish. |

* Each chart in `base-anatomy-charts.yaml` needs some Scholarship. It studies the charts you can read, hardest first. With a compendium, it LOOKs at it first and only studies the charts in it. With a textbook, it tries every chart.
* For each chart, it turns to it and studies. While the game says you're "gradually absorbing" it, it studies up to 3 more times.
* If it can't get your book: "Could not get _book_, exiting."

See [First Aid Strategy](https://github.com/elanthia-online/dr-scripts/wiki/First-Aid-Strategy) for more ways to train First Aid.

#### Bleed bot
```yaml
bleed_bot: Someone
bleed_bot_room: 1234
```
| Setting        | Default | Purpose |
|----------------|---------|---------|
| bleed_bot      |         | A player who lets you tend their wounds. Instead of studying, it walks to `bleed_bot_room`, runs `;tendother <bleed_bot>` for 10 seconds, then stops. |
| bleed_bot_room |         | Where your bleed bot waits. |

### Argument Settings
| Argument    | Purpose |
|-------------|---------|
| scholarship | Stop when Scholarship reaches 32, instead of First Aid. |
| both        | Stop when First Aid and Scholarship have both reached 32. |

## Usage
`;first-aid`

`;first-aid both`

#### Crossing Training
List `First Aid` in your `crossing_training`. It runs `;first-aid` while First Aid is below 30.

#### T2
```yaml
- skill: First Aid
  start: 20
  scripts:
  - first-aid
```
First Aid has a 400-second timer in the default `exp_timers`, so T2 waits that long between runs.
