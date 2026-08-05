ID: `kryptonite:nbt`

Checks the NBT of a block entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `nbt` | NBT | The NBT data to check for. | true | / |

### Examples

```json
{
    "type": "kryptonite:nbt",
    "nbt": {
        "CustomName": "Test Chest",
        "Items": []
    }
}
```

This example will check if the block entity has the custom name of `Test Chest` and has no items inside.