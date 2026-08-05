ID: `kryptonite:is_entity`

Checks what `instanceof` type the entity is. `existing` simply checks if the entity exists.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | `"existing" "living" "projectile" "arrow" "mob" "neutral_mob" "pathfinder_mob" "monster" "animal" "flying_animal" "tamable_animal" "ageable_mob" "ageable_water_creature" "shoulder_riding" "leashable" "bucketable" "raider"` | The `instanceof` type. | false | EXISTING |

### Examples

```json
{
    "type": "kryptonite:area_of_effect"
    "instanceof": "projectile"
}
```

This example will check if the entity is a projectile entity.
