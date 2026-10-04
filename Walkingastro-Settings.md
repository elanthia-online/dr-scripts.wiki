## Description
Trains Astrology for Moon Mages in the background while you do other things. Every few minutes, when it's safe to, it takes out your telescope, observes a constellation, and predicts from the prediction pools it builds up.

For a full Astrology session instead, see [astrology](https://github.com/elanthia-online/dr-scripts/wiki/Astrology-Settings).

**Warning: with Lich 5.15.0 or later, walkingastro doesn't currently work.** It takes your telescope out and then does nothing more. Because it only observes with empty hands, it never tries again, and the telescope stays in your hand until you stop the script. The cause is a change in how Lich reports getting the telescope. Until the script is updated, use `;astrology` instead.

###### Moon Mages only. For anyone else it stops straight away, without a message.
###### You need a telescope. Its noun must be `telescope`; `telescope_name` isn't used by this script.

## Settings
### YAML Settings
#### Options
```yaml
walkingastro:
  startup_delay:
  use_tools: false
  use_partial_pools: false
  predict_regardless_of_mindstate: false
  analyze_divination_tool: false
```
All of these go under `walkingastro:`. Left blank, each one is off.

| Setting                         | Default | Purpose |
|---------------------------------|---------|---------|
| startup_delay                   |         | Seconds to wait after starting before doing anything. |
| use_tools                       | off     | Predict with your divination bones or tool instead of PREDICT FUTURE (see Divination). |
| use_partial_pools               | off     | Predict after every successful observation, aligned to the pool that constellation feeds. When this is off, it only predicts when a pool is full. |
| predict_regardless_of_mindstate | off     | Predict even when Astrology is above 25 mindstates. This is meant for passively bonding with a divination tool; if you're doing that, leave `use_partial_pools` off. |
| analyze_divination_tool         | off     | ANALYZE your divination tool after each use. This is for logging only and gives no in-game benefit. |

#### When it observes
```yaml
walkingastro_no_use_scripts:
  - alchemy
  - astrology
  - athletics
  - bescort
  - burgle
  - buff
  - carve
  - combat-trainer
  - craft
  - enchant
  - faskinner
  - first-aid
  - forge
  - go2
  - hunting-buddy
  - mech-lore
  - performance
  - pick
  - remedy
  - safe-room
  - sew
  - shape
  - smelt
  - smith
  - steal
  - study-art
  - tinker
  - workorders
```
It tries to observe about every 3.5 minutes, or sooner when the game says "You feel you have sufficiently pondered your latest observation". It only observes when all of these are true:
* None of the scripts in `walkingastro_no_use_scripts` is running.
* Both your hands are empty.
* You can see the sky. It checks this once each time you move to a new room.

**This list comes with useful defaults. If you set your own, yours replaces the default list completely, so start from the list above and add to it.**

While it observes, your other scripts are paused. It runs `;buff walkingastro` first, so you can keep spells such as Piercing Gaze up with a `walkingastro` [waggle set](https://github.com/elanthia-online/dr-scripts/wiki/Waggle-Sets).

#### What it observes
At the moment it always centers your telescope on one of Champions, Elide, Issendar or Kirmhara, picked at random, day or night. These four feed the survival pool. The script marks this as a temporary change for the Wild Magic event, and it overrides the usual choice of constellations by circle and time of day.

If it can't see the sky, or observing hurts ("The pain is too much" or "Your vision is too fuzzy"), it puts the telescope away and waits for the next chance.

#### Predicting
* It only predicts while Astrology is at 25 mindstates or below, unless `predict_regardless_of_mindstate` is on.
* Without `use_partial_pools`, it predicts when the game says a pool is full, aligning to that pool. If it isn't sure which, it checks with PREDICT STATE ALL first.
* If a creature closes to melee or pole range during a prediction, it retreats.

#### Divination
```yaml
divination_bones_storage:
  container: bag
divination_tool:
  name: mirror
  container: bag
```
With `use_tools` on, it rolls your bones if `divination_bones_storage` is set, otherwise it uses your `divination_tool` if that's set, otherwise PREDICT FUTURE. With `use_tools` off, it always uses PREDICT FUTURE.

These settings, and `telescope_storage`, work the same way as for [astrology](https://github.com/elanthia-online/dr-scripts/wiki/Astrology-Settings); see that page for their formats.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| debug    | Show detailed messages about each observation and prediction. |

You can also turn on debug output with `;e UserVars.walkingastro_debug = true`.

## Usage
`;walkingastro`

`;walkingastro debug`

Leave it running. When it stops, it puts away your telescope and divination tool if they're in your hands.
