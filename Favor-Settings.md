## Description
Gets you a favor orb. Plain `;favor` does your town's favor puzzle: it walks to the puzzle room, PRAYs until a voice asks the name of your god, says your `favor_god`, takes the orb from the altar and goes through the arch. Then it works through each puzzle room (filling the font, lighting the candles, cleaning the altar, opening the window, picking flowers) until it's out through the last door.

`;favor <immortal>` uses that immortal's altar instead. It buys the immortal's aspect primer if you don't have one, fills your `water_holder` with holy water, cleans the altar, puts the primer on it, prays, and takes the orb.

###### It empties your hands first.
###### It works in your `favor_town`, `fang_cove_override_town` or `hometown`, the first one you've set. The puzzle is in Crossing, Shard, Riverhaven, Therenborough, Langenfirth, Hibarnhvidar, Boar Clan and Muspar'i. Crossing has an altar for every immortal; a few other towns have some (see `favor_altars` in `base-theurgy.yaml`).
###### The puzzle only knows the neutral aspects. Name another as your `favor_god` and it stops: "\*\*\*Only neutral aspects can be used with favor puzzles\*\*\*". If the gods won't hear you: "\*\*\*CANNOT GET A FAVOR YOU HEATHEN!\*\*\*"
###### Altar favors need a `water_holder` ("You must purchase a water container and set water_holder: in your yaml to use altars for favors"). It makes sure you carry 250 to 750 coppers for the primer.
###### If the town has no altar for that immortal: "No usable _Immortal_ altar in your hometown (_town_)." Then it lists the immortals it does have.

## Settings
### YAML Settings
```yaml
favor_god: Hodierna
favor_town: Crossing
water_holder: chalice
```
| Setting      | Default  | Purpose |
|--------------|----------|---------|
| favor_god    | Hodierna | The immortal to name at the puzzle. |
| favor_town   |          | The town to get favors in. Without it, your `fang_cove_override_town`, then your `hometown`. |
| water_holder |          | Altar favors: what you carry holy water in. |

### Argument Settings
| Argument   | Purpose |
|------------|---------|
| _immortal_ | Get the orb at this immortal's altar instead of doing the puzzle. |

## Usage
`;favor`

`;favor everild`

[Training Manager](https://github.com/elanthia-online/dr-scripts/wiki/Training-Manager-Settings) and [Checkfavors](https://github.com/elanthia-online/dr-scripts/wiki/Checkfavors-Settings) run it when you're below your `favor_goal`.
