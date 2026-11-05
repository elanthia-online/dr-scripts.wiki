## Description
Files your new collectible cards. It takes each card from your `fresh` bag and adds it to your collector's case with CARDS ADD. Cards you already have go in your `duplicates` bag. At the end it shows CARDS COUNT and puts the case in your duplicates bag.

## Settings
### YAML Settings
```yaml
card_bags:
  fresh: pouch
  duplicates: sack
```
| Setting               | Default | Purpose |
|-----------------------|---------|---------|
| card_bags: fresh      |         | **Required.** Where your new cards are. |
| card_bags: duplicates |         | **Required.** Where duplicates go, and where you keep the collector's case. |

### Argument Settings
None.

## Usage
`;card-collector`
