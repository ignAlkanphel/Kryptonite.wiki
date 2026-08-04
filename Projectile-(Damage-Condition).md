ID: `kryptonite:projectile`

Checks whether the damage source was projectile damage, and optionally the type of projectile it was (if specified).

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `projectile_conditions` | Condition, Condition[] | If specified, the check will only pass if the projectile entity fulfills these conditions. | false | / |
| `projectile` | Entity Type ID(s) / Tag | If specified, the check will only pass if the projectile was of the specified entity type. | false | / |

### Examples

```json
{
    "type": "kryptonite:projectile",
    "projectile": "minecraft:arrow"
}
```

This example will check if the damage source is projectile entity `"minecraft:arrow"`.

```json
{
    "type": "kryptonite:projectile",
    "projectile": "minecraft:arrow",
    "projectile_conditions": {
      "type": "palladium:is_on_fire"
    }
}
```

This example will check if the damage source is a projectile entity `"minecraft:arrow"` that is on fire.