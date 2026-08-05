ID: `kryptonite:block`

Checks whether the block is of a specified type.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block` | Block ID(s) / Tag(s) | Block IDs or tags the block(s) must be. | true | / |

### Examples

```json
{
    "type": "kryptonite:block",
    "block": "minecraft:stone"
}
```

This example will check if the block is a `minecraft:stone` block
