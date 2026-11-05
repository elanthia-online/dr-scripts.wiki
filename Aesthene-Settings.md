## Description
Solves the time locks in Aesthene's Close: a five-letter word in six guesses, with clues after each guess, like Wordle.
* `full`: walks to the apprentice Timekeeper, redeems a time slip, asks for access, attunes to the lock you're shown, and solves it. Run it again for the next slip.
* `solve`: attunes to the lock in your room, or picks up where you left off, and solves it.
* `check`: lists the answers still possible for the lock in your room, without guessing.

###### It knows the answers from `data/base-aesthene.yaml`. If the answer isn't there, it says so; post it in the Lich Discord so it can be added, and meanwhile add it to `aesthene_lock_answers`.
###### When it's done: "aesthene: solved! The word was _word_."

## Settings
### YAML Settings
```yaml
aesthene_lock_answers:
- cloak
- patch
```
| Setting               | Default | Purpose |
|-----------------------|---------|---------|
| aesthene_lock_answers |         | Answers to add to the built-in list. |

### Argument Settings
| Argument | Purpose |
|----------|---------|
| full     | Redeem a slip and solve the lock you're shown. |
| solve    | Solve the lock in this room. |
| check    | List the answers still possible. |

## Usage
`;aesthene full`

`;aesthene check`
