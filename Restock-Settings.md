## Description
Keeps you stocked with consumables such as arrows, bolts, sling rocks, throwing weapons and runestones. For each item in your `restock:` list, it counts how many you have. If you're low, it takes coins out of the bank, walks to the shop (or tracks down the NPC who sells it), buys enough to get back to your target, puts them away, and banks the change.

It runs once and exits. `;hunting-buddy` runs it for you each time it starts (see Usage).

## Settings
### YAML Settings
All of these go under `restock:` unless noted.

#### Built-in items
```yaml
restock:
  arrow:
    quantity: 40
  tk_ammo:
    quantity: 5
    min_quantity: 2
```
For the keys below, restock already knows the shop, the price and how many come with each purchase (from `data/base-consumables.yaml`), for your `hometown` (or your `fang_cove_override_town`, if set). Only add what you want to change, usually `quantity`.

**Put at least one setting under each item. An item with nothing under it (`arrow:` on its own line) stops the script with an error.**

| Town                       | Key     | Item                    | Per purchase | Default quantity |
|----------------------------|---------|-------------------------|--------------|------------------|
| Crossing                   | arrow   | boar-tusk arrows        | 5            | 30               |
|                            | bolt    | crossbow bolts          | 15           | 30               |
|                            | tk_ammo | short-handled kris      | 1            | 3                |
|                            | rock    | small rocks             | 10           | 30               |
|                            | milk    | fresh milk              | 1            | 5                |
| Langenfirth, Therenborough | arrow   | long arrows             | 15           | 30               |
|                            | bolt    | crossbow bolts          | 15           | 30               |
|                            | rock    | small rocks             | 10           | 30               |
| Shard                      | arrow   | long arrows             | 15           | 30               |
|                            | bolt    | crossbow bolts          | 15           | 30               |
|                            | tk_ammo | brass razor             | 1            | 1                |
|                            | rock    | large rocks             | 15           | 30               |
|                            | runestones | see Runestones below | 1            | 1                |
| Riverhaven                 | arrow   | barbed arrows           | 15           | 30               |
|                            | bolt    | crossbow bolts          | 15           | 30               |
| Hibarnhvidar               | arrow   | long arrows             | 10           | 30               |
|                            | bolt    | crossbow bolts          | 15           | 30               |
|                            | tk_ammo | big-fist katar          | 1            | 3                |
|                            | rock    | smooth rocks            | 30           | 30               |
| Mer'Kresh                  | arrow   | broad-barbed arrows     | 10           | 30               |
|                            | bolt    | crossbow bolts          | 15           | 30               |
| Aesry                      | arrow   | triple-fluted arrows    | 10           | 20               |
|                            | bolt    | aged oak crossbow bolts | 15           | 15               |
|                            | rock    | large rocks             | 15           | 15               |

Therenborough's shop is behind citizenship, so Therenborough uses Langenfirth's shop. Other towns have no built-in items; use your own items instead (see below).

##### Runestones
Shard only. The key is the spell's name, and must match exactly, capitals included.

| Key                  | Runestone            |
|----------------------|----------------------|
| Arc Light            | calavarite runestone |
| Athleticism          | selenite runestone   |
| Bless                | elbaite runestone    |
| Calm                 | xibaryl runestone    |
| Clear Vision         | avaes runestone      |
| Compost              | asketine runestone   |
| Eagle's Cry          | electrum runestone   |
| Fire Shards          | rhodonite runestone  |
| Geyser               | celestite runestone  |
| Glythtide's Gift     | axinite runestone    |
| Protection from Evil | topaz runestone      |
| Refresh              | quartz runestone     |
| Shadows              | azurite runestone    |
| Zephyr               | imnera runestone     |

#### Item settings

| Setting        | Default       | Purpose |
|----------------|---------------|---------|
| quantity       | from the list | How many you want. When you have fewer, it buys enough to get back to at least this many. Purchases come in packs of `size`, so it can go over: with 27 Crossing arrows and `quantity: 30`, it buys one bundle of 5 and you end up with 32. |
| min_quantity   |               | Wait until you have fewer than this before restocking, then buy back up to `quantity`. Without it, it restocks as soon as you have fewer than `quantity`. |
| container      |               | The container to count this item in, and to put new ones into. See How counting works. |
| countable_name |               | What to look for when counting, if it isn't `name`. Only used with `container`. |
| clerk          |               | Get the item with `ask <clerk> for <name>` instead of buying it. |
| hometown       |               | Buy this item in another town. See Buying in another town. |
| wandering_npc  |               | Order the item from an NPC who walks around town, instead of buying it in a shop. See Wandering NPCs. |
| order_number   |               | The item's number on that NPC's menu. Needed with `wandering_npc`. |
| name, size, room, price, stackable | from the list | You can change these too. See Your own items. |

#### Your own items
```yaml
restock:
  my_item:
    name: <what you type after BUY>
    size: 1
    room: 1234
    price: 500
    stackable: false
    quantity: 10
```
Any key that isn't in the list for your town needs all six of these. If one is missing, the item is skipped with `No hometown of explicit data for '<key>'`. An item from a wandering NPC swaps `room` for `wandering_npc` and `order_number` (see Wandering NPCs).

| Setting   | Purpose |
|-----------|---------|
| name      | What you'd type after `buy` (or `ask <clerk> for`), for example `boar-tusk arrows`. It's also used to COUNT, TAP and PUT the item, so it has to work for those too. |
| size      | How many you get for one purchase: 5 for a bundle of five arrows, 1 for a single item. |
| room      | The shop's room id. |
| price     | What one purchase costs, in coppers of that town's currency. It's only used to work out how much to take out of the bank. |
| stackable | `true` for things that stack, where COUNT tells you how many are left, like arrows, bolts and rocks. `false` for single items. |
| quantity  | How many you want, as above. |

#### Buying in another town
```yaml
restock:
  Refresh:
    hometown: Shard
    name: quartz runestone
    size: 1
    room: 13105
    price: 8118
    stackable: false
    quantity: 2
```
An item with its own `hometown` is bought in that town. Restock doesn't look these up in the built-in list, even for a built-in key, so give it all six fields. You can copy them from `data/base-consumables.yaml`.

Restock does your own town first, then each other town in turn. In each town it takes the coins out of, and banks them in, that town's bank, in its currency. In other towns it doesn't take `sell_loot_money_on_hand` back out.

#### Wandering NPCs
```yaml
restock:
  wolf_primer:
    hometown: Shard
    name: wolf primer
    wandering_npc: theurgist
    order_number: 103
    size: 1
    price: 250
    stackable: false
    quantity: 1
```
Some items are sold by an NPC who walks around town, such as the theurgist in Shard. Set `wandering_npc` to the NPC's noun, and `order_number` to the item's number on its menu (ASK THEURGIST ABOUT PRIMER lists them). These take the place of `room`, so the item needs `name`, `size`, `price`, `stackable`, `quantity`, `wandering_npc` and `order_number`. Set `hometown` to the NPC's town, so the coins come out of that town's bank.

For each purchase, restock runs `;find <town> <npc>` to reach the NPC, or just `;find <npc>` outside Crossing, Dirge, Shard, Boar Clan and Riverhaven. Then it sends `order <order_number> from <npc>` once. It stops buying that item, and says why, when:
* `;find` didn't bring you to the NPC: `Could not find <npc> in <town>; not buying <name>`.
* The NPC says you don't have the coins: `Not enough coin to buy <name> from <npc>`.
* The reply is anything else, or nothing: `No known reply from <npc> to the order for <name>; not buying more`. Each ORDER pays, so it never orders again when it can't tell whether the last one went through.

#### Hometown and Fang Cove
```yaml
hometown: Fang Cove
fang_cove_override_town: Crossing
```
Top level. Your `hometown` picks the built-in list, and it's where coins are withdrawn and banked for items without their own `hometown`.

Fang Cove has no built-in list, so with `hometown: Fang Cove` and no override, the built-in keys are skipped. Set `fang_cove_override_town` to the mainland town you shop in. Restock then uses that town for everything: its built-in list, its shops, and its bank, in its currency. It doesn't take `sell_loot_money_on_hand` back out there, and the dokoras you carry are left alone.

#### Money
```yaml
sell_loot_money_on_hand: 3 silver
```

| Setting                 | Default  | Purpose |
|-------------------------|----------|---------|
| sell_loot_money_on_hand | 3 silver | Top level, and shared with sell-loot. After buying in your `hometown`, restock deposits all your coins and takes this much back out. In any other town, including your `fang_cove_override_town`, it deposits without taking any back out. Write it as an amount and a coin, like `3 silver` or `1 gold`. |

If you use a bank bot (`bankbot_enabled`), withdrawals go through it when it's in its room, and through the bank otherwise. Deposits are always at the bank. **The bot always pays out in your `hometown`'s currency, even when restock is buying in another town. In a town with a different currency, such as your `fang_cove_override_town`, that money can't pay the shops.**

#### Containers
```yaml
storage_containers:
  - backpack
  - duffel bag
runestone_storage: backpack
```

| Setting            | Default  | Purpose |
|--------------------|----------|---------|
| storage_containers |          | Top level. Opened at the start, so what's inside can be counted. |
| runestone_storage  | backpack | Top level, and shared with invoke-rune. New runestones go here, unless the item has its own `container`. Any item with "runestone" in its name counts. |

#### How counting works
There are no settings for these; this is what to expect.
* **Stackable items.** It counts each stack with `count my first <name>`, `count my second <name>` and so on, up to twenty stacks, and adds them up. It also understands items that show how many uses are left. An empty one counts as 0 and is left where it is, with the message `<ordinal> <name> is empty; skipping it`, so throw empty ones away yourself. If COUNT can't tell it anything, it treats the item as a single item instead.
* **Single items** (`stackable: false`). With a `container`, it rummages that container and counts the matches. Without one, it TAPs the item to find which container the first one is in, and counts only that container. If TAP doesn't find one inside a container (you have none, or it's in your hands or worn), it counts 0 and buys the full amount.

**Set `container` for single items you keep in more than one place, or that you wear or keep "on" something rather than "in" it.**

#### What each run does
There are no settings for these; this is what to expect.
1. Opens your `storage_containers`.
2. Counts each item for your hometown (or your `fang_cove_override_town`). If you named keys (see Argument Settings), it counts only those.
3. For each item below `quantity` (and below `min_quantity`, if set), works out how many purchases it needs: what's missing divided by `size`, rounded up.
4. If nothing's needed, it stops there, without going to the bank.
5. Stows whatever's in your hands.
6. Gets the coins: `price` times the purchases for each item, plus 2,502 coppers per item to cover Shard's night-time bribes. It only withdraws what you don't already have on you.
7. For each purchase, walks to the shop and BUYs the item, OFFERing the price the shopkeeper asks (or ASKs the clerk). For a wandering-NPC item, it finds the NPC and ORDERs instead (see Wandering NPCs). If you're too encumbered to take it, the shop leaves it on the counter and restock picks it up from there. Then it puts it away: in its `container`, in `runestone_storage` for runestones, and otherwise with STOW.
8. Walks to the bank and deposits all your coins in that town's currency, not just the change. In your `hometown`, it then takes `sell_loot_money_on_hand` back out.
9. Repeats steps 2 to 8 for each other town named by an item's `hometown`.

**It doesn't check that the withdrawal worked. If you don't have the money in the bank, it still walks to each shop and tries to buy.**

#### Full example
```yaml
hometown: Crossing
sell_loot_money_on_hand: 3 silver
storage_containers:
  - backpack
runestone_storage: backpack
restock:
  arrow:
    quantity: 40
    min_quantity: 15
  tk_ammo:
    quantity: 5
  Refresh:
    hometown: Shard
    name: quartz runestone
    size: 1
    room: 13105
    price: 8118
    stackable: false
    quantity: 2
```

### Argument Settings

| Argument | Purpose |
|----------|---------|
| debug    | Shows each item as read from your settings, the item list after the built-in values are filled in, each count, and the coins it needs. |
| key ...  | Restock only these items: keys from your `restock:` list, such as `;restock arrow bolt`. Capitals don't matter. Put a key with spaces in double quotes, such as `"Protection from Evil"`. A key that isn't in your list is skipped with `No restock entry named '<key>'; known keys: ...`. Without keys, it restocks everything. |

## Usage
`;restock`

`;restock debug`

`;restock arrow bolt`

`;restock arrow debug`

#### Hunting Buddy
`;hunting-buddy` runs `;restock` every time it starts and waits for it to finish, unless you have `sell_loot_skip_bank: true`. With nothing in `restock:`, that run just opens your storage containers.

#### Invoke Rune
With `runestone_purchase: true`, `;invoke-rune` runs `;restock` when it can't find the runestone in your `runestone_storage` (unless `;combat-trainer` is running), then casts. Add that runestone to your `restock:` list: by spell name if your hometown is Shard, otherwise as an item with `hometown: Shard` (see Buying in another town). **If restock doesn't buy it, invoke-rune runs restock over and over.**

#### T2
```yaml
t2_before_startup:
  - restock
```
T2 waits for it to finish before it starts training.
