ID: `kryptonite:block_breaking`

Checks if the player is currently breaking a block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, these conditions must be fulfilled by the block that is breaking. | true | / |
| `using_correct_tool` | (Dynamic) Value | If omitted, the tool is ignored. True requires using the correct tool to harvest, while false requires the incorrect one. | false | false |

### Examples

```json
{
    "type": "kryptonite:block_breaking"
}
```

This example will check if the player is currently breaking a block in general.

```json
{
    "type": "kryptonite:block_breaking",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:diamond_block"
    },
    "using_correct_tool": true
}
```

This example will check if the player is currently breaking a diamond block with the correct tool to harvest.

```json
{
    "type": "kryptonite:block_breaking",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:diamond_block"
    },
    "using_correct_tool": false
}
```

This example will check if the player is currently breaking a diamond block with the incorrect tool to harvest.

```json
{
    "type": "kryptonite:block_breaking",
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:diamond_block"
    }
}
```

This example will check if the player is currently breaking a diamond block, with the tool to harvest not mattering because the `using_correct_tool` field was omitted.
