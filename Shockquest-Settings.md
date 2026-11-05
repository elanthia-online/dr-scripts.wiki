## Description
For Empaths: does the shock quest (see the [walkthrough](https://elanthipedia.play.net/Shock_quest_walkthrough)). Without a vela'tohr seed, it asks Nadigo for one. Then it walks a route of outdoor spots and MEDITATEs on the seed at each. After each bond, it waits out the seed's cooldown, about an hour, in the spot or in its safe room. Once the seed is full, it takes it back to Nadigo.

###### If the seed is still processing, or you can't concentrate, it waits 2 minutes and tries the same spot again, up to 10 times. Spots that won't work (you've been there, it's too near the tainted vela'tohr, or nothing happens) are skipped.
###### If it runs out of spots first: "Ran out of meditation spots before the seed was full." Progress is kept on the seed, so run it again later, or add spots.
###### If Nadigo says it's too soon: "You cannot start this quest again so soon - exiting."
###### Anyone else: "Wait... You're no Empath! Bye!"

## Settings
### YAML Settings
```yaml
shockquest_meditation_spots:
- room: 8741
  safe: 4105
- room: 4111
shockquest_cooldown_seconds: 3780
shockquest_retry_interval_seconds: 120
shockquest_max_retries: 10
```
| Setting                           | Default          | Purpose |
|-----------------------------------|------------------|---------|
| shockquest_meditation_spots       | 8 built-in spots | The route. Each spot has a `room`, and a `safe` room to wait in if the spot isn't safe. Spots must be in different areas. |
| shockquest_cooldown_seconds       | 3780             | How long to wait after each bond. |
| shockquest_retry_interval_seconds | 120              | How long to wait before trying a spot again. |
| shockquest_max_retries            | 10               | How many times to retry a spot, or to ask Nadigo. |

### Argument Settings
None.

## Usage
`;shockquest`
