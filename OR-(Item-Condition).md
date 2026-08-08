ID: `kryptonite:or`

Allows you to group multiple item conditions into one using the OR logic. <br>
At least one of the given item conditions must be true for this one to be true aswell.

| Note |
| ---- |
| The alias for the namespace of this condition is `palladium:or` <br> The alias for the field `item_conditions` is `conditions` |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `item_conditions` | Item Condition, Item Condition[] | List of item conditions. | true | / |

### Examples

```json
{
    "type": "kryptonite:or",
    "item_conditions": [
        {
            "type": "kryptonite:enchantable"
        },
        {
            "type": "kryptonite:smeltable"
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
            "type": "kryptonite:enchantable"
        },
        {
            "type": "kryptonite:smeltable"
        }
    ]
}
```

Using the aliases.