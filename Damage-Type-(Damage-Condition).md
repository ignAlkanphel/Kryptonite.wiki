ID: `kryptonite:damage_type`

Checks whether the damage source is of a certain damage type.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `conditions` | Damage Type ID(s) / Tag | Damage types or tags to check against. | false | / |

### Examples

```json
{
    "type": "kryptonite:damage_type",
    "damage_type": "#minecraft:is_fall"
}
```

This example will check if the damage was apart of the `damage_type` tag `"#minecraft:is_fall"`.
