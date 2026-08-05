ID: `kryptonite:action_on_land`

Run actions when the entity lands after being airborne.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity upon it landing. | true | / |

### Examples

```json
{
    "type": "kryptonite:action_on_land",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on land!"
    }
}
```

This example will run a command when the entity lands after being in the air.