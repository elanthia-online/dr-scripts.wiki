## Description
Makes one remedy from start to finish. It looks up the recipe in `base-recipes.yaml`, and for each herb the recipe needs that you don't have, forages 25 and prepares them with [Alchemy](https://github.com/elanthia-online/dr-scripts/wiki/Alchemy-Settings). Then it runs [Remedy](https://github.com/elanthia-online/dr-scripts/wiki/Remedy-Settings) to make it: from your book, or from the recipe's instructions for an instructions recipe.

###### If Remedy doesn't leave the remedy in your hands, it says "CreateRemedies: remedy did not leave _recipe_ (_noun_) in hand. Stopping."
###### Red and blue flowers are used dried and crushed.

## Settings
### YAML Settings
None of its own. It uses your [Alchemy](https://github.com/elanthia-online/dr-scripts/wiki/Alchemy-Settings) and [Remedy](https://github.com/elanthia-online/dr-scripts/wiki/Remedy-Settings) settings, and with `tools`, your `alchemy` toolset in [Clerk Tools](https://github.com/elanthia-online/dr-scripts/wiki/Clerk-Tools-Settings).

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| _recipe_   | **Required.** The recipe, or part of its name. |
| tools      | Get your alchemy tools from the clerk first with `;clerk-tools alchemy get`, and give them back after. |
| _catalyst_ | The catalyst to use. Without it, a coal nugget. |
| debug      | Show debug messages. |

## Usage
`;create_remedies blister`

`;create_remedies blister tools`
