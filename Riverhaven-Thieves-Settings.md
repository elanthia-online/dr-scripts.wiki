## Description
Finds the Thieves' guild in Riverhaven, which hides in one of six places. It walks to each in turn, gets in with your password, and looks for Crow. When it finds him, it pauses so you can do your business; `;unpause riverhaven-thieves` takes you back out and stops it. If he isn't there, it leaves and tries the next place.

## Settings
### YAML Settings
```yaml
riverhaven_password: secret
```
| Setting             | Default | Purpose |
|---------------------|---------|---------|
| riverhaven_password |         | **Required.** The guild's password. `;vars set riverhaven_password=_password_` wins over this. |

### Argument Settings
None.

## Usage
`;riverhaven-thieves`
