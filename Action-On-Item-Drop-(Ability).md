ID: `kryptonite:action_on_item_drop`

Runs actions when the player throws/drops an item.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the player when they drop an item. | false | / |
| `item_actions` | Item Action, Item Action[] | The item actions to run on the dropped item. | false | / |
| `item_conditions` | Item Condition, Item Condition[] | If specified, only enables if the dropped item fulfills these item conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_item_drop",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say You dropped up an item!"
    }
}
```

This example will run a command when the player drops an item in general.

```json
{
    "type": "kryptonite:action_on_item_fished",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say You dropped a diamond!"
    },
    "item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:diamond"
    }
}
```

This example will run a command when the player drops a `minecraft:diamond` item.