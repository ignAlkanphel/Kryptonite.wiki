ID: `kryptonite:vehicle_riding_action`

Runs actions on the entity/entities being ridden by said entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `actions` | Action, Action[] | If specified, runs the actions on the entity/entities being ridden. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, runs these actions on the entity/entities being ridden. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only runs the actions if these conditions are fulfilled. | false | / |
| `recursive` | (Dynamic) Value | If set to true, the specified actions will run on all entities that are being ridden. | false | false |

### Examples

```json
{
    "type": "kryptonite:vehicle_passenger_action",
    "actions": {
        "type": "palladium:run_command",
        "command": "effect give @s minecraft:speed 30 2"
    }
    "recursive": true
}
```

This example will apply `minecraft:speed` effect with an amplifier of 2 for 30 seconds to the entity that is currently being ridden by the entity that run the `actions`.