ID: `kryptonite:or`

Allows you to group multiple dimension conditions into one using the OR logic. <br>
At least one of the given dimension conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:or` <br> The alias for the field `dimension_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `dimension_conditions` | Dimension Condition, Dimension Condition[] | List of dimension conditions. | true | / |

### Examples

```json
{
    "type": "kryptonite:or",
    "dimension_conditions": [
        {
            "type": "kryptonite:has_fixed_time"
        },
        {
            "type": "kryptonite:has_ender_dragon_fight"
        }
    ]
}
```

Using the defaults.

```json
{
    "type": "palladium:or",
    "conditions": [
        {
            "type": "kryptonite:has_fixed_time"
        },
        {
            "type": "kryptonite:has_ender_dragon_fight"
        }
    ]
}
```

Using the aliases.