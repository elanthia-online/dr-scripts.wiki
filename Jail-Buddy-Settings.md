## Description
Gets you out of jail. It runs in the background, and when you're arrested it pauses your other scripts, says "\*\* DON'T PANIC JAIL BUDDY HAS YOUR BACK! \*\*", pleads when the judge asks, and deals with the sentence:
* **Innocent:** carries on.
* **A fine:** pays it with `;pay-debt` and collects the sack with your belongings.
* **The stocks:** waits until you're released.

Then it puts your belongings away and throws out the empty sack, touches your gweth if you have one, makes sure you're carrying `sell_loot_money_on_hand`, walks back to where you were arrested, and lets your scripts carry on.

###### It isn't stopped by `;kill all` or paused by `;pause all`. [Steal](https://github.com/elanthia-online/dr-scripts/wiki/Steal-Settings) starts it if it isn't running.
###### If it can't pay the fine and get your sack: "\*\*\*STATUS\*\*\* Failed to pay debt and retrieve items", a beep, and it stops.

## Settings
### YAML Settings
```yaml
guilty_plea: innocent
sell_loot_money_on_hand: 3 silver
```
| Setting                 | Default  | Purpose |
|-------------------------|----------|---------|
| guilty_plea             | innocent | How to plead: `innocent` or `guilty`. |
| sell_loot_money_on_hand | 3 silver | Money to have on you afterwards. |

### Argument Settings
None.

## Usage
`;jail-buddy`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - jail-buddy
```
