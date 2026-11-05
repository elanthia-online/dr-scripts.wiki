## Description
Spins yarn. It buys a load of the fiber you choose from your town's tailoring supply shop, finds a spinning wheel, sets it to the thickness you want, and SPINs, cleaning, turning or pushing the wheel when it needs it, until the yarn is done. Then it stows the yarn.

| Fiber  | Bundles bought |
|--------|----------------|
| silk   | 14 |
| cotton | 8 |
| linen  | 8 |
| wool   | 8 |
| burlap | 4 |

###### It makes sure you have the money first (from about 800 to 2,600 copper, depending on the fiber).
###### If every wheel is busy, it goes out the door and tries again 30 seconds later.

## Settings
### YAML Settings
```yaml
crafting_container: backpack
crafting_items_in_container:
- scissors
outfitting_belt:
force_crafting_town:
```
| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| crafting_container          | backpack | Where your scissors are. They're only used for silk. |
| crafting_items_in_container |          | Which crafting tools are kept in the container. |
| outfitting_belt             |          | A toolbelt for your scissors. |
| force_crafting_town         |          | The town to work in, instead of your `hometown`. |

### Argument Settings
| Argument    | Purpose |
|-------------|---------|
| _fiber_     | **Required.** `silk`, `cotton`, `linen`, `wool` or `burlap`. |
| _thickness_ | `fine`, `thin`, `average`, `thick`, `heavy` or `yarn`. Without it, heavy. |

## Usage
`;spin wool`

`;spin silk fine`
