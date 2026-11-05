## Description
For Thieves: fights by backstabbing. It hides, ADVANCEs on the first creature in the room and BACKSTABs it until it's dead. Then it loots, rearms, starts your `stabbity` khri, runs Wand Watcher once, and hides again. It carries on as creatures arrive.
* If a backstab only lands a light hit, it switches between your preferred and alternate weapons for that creature.
* Creatures in `use_alternate_on` get your alternate weapon, and those in `use_thrown_on` your thrown weapon. It THROWs that (LOBs one that lodges, HURLs a bonded one) and picks it up, or INVOKEs it back, each time.
* If a creature flies out of reach, it switches to your thrown weapon: "\*\*\* Switching to thrown weapon -- add '_creature_' to your use_thrown_on setting \*\*\*"

###### If Wand Watcher is running, it stops it and runs it between fights instead.
###### Outside the arena, it leaves your `ignored_npcs` alone.
###### Your weapons must be in your `gear`.
###### `;vars set stabbity_debug=true` shows debug messages. Anyone but a Thief: "\*\*\* But you're not a thief! \*\*\*"

## Settings
### YAML Settings
```yaml
stabbity:
  weapons:
    preferred: assassin's blade
    alternate: belaying pin
    thrown: imperial spear
  use_alternate_on:
  - warcat
  - frostweaver
  use_thrown_on:
  - bat
  - gryphon
  eliminate: false
custom_loot_type: treasure
waggle_sets:
  stabbity:
  - delay hasten strike
```
**If you set `stabbity`, copy every setting into it.** Your own block replaces the whole default.

| Setting               | Default             | Purpose |
|-----------------------|---------------------|---------|
| weapons: preferred    | assassin's blade    | Your main backstab weapon. |
| weapons: alternate    | belaying pin        | Your second weapon. |
| weapons: thrown       | imperial spear      | Your thrown weapon. |
| use_alternate_on      | warcat, frostweaver | Creatures to use the alternate weapon on. |
| use_thrown_on         | bat, gryphon        | Creatures to use the thrown weapon on. |
| eliminate             | false               | In the arena, use Khri Eliminate on every fifth round. |
| custom_loot_type      |                     | What to LOOT, e.g. `treasure`. Without it, a plain LOOT. |
| waggle_sets: stabbity |                     | Khri to start between fights. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| arena    | For the Duskruin arena: fight everything, WATCH each foe to dodge its trap, and don't loot. |
| single   | Stop when there's nothing left to fight. |
| equip    | Wield your preferred weapon and stop. |
| cleanup  | Put your weapon away and stop. |
| noloot   | Don't loot. |

## Usage
`;stabbity`

`;stabbity single noloot`

`;stabbity arena`
