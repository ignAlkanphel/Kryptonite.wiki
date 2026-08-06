ID: `kryptonite:prevent_game_event`

Prevents the entity from emitting game events.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Action, Action[] | The actions to run on the entity when the game events are prevented. | false | / |
| `game_events` | Game Event ID(s) / Tag(s) | The game events to prevent. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_game_event",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say A game event was prevented!"
    },
    "game_events": "minecraft:hit_ground"
}
```

This example will run a command on the entity if the `minecraft:hit_ground` game event was prevented.

```json
{
    "type": "kryptonite:prevent_game_event",
    "game_events": [
        "minecraft:teleport",
        "minecraft:step"
    ]
}
```

This example will prevent the entity from causing the listed game events.