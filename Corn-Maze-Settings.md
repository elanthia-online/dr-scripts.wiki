## Description
For Hollow Eve: smashes shells for prizes, over and over. It grabs a shell, breaks it, and sorts what's inside: junk on your `hollow_eve_junk` list goes in the bucket, and everything else into your `hollow_eve_loot_container` (it coils ropes first). When a shell explodes, it runs `;tendme`.

###### Out of money, it withdraws 3 platinum and carries on.
###### It stops when you're bleeding or below half health, too injured ("\*\*\* You are too injured to play! Go get some healing! \*\*\*"), or when a prize won't fit (it beeps).

## Settings
### YAML Settings
```yaml
hollow_eve_loot_container:
- backpack
hollow_eve_junk:
- apple
- cake
```
| Setting                   | Default                       | Purpose |
|---------------------------|-------------------------------|---------|
| hollow_eve_loot_container | backpack                      | Where to keep your prizes: a container, or a list to try in turn. |
| hollow_eve_junk           | a long list (see `base.yaml`) | What to put in the bucket. Your list replaces the default. |

### Argument Settings
None.

## Usage
`;smash-shells`
