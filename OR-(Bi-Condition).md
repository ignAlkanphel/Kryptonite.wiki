ID: `kryptonite:or`

Allows you to group multiple bi conditions into one using the OR logic. <br>
At least one of the given bi conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:or` <br> The alias for the field `bi_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bi_conditions` | Bi Condition, Bi Condition[] | List of bi conditions. | true | / |

### Examples

```json
{
    "type": "kryptonite:or",
    "damage_conditions": [
        {
            "type": "kryptonite:owner"
        },
        {
            "type": "kryptonite:can_see"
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
            "type": "kryptonite:owner"
        },
        {
            "type": "kryptonite:can_see"
        }
    ]
}
```

Using the aliases.