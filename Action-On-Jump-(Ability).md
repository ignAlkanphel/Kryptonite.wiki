ID: `kryptonite:action_on_jump`

Runs actions when the entity jumps.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity upon it jumping. | true | / |

### Examples

```json
{
    "type": "kryptonite:action_on_jump",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on jump!"
    }
}
```

This example will run a command when the entity jumps.