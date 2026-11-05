## Description
Runs a list of commands a number of times. Separate the commands, and the count, with commas. The count goes first or last. To run a script, start it with `;` or `:` (Genie strips semicolons, so use `:` there); `;multi` waits for each script to finish.

###### Without commas, it splits on semicolons instead.
###### **Give a count.** Without one, nothing runs.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| _count_    | How many times to run the list. |
| _commands_ | The commands, separated by commas. |
| help       | Show where the usage is documented. |

## Usage
`;multi 3, forage grass, drop grass`

`;multi 2, ;burgle start, ;wait 5`
