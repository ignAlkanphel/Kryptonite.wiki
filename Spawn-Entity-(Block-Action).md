ID: `kryptonite:spawn_entity`

Spawns an entity at the block's position.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_type` | Entity Type ID(s) \/ Tag | The entity to spawn of the specified Entity IDs or tags. | true | / |
| `entity_actions` | Action, Action[] | If specified, these actions will run on the spawned entity. | false | / |
| `entity_nbt` | NBT | If specified, this NBT data will apply to the spawned entity. | false | / |

### Examples

```json
{
    "type": "kryptonite:spawn_entity",
    "entity_type": "minecraft:creeper",
    "entity_actions": {
        "type": "palladium:run_command",
        "command": "effect give @s glowing 4 0 true"
    },
    "entity_nbt": {
        "CustomName": "Aw, Man"
    }
}
```

This example will spawn, at the location of the block, a `"minecraft:creeper"` with a custom name and will run the [Run Command](https://docs-preview.threetag.net/docs/logic/actions#palladiumrun_command) action to give it a glowing effect.