## Description
TIPs another player, working out the amount for you. Give it an amount in any denomination (`10 plat`, `5.5 gold`, or a plain number for copper), and optionally a currency. Without a currency, it uses whichever one you have the most of.

## Settings
### YAML Settings
None.

### Argument Settings
`;tip <player> <amount> [denomination] [currency]`

| Argument       | Purpose |
|----------------|---------|
| _player_       | **Required.** Who to tip. The start of their name is enough. |
| _amount_       | **Required.** A number, decimals allowed but no commas. |
| _denomination_ | `plat`, `gold`, `silver`, `bronze` or `copper`, abbreviated if you like. Without it, copper. |
| _currency_     | `kronars`, `lirums` or `dokoras`, abbreviated if you like. |

## Usage
`;tip Someone 10 plat`

`;tip Someone 2.5 gold kron`

`;tip Someone 500`
