ID: `kryptonite:block_on`

Checks if the entity is standing on a block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, these conditions must be fulfilled for the block underneath the entity's feet. | false | / |

### Examples

```json
{
    "type": "kryptonite:block_on"
}
```

This example will check if the entity is standing on a block in general.

```json
{
    "type": "kryptonite:block_on",
    "block_conditions": {
        "type": "kryptonite:friction",
        "comparator": ">=",
        "compare_to": 0.98
    }
}
```

This example will check if the block that the entity is on has a friction value of `0.98` like 'minecraft:ice'