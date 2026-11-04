## Description
Joins classes for you. It runs in the background, and when someone "begins to lecture you on the proper usage of" a skill in your `listen_skills`, it pauses your other scripts, LISTENs to the teacher, and lets your scripts carry on. It keeps running until you stop it.

###### It isn't stopped by `;kill all` or paused by `;pause all`; use `;kill smartlisten`.
###### If it can't pause your scripts yet, it tries again every 30 seconds.

## Settings
### YAML Settings
```yaml
listen_skills:
- Alchemy
- Appraisal
- Arcana
listen_observe: false
```
| Setting        | Default                | Purpose |
|----------------|------------------------|---------|
| listen_skills  | (49 skills, see below) | The skills to accept classes in. |
| listen_observe | false                  | Listen with LISTEN TO _teacher_ OBSERVE. |

The default `listen_skills` is every general skill: Alchemy, Appraisal, Arcana, Athletics, Attunement, Augmentation, Bows, Brawling, Brigandine, Chain Armor, Crossbow, Debilitation, Defending, Enchanting, Engineering, Evasion, First Aid, Forging, Heavy Thrown, Large Blunt, Large Edged, Life Magic, Light Armor, Light Thrown, Locksmithing, Melee Mastery, Missile Mastery, Offhand Weapon, Outdoorsmanship, Outfitting, Parry Ability, Perception, Performance, Plate Armor, Polearms, Scholarship, Shield Usage, Skinning, Slings, Small Blunt, Small Edged, Staves, Stealth, Tactics, Targeted Magic, Twohanded Blunt, Twohanded Edged, Utility and Warding. Your own list replaces it.

It adds some skills for you:
* Everyone except Barbarians and Thieves: Life, Elemental, Lunar and Holy Magic.
* Barbarian: Expertise and Inner Fire, and it takes out Arcana. Bard: Bardic Lore. Cleric: Theurgy. Empath: Empathy. Moon Mage: Astrology. Necromancer: Thanatology and Arcane Magic. Paladin: Endurance. Ranger: Instinct. Thief: Backstab and Inner Magic. Trader: Trading. Warrior Mage: Summoning and Elemental Magic.

### Argument Settings
None.

## Usage
`;smartlisten`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - smartlisten
```
