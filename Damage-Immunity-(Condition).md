ID: `kryptonite:damage_immunity`

Checks if the entity is immune against certain damage types.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `damage_type` | Damage Type ID(s) / Tag | IDs or tags of the damage types | true | / |

### Examples

```json
{
    "type": "kryptonite:damage_immunity",
    "damage_type": "minecraft:cactus"
}
```

This example will check if the entity is immune to the `minecraft:cactus` damage type.

```json
{
    "type": "kryptonite:damage_immunity",
    "damage_type": "minecraft:cactus"
}
```

This example will check if the entity is immune to the `minecraft:cactus` and `minecraft:in_fire` damage types.