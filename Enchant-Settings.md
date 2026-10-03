## Description
Enchants one artificing item from its recipe: it studies the recipe, puts the base item on a brazier, waves a fount at it, imbues it, then scribes sigils until it's done, handling each step the game asks for along the way.

You don't usually run it yourself: `;workorders artificing` and `;craft` run it for each item. Run it directly to make a specific item, or to `resume` one left on your brazier.

###### See [Crafting Setup](https://github.com/elanthia-online/dr-scripts/wiki/Crafting-Setup) for enchanting tools, toolbelts, buffs and getting your imbuement rod ready.

## Settings
### YAML Settings
#### Tools
```yaml
enchanting_tools:
  - brazier
  - augmenting loop
  - burin
  - imbuement rod
  - fount
enchanting_belt:
crafting_container: backpack
crafting_items_in_container:
```
Each tool is found in `enchanting_tools` by name. If one isn't listed, these names are used:

| Tool        | Found by        | Used as if not listed |
|-------------|-----------------|-----------------------|
| Brazier     | contains `brazier` | `brazier`          |
| Fount       | contains `fount`   | `fount`            |
| Loop        | contains `loop`    | `aug loop`         |
| Imbue tool  | contains `wand` or `rod` | `rod`        |
| Burin       | contains `burin`   | `burin`            |

| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| enchanting_tools            | augment loop, brazier, burin | Your enchanting tools. |
| enchanting_belt             |          | Toolbelt your tools hang on, if any. |
| crafting_container          | backpack | Where tools, the base item and the recipe book are kept. |
| crafting_items_in_container |          | Items to take only from `crafting_container`. |

###### If there's an enchanter's brazier in the room, it's used instead of your own.

#### What you need on hand
* **The base item** in `crafting_container`.
* **A fount**, unless the item you're making is a fount. Without one, the script stops.
* **Sigil-scrolls** for the sigils the recipe asks for. When the game asks for a sigil, it takes your `<type> sigil` scroll, studies it and traces it.
* **The recipe**: your `master_crafting_book`, or an artificing book from `crafting_container`.
```yaml
master_crafting_book:
```

#### Imbuing
```yaml
waggle_sets:
  imbue:
    Imbue:
      mana: 25
      cambrinth:
      - 25
```
If you have an `imbue` waggle set with an `Imbue` entry, it casts Imbue on the item and retries until the cast succeeds. Otherwise it waves your imbuement rod (or wand) at the item, retrying if the imbue fails.

#### Buffs
Before starting, it casts your `enchant` waggle set (`;buff enchant`), if you have one.
```yaml
waggle_sets:
  enchant:
```

#### Other settings
| Setting            | Default | Purpose |
|--------------------|---------|---------|
| mark_crafted_goods | false   | Mark the finished item with your stamp. |
| cube_armor_piece   |         | The item your Hollow Eve cube is attached to. It's touched before imbuing. |
| worn_trashcan / worn_trashcan_verb | | A worn trash container, used for an already-enchanted totem. |

#### How enchanting is handled
There are no settings for these; this is what to expect.
- **Prompts.** When the game asks, it focuses, meditates, pushes the sigils back with your loop, imbues again, or traces another sigil, then keeps scribing.
- **A busy brazier.** If the brazier needs cleaning or still has something on it, it cleans it and stows what was there before placing your item.
- **An already-enchanted totem** is thrown away, and it starts again with the next one.
- **A backlash.** If an imbue backlashes, it stows everything and runs `;safe-room force`.
- **When it's done,** your tools are stowed and you're left holding the finished item, marked if `mark_crafted_goods` is on.

### Argument Settings
| Argument    | Purpose |
|-------------|---------|
| chapter     | Required. The recipe's chapter number. |
| recipe      | Required. The recipe name, in double quotes if it's more than one word. |
| noun        | Required. The finished item's noun, in double quotes if more than one word, e.g. `"small brazier"`. |
| base_noun   | Optional. The base item's noun, if it differs from the finished item. For example, a short pole becomes a loop once it's on the brazier. |
| resume _noun_ | Continue the item already on your brazier: it checks what the item needs next, then imbues or scribes. |

## Usage
`;enchant 2 "a radiant trinket" totem`

`;enchant 5 "oval augmenting loop" loop pole`

`;enchant resume totem`
