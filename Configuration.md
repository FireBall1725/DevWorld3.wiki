DevWorld 3 reads one JSON file, `config/devworld.json`. The first launch writes it with the defaults, so you can open it and edit it. Every key is optional; anything you leave out keeps its default.

```json
{
  "world_config": {
    "world_name": "DevWorld",
    "world_generation_preset": "minecraft:bedrock,3*minecraft:stone,116*minecraft:sandstone;minecraft:desert",
    "bonus_chest": false,
    "game_mode": "creative",
    "difficulty": "normal",
    "seed": 0,
    "generate_structures": false,
    "allow_commands": true,
    "time_of_day": 6000
  },
  "game_rules": {
    "doDaylightCycle": false,
    "doWeatherCycle": false,
    "doFireTick": false,
    "mobGriefing": false,
    "doMobSpawning": true,
    "disableRaids": true,
    "doInsomnia": false
  }
}
```

### World settings

- `world_name` is the folder the dev world is saved in.
- `world_generation_preset` is a flat world preset string, in the same format as the flat world screen.
- `game_mode` is `survival`, `creative`, `adventure` or `spectator`.
- `difficulty` is `peaceful`, `easy`, `normal` or `hard`.
- `time_of_day` is the time the world is set to when it opens. It only applies while `doDaylightCycle` is off.

### Game rules

`game_rules` takes any vanilla game rule by its in-game name, and rules added by other mods work too. A wrong name or a wrong value type is logged and skipped.

From Minecraft 26.1 the rules were renamed. Most of the names above are translated for you, and `disableRaids` becomes `raids` with the value flipped. The new names work as well.

The full list, with defaults and example values, is on the [Game Rules](https://github.com/FireBall1725/DevWorld3/wiki/Game-Rules) page.

Older config files used keys like `rule_daylight` and `daylight_time`. They are still read and rewritten with the new names.

### Shared defaults

Set the `DEVWORLD_CONFIG` environment variable to the URL of a JSON file in the same format, and it is used as the defaults for everyone who sets it. Your local `config/devworld.json` still wins over it. The title screen shows a green line in the top left when the external file loaded, and a red one when it did not.

To pick up a changed external file, delete `config/devworld.json` and launch again, so it is written fresh.
