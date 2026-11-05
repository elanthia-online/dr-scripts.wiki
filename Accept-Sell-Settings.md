## Description
Sells gem pouches for other players. It waits for someone to offer you a pouch, ACCEPTs it, APPRAISEs it, SELLs it, and TIPs the money back to them, whispering how much above appraisal it sold for. Then it gives them back the empty pouch. It keeps going until you stop it. Run it in a gem shop.

###### Start with empty hands, or it says "Empty your hands!" and stops.
###### If they don't take the pouch back, it goes in the bucket.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| skip     | Don't appraise: just sell, tip and hand back. |
| buy      | Buy the pouch yourself instead of selling it: TIP them half again its appraised value, and keep it. |
| dump     | Put the empty pouch in the bucket instead of handing it back. |

## Usage
`;accept-sell`

`;accept-sell dump`

The other player can hand you all their pouches with [Gpouch](https://github.com/elanthia-online/dr-scripts/wiki/Gpouch-Settings).
