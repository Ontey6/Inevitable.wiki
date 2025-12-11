# Features
1.0 brings the first feature set

## Custom join & quit message
The join message is the message that every player gets sent when a player joins the server.

The same goes for the quit message, but that is sent when a player leaves/quits.

They are located in the config.yml file: `join-message`, `quit-message`.

Sadly, you can't fully disable these features yet, but the closes it gets to is setting the message to the minecraft default:

```yaml
join-message: '&e<player> joined the game'
quit-message: '&e<player> left the game'
```

## On join & on quit actions
Some actions that get executed when a player joins or quits.

NOTE: players won't be able to see messages sent on quit.

They are located in the config.yml file: `on-join`, `on-quit`.

They use the ActionSection API (example in config.yml, `action-section`)

```yaml
on-join:
  message: 'Welcome to the server!'
  actionbar: '&aWelcome' # corrected

on-quit: {}
```

Disable them by emptying the section:

```yaml
on-join: {}
# or
on-quit:
```

# Commands

## Configuration of Commands
A command-configuration will look like this on v1.0:

```yaml
enderchest:
    name: enderchest
    description: Opens your enderchest
    usage: /<command> [player]
    enabled: true
    permission: inevitable.command.enderchest
    aliases:
    - ec
    options: {}
```

## Fly Command
Toggles whether you can fly

Command: `/fly`

Usage: `/fly <on|off|toggle> [target]`

## GUI Commands
These are commands that always open a utility block _(crafting table, anvil...)_.
They all open the utility block of their name and have a common usage.

Usage: `/<cmd> [target]`

### List
  - /anvil
  - /cartography
  - /crafting
  - /enchanting
  - /enderchest
  - /grindstone
  - /loom
  - /smithing
  - /stonecutter

# [API's](https://github.com/Ontey6/Inevitable/releases/tag/v1.0)
- [Color API](https://github.com/Ontey6/Inevitable/releases/download/v1.0/ColorAPI-v1.0.java)
- [ActionSection API](https://github.com/Ontey6/Inevitable/releases/download/v1.0/ActionSectionAPI-v1.0.java)