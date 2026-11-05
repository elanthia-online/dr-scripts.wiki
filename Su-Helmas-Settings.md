## Description
Does the non-combat tasks in the Su Helmas catacombs. It joins the empath in violet robes, who leads you in, and does each task as it comes: it SEARCHes, SITs, MEDITATEs, CLIMBs, DODGEs, CRAWLs, BREAKs the barrier (magic users INVOKE instead) and SMITEs (Empaths TOUCH the seed). When the guide gives you something, it stows it in your `loot_container` and joins again, until the guide thanks you for all your hard work.

###### If the guide is busy, you need a pass: with `redeem_contract`, it redeems a contract from your `contract_container`; otherwise "You need to REDEEM a Su Helmas contract first, then retry this script."
###### To break the barrier you need a melee weapon in your right hand; set `weapon` and it wields it at the start.

## Settings
### YAML Settings
```yaml
suhelmas:
  catacombs:
    loot_container: backpack
    redeem_contract: true
    contract_container: backpack
    weapon: scimitar
```
**If you set `suhelmas`, copy every setting into it.** Your own block replaces the whole default.

| Setting            | Default | Purpose |
|--------------------|---------|---------|
| loot_container     |         | Where to put rewards. Without it, it STOWs them. |
| redeem_contract    | false   | Redeem a contract when you need a pass. |
| contract_container |         | Where your contracts are. |
| weapon             |         | A melee weapon to wield, for breaking the barrier. |

### Argument Settings
None.

## Usage
`;su-helmas`
