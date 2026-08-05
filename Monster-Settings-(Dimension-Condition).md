ID: `kryptonite:monster_settings`

Checks the monster settings of the dimension.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `monster_spawn_block_light_limit` | Integer (0 ~ 15) | The block light limit for monsters to spawn. | true | / |
| `monster_spawn_light_level` | Integer (0 ~ 15) | The light level for monsters to spawn. | true | / |

### Examples

```json
{
    "type": "kryptonite:monster_settings",
	"monster_spawn_block_light_limit": 0,
    "monster_spawn_light_level": {
        "type": "minecraft:uniform",
        "min_inclusive": 0,
        "max_inclusive": 7
    }
}
```

This example will check if the monster settings of the dimension match the default Overworld.

```json
{
    "type": "kryptonite:monster_settings",
    "monster_spawn_light_level": {
        "type": "minecraft:uniform",
        "min_inclusive": 0,
        "max_inclusive": 15
    }
}
```

This example will check if the monster settings of the dimension match the default End.