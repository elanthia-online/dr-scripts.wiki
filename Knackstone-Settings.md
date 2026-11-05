## Description
Casts your vote with your knackstone. It gets the knackstone out (or takes it off, if you wear it), RUBs it to see the three boons on offer this cycle, and WHISPERs it the one highest on your `knackstone_preferences` list. Then it puts the knackstone back.

###### If you've already voted this cycle: "Knackstone has already been used for this cycle."
###### It won't run while you're hidden or invisible.
###### With `slack_username`, it messages you on Slack with its choice.

## Settings
### YAML Settings
```yaml
knackstone_noun: knackstone
knackstone_container: watery portal
knackstone_worn: false
knackstone_preferences:
- bonus experience
- bonus REXP value
knackstone_debug: false
```
| Setting                | Default       | Purpose |
|------------------------|---------------|---------|
| knackstone_noun        | knackstone    | Its noun. |
| knackstone_container   | watery portal | Where it's kept. |
| knackstone_worn        | false         | You wear it instead. |
| knackstone_preferences | see below     | Boons, best first. |
| knackstone_debug       | false         | Show debug messages. |
| slack_username         |               | Your Slack name, to be told the choice. |

The default preferences, best first: bonus gem value from creatures, bonus creature swarm activity, bonus coins dropped from creatures, bonus REXP value, bonus experience, bonus scroll drop chance, bank fee removal, bonus crafting experience, bonus work order payouts, bonus item drop chance, bonus crafting prestige, bonus to treasure map drop chance.

### Argument Settings
None.

## Usage
`;knackstone`
