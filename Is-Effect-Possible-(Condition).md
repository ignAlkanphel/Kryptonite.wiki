ID: `kryptonite:is_effect_possible`

Checks if the entity is NOT immune to the specified effects.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `effects` | Mob Effect ID(s) / Tag | IDs or tags of the effects | true | / |


### Examples

```json
{
    "type": "kryptonite:is_effect_possible",
    "effects": "minecraft:poison"
}
```

This example will check if the entity CAN have the `minecraft:poison` effect. The entity `minecraft:cave_spider` can NOT for example.