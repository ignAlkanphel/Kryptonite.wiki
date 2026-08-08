ID: `kryptonite:modify_block_destroy_speed`

Modifies how fast the player destroys blocks.

| Note |
| ---- |
| See also: https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type) |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modifiers` | [Value Modifier (amount*, operation*)](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type)) | If specified, these modifiers will be applied to the destroy speed. | false | / |
| `hardness_modifiers` | [Value Modifier (amount*, operation*)](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type)) | If specified, these modifiers will be applied to the effective destroy speed value of the block while calculating the block's destroy speed. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, the modifiers will only apply to blocks that fulfill these conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:modify_block_destroy_speed",
    "modifiers": {
        "amount": 0.35,
        "operation": "multiply_base_additive"
    },
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:stone"
    }
}
```

This example will allow the player to break `minecraft:stone` blocks 35% faster.

```json
{
    "type": "kryptonite:modify_block_destroy_speed",
    "modifiers": {
        "amount": -0.9,
        "operation": "multiply_base_additive"
    },
    "hardness_modifiers": [
        {
            "amount": -1,
            "operation": "max_total"
        },
        {
            "amount": 0.1,
            "operation": "min_total"
        }
    ]
}
```

This example will make the player break blocks 90% slower than usual, which also applies to blocks that can be mined instantly (which is handled by assigning a minimum value of `0.1` if the hardness/destroy speed value of the block is 0, which is the case for such blocks.)

```json
{
    "type": "kryptonite:modify_block_destroy_speed",
    "modifiers": {
        "operation": "set_total",
        "amount": 0.1
    },
    "block_conditions": {
        "type": "kryptonite:block",
        "block": "minecraft:bedrock"
    }
}
```

This example will allow the player to break `minecraft:bedrock` blocks.