## Description
For Clerics: learns the Fire of Ushnish spell. It studies the cone, then goes to the Fangs of Ushnish and, over and over, finds the lava crevasse with `;bescort`, puts mobar blood in it, retreats until a viper appears, and studies the crevasse. When the study succeeds, it goes back to the cone, kneels and prays to Ushnish to learn the spell, then heads home with `;bescort` and `;gosafe`.

###### It needs mobar blood: one per try. With none: "No mobar blood - need to have at least one, but recomended at \*least\* 5." With fewer than five, it warns you and waits 20 seconds, so you can stop it.
###### If it runs out partway: "Ran out of Mobar Blood!  Headding to your saferoom!", and it leaves.
###### Waiting for the crevasse to close between tries can take a while, and praying at the cone has long roundtimes.

## Settings
### YAML Settings
None. It uses your `safe_room` to get home.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| crevasse | Skip studying the cone, and start at the crevasse. |

## Usage
`;learn-fou`

`;learn-fou crevasse`
