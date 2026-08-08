ID: `kryptonite:prevent_teleport`

Prevents teleporting by the specified sources for the entity that has this ability.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these modifiers will be applied to the destroy speed. | false | / |
| `from_dimension_conditions` | Dimension Condition, Dimension Condition[] | pppp | false | / |
| `to_dimension_conditions` | Dimension Condition, Dimension Condition[] | pppp | false | / |
| `min_distance` | (Dynamic) Value | pppp | false | / |
| `max_distance` | (Dynamic) Value | pppp | false | / |
| `source` | `"command_teleport" "command_spread_players" "dimension_travel" "ender_entity" "ender_pearl" "item_consumption"` | pppp | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_teleport",
    "source": "ender_pearl"
}
```

This example will prevent the entity from teleporting via ender pearls.

```json
{
    "type": "kryptonite:prevent_teleport",
    "from_dimension_conditions": {
        "type": "kryptonite:dimension",
        "dimension": "minecraft:overworld"
    },
    "to_dimension_conditions": {
        "type": "kryptonite:dimension",
        "dimension": "minecraft:the_nether"
    },
    "source": "dimension_travel"
}
```

This example will prevent the entity from teleporting to the Nether dimension if they are in the Overworld dimension.