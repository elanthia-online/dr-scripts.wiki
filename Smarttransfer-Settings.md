## Description
For Empaths: takes another player's wounds, but only as much as is safe for you. It perceives your own wounds and TOUCHes the player, adds their wounds to yours (a fresh wound you take also adds to your scars), and leaves alone any body part where the total would go above 12. If every part is safe, it uses TRANSFER _player_ QUICK ALL; otherwise it transfers each safe part separately.

###### If the player avoids your touch, it stops.

## Settings
### YAML Settings
None.

### Argument Settings
| Argument | Purpose |
|----------|---------|
| _player_ | **Required.** Who to heal. |
| bleed    | Leave their external bleeders: for a part with a serious fresh external wound, it takes only the internal wounds and the external scar. |

## Usage
`;smarttransfer Someone`

`;smarttransfer Someone bleed`
