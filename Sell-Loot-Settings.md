## Description
Sells the loot you've gathered and banks your coins. Each part only runs when you've turned it on and you're carrying something for it, and coins are banked even on a run with nothing to sell. In one run it can:
- sell tied gem pouches and skin bundles to Trader kiosks (opt-in, see [Trader kiosks](#trader-kiosks))
- sell loose gems from your gem pouch at the gemshop
- sell your skin bundle at the tannery
- sell metals and stones (nuggets, bars) at the gemshop
- sell spare runestones at the pawnshop (opt-in, see [Runestones](#runestones))
- sell harvested trap components at the locksmith (Thieves only)
- restock spare gem pouches at the gemshop
- exchange foreign coins, then deposit at the bank or tip a bankbot

###### If a feature you've turned on is missing a setting it needs, sell-loot stops before selling anything and names the missing setting.

## Settings
### YAML Settings
#### Where to sell
Sells and banks in `sell_loot_town` if it's set, otherwise in your `hometown`. The `town` argument overrides both.
```yaml
hometown: Crossing
sell_loot_town:
```

#### Gems
Opens your gem pouch, sells its loose gems at the gemshop, and closes it again. **This is on by default, and sell-loot won't run until `gem_pouch_adjective` is set.** If you don't sell loose gems this way, set `sell_loot_pouch: false`.
```yaml
sell_loot_pouch: true
gem_pouch_adjective:
gem_pouch_noun: pouch
sell_loot_skip_pouch_close: false
```
| Setting                    | Default | Purpose                                                                                        |
|----------------------------|---------|---------------------------------------------------------------|
| sell_loot_pouch            | true    | Sell the loose gems in your worn gem pouch at the gemshop.    |
| gem_pouch_adjective        | none    | Your gem pouch's adjective, e.g. `red`.                       |
| gem_pouch_noun             | pouch   | Your gem pouch's noun.                                        |
| sell_loot_skip_pouch_close | false   | Leave the pouch open after selling.                           |

A tied pouch can't be opened, so the gemshop can't sell its gems. With [Trader kiosks](#trader-kiosks) turned on, a tied worn pouch is offered to the kiosks instead (unless `sell_loot_trader_pouches: false`).

#### Spare gem pouches
Keeps a stock of empty gem pouches in `spare_gem_pouch_container`, buying more at the gemshop whenever you drop below `spare_gem_pouch_target`. This runs every time, even when there's nothing to sell.
```yaml
spare_gem_pouch_container:
spare_gem_pouch_target: 5
```
Restocking needs `gem_pouch_adjective` as well. With only the container set, sell-loot says `Spare-pouch restocking is off: set gem_pouch_adjective to enable it.` (Appraisal can use a spares container without an adjective, so this is a notice, not an error.) If the town you're selling in has no gemshop on the map, sell-loot says it can't restock there.

#### Trader kiosks
Opt-in. Sells tied gem pouches and skin bundles whole to Trader kiosks (from Prosperity in Absentia), at the markup each kiosk's owner has set. You don't need to be a Trader. Anything the kiosks won't take still goes to the gemshop or tannery as usual.
```yaml
sell_loot_trader: false
sell_loot_trader_pouches: true
sell_loot_trader_room:
sell_loot_trader_nouns:
  - kiosk
  - plinth
  - booth
  - lectern
  - pedestal
  - stand
sell_loot_minimum_markup: 0
full_pouch_container:
tie_gem_pouches: true
```
| Setting                  | Default         | Purpose                                                                                        |
|--------------------------|-----------------|------------------------------------------------------------------------------------------------|
| sell_loot_trader         | false           | Turns kiosk selling on.                                                                        |
| sell_loot_trader_pouches | true            | Set `false` to sell only bundles at the kiosks. No gem pouch is offered then: not your worn pouch, and not the ones in `full_pouch_container` (pouches you keep for appraisal training, for example). |
| sell_loot_trader_room    | none            | Room id where the kiosks are, or a list of room ids to try in order. Required when this is on. |
| sell_loot_trader_nouns   | kiosk, plinth, booth, lectern, pedestal, stand | What to look for in the room. Add a noun if a Trader has altered theirs. If your profile still lists only kiosk and plinth, the other kinds are never looked for. |
| sell_loot_minimum_markup | 0               | Lowest markup % to accept. Owners set -10 to 80. Use `-10` to sell to any kiosk.               |
| full_pouch_container     | none            | Where your tied, full gem pouches are stored.                                                  |
| tie_gem_pouches          | true            | Stored pouches are only offered when this is on.                                               |

To use kiosks in more than one room, list the rooms in the order to try them:
```yaml
sell_loot_trader_room:   # room ids holding the kiosks
  - 4652
  - 8266
```
A single id (`sell_loot_trader_room: 4652`) or a comma-separated line (`sell_loot_trader_room: 4652, 8266`) works too. If any entry isn't a room id, sell-loot stops before selling anything and says so.

It sells:
- **tied gem pouches** stored in `full_pouch_container`: every gem pouch there, whatever its adjective
- **your worn gem pouch**, if it's already tied
- **your skin bundle**, if `sell_loot_bundle` is on. sell-loot ties it first.

With `sell_loot_trader_pouches: false`, only the bundle goes to the kiosks. `sell_loot_pouch` has no say here: it's the gemshop setting.

How a run goes:
1. sell-loot walks to the first room in `sell_loot_trader_room` and studies every kiosk there to read its markup.
2. Kiosks below `sell_loot_minimum_markup` are skipped, and so is any kiosk that won't show its markup. The rest are tried richest first. If no kiosk in the room is worth selling to, or the room can't be reached, sell-loot moves on to the next room.
3. Each pouch or bundle is offered and the sale confirmed. The kiosk pays you and hands the item back.
4. When a kiosk runs out of funds partway through a pouch, the pouch moves on to the next kiosk, and the empty kiosk is skipped for the rest of the run.
5. When every kiosk in the room is out of funds and you still have something to sell, sell-loot tries the next room. After the last room, it carries on to the gemshop and tannery as usual.
6. At the end you get a summary: pouches sold, empties cleared, and anything left behind and why.

sell-loot only moves on to another room when a room has no kiosk worth selling to, or every kiosk in it has run out of funds. While kiosks there still have funds, whatever they refused (such as a pouch worth under 1 gold) isn't taken to another room.

What happens to each pouch:

| After the kiosk        | What sell-loot does                                                                                                                                           |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sold and emptied       | Goes to `spare_gem_pouch_container` until you have `spare_gem_pouch_target` spares. Extras are thrown away (see [Discarding empty pouches](#discarding-empty-pouches)). |
| Worn pouch emptied     | Put back on, ready for the next hunt.                                                                                                                         |
| Bundle emptied         | Worn again so the next hunt fills it.                                                                                                                         |
| Partly sold            | Kept. It still holds gems, so it's offered to the next kiosk and then your next trader room, and goes back in `full_pouch_container` if they're all out of funds. |
| Refused as too cheap   | Kept in `full_pouch_container`, and the run moves on to your next pouch. Kiosks won't buy anything worth under 1 gold.                                        |
| Untied                 | Left as it is. sell-loot never ties a pouch you stored: only Traders can untie, so a tie can't be undone.                                                     |
| Couldn't be read       | Left as it is, and listed in the summary.                                                                                                                     |

When in doubt, sell-loot keeps the pouch. A pouch is only treated as empty when the game says there's nothing in it.

Before you turn it on:
- `spare_gem_pouch_container` must be a different container from `full_pouch_container`. sell-loot stops with an error if they're the same, because emptied pouches would get mixed back in with full ones. With `sell_loot_trader_pouches: false` this doesn't matter, since no pouch is emptied at the kiosks.
- With `tie_gem_pouches: false`, stored pouches are skipped entirely, since none of them will be tied.
- A kiosk that runs dry needs its owner to add funds before it buys again. The summary tells you when that happened.

#### Bundles
Sells your worn bundle at the tannery, if it holds any skins. With [Trader kiosks](#trader-kiosks) turned on, the bundle is offered to the kiosks first.
```yaml
sell_loot_bundle: true
```

#### Metals and stones
Sells nuggets, bars and other metals and stones at the gemshop.
```yaml
sell_loot_metals_and_stones: false
sell_loot_metals_and_stones_container:
sell_loot_ignored_metals_and_stones:
autoloot_container:
autoloot_metals:
```
| Setting                               | Default                   | Purpose                                                                                     |
|---------------------------------------|---------------------------|---------------------------------------------------------------------------------------------|
| sell_loot_metals_and_stones           | false                     | Turns metal and stone selling on. You may also want `nugget` and `bar` in `loot_additions`. |
| sell_loot_metals_and_stones_container | none                      | The container to sell from. Can be one container or a list. Required when this is on.       |
| sell_loot_ignored_metals_and_stones   | rare metals and stones    | Metals and stones NOT to sell. The full list of names is in `data/base-items.yaml`.         |
| autoloot_container                    | none                      | Your autoloot container.                                                                    |
| autoloot_metals                       | none                      | Set to `true` to also sell metals and stones from `autoloot_container`.                     |

Names in `sell_loot_ignored_metals_and_stones` match whole words, so `tin` doesn't protect `platinum`.

#### Runestones
Opt-in. Sells spare runestones from your loot container at the pawnshop, keeping any your spells use.
```yaml
sell_loot_runestones: false
sell_loot_runestones_container:
sell_loot_runestones_keep_count: 0
sell_loot_ignored_runestones:
runestone_storage: backpack
```

| Setting                         | Default  | Purpose                                                                               |
|---------------------------------|----------|---------------------------------------------------------------------------------------|
| sell_loot_runestones            | false    | Turns runestone selling on.                                                           |
| sell_loot_runestones_container  | none     | The container to sell from. Can be one container or a list. Required when this is on. |
| sell_loot_runestones_keep_count | 0        | How many of each mineral to keep in each container. `0` sells them all.               |
| sell_loot_ignored_runestones    | none     | Minerals NOT to sell, e.g. `quartz`. `base.yaml` lists all 25 with their spells.      |
| runestone_storage               | backpack | Where your casting runestones are kept. sell-loot never sells from it.                |

What it sells and what it leaves:
- Only plain runestones of the 25 recognised minerals, like `quartz runestone`. Anything else in the container is left alone.
- Minerals your settings use are never sold: any named in `runestone_name`, `waggle_sets`, `buff_spells`, `offensive_spells` or `restock`.
- If a marked runestone (`... marked with a symbol for ...`) shares the container, no runestone of that mineral is sold from it, since getting a plain one could pick up the marked stone.
- A container that matches `runestone_storage`, even with a shortened adjective (`zill pouch` for `zillinen pouch`), is skipped with a warning. If every container matches, no runestones are sold.
- Runestones go to the pawnshop in the town you're selling in. If that town has no pawnshop on the map (Fang Cove, for one), sell-loot says so and keeps them.

#### Trap components
Thieves only. Removes your component container, sells the harvested traps in it to the locksmith in one go, and wears the container again. If other players are in the shop, it waits up to about 25 seconds for them to leave.
```yaml
sell_loot_traps: false
pick:
  component_container:
component_container:
sort_auto_head: true
```
| Setting                  | Default | Purpose                                                                 |
|--------------------------|---------|-------------------------------------------------------------------------|
| sell_loot_traps          | false   | Turns trap selling on. You likely also want `harvest_traps` set.        |
| pick: component_container | none   | The container holding your traps. Checked first.                        |
| component_container      | none    | Used when `pick: component_container` isn't set.                        |
| sort_auto_head           | true    | Runs `sort auto head` after putting the container back on.              |

#### Banking
sell-loot only walks to the bank when you're carrying more than `sell_loot_money_on_hand`, or any foreign coins. It exchanges foreign coins into the local currency first, then deposits everything except the amount you keep on hand.
```yaml
sell_loot_money_on_hand: 3 silver
sell_loot_skip_exchange: false
sell_loot_skip_bank: false
```
| Setting                 | Default  | Purpose                                                              |
|-------------------------|----------|----------------------------------------------------------------------|
| sell_loot_money_on_hand | 3 silver | Coins to keep on hand, as an amount and a denomination.              |
| sell_loot_skip_exchange | false    | Don't exchange foreign coins.                                        |
| sell_loot_skip_bank     | false    | Don't deposit at the bank.                                           |

Money-changers won't exchange more than 1,000 platinum at once, so sell-loot exchanges larger purses in 1,000-platinum chunks (or whatever limit the changer names). If a changer won't take even a chunk, sell-loot tells you, so you can exchange the rest by hand. Remember that `deposit all` only banks the local currency, so any foreign coins that couldn't be exchanged stay in your purse.

#### Bankbot
Deposits by tipping a bankbot instead of using the bank.
```yaml
bankbot_enabled: false
bankbot_name:
bankbot_room_id:
bankbot_deposit_threshold: 0
```
| Setting                   | Default | Purpose                                                                 |
|---------------------------|---------|-------------------------------------------------------------------------|
| bankbot_enabled           | false   | Turns the bankbot on. Needs `bankbot_name` and `bankbot_room_id` too.   |
| bankbot_name              | none    | The bankbot's name. It must be in the room.                             |
| bankbot_room_id           | none    | Room id where the bankbot waits.                                        |
| bankbot_deposit_threshold | 0       | Copper of your local currency to keep instead of tipping it over.       |

With the bankbot on, sell-loot still exchanges foreign coins first (unless `sell_loot_skip_exchange` is set), then tips the bankbot your local currency above `bankbot_deposit_threshold`. If `sell_loot_skip_bank` is also `true`, it skips the exchange and tips every currency instead, still keeping `bankbot_deposit_threshold` of the local one.

#### Discarding empty pouches
Used when kiosk selling leaves more empty pouches than `spare_gem_pouch_target`. Without a worn trashcan, sell-loot uses a bin in the room, or drops the pouch as a last resort.
```yaml
worn_trashcan:
worn_trashcan_verb:
```

### Argument Settings
| Argument    | Purpose                                                                                   |
|-------------|-------------------------------------------------------------------------------------------|
| town        | Sell and bank in this town instead of `sell_loot_town` or `hometown`.                     |
| amount type | Coins to keep on hand, e.g. `5 gold`. Overrides `sell_loot_money_on_hand` for this run.   |

## Usage
`;sell-loot`

`;sell-loot Shard`

`;sell-loot 5 gold`

`;sell-loot Shard 5 gold`

You can run it automatically after hunting, as a T2 after-shutdown script or inside a training block.
#### T2
```yaml
t2_after_shutdown:
  - gosafe
  - sell-loot
```
```yaml
- skill: Athletics
  start: 10
  scripts:
  - hunting-buddy
  - sell-loot
```
