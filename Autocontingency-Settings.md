## Description
For Moon Mages: sets up or invokes Contingency. To set it up, it walks to the room you give and casts every spell in your `contingency` waggle set with CAST _anchor_. To use it, `;autocontingency invoke` INVOKEs CONTINGENCY if you have one up, or says "No contingency".

###### Setting up only works while a moon is up with at least 32 more minutes, from moonwatch's moon data. Otherwise it does nothing.

## Settings
### YAML Settings
```yaml
waggle_sets:
  contingency:
    Contingency:
      abbrev: contingency
      mana: 30
```
| Setting                  | Default | Purpose |
|--------------------------|---------|---------|
| waggle_sets: contingency |         | **Required for setting up.** The spells to cast. It adds the anchor to each spell's `cast`. |

### Argument Settings
| Argument        | Purpose |
|-----------------|---------|
| _anchor_ _room_ | Walk to this room and cast your `contingency` spells at the anchor. |
| invoke          | Invoke your contingency. |

## Usage
`;autocontingency anchor 1234`

`;autocontingency invoke`
