ID: `kryptonite:set_block`

Sets/replaces a block at the action position (offset by the direction of the action).

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block` | Block State | The block state to place. | true | / |

### Examples

```json
{
    "type": "kryptonite:set_block",
    "block": {
        "Name": "minecraft:stone"
    }
}
```

This example will set a stone block at the position of the block action.