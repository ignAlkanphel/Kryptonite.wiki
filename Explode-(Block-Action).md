ID: `kryptonite:explode`

Creates an explosion at the block's position.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Explosion |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `destructible` | Block Condition, Block Condition[] | If specified, the blocks that fulfill these conditions CAN be destroyed by the explosion. | false | / |
| `indestructible` | Block Condition, Block Condition[] | If specified, the blocks that fulfill these conditions can NOT be destroyed by the explosion. | false | / |
| `destruction_type` | [Destruction Type](https://github.com/ignAlkanphel/Kryptonite/wiki/Destruction-Type-(Action-Result)) | How the explosion interacts with blocks. | false | BLOCK |
| `create_fire` | (Dynamic) Value | If the explosion creates fire (e.g. a ghast fireball). | false | false |
| `power` | (Dynamic) Value | The strength/radius of the explosion. | true | / |
| `indestructible_resistance` | (Dynamic) Value | The explosion resistance value used for indestructible blocks. | false | 10.0 |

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