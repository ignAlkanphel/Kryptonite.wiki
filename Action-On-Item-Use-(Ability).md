ID: `kryptonite:action_on_item_use`

Runs actions when the player uses an item (e.g. drawing a bow or eating food).

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these actions will be run on the player after they use an item. | false | / |
| `item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the remaining item. | false | / |
| `item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only run if these conditions are fulfilled by the item before use. | false | / |
| `trigger` | `"start" "tick" "stop" "finish" "instant"` | At which point the actions run. | false | FINISH |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:action_on_item_use",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Stopped drawing bow!"
    },
    "item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:bow"
    },
    "trigger": [
        "finish"
    ]
}
```

This example will run a command upon the player stopping their bow from being drawn using the `finish` trigger.

```json
{
    "type": "kryptonite:action_on_item_use",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Ender Pearl thrown!"
    },
    "item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:ender_pearl"
    },
    "trigger": [
        "instant"
    ]
}
```

This example will run a command upon the player throwing an ender pearl using the `instant` trigger.