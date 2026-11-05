## Description
For Hollow Eve: smashes pumpkins for prizes, over and over. It grabs a pumpkin from the vat, breaks it, puts anything on your `pumpkin_junk` list in the bucket, and stows the rest. When leeches rain down from a pumpkin, it runs `;tendme` twice, 20 seconds apart.

###### Out of money, it withdraws 3 platinum and carries on.
###### It stops when you're bleeding or below half health, when you're too injured (it walks out first), or when your containers are full.

## Settings
### YAML Settings
```yaml
pumpkin_junk:
- seed
- rind
```
| Setting      | Default | Purpose |
|--------------|---------|---------|
| pumpkin_junk |         | What to put in the bucket. Without it, it keeps everything. |

### Argument Settings
None.

## Usage
`;smash-pumpkins`
