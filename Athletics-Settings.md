## Description
Trains Athletics by climbing, swimming, or climbing a rope while you play music. It stops once you've gained 15 mindstates (stopping at 29 at most), or at 32 with `max`. With no settings it picks a routine for your town and Athletics ranks; the settings below choose something specific. At higher ranks some routines train Outdoorsmanship too, by collecting between climbs.

###### Before it starts, it casts your `athletics` waggle set with `;buff athletics`, unless you pass `skip_magic`.
###### However it stops, it stops climbing and stops `;performance`. When it finishes normally, it also puts away any `held_athletics_items`.
###### If it can't walk to a room it needs, it says "Athletics: could not reach room _id_. Stopping athletics training." and stops.

## Settings
### YAML Settings
#### What to train on
```yaml
athletics_town:
climbing_target:
swimming_target:
avoid_athletics_in_justice: false
```
| Setting                    | Default | Purpose |
|----------------------------|---------|---------|
| athletics_town             |         | The town whose routine to use. Without it, your `fang_cove_override_town`, then your `hometown`. |
| climbing_target            |         | A climbing practice spot from `base-athletics.yaml`, such as `segoltha_bank`, `shard_wall` or `ratha_vines`. Or `wyvern`, `undergondola`, `xalas` or `cliffs` to always use that route. |
| swimming_target            |         | A swimming route from `base-athletics.yaml`: `arthe_dale`, `lang`, `jantspyre` or `riverhaven_creek_lite`. |
| avoid_athletics_in_justice | false   | Crossing and Shard: skip the climbs that are inside justice areas. |

It uses the first of these that applies:
1. A route argument (`wyvern`, `undergondola`, `xalas` or `cliffs`), or a `climbing_target` with that name.
2. Your climbing rope, with `have_climbing_rope: true` (see Climbing rope).
3. Your `swimming_target`.
4. Your `climbing_target`.
5. Your town's routine:

| Town | Routine |
|------|---------|
| Crossing | Up to 50 ranks, swims at Arthe Dale. Below 290, climbs around town while `;performance` plays. Below 450, practices on the Segoltha bank. After that, on the Arthelun rocks (above 650 it suggests the `xalas` argument). |
| Riverhaven | Up to 300 ranks, a climbing circuit around town. After that, the Crossing routine. |
| Shard | Below 240 ranks, climbs around town. Below 540, the cliffs. Below 850, the undergondola branch. After that, the wyvern route. |
| Hibarnhvidar | Swims the Liirewsag. |
| Ratha | Up to 185 ranks, the rock gorge. After that, the deep crack, which needs 130 Stealth ("You don't meet current requirements for Ratha climbing. You need at least 130 stealth."). |

With any other town and nothing else set, it does nothing.

#### The long routes
```yaml
athletics_outdoorsmanship_rooms:
- 1234
- 5678
```
The `wyvern`, `cliffs` and `xalas` routes, and the undergondola from 540 ranks, train by walking: each round it walks to a random room from `athletics_outdoorsmanship_rooms` and collects rocks there with `;outdoorsmanship`, then goes on to the next. Pick rooms on either side of the climbs, so the walks between them cross them. Below 540, `undergondola` practices on the branch instead.

**These routes need `athletics_outdoorsmanship_rooms`. Without them it collects where you stand, trains no Athletics and never finishes.**

#### Climbing rope
```yaml
have_climbing_rope: true
climbing_rope_adjective: climbing
worn_instrument: zills
safe_room:
```
| Setting                 | Default  | Purpose |
|-------------------------|----------|---------|
| have_climbing_rope      | false    | Train by practicing on your climbing rope. |
| climbing_rope_adjective | climbing | The rope's adjective, as in `climbing rope`. |
| worn_instrument         | zills    | The instrument it plays while you climb. |
| safe_room               |          | Where it walks to practice, unless you pass `stationary`. |

**It needs both the rope and your `worn_instrument`. If either is missing, it does nothing.**

* It plays a climbing song while you climb. The song is picked from your Athletics ranks: a lament, then a psalm from 101, a tarantella from 251, a rondo from 351 and a masterful concerto from 451. When the game says the climb is too hard or too easy, it moves the song a step down or up.
* It picks the song again when your ranks move into a new band, you change `worn_instrument`, or the stored song isn't one it knows.
* If 3 climbs in a row teach no Athletics, it stops and says so, suggesting `;performance checksong` or setting a song yourself with `;vars set climbing_song=<song>`.
* If the rope has no climbing left for today, it says "Your rope is dead tired! Get a better one, you poor slob!" and stops.

#### Other settings
```yaml
held_athletics_items:
  - bolts
  - arrows
performance_pause: 3
```
| Setting              | Default | Purpose |
|----------------------|---------|---------|
| held_athletics_items |         | Items to hold while you climb, to make it harder. Ammunition works well. They're stowed again afterwards. |
| performance_pause    | 3       | Seconds to wait for `;performance` to start playing before climbing. |

### Argument Settings
| Argument     | Purpose |
|--------------|---------|
| wyvern       | Use the wyvern route (see The long routes). |
| undergondola | Use the undergondola: the branch below 540 ranks, the long route from 540. |
| xalas        | Use the xalas route in Zoluren. |
| cliffs       | Use the cliffs route. |
| stationary   | With a climbing rope, practice where you are instead of walking to `safe_room`. |
| max          | Keep training until 32 mindstates. |
| skip_magic   | Don't cast the `athletics` waggle set, and pass `skip_magic` to `;outdoorsmanship`. |
| force_buff   | Recast the `athletics` waggle set even if it's already active. |

## Usage
`;athletics`

`;athletics max`

`;athletics cliffs`

`;athletics stationary`

#### Hunting Buddy
Run it after a hunt:
```yaml
hunting_info:
- :zone:
  - zombie_stompers
  - mountain_giants
  :duration: 20
  args:
  - d0
  after:
  - athletics cliffs
```
#### Crossing Training
List it in `crossing_training`, which is in priority order from top to bottom:
```yaml
crossing_training:
- Athletics
```
#### T2
Give Athletics its own subsection. It's worth making it a priority until you have 540 Athletics, so you can take the undergondola shortcut when travelling.
```yaml
- skill: Athletics
  start: 10
  scripts:
  - athletics
```
