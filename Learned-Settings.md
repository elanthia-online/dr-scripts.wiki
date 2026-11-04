## Description
Shows the ranks you've gained since you logged in, or since you last reset it: each skill's gain with its rate per hour and per day, then the totals in ranks and TDPs and how long it's been counting. The skills with the biggest gains come first.

## Settings
### YAML Settings
```yaml
learned_column_count: 2
```
| Setting              | Default | Purpose |
|----------------------|---------|---------|
| learned_column_count | 2       | How many skills to show on each line. |

### Argument Settings
Give one of these, or none for every skill:

| Argument         | Purpose |
|------------------|---------|
| combat or comb   | Armor and weapon skills, plus Targeted Magic, Debilitation, Evasion and Tactics. |
| survival or surv | Survival skills. |
| magic            | Magic skills. |
| armor            | Armor skills. |
| weapons or weap  | Weapon skills. |
| lore             | Lore skills. |
| guild            | Guild skills, such as Empathy, Astrology or Backstab. |
| zero             | Also show the skills you've gained nothing in. |
| reset            | Start counting again from now. |

## Usage
`;learned`

`;learned combat`

`;learned reset`
