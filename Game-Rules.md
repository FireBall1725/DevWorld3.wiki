Every game rule goes under `game_rules` in `config/devworld.json`, by its in-game name. Booleans are `true` or `false`, numbers are plain integers. A wrong name or a wrong value type is logged and skipped, and the rest of the file still loads.

The names and defaults below are from Minecraft 1.21.1. 1.19.2 and 1.20.1 have fewer rules, and a rule the game doesn't have is skipped. Minecraft 26.1 renamed most of them, so see [the 26.1 names](#minecraft-261-and-later) further down.

The tables show the vanilla default. DevWorld 3 starts with `doDaylightCycle`, `doWeatherCycle`, `doFireTick`, `mobGriefing` and `doInsomnia` set to `false`, and `disableRaids` set to `true`. `doMobSpawning` stays `true`. Any rule you don't list keeps its vanilla value.

## Examples

A quiet build world, where nothing changes on its own:

```json
"game_rules": {
  "doDaylightCycle": false,
  "doWeatherCycle": false,
  "doMobSpawning": false,
  "doFireTick": false,
  "mobGriefing": false,
  "randomTickSpeed": 0
}
```

Redstone and command block testing, with no output spam and bigger limits:

```json
"game_rules": {
  "commandBlockOutput": false,
  "sendCommandFeedback": false,
  "logAdminCommands": false,
  "maxCommandChainLength": 1000000,
  "commandModificationBlockLimit": 1000000
}
```

Mob and combat testing, with hostile spawns on and a fast respawn:

```json
"game_rules": {
  "doMobSpawning": true,
  "doInsomnia": true,
  "doImmediateRespawn": true,
  "keepInventory": true,
  "showDeathMessages": false
}
```

Crop and growth testing, where plants grow 10 times faster than vanilla:

```json
"game_rules": {
  "randomTickSpeed": 30,
  "doWeatherCycle": false
}
```

## Time and weather

| Rule | Default | Example | What it does |
|---|---|---|---|
| `doDaylightCycle` | `true` | `false` | Time moves on. Off freezes it at `time_of_day`. |
| `doWeatherCycle` | `true` | `false` | Weather changes. Off keeps the current weather. |
| `randomTickSpeed` | `3` | `0`, `30` | Random ticks per chunk section per tick. `0` stops crop growth and leaf decay, `30` is 10 times faster. |

## Spawning

| Rule | Default | Example | What it does |
|---|---|---|---|
| `doMobSpawning` | `true` | `false` | Mobs spawn naturally. |
| `doInsomnia` | `true` | `false` | Phantoms spawn when a player hasn't slept. |
| `doPatrolSpawning` | `true` | `false` | Pillager patrols spawn. |
| `doTraderSpawning` | `true` | `false` | Wandering traders spawn. |
| `doWardenSpawning` | `true` | `false` | Wardens spawn from sculk shriekers. |
| `disableRaids` | `false` | `true` | Raids don't start. |
| `spawnRadius` | `10` | `0` | Blocks around the world spawn where players spawn and respawn. `0` puts everyone on the spawn block. |
| `spawnChunkRadius` | `2` | `0` | Radius of chunks around spawn that stay loaded. |

## Mobs

| Rule | Default | Example | What it does |
|---|---|---|---|
| `mobGriefing` | `true` | `false` | Mobs can change blocks. Creepers, endermen, ghasts and zombies breaking doors all stop. |
| `maxEntityCramming` | `24` | `0` | Entities in one block before they take damage. `0` turns the limit off. |
| `forgiveDeadPlayers` | `true` | `false` | Angered neutral mobs calm down when their target dies. |
| `universalAnger` | `false` | `true` | An angered neutral mob attacks any nearby player. |

## Players

| Rule | Default | Example | What it does |
|---|---|---|---|
| `keepInventory` | `false` | `true` | Items and experience stay on death. |
| `doImmediateRespawn` | `false` | `true` | Skips the death screen. |
| `doLimitedCrafting` | `false` | `true` | Only unlocked recipes can be crafted. |
| `naturalRegeneration` | `true` | `false` | Health comes back from a full hunger bar. |
| `fallDamage` | `true` | `false` | Falling hurts. |
| `fireDamage` | `true` | `false` | Fire and lava hurt. |
| `drowningDamage` | `true` | `false` | Running out of air hurts. |
| `freezeDamage` | `true` | `false` | Powder snow hurts. |
| `enderPearlsVanishOnDeath` | `true` | `false` | Ender pearls a player threw vanish when they die. |
| `playersSleepingPercentage` | `100` | `1`, `0` | Share of players who must be in bed to skip the night. `0` and `1` both let one player do it. |
| `playersNetherPortalDefaultDelay` | `80` | `1` | Ticks standing in a portal before a survival player travels. |
| `playersNetherPortalCreativeDelay` | `1` | `0` | The same wait for creative players. |
| `spectatorsGenerateChunks` | `true` | `false` | Spectators load new chunks as they fly. |
| `disableElytraMovementCheck` | `false` | `true` | The server stops checking elytra speed. |

## Drops

| Rule | Default | Example | What it does |
|---|---|---|---|
| `doTileDrops` | `true` | `false` | Broken blocks drop items. |
| `doMobLoot` | `true` | `false` | Mobs drop loot. |
| `doEntityDrops` | `true` | `false` | Minecarts, boats and item frames drop items. |
| `blockExplosionDropDecay` | `true` | `false` | Some blocks lost to block explosions drop nothing. Off drops them all. |
| `mobExplosionDropDecay` | `true` | `false` | The same for creepers and other mob explosions. |
| `tntExplosionDropDecay` | `false` | `true` | The same for TNT. |
| `projectilesCanBreakBlocks` | `true` | `false` | Arrows and wind charges can break blocks like decorated pots. |

## World updates

| Rule | Default | Example | What it does |
|---|---|---|---|
| `doFireTick` | `true` | `false` | Fire spreads and burns out. |
| `doVinesSpread` | `true` | `false` | Vines spread on their own. |
| `lavaSourceConversion` | `false` | `true` | Flowing lava between two lava sources becomes a source. |
| `waterSourceConversion` | `true` | `false` | Flowing water between two water sources becomes a source. |
| `snowAccumulationHeight` | `1` | `8` | Layers of snow that build up in a snowfall. |

## Chat and commands

| Rule | Default | Example | What it does |
|---|---|---|---|
| `announceAdvancements` | `true` | `false` | Advancements are announced in chat. |
| `showDeathMessages` | `true` | `false` | Deaths are announced in chat. |
| `commandBlockOutput` | `true` | `false` | Command blocks send their output to admins. |
| `sendCommandFeedback` | `true` | `false` | Commands reply to the player who ran them. |
| `logAdminCommands` | `true` | `false` | Admin commands are written to the log. |
| `commandModificationBlockLimit` | `32768` | `1000000` | Blocks one command like `fill` or `clone` can change. |
| `maxCommandChainLength` | `65536` | `1000000` | Commands that can run in one chain. |
| `maxCommandForkCount` | `65536` | `1000000` | Contexts one `execute` can fork into. |
| `reducedDebugInfo` | `false` | `true` | Hides coordinates and other detail from the F3 screen. |
| `globalSoundEvents` | `true` | `false` | Sounds like the Ender Dragon dying are heard everywhere. |

## Minecraft 26.1 and later

26.1 renamed the rules to snake case. The config still takes the names above for most of them and translates them. The new names work too, and are the only form for the rules in the last table.

| Name above | 26.1 name | Note |
|---|---|---|
| `doDaylightCycle` | `advance_time` | |
| `doWeatherCycle` | `advance_weather` | |
| `doMobSpawning` | `spawn_mobs` | |
| `doInsomnia` | `spawn_phantoms` | |
| `doPatrolSpawning` | `spawn_patrols` | |
| `doTraderSpawning` | `spawn_wandering_traders` | |
| `doWardenSpawning` | `spawn_wardens` | |
| `disableRaids` | `raids` | Value flipped. `disableRaids: true` is `raids: false`. |
| `disableElytraMovementCheck` | `elytra_movement_check` | Value flipped. |
| `doTileDrops` | `block_drops` | |
| `doMobLoot` | `mob_drops` | |
| `doEntityDrops` | `entity_drops` | |
| `doVinesSpread` | `spread_vines` | |
| `announceAdvancements` | `show_advancement_messages` | |
| `doFireTick` | `fire_spread_radius_around_player` | A number now. `false` sets `0` and `true` sets `128`. |
| `doImmediateRespawn` | `immediate_respawn` | |
| `doLimitedCrafting` | `limited_crafting` | |
| `keepInventory` | `keep_inventory` | |

Every other rule above becomes its snake case form in the same way, for example `mobGriefing` is `mob_griefing` and `fallDamage` is `fall_damage`.

Six rules were renamed in a way the translation doesn't cover, so on 26.1 and later write the new name. The old name is logged as unknown and skipped.

| 1.21.1 name | 26.1 name |
|---|---|
| `naturalRegeneration` | `natural_health_regeneration` |
| `spawnRadius` | `respawn_radius` |
| `snowAccumulationHeight` | `max_snow_accumulation_height` |
| `commandModificationBlockLimit` | `max_block_modifications` |
| `maxCommandChainLength` | `max_command_sequence_length` |
| `maxCommandForkCount` | `max_command_forks` |

`spawnChunkRadius` is gone in 26.1. The default for `playersNetherPortalCreativeDelay` also changed, from `1` to `0`.

To share one config across versions, put both names in `game_rules`. Each version applies the one it knows and skips the other with a log line.

### Rules added in 26.1

| Rule | Default | Example | What it does |
|---|---|---|---|
| `pvp` | `true` | `false` | Players can hurt each other. |
| `locator_bar` | `true` | `false` | Shows the locator bar. |
| `spawn_monsters` | `true` | `false` | Hostile mobs spawn naturally. `spawn_mobs` still covers every mob. |
| `tnt_explodes` | `true` | `false` | TNT can explode. |
| `command_blocks_work` | `true` | `false` | Command blocks run. |
| `spawner_blocks_work` | `true` | `false` | Mob spawners spawn. |
| `allow_entering_nether_using_portals` | `true` | `false` | Nether portals work. |
