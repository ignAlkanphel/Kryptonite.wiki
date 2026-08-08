ID: `kryptonite:modify_friction`

Modifies the friction multiplier of blocks the entity moves on.

| Note |
| ---- |
| See also: https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type) |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modifiers` | [Value Modifier (amount*, operation*)](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type)) | The modifiers to apply to the friction. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, the modifiers will only apply to blocks that fulfill these conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:modify_friction",
    "modifiers": {
        "amount": 0.75,
        "operation": "multiply_base_additive"
    }
}
```

This example will make all blocks 75% more slippery.