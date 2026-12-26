## Description
Enchants one artificing item from its recipe, or from instructions: it studies the recipe, puts the base item on a brazier, waves a fount at it, imbues it, then scribes sigils until it's done, handling each step the game asks for along the way.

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
* **A fount**, unless the item you're making is a fount. It checks before anything goes on the brazier, and stops without one.
* **Sigil-scrolls** for the sigils the recipe asks for. When the game asks for a sigil, it takes your `<type> sigil` scroll, studies it and traces it. If you don't have that scroll, it stops.
* **The recipe**: your `master_crafting_book`, or an artificing book from your `enchanting_belt` or `crafting_container`. With the `instructions` form (see Argument Settings), it studies the instructions instead, and puts them back afterwards unless the game throws them away.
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
If you have an `imbue` waggle set with an `Imbue` entry, it casts Imbue on the item, and casts again if the cast fails. Otherwise it waves your imbuement rod (or wand) at the item, and waves again if the streams collide. Either way, it stops after 5 failures.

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
- **When it's done,** your tools are put away. The game sets the finished item at your feet, and it picks it up and leaves it in your hand, marked if `mark_crafted_goods` is on. It puts the fount away too, unless its last use went into the item. Then it says `The <fount> was used up and is gone.`
- **When it stops.** It stops with a bold `Enchant:` message saying why. Anything already on the brazier stays there, so `;enchant resume <noun>` can carry on once you've fixed the problem. It stops when:
  - you have no fount (checked before it starts);
  - it can't get the base item, or the base item won't go on the brazier, including `You have no idea how to craft ... from this.` when that item can't make the recipe;
  - waving the fount at the item doesn't work;
  - the instructions can't be studied;
  - the game asks for a sigil you have no scroll for;
  - a step can't work, because a tool isn't in your hand or the brazier isn't out (`You jot down some notes...`);
  - a step gets no reply 3 times in a row;
  - imbuing fails 5 times;
  - the item still isn't finished after 150 scribing steps.

### Argument Settings

| Argument    | Purpose |
|-------------|---------|
| chapter     | Required. The recipe's chapter number. |
| recipe      | Required. The recipe name, in double quotes if it's more than one word. |
| noun        | Required. The finished item's noun, in double quotes if more than one word, e.g. `"small brazier"`. |
| base_noun   | Optional. The base item's noun, if it differs from the finished item. For example, a short pole becomes a loop once it's on the brazier. |
| resume _noun_ | Continue the item already on your brazier. It checks what the item needs next. If that's scribing, it scribes on. If it's an imbue, it waves a fount at the item first (unless one is already on the brazier), imbues, then scribes to the end. |
| instructions _name_ _noun_ [_base_noun_] | Craft from instructions instead of the book; no chapter is needed. _name_ is the name on the instructions, in double quotes if it's more than one word: `"virga wand"` for virga wand instructions. _noun_ is the finished item's noun, which may be the base item's, such as `rock` for a spongestone. _base_noun_ works as above. |

## Usage
`;enchant 2 "a radiant trinket" totem`

`;enchant 5 "oval augmenting loop" loop pole`

`;enchant resume totem`

`;enchant instructions spongestone rock`

`;enchant instructions "virga wand" wand`
