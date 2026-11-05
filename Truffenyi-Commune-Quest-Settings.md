## Description
For Clerics: does the Truffenyi commune quest, one step at a time.
* `altar`: reads the carvings on the quest's miniature altar to work out the three immortals it wants (a neutral, a light and a dark aspect). It gets each one's favor orb at their altar with `;favor <immortal>`, puts the orbs in the miniature altar and prays. It stows the murky vial you get, then runs `;safe-room` to get you healed.
* `vial`: drinks the murky vial, then sees you through the visions that follow, praying to the immortal each one shows. It drops any food you find yourself holding. When it's over, it tells you how long it took.
* `findshrine`: searches the forest near Therenborough for the hidden shrine, then does `shrine`.
* `shrine`: from the shrine, it follows the magpie, catches the weasel and frees the ox.

###### `altar` needs your `hometown` to be Crossing, the only town with an altar for every immortal. It also needs what altar favors need: a `water_holder` and money for the primers. See [Favor](https://github.com/elanthia-online/dr-scripts/wiki/Favor-Settings).
###### **The vial takes 3 hours or more.** Be somewhere safe, and do nothing else meanwhile. It waits 35 seconds before drinking, so you can still kill it. If you've already drunk the vial, run it anyway and it carries on.
###### `shrine` has to start at the shrine, or in the forest past it: "You can only start this part once you've found the shrine."

## Settings
### YAML Settings
```yaml
hometown: Crossing
water_holder: chalice
```
| Setting      | Default  | Purpose |
|--------------|----------|---------|
| hometown     | Crossing | Must be Crossing for the `altar` step. |
| water_holder |          | What you carry holy water in, for the altar favors. |

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| altar      | **One step is required.** Fill the miniature altar and get the vial. |
| vial       | Drink the vial and get through the visions. |
| findshrine | Find the shrine, then do the shrine step. |
| shrine     | Do the shrine step. |

## Usage
`;truffenyi-commune-quest altar`

`;truffenyi-commune-quest vial`

`;truffenyi-commune-quest findshrine`
