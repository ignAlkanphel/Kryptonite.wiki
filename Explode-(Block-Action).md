ID: `kryptonite:explode`

Creates an explosion at the block's position.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Explosion |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `destructible` | Block Condition, Block Condition[] | Block condition(s) the blocks in the explosion must meet to be destroyed. | false | / |
| `indestructible` | Block Condition, Block Condition[] | Block condition(s) the blocks in the explosion must meet to not be affected. | false | / |
| `destruction_type` | [Destruction Type](https://github.com/ignAlkanphel/Kryptonite/wiki/Destruction-Type-(Action-Result)) | How the explosion interacts with blocks. | false | BLOCK |
| `create_fire` | Boolean / Value | If true, the explosion will create fire (e.g. ghast fireball). | false | false |
| `power` | Float / Value | The strength/radius of the explosion. | true | / |
| `indestructible_resistance` | Float / Value | The explosion resistance value used for indestructible blocks. | false | 10.0 |

### Examples

```json
{
    "type": "kryptonite:explode",
    "destruction_type": "none"
    "create_fire": false
    "power": 5
}
```

This example will create an explosion at the position of the block action that does not destroy terrain nor create fire.