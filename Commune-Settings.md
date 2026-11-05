## Description
For Clerics: does one commune for you, getting it ready first: it sprinkles holy water or holy oil, waves lit incense, or forages dirt, as each commune needs. Name the commune by its immortal; the first letters are enough, e.g. `;commune k` for Kertigen.

###### Your supplies must be in your `theurgy_supply_container`: holy water in your `water_holder`, holy oil, incense and flint, jalbreth balm. If one is missing, it stops without communing.
###### Anyone else gets "Silly rabbit, communes are for clerics."
###### To train Theurgy with communes and rituals, use [Theurgy](https://github.com/elanthia-online/dr-scripts/wiki/Theurgy-Settings).

## Settings
### YAML Settings
```yaml
theurgy_supply_container: backpack
water_holder: chalice
flint_lighter: sword
```
| Setting                  | Default  | Purpose |
|--------------------------|----------|---------|
| theurgy_supply_container | backpack | Where your holy water, holy oil, incense, flint and balm are. |
| water_holder             |          | What holds your holy water. |
| flint_lighter            |          | What you strike your flint with to light incense, e.g. a sword. |

### Argument Settings
| Argument           | Purpose |
|--------------------|---------|
| tamsine            | Sprinkle yourself with holy water and commune with Tamsine. |
| eluned             | Forage some dirt and commune with Eluned, filling your `water_holder` with holy water. |
| athletics          | Rub jalbreth balm on yourself and commune, for Athletics. Add `debug` for debug messages. |
| kertigen _target_  | Sprinkle holy oil on the target and commune with Kertigen to bless it. The target is a weapon or a person; without one, it's you. |
| hodierna           | Sprinkle yourself with holy water and holy oil, and commune with Hodierna to stop your bleeding. |
| meraud             | Wave lit incense and sprinkle holy water, and commune with Meraud to raise the mana in the room. |
| truffenyi _target_ | Commune with Truffenyi to get or return a favor orb. Hold the offering, or the orb, in your right hand. With a target, it gets an orb for them; they must be kneeling. |
| carve              | Bead carving has moved to [Carve Bead](https://github.com/elanthia-online/dr-scripts/wiki/Carve-Bead-Settings). |

## Usage
`;commune eluned`

`;commune kertigen sword`

`;commune tr`
