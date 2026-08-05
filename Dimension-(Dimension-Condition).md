ID: `kryptonite:dimension`

Checks if the dimension matches the specified id.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `dimension` | Identifier | The dimension id to check. | true | / |

### Examples

```json
{
    "type": "kryptonite:dimension",
    "dimension": "minecraft:overworld"
}
```

This example will check if the dimension is the default Overworld.