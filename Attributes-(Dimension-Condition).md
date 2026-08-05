ID: `kryptonite:attributes`

Checks the environment attributes of the current dimension the entity is in.

| Note |
| ---- |
| See also: https://minecraft.wiki/w/Environment_attribute |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `attributes` | JSON Object | The environment attributes to match. | false | / |

### Examples

```json
{
    "type": "kryptonite:attributes",
    "attributes": {
        "minecraft:gameplay/respawn_anchor_works": true,
        "minecraft:gameplay/bed_rule": {
            "can_sleep": "never",
            "can_set_spawn": "never",
            "explodes": true
        }
    }
}
```

This example will check if the environment attributes of the current dimension you are in have these settings.