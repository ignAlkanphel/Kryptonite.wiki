ID: `kryptonite:equipable`

Checks whether the item is able to be equipped.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `equipment_slot` | `"any" "mainhand" "offhand" "hand" "feet" "legs" "chest" "head" "armor" "body" "saddle"` | If specified, checks if the item is equipable in the specified equipment slot. | false | / |

### Examples

```json
{
    "type": "kryptonite:equipable"
}
```

This example will check if the item is equipable in general.

```json
{
    "type": "kryptonite:equipable",
    "equipment_slot": "chest"
}
```

This example will check if the item is equipable to the `chest` slot.
