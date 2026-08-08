ID: `kryptonite:inventory`

Checks and compares the inventory of the entity.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Slot_sources |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `process_mode` | `"stacks" "items"` | Determines how the item stacks in the inventory are evaluated. | false | ITEMS |
| `item_conditions` | Item Condition, Item Condition[] | If specified, only account for items from the inventory that fulfill these conditions. | false | / |
| `slots` | Slot Ranges | If specified, only items from these specified item slots are evaluated. | false | / |
| `curios_slots` | String | If specified, these slots from the Curios mod are also evaluated (independently from the `slots` field). An empty list evaluates all Curios slots. If this field is not specified at all, Curios slots are not evaluated. | false | / |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Determines how the amount of items/stacks that were evaluated should be compared to the specified value. | false | GREATER_THAN |
| `compare_to` | Integer | The value at which the amount of items/stacks that were evaluated will be compared to. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:inventory",
    "process_mode": "stacks",
    "comparator": ">=",
    "compare_to": 10
}
```

This example will check if 10 or more slots are occupied by any items in the inventory.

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

This example will check if the entity has 16 or less individual items that are included in the tag `#minecraft:flowers (data\minecraft\tags\block\)` in the inventory.