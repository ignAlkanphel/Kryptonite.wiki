ID: `kryptonite:projectile_accuracy`

Makes projectiles shot by the player more accurate by making their divergence less random.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & `target` the projectile. <br>
See also: https://minecraft.wiki/w/Projectile#Throwable_projectiles_(except_eye_of_ender) |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only affects projectiles that fulfill these conditions. | false | / |

```json
{
    "type": "kryptonite:projectile_accuracy",
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:arrow"
        }
    }
}
```

This example will check if the target entity a `minecraft:arrow` and only affect them.