## Description
Walks to your guild leader and asks about your circle, again and again, until you've risen as far as you can. Guild leaders and their rooms come from `base-town.yaml`.

###### If you need to finish a quest first, it says "\*\*\* Unable to circle, do you need to complete a quest? \*\*\*" and stops.
###### If the guild leader isn't there: "\*\*\* Did not find _guild_ guild leader _name_. This may be an issue with Lich base-town data. \*\*\*"

## Settings
### YAML Settings
```yaml
hometown: Crossing
fang_cove_override_town:
```
| Setting                 | Default  | Purpose |
|-------------------------|----------|---------|
| hometown                | Crossing | The town whose guild leader it visits. |
| fang_cove_override_town |          | Used instead of `hometown`, if you set it. |

If the town has no leader for your guild in `base-town.yaml`, it says "Could not find a guild leader name for guild '_guild_' in town '_town_'" and stops.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _town_   | Use this town's guild leader instead, e.g. `;levelup shard`. If it can't tell which town you mean, it asks you to use the town's full name. |

## Usage
`;levelup`

`;levelup riverhaven`
