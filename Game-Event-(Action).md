ID: `kryptonite:game_event`

Emits the specified game events at the entity's position. See: https://minecraft.wiki/w/Vibration

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Vibration |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `game_events` | Game Event ID(s) / Tag(s) | The game events to emit. | true | / |

### Examples

```json
{
    "type": "kryptonite:game_event",
    "game_events": [
        "minecraft:teleport",
        "minecraft:block_destroy"
    ]
}
```

This example will emit the `minecraft:teleport` and `minecraft:block_destroy` game events at the entity's position.