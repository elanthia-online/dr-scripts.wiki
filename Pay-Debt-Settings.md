## Description
Pays your debt at the debt office in your hometown, or in the nearest town of the province you name. It gets the money first: from your bank, or, if that town uses a different currency, by exchanging your hometown's coins. With `sack`, it then collects your sack of belongings from the guard house.

###### If you have no debt there, it does nothing. If you can't afford it: "\*\*\*STATUS\*\*\* Insufficient funds to pay your debt", a beep, and it stops.

## Settings
### YAML Settings
```yaml
hometown: Crossing
sell_loot_money_on_hand: 3 silver
```
| Setting                 | Default  | Purpose |
|-------------------------|----------|---------|
| hometown                | Crossing | Where to pay, when you don't name a province, and where your money is. |
| sell_loot_money_on_hand | 3 silver | After exchanging currency, it banks your coins but keeps this much. |

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| sack       | Also collect your sack of belongings from the guard house. |
| _province_ | Pay in the nearest town of this province instead: `zoluren` (Crossing, Leth Deriel), `therengia` (Riverhaven, Therenborough, Langenfirth, Muspar'i), `ilithi` (Shard), `forf` (Hibarnhvidar, Boar Clan) or `qi` (Aesry, Mer'Kresh, Ratha). |

## Usage
`;pay-debt`

`;pay-debt sack zoluren`

[Jail Buddy](https://github.com/elanthia-online/dr-scripts/wiki/Jail-Buddy-Settings) runs it when you're fined.
