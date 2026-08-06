ID: `kryptonite:action_on_item_fished`

Runs actions when the player reels in an item with a fishing rod.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions that will be run on the player after they reeled an item. | false | / |
| `item_actions` | Item Action, Item Action[] | The item actions that will be run on the reeled item. | false | / |
| `item_conditions` | Item Condition, Item Condition[] | If specified, the actions will only run if these item conditions are fulfilled by the reeled item. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_item_fished",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say You fished up an item!"
    }
}
```

This example will run a command when the player reels in an item in general.

```json
{
    "type": "kryptonite:action_on_item_fished",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say You fished up raw cod!"
    },
    "item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:cod"
    }
}
```

This example will run a command when the player reels in a `minecraft:cod` item.