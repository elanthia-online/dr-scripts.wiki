## Description
For Clerics: does the commune quest for your circle, taking you through it and waiting while the long parts play out. Run it at the circle the quest is for:

| Circle | Quest           | What it does |
|--------|-----------------|--------------|
| 2      | Tamsine         | Buys a flower in Crossing and offers it on the flat rock. |
| 3      | Eluned          | Meditates by the water, dives deeper and swims down, then meditates again. |
| 8      | Kertigen        | Says GREK at the door, follows the brightest torches and the floor carvings, and prays. |
| 12     | Hodierna        | Reads the book, then takes the flame. |
| 15     | Eluned's second | Asks Bartling about Eluned and the sea, then dives off the cliff. |
| 20     | Meraud          | Climbs the tower and scratches the wolf statue. |
| 35     | Glythtide       | Drinks the wine, gathers a petal and some rue, and goes through the trapdoor. |

###### At any other circle: "\*\*\*CANNOT DETERMINE WHICH QUEST TO DO\*\*\*". It sends INFO first, so it knows your circle.
###### For Eluned, if you did Tamsine's too recently, it tries again every minute until it can.
###### For Glythtide, if you've gathered petals or rue too recently, it stops; try again in 2 hours.
###### For Tamsine, it makes sure you carry 25 coppers in Crossing's currency.
###### It empties your hands first. Anyone else: "\*\*\*MUST BE A CLERIC\*\*\*".

## Settings
### YAML Settings
None.

### Argument Settings
None.

## Usage
`;cleric-quests`
