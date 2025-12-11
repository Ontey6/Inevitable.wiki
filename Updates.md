# [1.0 (Alpha version)](Version-1.0)
GUI & fly command, Join & Quit messages

## Added
- Customizable console prefix (in config.yml: `format.prefix`)
- Customizable placeholder format (in config.yml: `format.placeholder-prefix`)
- Ability to customize join message. Non-modular, supports the Color API (in config.yml: `join-message`)
- Ability to customize quit message. Non-modular, supports the Color API (in config.yml: `quit-message`)
- Ability to run actions on join. Uses the ActionSection API (in config: `on-join`)
- Ability to run actions on quit. Uses the ActionSection API (in config: `on-quit`)
- ### Commands:
  - /fly
  - /anvil
  - /cartography
  - /crafting
  - /enchanting
  - /enderchest
  - /grindstone
  - /loom
  - /smithing
  - /stonecutter
- Ability to customize commands in commands.yml (Changing the name might not work correctly)