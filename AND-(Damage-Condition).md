ID: `kryptonite:and`

Allows you to group multiple damage conditions into one using the AND logic. <br>
All of the given damage conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:and` <br> The alias for the field `damage_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `damage_conditions` | Damage Condition, Damage Condition[] | List of damage conditions. | true | / |

### Examples

```json
{
    "type": "kryptonite:and",
    "damage_conditions": [
        {
            "type": "kryptonite:attacker"
        },
        {
            "type": "kryptonite:amount",
            "comparator": ">=",
            "compare_to": 5
        }
    ]
}
```

Using the defaults.

```json
{
    "type": "palladium:and",
    "conditions": [
        {
            "type": "kryptonite:attacker"
        },
        {
            "type": "kryptonite:amount",
            "comparator": ">=",
            "compare_to": 5
        }
    ]
}
```

Using the aliases.