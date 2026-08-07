ID: `kryptonite:action_on_game_event`

Runs actions upon the entity emitting game events.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity when the game events are emitted. | false | / |
| `game_events` | Game Event ID(s) / Tag(s) | If specified, the actions will only run when these game events are emitted. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_game_event",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on game event!"
    },
    "game_events": "minecraft:step"
}
```

This example will run a command when the entity emits a `minecraft:step` game event.

```json
{
    "type": "kryptonite:action_on_game_event",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on game event!"
    },
    "game_events": [
      "minecraft:hit_ground",
      "minecraft:step"
    ]
}
```

This example will run a command when the entity emits the `minecraft:hit_ground` OR `minecraft:step` game event.
