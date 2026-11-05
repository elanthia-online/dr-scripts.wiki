## Description
Keeps a list of your spell scrolls and where they are. `search` LOOKs at every scroll in a container, READing any that haven't been read yet so they show their spell, and records each one. `list` shows everything it has recorded as a numbered table, then lets you fetch a scroll or move it to another container.

###### The list is kept between runs. Searching a container again replaces what it knew about that container.
###### For sorting scrolls into cases, see [Sort Scrolls](https://github.com/elanthia-online/dr-scripts/wiki/Sort-Scrolls-Settings) and [Stack Scrolls](https://github.com/elanthia-online/dr-scripts/wiki/Documentation-for-stack-scrolls.lic).

## Settings
### YAML Settings
```yaml
custom_scrolls:
- tablet
```
| Setting        | Default | Purpose |
|----------------|---------|---------|
| custom_scrolls |         | More nouns to treat as scrolls, as well as the ones in `base-items.yaml`. |

### Argument Settings
| Argument           | Purpose |
|--------------------|---------|
| search _container_ | Record the scrolls in this container. |
| list               | Show the recorded scrolls. Then `;send get <number>` gets that scroll, or `;send transfer <number> to <container>` moves it. |
| reset              | Forget everything recorded. |

## Usage
`;scroll-search search backpack`

`;scroll-search list`

For debug messages, `;vars set scroll_search_debug=true`.
