ID: `kryptonite:keep_inventory`

Prevents specific items in specific slots from dropping upon the player dying.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `slots` | [Slot Ranges](https://github.com/ignAlkanphel/Kryptonite/wiki/Slot-Ranges-(Setting-Type)) | If specified, only these slots are affected. | false | / |
| `curios_slots` | String | If specified, only these slots from the Curios mod are affected (independently from the `slots` field). | false | / |
| `item_conditions` | Item Condition, Item Condition[] | If specified, only items that fulfill these conditions are affected. | false | / |

### Examples

```json
{
    "type": "kryptonite:keep_inventory"
}
```

This example will act like the `minecraft:keep_inventory` game rule for the player.

```json
{
    "type": "kryptonite:keep_inventory",
    "slots": [
        "hotbar.*"
    ],
    "curios_slots": [
        "rings"
    ]
}
```

This example will, upon the player dying, keep their entire hotbar and `rings` slots from the Curios mod (if installed).