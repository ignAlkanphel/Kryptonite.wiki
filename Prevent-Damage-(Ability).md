ID: `kryptonite:prevent_damage`

Makes the entity immune to certain damage types.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `damage_conditions` | Damage Condition, Damage Condition[] | The damage conditions that must be fulfilled for damage to be prevented. | false | / |
| `prevent_fire` | (Dynamic) Value | If true, makes the entity unable to be set on fire. | false | false |
| `prevent_freeze` | (Dynamic) Value | If true, makes the entity unable to freeze. | false | false |

### Examples

```json
{
    "type": "kryptonite:prevent_damage"
}
```

This example will prevent the entity from taking any damage in general.

```json
{
    "type": "kryptonite:prevent_damage",
    "damage_conditions": {
        "type": "kryptonite:damage_type",
        "damage_type": "#minecraft:is_explosion"
    }
}
```

This example will prevent the entity from taking damage from damage types in the tag `#minecraft:is_explosion (data\minecraft\tags\damage_type\)`.