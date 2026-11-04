## Description
For Moon Mages: opens a moongate to another player, or teleports to them. It casts your `gate` waggle set, focuses a moonbeam on a moon that's up, shifts it, casts Clear Vision, LOCATEs the player and gestures the moon at them, then casts Moongate (or Teleport) with the mana from DISCERN. If you have `;lnet` running, it chats to the player as it goes ("Lets try to gate!", "found you!", "Moongate should be open!").

###### It needs a moon that's up for at least 8 more minutes, from moonwatch. If moonwatch isn't running, it starts it. With no moon: "No moons, no gates!"
###### If the moon sets before it's done: "_moon_ is no longer visible. Try again!"
###### It casts Focus Moonbeam and Clear Vision at 1 mana without waiting for them to be fully prepared. The script expects you to have the Raw Channeling feat.

## Settings
### YAML Settings
```yaml
waggle_sets:
  gate:
    Psychic Shield:
      abbrev: psy
      mana: 10
```
| Setting           | Default | Purpose |
|-------------------|---------|---------|
| waggle_sets: gate |         | Buffs to cast first, with `;buff gate`. |

Shift Moonbeam is cast at 25 mana unless it has more than 6 minutes left, and LOCATE at 25 mana. Clear Vision is skipped while it has more than 4 minutes left.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _player_ | **Required.** Who to gate to. |
| release  | Release the moongate once the player comes through. |
| teleport | Teleport to the player instead of opening a moongate. |

## Usage
`;gate Someone`

`;gate Someone release`

`;gate Someone teleport`
