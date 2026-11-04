## Description
Turns on your gweth and sets up your ESP channels. It TOUCHes your gweth (getting and wearing it if you aren't), listens to the channels you choose and stops listening to the rest, sets the channel you send on, and shows your channels.

###### Without a gweth: "You don't have a gweth!" If it breaks: "Uh oh, your gweth broke!"

## Settings
### YAML Settings
```yaml
esp_channels:
- General
- Guild
- Local
- Personal
- Private
- Race
- Trade
esp_default_channel: General
esp_listen_all: false
```
| Setting             | Default     | Purpose |
|---------------------|-------------|---------|
| esp_channels        | (all seven) | The channels to listen to: any of General, Trade, Guild, Race, Local, Private and Personal. It stops listening to the others. |
| esp_default_channel | General     | The channel you send on. |
| esp_listen_all      |             | Listen to every channel with ESP LISTEN ALL, ignoring `esp_channels`. |

### Argument Settings
None.

## Usage
`;esp`

#### Autostart
Add it to the `autostarts:` list in your setup YAML:
```yaml
autostarts:
  - esp
```
