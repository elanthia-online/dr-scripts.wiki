## Description
Crafts a full set of starter gear to give to new characters, and puts it all in the container you name:

| Material     | Items |
|--------------|-------|
| Heavy burlap | quilted cloth shirt, pants, mask, hood and gloves |
| Heavy linen  | backpack and duffel bag |
| Steel        | bastard sword, light metal spear, bar mace, throwing spike, nightstick, metal sallet, light plate gauntlets, scale balaclava, scale gloves, ring balaclava, ring gloves and metal target shield |

It makes the steel with [Makesteel](https://github.com/elanthia-online/dr-scripts/wiki/Makesteel-Settings) and forges it with [Smith](https://github.com/elanthia-online/dr-scripts/wiki/Smith-Settings), spins and weaves the cloth with [Spin](https://github.com/elanthia-online/dr-scripts/wiki/Spin-Settings) and [Weave Cloth](https://github.com/elanthia-online/dr-scripts/wiki/Weave-Cloth-Settings), and sews with [Sew](https://github.com/elanthia-online/dr-scripts/wiki/Sew-Settings), buying padding as it goes. After each material it repairs its tools with `;workorders <discipline> repair`, and it throws the leftover steel ingot in a bucket.

###### It makes sure you have 40,000 copper on you first. It uses rooms in Crossing, and expects your crafted items to land in your backpack.

## Settings
### YAML Settings
None of its own. It uses the settings of the crafting scripts it runs.

### Argument Settings
| Argument    | Purpose |
|-------------|---------|
| _container_ | **Required.** Where to put the finished gear. |

## Usage
`;newbie-gear haversack`
