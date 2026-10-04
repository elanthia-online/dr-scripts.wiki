## Description
Fills your five Moon Mage prediction pools: survival, magic, lore, defense and offense. For each pool that isn't full, it observes, through your telescope, the constellations that feed that pool, until PREDICT STATE says you have complete understanding.

It only fills the pools; it doesn't predict. Afterwards, predict yourself or run [astrology](https://github.com/elanthia-online/dr-scripts/wiki/Astrology-Settings).

###### You need a telescope. If it can't get yours, it says "Could not get telescope. Exiting." and stops.
###### **Run it outdoors, where you can see the sky, ideally at night.** It doesn't check either. Observations that can't succeed just fail, and it moves on.

## Settings
### YAML Settings
#### Telescope
```yaml
telescope_name: telescope
telescope_storage:
  container: bag
```
| Setting           | Default   | Purpose |
|-------------------|-----------|---------|
| telescope_name    | telescope | Your telescope's noun. |
| telescope_storage |           | Where it's kept: `container: <container>`, or `tied: <item it's tied to>`. With neither, it's fetched and stowed normally. See [astrology](https://github.com/elanthia-online/dr-scripts/wiki/Astrology-Settings) for more. |

#### Buffs
```yaml
waggle_sets:
  astrology:
```
It runs `;buff astrology` at the start, and again after every successful observation. It's the same `astrology` [waggle set](https://github.com/elanthia-online/dr-scripts/wiki/Waggle-Sets) that `;astrology` uses.

#### What a run does
There are no settings for these; this is what to expect.
1. Casts your `astrology` buffs.
2. For each pool in turn (survival, magic, lore, defense, offense), it checks PREDICT STATE. If the pool is full, it says "Survival is full!" (or whichever pool) and moves on.
3. Otherwise it gets your telescope and works through that pool's list of constellations, CENTERing on each and PEERing.
4. After a successful observation, it waits for "You feel you have sufficiently pondered" (the game's observation timer), recasts your buffs, and checks the pool again.
5. If the game says "Too many futures cloud your mind", it starts again from the first pool.
6. It puts the telescope away when it's done with each pool.

* **It can take a long time.** It tries every constellation in a pool's list, whatever your circle and whatever's in the sky. For one it can't see, it waits about 15 seconds for a reply it recognizes before moving on.
* **It doesn't stop as soon as a pool is full.** It keeps working through that pool's list.
* After a successful observation that leaves the pool still not full, it starts that pool's list again. If it gets through the whole list without a successful observation, it moves on to the next pool even though that one isn't full. Run it again later, or at another time of day, for the rest.

### Argument Settings
There are no arguments.

## Usage
`;mooniefill`
