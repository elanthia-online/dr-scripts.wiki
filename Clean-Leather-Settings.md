## Description
Turns rawhides (or bones) into cleaned material. For every matching hide in your source container, it SCRAPEs it with your scraper until it's clean, POURs preservative on it, and puts it in your storage container. Hides use tanning lotion in your `outfitting_room`; bones use bleaching solution in your `engineering_room`.

###### It counts the preservative you have first, and buys more bottles (30 uses each) from your town's tailoring or shaping supply shop if you'll run short.
###### Before scraping, it casts the `scraping` set in your `waggle_sets`, if you have one. When it's done: "Done with all _animal_ _hide_s."

## Settings
### YAML Settings
```yaml
crafting_container: backpack
crafting_items_in_container:
- scraper
outfitting_belt:
outfitting_room: 1234
engineering_room: 5678
force_crafting_town:
```
| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| crafting_container          | backpack | Where your scraper and preservatives are. |
| crafting_items_in_container |          | Which crafting tools are kept in the container. |
| outfitting_belt             |          | A toolbelt for the scraper. |
| outfitting_room             |          | Where to clean hides. |
| engineering_room            |          | Where to clean bones. |
| force_crafting_town         |          | The town to shop in, instead of your `hometown`. |

### Argument Settings
`;clean-leather <source> <animal> <hide> <storage> [speed] [applications]`

| Argument                 | Purpose |
|--------------------------|---------|
| _source_                 | **Required.** The container the rawhides are in. |
| _animal_                 | **Required.** The animal they came from, e.g. `troll`. |
| _hide_                   | **Required.** Their noun, e.g. `skin`, `pelt` or `bones`. |
| _storage_                | **Required.** Where to put the cleaned results. It can't be the same as the source. |
| normal, quick or careful | How to scrape. Without it, normal. |
| _number_ or max          | How many times to apply preservative to each, or `max` for 6. Without it, once. It stops early once more would damage it. |
| debug                    | Show debug messages. |

## Usage
`;clean-leather backpack troll skin rucksack quick`

`;clean-leather bundle kobold bones haversack max`
