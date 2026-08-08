ID: `kryptonite:not`

Allows you to group multiple block conditions into one using the NOT logic. <br>
None of the given block conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:not` <br> The alias for the field `block_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | List of block conditions. | true | / |

```json
{
    "type": "kryptonite:not",
    "block_conditions": [
        {
            "type": "kryptonite:block",
            "block": "minecraft:stone"
        },
        {
            "type": "kryptonite:is_in_rain"
        }
    ]
}
```

Using the defaults.

```json
{
    "type": "palladium:not",
    "conditions": [
        {
            "type": "kryptonite:block",
            "block": "minecraft:stone"
        },
        {
            "type": "kryptonite:is_in_rain"
        }
    ]
}
```

Using the aliases.