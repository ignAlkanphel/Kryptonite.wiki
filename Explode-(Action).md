ID: `kryptonite:explode`

Creates an explosion.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Explosion |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `destructible` | Block Condition, Block Condition[] | Block condition(s) the blocks in the explosion must meet to be destroyed. | false | / |
| `indestructible` | Block Condition, Block Condition[] | Block condition(s) the blocks in the explosion must meet to not be affected. | false | / |
| `destruction_type` | [Destruction Type](https://github.com/ignAlkanphel/Kryptonite/wiki/Destruction-Type-(Action-Result)) | How the explosion interacts with blocks. | false | BLOCK |
| `damage_entity_conditions` | Condition, Condition[] | Condition(s) an entity must meet to take damage from the explosion. | false | / |
| `damage_self` | Boolean / Value | If true, the entity that triggered the explosion will also take damage from it. | false | true |
| `create_fire` | Boolean / Value | If true, the explosion will create fire (e.g. ghast fireball). | false | false |
| `power` | (0 ~ Float.MAX_VALUE) | The strength/radius of the explosion. | true | / |
| `indestructible_resistance` | Float / Value (0 ~ Float.MAX_VALUE) | The explosion resistance value used for indestructible blocks. | false | 10.0 |

### Examples

```json
{
    "type": "kryptonite:explode",
    "power": 2,
    "destruction_type": "mob",
    "damage_self": false,
    "damage_entity_conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:villager"
   }
}
```

This example will create an explosion with a power of 2 and a destruction type of `mob` that does not damage yourself or `minecraft:villager` entities.