## Description
Does the non-combat tasks in the sleeping dragon corn maze. Plain `;corn-maze` follows the long route through the maze, doing each task and turning it in, and searching the landmarks it passes for loot and passes. `short` does the short 10-task run with the harried Halfling instead.

###### **Lag can throw it off; keep an eye on it.** If it gets lost, it tells you to find your own way back using the Corn Maze map.
###### For the short run, you need to REDEEM a corn maze pass first.
###### Loot on your `maze_junk` list goes in the trash, and the rest into your `cornmaze_containers`, tried in turn, or is stowed. **When there's no room left, it throws the item away.** At the end it tells you how many kernels you have.

## Settings
### YAML Settings
```yaml
cornmaze_containers:
- backpack
- duffel bag
maze_junk:
- muffin
- socks
worn_trashcan: bin
worn_trashcan_verb: put
```
| Setting             | Default                       | Purpose |
|---------------------|-------------------------------|---------|
| cornmaze_containers |                               | Where to put loot, tried in turn. Without them, it STOWs it. |
| maze_junk           | a long list (see `base.yaml`) | Loot to throw away. Your list replaces the default. |
| worn_trashcan       |                               | A trash container you wear. |
| worn_trashcan_verb  |                               | The verb for your worn trash container. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| short    | Do the short 10-task run with the harried Halfling. |
| noloot   | Do the tasks, only picking up passes. |
| restart  | Do the tasks, with no searching at all. |
| slow     | Move one room at a time, for a slow connection. It always does this outside Profanity and StormFront. |
| manual   | Walk the maze yourself; it searches and loots what you pass. |

## Usage
`;corn-maze`

`;corn-maze short`
