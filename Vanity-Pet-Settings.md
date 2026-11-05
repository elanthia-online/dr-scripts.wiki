## Description
Puts your vanity pet away, or lets it out. `stow` picks your pet up (waiting up to 15 seconds for it to catch up, if it's following you) and puts it in its home. `drop` takes it out and sets it on the ground. Handy in a hunt's `before` and `after` lists.

###### Some rooms, like banks, don't allow pets on the ground; it puts the pet back.

## Settings
### YAML Settings
```yaml
vanity_pet_action: stow
vanity_pet_name: kitten
vanity_pet_container: basket
```
| Setting              | Default | Purpose |
|----------------------|---------|---------|
| vanity_pet_action    | stow    | What to do when you don't say: `stow` or `drop`. |
| vanity_pet_name      |         | Your pet's noun. |
| vanity_pet_container |         | Your pet's home, which you must be holding or wearing. |

### Argument Settings
| Argument     | Purpose |
|--------------|---------|
| stow or drop | What to do. |
| _pet_        | The pet's noun, instead of `vanity_pet_name`. |
| _container_  | Its home, instead of `vanity_pet_container`. |
| debug        | Show debug messages. `;vars set pet_debug=true` does the same every time. |

## Usage
`;vanity-pet stow`

`;vanity-pet drop`
