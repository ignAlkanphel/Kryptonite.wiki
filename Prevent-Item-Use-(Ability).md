ID: `kryptonite:prevent_item_use`

Prevents the player from using items. (right-click actions such as eating food, using a shield, or placing them as blocks still work).

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `item_conditions` | Item Condition, Item Condition[] | If specified, only items that fulfills these item conditions will be prevented from being used. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_item_use"
}
```

This example will prevent the usage of items in general.