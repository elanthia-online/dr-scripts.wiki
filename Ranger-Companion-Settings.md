## Description
For Rangers: looks after your wolf or raccoon companion. It whistles for your companion, then keeps watch: it pets the companion when it paces, and feeds it when it whimpers.
* A baby wolf gets milk.
* A young or full-grown wolf gets meat: it rubs your red pouch, then feeds the meat if it smells fresh.
* A raccoon gets corn: it rubs your yellow pouch, then feeds the corn.

It pauses your other scripts while it does this.

###### If you run out of food, it signals your companion to sleep and stops. Meat that has gone off, it drops first.
###### When it stops, it signals your companion to sleep and then to hunt, and unpauses all your scripts.
###### It keeps running through `;pause all`.
###### If you can't whistle for a companion, it stops. Anyone else: "\*\*\*MUST BE A RANGER\*\*\*".

## Settings
### YAML Settings
```yaml
companion_milk_storage: backpack
companion_corn_storage: backpack
```
| Setting                | Default | Purpose |
|------------------------|---------|---------|
| companion_milk_storage |         | Where to put the milk back. Without it, it STOWs it. |
| companion_corn_storage |         | Where to put the corn back. Without it, it STOWs it. |

### Argument Settings
None.

## Usage
`;ranger-companion`
