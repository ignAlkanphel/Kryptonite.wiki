ID: `kryptonite:modify_block_destroy_speed`

Modifies how fast the player destroys blocks.

| Note |
| ---- |
| See also: https://github.com/ignAlkanphel/Kryptonite/wiki/Setting-Types#value-modifiers |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modifiers` | Value Modifier (amount*, operation*) | If specified, these modifiers will be applied to the destroy speed. | true | / |
| `hardness_modifiers` | Value Modifier (amount*, operation*) | If specified, these modifiers will be applied to the effective destroy speed value of the block while calculating the block's destroy speed. | true | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, the modifiers will only apply to blocks that fulfill these conditions. | false | / |

### Examples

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

This example will allow the player to break `minecraft:netherrack` blocks 50% faster.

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