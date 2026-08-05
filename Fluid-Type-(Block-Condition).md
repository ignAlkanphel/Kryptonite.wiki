ID: `kryptonite:fluid_type`

Checks if the fluid type is at the block position.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `fluid_type` | Fluid ID(s) / Tag(s) | Fluid IDs or tags of the required fluid type. | true | / |

### Examples

```json
{
    "type": "kryptonite:fluid_type",
    "fluid_type": "minecraft:water"
}
```

This example will check if the fluid is `minecraft:water`

```json
{
    "type": "kryptonite:fluid_type",
    "fluid_type": {
        "type": "neoforge:or",
        "values": [
            "#minecraft:water",
            "minecraft:lava"
        ]
    }
}
```

This example will check if the fluid is in the tag `#minecraft:water (data\minecraft\tags\fluid)` OR is `minecraft:lava`