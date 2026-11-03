## Description
Does Hollow Eve crafting tasks for the three taskmasters on the island: Poltu (forging), Bradyn (engineering and forging) and Zasele (outfitting). It takes a task, buys the materials, makes the items, hands them in, and sorts the prize sack. It can do one task, keep going for one taskmaster, cycle through all three, or run Zasele's tasks back to back.

The crafting is done by [forge](https://github.com/elanthia-online/dr-scripts/wiki/Forge-Settings), [sew](https://github.com/elanthia-online/dr-scripts/wiki/Sew-Settings) and `;shape`, so their settings apply. Stone and bone carving it does itself.

###### **Every time it starts, even just to list tools or show your loot history, it makes sure you have 110,000 copper in Kronars (11 platinum) on hand, withdrawing the difference from the Crossing bank.** It buys more coin as tasks need it.
###### To stop after the current task, say "Finish your tasks." in game.
###### Set your default STOW container to your `crafting_container`.

## Settings
### YAML Settings
#### Crafting
```yaml
crafting_container: backpack
crafting_items_in_container:
  - oil
  - glue
task_crafting_room:
cube_armor_piece:
```
| Setting                     | Default  | Purpose |
|-----------------------------|----------|---------|
| crafting_container          | backpack | Where tools, materials and finished items go. |
| crafting_items_in_container |          | Items to take only from `crafting_container`, even if you have others elsewhere. |
| task_crafting_room          |          | A room to forge and tailor in, instead of finding an anvil or using the tailoring room. Make sure it has what those crafts need. Not used for carving or shaping. |
| cube_armor_piece            |          | The item your Hollow Eve cube is attached to. It's touched before each carving. |
| crafting_hometown           | Crossing | Town to look for an anvil or shaping room in. Leave it unset; the taskmasters, shops and repairs are all in Crossing. |

Your forging, engineering and outfitting tools and belts (`forging_tools`, `forging_belt`, `engineering_tools`, `engineering_belt`, `outfitting_tools`, `outfitting_belt`) are used as usual. Tools collected from repair go back on whichever of those belts (or `alchemy_belt` / `enchanting_belt`) lists them. See [Crafting Setup](https://github.com/elanthia-online/dr-scripts/wiki/Crafting-Setup). `;taskmaster <npc> tools` lists the tools each taskmaster's tasks need.

#### Repairs
```yaml
task_no_repair: false
task_self_repair: false
task_get_tools_on_completion: false
```
| Setting                      | Default | Purpose |
|------------------------------|---------|---------|
| task_no_repair               | false   | Never repair tools. |
| task_self_repair             | false   | Repair your own tools with a wire brush and oil, buying them as needed. |
| task_get_tools_on_completion | false   | When the run ends, collect any tools still waiting at Rangu's, for all crafts. |

By default, after each task it gives the tools it used to Rangu, the repair NPC, and keeps the repair ticket. At the start of the next task it collects them, waiting until they're ready. `;taskmaster pickup` collects them any time.

#### Cooldowns
```yaml
task_use_boost: false
```
With `true`, when a taskmaster says you must wait before the next task, it uses BOOST TASK, once per run. Otherwise it waits and asks again every 15 seconds.

#### Prizes
```yaml
task_loot_bag: backpack
task_keep_list:
  - agonite
  - animite
  - diamondwood
```
| Setting        | Default | Purpose |
|----------------|---------|---------|
| task_loot_bag  | backpack | Where prize sacks worth keeping go. |
| task_keep_list | a long list of rare metals, woods, bones, hides and cloth | Keep a prize sack if its contents match any of these. The full default is in `base.yaml`. |

After each task it empties gems from the prize sack into your gem pouch and takes the coins. Then it keeps the sack in `task_loot_bag` if anything in it matches `task_keep_list`, or throws it away if not. Every sack's contents are written to a "Task Master" window and kept in your loot history.

**If you set `task_keep_list`, yours replaces the default list completely.** Copy the default from `base.yaml` and add to it.

Your gem pouch settings (`gem_pouch_adjective`, `gem_pouch_noun`, `full_pouch_container`, `spare_gem_pouch_container`, `tie_gem_pouches`) and `worn_trashcan` / `worn_trashcan_verb` are used too.

#### What a task does
There are no settings for these; this is what to expect.
1. Finds the taskmaster and asks for a task. If you're already on one, it finishes that task and stops.
2. Reads the instructions to work out the material and how much is needed, then buys it: bronze or steel ingots, deer bone stacks, alabaster boulders, balsa lumber, burlap cloth, rat leather or wool yarn.
3. Makes the items:
   * Forging: `;forge` at an anvil.
   * Shaping: `;shape`.
   * Tailoring and knitting: `;sew`.
   * Stone and bone: carved by the script itself.
4. Repairs or drops off the tools (see Repairs), and **throws away leftover material** and the instructions.
5. Hands the items in, sorts the prize sack, and runs DUMP JUNK.

If a "low fog" during stone carving takes your boulder, it buys another and carries on.

### Argument Settings
| Command | What it does |
|---------|--------------|
| `;taskmaster <npc>` | Do one task for `poltu`, `bradyn` or `zasele`. |
| `;taskmaster <npc> repeat` | Keep doing that taskmaster's tasks until you say "Finish your tasks." |
| `;taskmaster <npc> finish` | Finish a task you're already on. It gets a fresh copy of the instructions. |
| `;taskmaster <npc> find` | Walk to that taskmaster, then stop. |
| `;taskmaster <npc> tools` | List the tools that taskmaster's tasks need. |
| `;taskmaster cycle` | Do tasks for a random taskmaster each time, until you say "Finish your tasks." |
| `;taskmaster marathon` | Zasele only: stocks up on cloth, leather, yarn, thread and pins first, then does tasks back to back, restocking (and repairing) when it runs low. Stops when you say "Finish your tasks." |
| `;taskmaster pickup` | Collect tools waiting at Rangu's. |
| `;taskmaster loot_history` | Show every prize sack recorded so far, by taskmaster. |
| `;taskmaster reset_output` | Clear the "Task Master" window. |

## Usage
`;taskmaster zasele`

`;taskmaster poltu repeat`

`;taskmaster cycle`

`;taskmaster marathon`

`;taskmaster bradyn tools`
