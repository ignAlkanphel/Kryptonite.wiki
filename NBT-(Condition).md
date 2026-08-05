ID: `kryptonite:nbt`

Checks the NBT of an entity.

| Note |
| ---- |
| Some NBT data from the server (e.g. tags added via /tag) is NOT synced to the client. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `nbt` | NBT | Partial match NBT data to compare against the entity. | true | / |

### Examples

```json
{
    "type": "kryptonite:nbt",
    "nbt": {
        "abilities": {
            "flying": 1
        },
        "OnGround": 1,
        "Dimension": "minecraft:the_nether"
    }
}
```

This example will check if the player is creative flying.

```json
{
    "type": "kryptonite:nbt",
    "nbt": {
        "OnGround": 1,
        "Dimension": "minecraft:the_nether"
    }
}
```

This example will check if the entity is on the ground and is in the Nether dimension.