ID: `kryptonite:explode`

Creates an explosion.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Explosion |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `destructible` | Block Condition, Block Condition[] | If specified, the blocks that fulfill these conditions CAN be destroyed by the explosion. | false | / |
| `indestructible` | Block Condition, Block Condition[] | If specified, the blocks that fulfill these conditions can NOT be destroyed by the explosion. | false | / |
| `destruction_type` | [Destruction Type](https://github.com/ignAlkanphel/Kryptonite/wiki/Destruction-Type-(Action-Result)) | How the explosion interacts with blocks. | false | BLOCK |
| `damage_bientity_conditions` | Bi Condition, Bi Condition[] | If specified, determines if an entity will be damaged by the explosion if these conditions are fulfilled. In the context of this field, the `actor` is the entity who ran this action & the `target` is the entity in the explosion radius. | false | / |
| `damage_self` | (Dynamic) Value | If the entity that triggered the explosion also takes damage from it. | false | true |
| `create_fire` | (Dynamic) Value | If the explosion creates fire (e.g. a ghast fireball). | false | false |
| `power` | (Dynamic) Value | The strength/radius of the explosion. | true | / |
| `indestructible_resistance` | (Dynamic) Value | The explosion resistance value used for indestructible blocks. | false | 10.0 |

### Examples

```json
{
    "type": "kryptonite:explode",
    "power": 2,
    "destruction_type": "mob",
    "damage_self": false,
    "damage_bientity_conditions": {
      "type": "kryptonite:target_condition",
      "conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:villager"
      }
   }
}
```

This example will create an explosion with a power of 2 and a destruction type of `mob` that does not damage yourself or `minecraft:villager` entities.