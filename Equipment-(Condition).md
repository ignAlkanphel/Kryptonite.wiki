ID: `kryptonite:equipment`

Checks if the entity has the specified item equipped in the specified equipment slot.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `item_conditions` | Item Condition, Item Condition[] | The item conditions that must be fulfilled by the item. | true | / |
| `equipment_slot` | `"any" "mainhand" "offhand" "hand" "feet" "legs" "chest" "head" "armor" "body" "saddle"` | The equipment slot to check for the item. | true | / |

### Examples

```json
{
    "type": "kryptonite:equipment",
    "item_conditions": {
        "type": "kryptonite:empty"
    },
    "equipment_slot": "mainhand"
}
```

This example will check if the entity has NO item equipped in their `mainhand`

```json
{
    "type": "kryptonite:equipment",
    "item_conditions": {
        "type": "kryptonite:item",
        "block": "minecraft:diamond_sword"
    },
    "equipment_slot": "mainhand"
}
```

This example will check if the entity has a `minecraft:diamond_sword` item equipped in their `mainhand`