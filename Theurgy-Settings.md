## Description
For Clerics: trains Theurgy with communes and rituals. It PRAYs to your `favor_god`, buys any supplies you're short of, and fills your `water_holder` with holy water if it's empty. Then it does rituals, one after another, until your Theurgy mindstate reaches `theurgy_exp_threshold` or it runs out of rituals. Whenever the game says you can commune again, it does a commune in between. At the end it sends COMMUNE.

###### Each ritual is done at most once a run, in the order of the table below. Rituals whose supplies you don't have and can't buy in town are left out.
###### It uses your `fang_cove_override_town` or `hometown`. Crossing has every ritual; Shard, Ratha, Riverhaven, Aesry, Hibarnhvidar and Boar Clan have some (see `base-theurgy.yaml`). Elsewhere, only rituals that need no spot in town are left: pray_badge and clean_anloral, plus the altar rituals if you use a prayer mat.
###### It makes sure you carry enough for the supplies, plus 300 coppers.
###### Before it casts Bless or Glythtide's Gift, it deals with any research project: one at least 60% done gets a few minutes to finish; any other, it cancels, and starts a new project of the same kind afterwards.
###### If there's an NPC at the sirese seed spot that isn't in your `ignored_npcs`, it stops; it takes it for an invasion.

#### Rituals
| Ritual          | Needs                                                   | What it does |
|-----------------|---------------------------------------------------------|--------------|
| tithe           | `tithe: true`, an almsbox in town                       | Runs [Tithe](https://github.com/elanthia-online/dr-scripts/wiki/Tithe-Settings). |
| study_wall      | Crossing, 30th circle, no cyclic spell up               | Pulls the candlestick and studies the wall behind it. |
| refectory       | Crossing                                                | Meditates in the refectory. |
| carve_bead      | Engineering over 140, `immortal_aspect`, Bless          | Runs [Carve Bead](https://github.com/elanthia-online/dr-scripts/wiki/Carve-Bead-Settings). |
| sirese_seed     | holy water                                              | Gathers a sirese seed, plants it and sprinkles holy water on it. |
| bathe           | Crossing or Ratha, and the bath herbs                   | Bathes, rubbing sage and lavender in Crossing, or chamomile and lavender in Ratha. |
| pray_badge      | a pilgrim's badge                                       | Prays on your badge. |
| meditate_bead   | an altar, `immortal_aspect`, a prayer chain with beads  | Kneels at the altar and meditates on your prayer chain. |
| clean_altar     | an altar, holy water                                    | Cleans the altar with holy water. |
| recite_prayer   | an altar                                                | Recites a prayer at the altar. |
| kiss_altar      | an altar or prayer mat                                  | Kneels and kisses it. **Not in the default whitelist.** |
| dance           | an altar or prayer mat, 10th circle                     | Dances before it. |
| incense         | an altar or prayer mat, incense, flint, `flint_lighter` | Lights incense and waves it. |
| wine            | an altar or prayer mat, wine, Bless                     | Blesses the wine and pours it out. |
| clean_anloral   | holy water                                              | Cleans your anloral pin of your last favor's aspect, if it's dusty. |
| embarass_myself | golden parchment                                        | INVOKEs the parchment in your `safe_room`. **Blacklisted by default.** It STOWs the parchment afterwards, rather than putting it back in your `theurgy_supply_container`. |

"An altar" means your town's temple altar. With a prayer mat, meditate_bead, clean_altar and recite_prayer aren't done, and the others use the mat, unrolled in your `theurgy_prayer_mat_room`.

#### Communes
| Commune   | Needs                                                    | What it does |
|-----------|----------------------------------------------------------|--------------|
| Eluned    | 4th circle, Outdoorsmanship over 20, a dirt spot in town | Forages dirt and communes, filling your `water_holder` with holy water. |
| Tamsine   | 3rd circle, holy water                                   | Sprinkles you with holy water and communes. |
| Kertigen  | 9th circle, holy oil, or oil and Bless                   | Sprinkles you with holy oil and communes. |
| Truffenyi | 61st circle, taffelberries or Glythtide's Gift           | Offers taffelberries, or a drink from Glythtide's Gift, and communes. **It drops the favor orb you get.** |

## Settings
### YAML Settings
```yaml
theurgy_exp_threshold: 33
communes:
- Eluned
- Kertigen
- Tamsine
- Truffenyi
theurgy_whitelist:
- tithe
- pray_badge
- clean_altar
- incense
theurgy_blacklist:
- embarass_myself
theurgy_supply_levels:
  incense:
    min: 5
    target: 20
theurgy_supply_container: backpack
water_holder: chalice
flint_lighter: sword
immortal_aspect: boar
favor_god: Hodierna
theurgy_use_prayer_mat: false
prayer_mat: mat
prayer_mat_container: backpack
theurgy_prayer_mat_room: 1234
```
| Setting                  | Default                              | Purpose |
|--------------------------|--------------------------------------|---------|
| theurgy_exp_threshold    | 33                                   | Stop once your Theurgy mindstate reaches this. `0` does every ritual. |
| communes                 | Eluned, Kertigen, Tamsine, Truffenyi | Which communes to do. |
| theurgy_whitelist        | every ritual but kiss_altar          | Only do these rituals. An empty list allows them all. |
| theurgy_blacklist        | embarass_myself                      | Never do these rituals. It wins over the whitelist. |
| theurgy_supply_levels    |                                      | Per supply: restock when you have fewer than `min`, buying up to `target`. Both are 1 if you leave them out. Incense counts uses, 10 to a bundle; oil counts 5 to a bottle. |
| theurgy_supply_container | backpack                             | Where your supplies are: holy water, oil, incense, flint, wine, herbs, taffelberries, parchment. |
| water_holder             |                                      | What holds your holy water. Needed for every holy water ritual and commune. |
| flint_lighter            |                                      | What you strike your flint with, e.g. a sword. Needed for incense. |
| immortal_aspect          |                                      | Your aspect, for carve_bead and meditate_bead. |
| favor_god                | Hodierna                             | The immortal it prays to first. |
| theurgy_use_prayer_mat   | false                                | Use a prayer mat instead of the temple altar. |
| prayer_mat               |                                      | Your prayer mat. |
| prayer_mat_container     |                                      | Where your mat is. Without it, your `theurgy_supply_container`. |
| theurgy_prayer_mat_room  |                                      | The room to unroll your mat in. |
| tithe                    | false                                | Allows the tithe ritual. |
| safe_room                | 851                                  | Where to invoke the parchment. |

### Argument Settings
None.

## Usage
`;theurgy`

#### Crossing Training
List `Theurgy` in your `crossing_training`. It runs `;theurgy` to train it.
