## Description
Trains Scholarship, or Appraisal, by studying the art listed in `base-art.yaml`. It walks to each room in turn and STUDYs each piece, and stops when the skill reaches 30 mindstates or it has studied everything. The rooms are fixed in `base-art.yaml`; Crossing Training only uses it when your hometown is Crossing.

###### It plays `;performance noclean` while it studies, unless performance or crossing-training is already running, and stops it at the end.

## Settings
### YAML Settings
```yaml
performance_pause: 3
```
| Setting           | Default | Purpose |
|-------------------|---------|---------|
| performance_pause | 3       | Seconds to wait before starting `;performance`, so one that was just stopped can finish. |

### Argument Settings
| Argument    | Purpose |
|-------------|---------|
| scholarship | Stop when Scholarship reaches 30. This is the default. |
| appraisal   | Stop when Appraisal reaches 30. |

## Usage
`;study-art`

`;study-art appraisal`

#### Crossing Training
With Crossing as your hometown, Crossing Training trains Scholarship with `;study-art scholarship`, unless you're a Necromancer.

#### T2
```yaml
- skill: Scholarship
  start: 25
  scripts:
  - study-art
```
