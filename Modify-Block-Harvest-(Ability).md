ID: `kryptonite:modify_block_harvest`

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only applies to blocks that fulfill these conditions. | false | / |
| `allow` | Boolean | If true, allows harvesting. If false, prevents it. | false | true |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:modify_block_harvest",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:diamond_block"
    }
}
```

This example will allow the player to mine a `minecraft:diamond_block` with no item in their hand and still have it drop.