## Description
Shows your guild's circle requirements against your skills. At the top: your circle, the TDPs you'll get at the next one, a progress bar of the ranks you've earned toward the target circle, and the skill holding you back most. Then each requirement: the circle your ranks meet, and how many more ranks the next circle needs. If you can circle, it says "\*\*\*You're ready to circle!\*\*\*".

###### Requirements come from Elanthipedia.

## Settings
### YAML Settings
```yaml
circlecheck_prettyprint: false
```
| Setting                 | Default | Purpose |
|-------------------------|---------|---------|
| circlecheck_prettyprint | false   | Show the requirements as a table, with headings. |

### Argument Settings
| Argument             | Purpose |
|----------------------|---------|
| brief, short or next | Only show the requirements you don't meet yet. |
| _circle_             | Show the requirements for this circle. |
| debug                | Show debug messages. |

## Usage
`;circlecheck`

`;circlecheck brief`

`;circlecheck 50`

[Setupaliases](https://github.com/elanthia-online/dr-scripts/wiki/Setupaliases-Settings) adds `cc` as a shortcut.
