ID: `kryptonite:offset`

Checks block conditions with an offset position relative to the entity's current block position.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | The block conditions to check at the offset position. | true | / |
| `x` | (Dynamic) Value | How much to offset the position on the x-axis. | false | 0 |
| `y` | (Dynamic) Value | How much to offset the position on the y-axis. | false | 0 |
| `z` | (Dynamic) Value | How much to offset the position on the z-axis. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:offset",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:stone"
    }
    "y": 1
}
```

This example will check if the block above the block is a `minecraft:stone` block.