## Description
For Hollow Eve: plays Boggle Blast over and over. It pays the pumpkin farmer 200 Dokoras (waiting for a free game room), loads and fires the slingshot five times, and collects the prize. It sorts prizes as it goes: junk in the bucket, wallets into your `boggle_stow_container`, tickets combined into stacks (full stacks go in your `boggle_full_container`), everything else stowed. It throws away pumpkins left in your container.

###### When you're bleeding, it goes out by the spider path to run `;safe-room` and comes back; this assumes you've bought quick spider travel.
###### With `boggle_withdraw`, it withdraws `boggle_cash_on_hand` when you're down to 200 Dokoras, and stops when the bank won't give any ("Out of cash!").

## Settings
### YAML Settings
```yaml
boggle_stow_container: backpack
boggle_full_container: haversack
boggle_withdraw: true
boggle_cash_on_hand: 50 platinum
boggle_junk:
- doll
- fan
```
| Setting               | Default     | Purpose |
|-----------------------|-------------|---------|
| boggle_stow_container | backpack    | Your main container, the one STORE DEFAULT uses. |
| boggle_full_container | haversack   | A different container, for full ticket stacks. |
| boggle_withdraw       | true        | Withdraw Dokoras when you run low. |
| boggle_cash_on_hand   | 50 platinum | How much to withdraw. |
| boggle_junk           |             | Prizes to put in the bucket. |

### Argument Settings
None.

## Usage
`;boggle_blast`
