ID: `kryptonite:equipment`

Runs item actions on an item stack in the specified equipment slot.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `equipment_slot` | `"any" "mainhand" "offhand" "hand" "feet" "legs" "chest" "head" "armor" "body" "saddle"` | The equipment slot to run the actions on. | true | / 
| `item_actions` | Item Action, Item Action[] | These actions will be run on the item stack in the specified equipment slot. | true | / |

### Examples

```json
{
    "type": "kryptonite:equipment",
    "equipment_slot": "mainhand",
    "item_actions": {
        "type": "kryptonite:consume",
        "amount": 1
    }
}
```

This example will remove 1 item from the item stack in the entity's `mainhand`