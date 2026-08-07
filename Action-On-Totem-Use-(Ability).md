ID: `kryptonite:action_on_wake_up`

Run actions when the player wakes up from sleeping.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the player when waking up. | false | / |
| `block_actions` | Block Action, Block Action[] | The actions to run on the block the player was sleeping on. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only runs the actions if the sleeping block fulfills these conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_wake_up",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Action on wake up!"
    },
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:red_bed"
    }
}
```

This example will run a command on the player if they slept in a `minecraft:red_bed` block.