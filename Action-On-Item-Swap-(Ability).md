ID: `kryptonite:action_on_item_swap`

Runs actions when a player swaps items between their main hand & off hand.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these actions will be run on the player when the swap conditions are fulfilled. | false | / |
| `main_item_actions` | Item Action, Item Action[] | If specified, these item actions will be run on the item swapped into the main hand. | false | / |
| `off_item_actions` | Item Action, Item Action[] | If specified, these item actions will be run on the item swapped into the off hand. | false | / |
| `main_item_conditions` | Item Condition, Item Condition[] | If specified, the main hand item after the swap must fulfill these conditions. | false | / |
| `off_item_conditions` | Item Condition, Item Condition[] | If specified, the off hand item after the swap must fulfill these conditions. | false | / |
| `trigger` | `"main" "off" "both"` | If specified, the off hand item after the swap must fulfill these conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:action_on_item_swap",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Diamond in main hand + Coal in off hand!"
    },
    "main_item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:diamond"
    },
    "off_item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:coal"
    }
}
```

This example will run a command if the player swaps a `minecraft:diamond` item in their mainhand with a `minecraft:coal` item in their offhand.

```json
{
    "type": "kryptonite:action_on_item_swap",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "say Dirt in off hand!"
    },
    "off_item_conditions": {
        "type": "kryptonite:item",
        "item": "minecraft:dirt"
    },
    "trigger": "off"
}
```

This example will run a command if the player swaps a `minecraft:dirt` item to their offhand.