## Description
Works with your deed register. It can search it for a material, showing every line of the contents that matches, or label pages: it READs a page and WRITEs a short label on it, such as `3V 45Q - pure HCS` or `12V 60Q - 70% Copper, 30% Tin`, built from the deed's volume, quality, whether it's pure, the steel grade and the metal mix.

## Settings
### YAML Settings
```yaml
crafting_container: backpack
writing_instrument: quill
```
| Setting            | Default  | Purpose |
|--------------------|----------|---------|
| crafting_container | backpack | Where your deed register and pen are. |
| writing_instrument |          | Your pen, for labelling. |

### Argument Settings
| Argument     | Purpose |
|--------------|---------|
| _material_   | Search the contents for this. Put more than one word in quotes. |
| label _page_ | Label this page. |
| label all    | Label every page that has no label yet. |

* Steel is labelled HCS, MCS or LCS from its hardness (90, 85 or 80). Metal with no known mix is labelled "unknown mix".
* Messages: "Can't find your _item_!", "Invalid page number.", "This is not your deed register!", "This page is blank!".

## Usage
`;register iron`

`;register "yellow gold"`

`;register label 12`

`;register label all`
