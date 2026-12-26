## Description
Does Hollow Eve crafting tasks for the five taskmasters on the island: Poltu (forging), Bradyn (engineering and forging), Zasele (outfitting), Dorhum (enchanting) and Nezhiri (alchemy). It takes a task, buys the materials, makes the items, hands them in, and sorts the prize sack. It can do one task, keep going for one taskmaster, cycle through Poltu, Bradyn and Zasele, or run Zasele's tasks back to back. It can also pick up a task you're already on and finish it.

The crafting is done by [forge](https://github.com/elanthia-online/dr-scripts/wiki/Forge-Settings), [sew](https://github.com/elanthia-online/dr-scripts/wiki/Sew-Settings), [shape](https://github.com/elanthia-online/dr-scripts/wiki/Shape-Settings), [enchant](https://github.com/elanthia-online/dr-scripts/wiki/Enchant-Settings) and [remedy](https://github.com/elanthia-online/dr-scripts/wiki/Remedy-Settings), so their settings apply. Stone and bone carving it does itself.

###### To stop after the current task, say "Finish your tasks." in game.
###### Set your default STOW container to your `crafting_container`. After each task's work, your hands are emptied before any repair: a tool that's on no belt and not in `crafting_items_in_container` is put away with STOW, and so is anything else in your hands when the instructions are read.
###### It tops up your coins before each task, from the Crossing bank (see Coins). Listing tools, finding a taskmaster, picking up tools and showing your loot history don't touch your coins.

## Settings
### YAML Settings
#### Crafting
```yaml
crafting_container: backpack
crafting_items_in_container:
  - oil
  - glue
task_crafting_room:
enchanting_room:
alchemy_room:
cube_armor_piece:
```

| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| crafting_container          | backpack | Where tools, materials, finished items and the task instructions go. |
| crafting_items_in_container |          | Items to take only from `crafting_container`, even if you have others elsewhere. |
| task_crafting_room          |          | A room to forge, tailor and enchant in, instead of finding an anvil, using the tailoring room or going to a brazier room. Make sure it has what those crafts need. With it set, the oil check before forging is skipped. Not used for carving, shaping or remedies. |
| enchanting_room             |          | Where Dorhum's tasks enchant when `task_crafting_room` isn't set. With neither, they enchant where you stand if you carry a brazier, and otherwise at a Crossing brazier room. |
| alchemy_room                |          | Where Nezhiri's remedies are made. Unset, it's the Crossing alchemy supplies (room 8862), where the herbs are bought. |
| cube_armor_piece            |          | The item your Hollow Eve cube is attached to. It's touched before each carving. |
| crafting_hometown           | Crossing | Town to look for an anvil or shaping room in. Leave it unset; the taskmasters, shops and repairs are all in Crossing. |

Your tool and belt settings (`forging_tools`, `forging_belt`, `engineering_belt`, `outfitting_tools`, `outfitting_belt`, `enchanting_tools`, `enchanting_belt`, `alchemy_tools`, `alchemy_belt`) are used as usual. Bradyn's lumber tasks repair your `shaping_tools` (default carving knife, clamps, drawknife, rasp and shaper). See [Crafting Setup](https://github.com/elanthia-online/dr-scripts/wiki/Crafting-Setup). `;taskmaster <npc> tools` lists the tools each taskmaster's tasks need.

#### Hometown
```yaml
task_hometown: Crossing
```

| Setting       | Default | Purpose |
|---------------|---------|---------|
| task_hometown |         | The town that sew, restock and your other scripts treat as your hometown while taskmaster runs. Set it to Crossing if your hometown is somewhere else, so they use the same town taskmaster does. Nezhiri's tasks don't need it. |

* Short forms work too, such as `cross` for Crossing.
* A name that isn't a town gives "task_hometown '_name_' does not match any town; leaving your hometown alone. Use a town name such as Crossing." and the run carries on.
* Your own hometown is put back when taskmaster stops, however it stops.
* While it runs, every script in your session sees this hometown, background scripts included.

#### Coins
```yaml
task_copper_floor: 20000
task_copper_target: 110000
```

| Setting            | Default | Purpose |
|--------------------|---------|---------|
| task_copper_floor  | 20000   | Before each task, if you carry less than this, in copper Kronars, it tops you up. |
| task_copper_target | 110000  | How much to top up to. A value below `task_copper_floor` is raised to the floor. |

Topping up walks to the Crossing exchange, changes all your Lirums and Dokoras into Kronars, then withdraws the rest from the Crossing bank. Each purchase also withdraws anything more it needs.

#### Before each task
```yaml
task_before_scripts:
  - buff crafting
```

| Setting             | Default | Purpose |
|---------------------|---------|---------|
| task_before_scripts | []      | Scripts to run, one at a time and to the end, before asking for each task. Put any arguments after the script name, separated by spaces. |

* They run while the taskmaster's cooldown from the last task is ticking, so they cost little time.
* They aren't run by `;taskmaster <npc> finish`.
* A script that doesn't exist gives "DRC: Failed to find a script named '_name_'" and the run carries on.

#### Repairs
```yaml
task_no_repair: false
task_self_repair: false
task_get_tools_on_completion: false
task_repair_by: rangu
task_repair_every:
  default: 0
```

| Setting                      | Default    | Purpose |
|------------------------------|------------|---------|
| task_no_repair               | false      | Never repair tools. They're just stowed. |
| task_self_repair             | false      | Repair your own tools with a wire brush and oil, buying them as needed. |
| task_get_tools_on_completion | false      | When the run ends, collect any tools still waiting for repair. Useful if you put your tools away with [Clerk Tools](https://github.com/elanthia-online/dr-scripts/wiki/Clerk-Tools-Settings) afterwards. |
| task_repair_by               | rangu      | Where tools go for repair: `rangu` (Rangu, at the Crossing Engineering Society), `town` (Crossing's town repairer, Catrox) or `task_type` (the Crossing society repairer for the task's craft: tailoring for Zasele, remedies for Nezhiri, blacksmithing for Poltu, shaping for Bradyn, artificing for Dorhum). Always in Crossing, whatever `task_hometown` says. |
| task_repair_every            | default: 0 | Seconds between repairs of each tool, by taskmaster. For example, `{ nezhiri: 10800, zasele: 43200 }` sends Nezhiri's tools at most every 3 hours and Zasele's every 12. A taskmaster with no entry uses `default`, and 0 repairs after every task. Write plain digits: YAML reads `0600` as octal and `3:00:00` as 10800. |

By default, after each task it gives the tools it used to the repairer and keeps the tickets, noting each tool left. Once the next task is accepted, it picks up the tools that task needs by their tickets, waiting up to 10 minutes at each repairer for them to be ready. Poltu's and Bradyn's metal tasks share the forging tools. A task whose tools are still at repair stops before its work, and stays open for the next run. Each tool goes back on whichever belt lists it (`forging_belt`, `engineering_belt`, `outfitting_belt`, `alchemy_belt` or `enchanting_belt`), or into `crafting_container`. `;taskmaster pickup` collects every tool left for repair, at every repairer holding one.

* If you hand a ticket in yourself, run `;taskmaster pickup` afterwards. Until then, taskmaster takes that tool to still be at repair.
* With `town`, crossing-repair (which training-manager runs after hunts) and `;repair` hand in every Catrox ticket, taskmaster's included, and put the tools in your default STOW container. Run `;taskmaster pickup` before those scripts run, or use `rangu` or `task_type`.
* With `task_self_repair` and an interval above 0, only the tools that are due get repaired.
* Before a Dorhum or Nezhiri task's work, a tool it needs that you don't have is looked for among the repair tickets you carry, whatever these settings say.

#### Cooldowns and boosts
```yaml
task_cooldown_poll: 15
task_boosts:
  - task
  - haste
```

| Setting            | Default | Purpose |
|--------------------|---------|---------|
| task_cooldown_poll | 15      | Seconds to wait between asks while a taskmaster makes you wait, or says it's too busy to give out tasks. Never less than 3. |
| task_boosts        | []      | Boosts to use: `task`, `haste` or both. |
| task_use_boost     | false   | The older way to turn on `task`. `true` is the same as adding `task` to `task_boosts`. |

* **task:** when a taskmaster says you must wait before your next task, it uses BOOST TASK, once per run. Otherwise it waits and asks again.
* **haste:** before each task, it keeps BOOST HASTE (Minor Haste: one hour of roundtimes one second shorter) running. It remembers when the hour ends, even between runs, and only boosts again after that. Any other reply makes it wait 10 minutes before trying again.
* Once the game says you're out of credits for a boost, it isn't asked for again until the game's daily rollover (midnight US Central) or your next login.

#### Daily limit
```yaml
task_fallback_npc: zasele
```

| Setting           | Default | Purpose |
|-------------------|---------|---------|
| task_fallback_npc |         | A second taskmaster (`zasele`, `nezhiri`, `poltu`, `bradyn` or `dorhum`) whose task to work when the one you asked says you've done the most tasks it allows today. |

* Each run asks the first taskmaster again, so its tasks resume once its limit resets. A task left open for the fallback is finished, not cancelled.
* With `task_repair_every` entries for both (the first one's above 0), it also works one fallback task right after the first one's tools are left for repair, so the run doesn't wait at the repairer. It doesn't while any of the fallback's own tools are at repair. Poltu and Bradyn share the forging tools, so a Poltu run never detours to Bradyn.
* A fallback that has given its own limit since the daily rollover isn't asked again until the next one. If the first one is then at its limit too, the run stops and says so.
* Unset, the run stops at the limit. Marathon ignores it.

#### Another taskmaster's task
```yaml
task_cancel_foreign_tasks: false
```

| Setting                   | Default | Purpose |
|---------------------------|---------|---------|
| task_cancel_foreign_tasks | false   | A run never works another taskmaster's task. With this on, it cancels one it finds open (ASK _taskmaster_ FOR TASK CANCEL), waits out the 10 minutes taskmasters then refuse you for, and goes back to its own taskmaster. |

* Off, it stops with "You are on a task for _name_, not _npc_." and how to finish or cancel it.
* A `cycle` run finishes an open task of Poltu, Bradyn or Zasele as its own, whichever it picked.
* A task from a taskmaster this script doesn't do is named, for you to finish yourself.

#### Instructions
```yaml
task_cancel_when_instructions_short: true
```

| Setting                             | Default | Purpose |
|-------------------------------------|---------|---------|
| task_cancel_when_instructions_short | true    | When the task's one replacement set of instructions is used up, and the sets you carry still have too few uses, cancel the task (the items made for it are lost), wait out the 10-minute cooldown, and take a new one. Off, every run stops with "Already asked _npc_ for _item_ instructions on this task, and ..." for you to look at. |

It reads every set of instructions you carry before asking for another, and throws away instructions written for someone else.

#### Prizes
```yaml
task_loot_bag: backpack
task_keep_list:
  - agonite
  - animite
  - diamondwood
task_junk_list: []
task_unpack_keepers: false
task_slack_keepers: false
slack_username:
```

| Setting             | Default  | Purpose |
|---------------------|----------|---------|
| task_loot_bag       | backpack | Where keepers go. |
| task_keep_list      | a long list of rare metals, woods, bones, hides and cloth | Keep a prize sack if its contents match any of these. The full default is in `base.yaml`. |
| task_junk_list      | []       | The opposite way round: prizes to throw away. **When this list has anything in it, `task_keep_list` is ignored and every prize that doesn't match is kept**, so a new prize nobody has listed yet isn't lost. |
| task_unpack_keepers | false    | Keep just the prizes, not the sack. Each item goes in `task_loot_bag` and the empty sack is thrown away. |
| task_slack_keepers  | false    | Send yourself a Slack message, "Found a keeper: ...", for each keeper. |
| slack_username      |          | Your Slack username. **Without it, `task_slack_keepers` sends nothing, and doesn't say so.** |

After each task it empties gems from the prize sack into your gem pouch and takes the coins. Then it keeps the sack in `task_loot_bag` or throws it away. Every sack's contents are written to a "Task Master" window and to your loot history, which keeps the last 100 sacks for each taskmaster.

**If you set `task_keep_list`, yours replaces the default list completely.** Copy the default from `base.yaml` and add to it.

* In `task_keep_list`, text matches anywhere in the sack's contents, with the capitals exactly as written. In `task_junk_list`, text matches whole words only, so `steel` doesn't match silversteel. In either list, a `!ruby/regexp` is used as written.
* An empty sack is never kept. A sack it couldn't look in is kept, to be safe.
* With `task_unpack_keepers`, the sack is only thrown away once it's empty. If a step fails (for example an item won't fit in `task_loot_bag`), it keeps the sack with whatever is still in it.

Your gem pouch settings (`gem_pouch_adjective`, `gem_pouch_noun`, `full_pouch_container`, `spare_gem_pouch_container`, `tie_gem_pouches`) and `worn_trashcan` / `worn_trashcan_verb` are used too.

#### Zasele's leftover stock
```yaml
task_bin_leftover_stock: true
worn_trashcan:
worn_trashcan_verb:
```

| Setting                 | Default | Purpose |
|-------------------------|---------|---------|
| task_bin_leftover_stock | false   | After each Zasele task is handed in, put the burlap cloth, rat leather and wool yarn left in your crafting bag, and the offcuts, into your worn trashcan, up to 100 pieces. |

* **It bins every piece of those three stocks in your crafting bag, including ones you bought yourself.**
* It needs `worn_trashcan`. Without it, this setting does nothing.
* With it on, Zasele's tasks skip the walk to the bin room with the leftovers (see What a task does).
* It says how many pieces it binned.
* After a sew run that made nothing, or before a task whose instructions ran out is cancelled, it also bins those three stocks from `task_loot_bag`, yours included, when that's a different bag from your crafting bag.
* It never runs in marathon, which keeps its stock for the next task.

#### Leftover task metal
```yaml
task_bin_metal_from: backpack
```

| Setting             | Default | Purpose |
|---------------------|---------|---------|
| task_bin_metal_from |         | A container to sweep before the first Poltu or Bradyn metal task of a run: every bronze and steel ingot in it is binned. Forge used to leave the unused part of a split ingot in your STOW container, where taskmaster never looked, so some characters carry dozens. |

* **It bins your own bronze and steel ingots in that container too.** Unset it once it says none are left. Until then, it tries again before each metal task.
* It's ignored when it could be your `crafting_container`.

#### Dorhum's tasks
```yaml
task_loot_bag: duffel bag
task_rock_room: 793
task_shell_room: 793
```

| Setting         | Default | Purpose |
|-----------------|---------|---------|
| task_rock_room  | 793     | Where his spongestone and splashstone tasks forage rocks, one per FORAGE ROCK. Rocks can't be foraged on Andreshlew. 793 is The Crossing, Town Green Southeast. |
| task_shell_room | 793     | Where his glow shell tasks forage shells, one per FORAGE SHELL. |

Dorhum asks for spongestones and splashstones (made from rocks you forage), virga wands (made from a wand bought at the Crossing enchanting supplies) and glow shells (made from shells you forage). For each task, it checks your enchanting tools and coins, buys the sigil-scrolls the instructions call for (counting the ones already in your crafting bag), makes sure your fount has a use left for every item, gets the base items, then makes each item with `;enchant instructions` (see [Enchant](https://github.com/elanthia-online/dr-scripts/wiki/Enchant-Settings)).

* **Set `task_loot_bag` to a container other than `crafting_container`.** A finished item keeps its base item's noun (a spongestone is still a rock), so finished items wait there, apart from the unworked ones. A task stops before buying anything if `task_loot_bag` already holds that noun, since the hand-in would give those first.
* If you set `task_crafting_room`, make it a room of your own, such as a private forge. Each finished item is picked up off the floor by its noun, so another rock or shell lying there could be taken instead. A rented room's rental is renewed when under ten minutes are left.
* His tasks use a brazier, burin, augmenting loop, mana fount, and an imbuement rod or the Imbue spell. The fount is never sent for repair.
* An item it doesn't know how to make pauses the script, with a message.

#### Nezhiri's tasks
```yaml
alchemy_tools:
  - bowl
  - mixing stick
  - mortar
  - pestle
  - sieve
alchemy_belt:
task_remedy_herbs:
  mortar: 25
  bowl: 25
```

| Setting           | Default  | Purpose |
|-------------------|----------|---------|
| alchemy_tools     | bowl, mixing stick, mortar, pestle, sieve | Her remedies use the mortar and pestle or the bowl and mixing stick, whichever the remedy needs, and the sieve. The two used and the sieve go for repair after each task. |
| alchemy_belt      |          | The toolbelt your alchemy tools are tied to, if any. |
| task_remedy_herbs | 25 each  | Herb pieces one craft takes with each vessel: 25 (one herb stack), 50 or 75. Set it only for a vessel that holds that many, such as the diamondique large mortar carved with delicate flowers, which holds 50 ("12 remedies per 50 herb batch"). The usual mortars and bowls take 25. |

Nezhiri asks for doses of gill glop and scale moisturizer (made in the mortar), and of landsickness potion and deep-sea draught (made in the bowl). For each task, it buys brewer's brine on Andreshlew, then in Crossing the herbs (one 25-piece stack per craft), a coal nugget when yours are running low, and water and alcohol if you have none. It makes each craft with `;remedy`'s instructions form (see [Remedy](https://github.com/elanthia-online/dr-scripts/wiki/Remedy-Settings)), combines everything into one stack in your crafting bag, and hands in the doses she asked for, putting the rest back.

* Doses left over from earlier tasks count toward the next one.
* It plans one craft per 6 doses owed (12 for a vessel set to 50 pieces). A craft can make fewer, so for each remedy it remembers the fewest doses a craft made last time, and plans by that. If the crafts still come up short, it makes more, up to two extra rounds. If it's still short after that, it stops, and `;taskmaster nezhiri finish` makes the rest.
* Above 25 pieces, carry that herb only as whole 25-piece stacks (taskmaster buys it that way). Odd-sized stacks left from other crafting stop the craft.
* If a run stopped with the mortar or bowl in your hand, the next run looks in it. An unfinished remedy is carried on with remedy's continue form.

#### What a task does
There are no settings for these; this is what to expect.
1. Tops up your coins, keeps haste running, and runs your `task_before_scripts`.
2. Finds the taskmaster, starting where it last saw them, and asks for a task. It waits through any cooldown, or while the taskmaster says it's too busy. If you're already on that taskmaster's task, it finishes that first (see Finishing a task you're already on). If it's another taskmaster's task, see Another taskmaster's task.
3. Reads the task and the instructions to work out the material and how much is needed. The instructions stay in your crafting bag until the task is handed in, then they're thrown away.
4. Collects the task's tools from repair (see Repairs), then buys the material: steel or bronze ingots, deer bone stacks, alabaster boulders, balsa lumber, burlap cloth, rat leather or wool yarn. For Dorhum's and Nezhiri's tasks, see their sections.
5. Makes the items:
   * Forging: `;forge` at an anvil, after checking you have enough oil.
   * Bradyn's lumber: `;shape`.
   * Zasele's tailoring and knitting: `;sew`, after checking you have enough pins and thread.
   * Bradyn's stone and bone: carved by the script itself.
   * Dorhum's items: `;enchant instructions`.
   * Nezhiri's remedies: `;remedy`, from her instructions.
6. Repairs or drops off the tools (see Repairs), and **throws away leftover material**, up to 100 pieces: the ingots the task left over at room 793 (not ones you had before), everything else at room 14886.
7. Hands the items in, sorts the prize sack, and runs DUMP JUNK. If it can't hand an item over after 5 tries, it stops with "Could not hand a _item_ to _npc_ after 5 tries, stopping." If the taskmaster says an item isn't made well enough, it goes in the trash and the items still owed are made again. After two remakes on one task, it stops.

If a "low fog" during stone carving takes your boulder, it buys another and carries on.

#### Finishing a task you're already on
There are no settings for these; this is what to expect from `;taskmaster <npc> finish`, or from asking for a task while you're already on one.
1. Every run starts by checking your hands. A prize sack in hand is sorted. For Zasele, an unfinished burlap, rat-pelt or wool piece is finished with `;sew resume`. If sew can't finish it: "sew could not finish your _item_. Throwing it away and starting a new task." For Nezhiri, a mortar or bowl in hand is looked in (see Nezhiri's tasks). Any other unfinished item is left alone, with "Leaving your _item_ alone: ...".
2. Reads the task to see how many items are still owed, leaving out the ones you've already handed in.
3. Hands in any finished items already in your crafting bag. If that completes the task, it sorts the prize sack and stops.
4. Uses a set of instructions you carry with enough uses left. Otherwise it asks the taskmaster for a new copy, but only once per task. If that runs short too, see Instructions.
5. Makes the rest, hands them in, sorts the prize sack, and stops. With `repeat` or `cycle`, it then goes on to the next task.

If you aren't on a task, it says "You are not on a task with _npc_." and stops.

### Argument Settings

| Command | What it does |
|---------|--------------|
| `;taskmaster <npc>` | Do one task for `poltu`, `bradyn`, `zasele`, `dorhum` or `nezhiri`. |
| `;taskmaster <npc> repeat` | Keep doing that taskmaster's tasks until you say "Finish your tasks." A task already open is finished first. |
| `;taskmaster <npc> finish` | Finish a task you're already on (see Finishing a task you're already on). |
| `;taskmaster <npc> find` | Walk to that taskmaster, then stop. |
| `;taskmaster <npc> tools` | List the tools that taskmaster's tasks need. |
| `;taskmaster cycle` | Do tasks for a random taskmaster among Poltu, Bradyn and Zasele each time, until you say "Finish your tasks." An open task of any of the three is finished first. |
| `;taskmaster marathon` | Zasele only: stocks up first (burlap cloth and rat leather to about 100 yards, wool yarn and cotton thread to about 400 yards, and pins), then does tasks back to back. When a task needs more than you have, it repairs your outfitting tools and restocks. Leftovers are kept for the next task. Without `task_crafting_room`, it sews right where it is, next to Zasele. Stops when you say "Finish your tasks." |
| `;taskmaster pickup` | Collect every tool left for repair, at every repairer holding one, and any Rangu ticket you carry. |
| `;taskmaster loot_history` | Show the prize sacks recorded so far, by taskmaster. |
| `;taskmaster reset_output` | Clear the "Task Master" window. |

## Usage
`;taskmaster zasele`

`;taskmaster poltu repeat`

`;taskmaster bradyn finish`

`;taskmaster dorhum`

`;taskmaster nezhiri finish`

`;taskmaster cycle`

`;taskmaster marathon`

`;taskmaster bradyn tools`
