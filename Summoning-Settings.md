## Description
Trains Summoning by summoning a weapon and breaking it, over and over. From circle 4 it also uses PATHWAY FOCUS DAMAGE each time, to use up the elemental charge. It stops when Summoning has gone up by `summoning_target_increment` mindstates, but never past `crossing_training_max_threshold`.

###### It stows whatever is in your hands first, because breaking a summoned weapon needs your other hand empty.

## Settings
### YAML Settings
```yaml
summoning_target_increment: 17
crossing_training_max_threshold: 28
```
| Setting                         | Default | Purpose |
|---------------------------------|---------|---------|
| summoning_target_increment      | 17      | How many mindstates to gain in one run. |
| crossing_training_max_threshold | 28      | Never train past this mindstate. If you start at or above it, it does nothing. |

### Argument Settings
None.

## Usage
`;summoning`

#### T2
```yaml
- skill: Summoning
  start: 15
  scripts:
  - summoning
```
