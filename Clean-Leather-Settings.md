## Description
Gathers and prepares herbs for alchemy. `forage` walks to where an ingredient grows and forages it until you have enough. `prepare` takes the raw herbs to a press or grinder and turns them into the prepared form. Ingredients, where they grow, and what they turn into come from `base-ingredients.yaml`. [Create Remedies](https://github.com/elanthia-online/dr-scripts/wiki/Create-Remedies-Settings) runs it for the herbs a recipe needs.

###### Foraging needs enough Outdoorsmanship for the ingredient, or it says "insufficient ranks to forage _ingredient_".
###### If the room is too cluttered to forage, it kicks the pile; if foraging there is futile, it stops.

## Settings
### YAML Settings
```yaml
alchemy_herb_storage: herb pouch
herb_container: backpack
alchemy_herb_quantity: 25
alchemy_prep_quantity: 25
alchemy_forage_type: careful
forage_override_room:
forage_override_town:
force_crafting_town:
```
| Setting               | Default | Purpose |
|-----------------------|---------|---------|
| alchemy_herb_storage  |         | **Required.** Where raw herbs go, and where prepared herbs end up. |
| herb_container        |         | Where it looks for prepared herbs when combining them. |
| alchemy_herb_quantity | 25      | How many raw herbs to have, when you don't give a number. |
| alchemy_prep_quantity | 25      | `prepare` does nothing if you already have this many prepared. |
| alchemy_forage_type   |         | Added to FORAGE: `careful` or `precise`. |
| forage_override_room  |         | A room to forage every ingredient in, if your Outdoorsmanship is high enough to find it anywhere. Without it, the ingredient's own room in your town. |
| forage_override_town  |         | The town whose press and grinder to use. |
| force_crafting_town   |         | The town to work in, instead of your `hometown`. |

* Each FORAGE gets 6 herbs, so it forages until it has at least the number you want.
* To prepare, it uses the press for an ingredient that turns into a "dried" herb, and the grinder for the rest, then combines the result into stacks.

### Argument Settings
| Argument     | Purpose |
|--------------|---------|
| _ingredient_ | **Required.** The ingredient, or part of its name. |
| forage       | Forage it. |
| prepare      | Prepare it. |
| _number_     | With `forage`: how many raw herbs to have. |
| debug        | Show debug messages. |

The `craft` argument is listed but does nothing.

## Usage
`;alchemy nemoih forage`

`;alchemy nemoih forage 50`

`;alchemy nemoih prepare`
