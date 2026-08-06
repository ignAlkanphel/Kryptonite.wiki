ID: `kryptonite:prevent_effects`

Prevents the entity from being able to gain OR only be able to gain the specified effects. Does NOT clear effects.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `effects` | Mob Effect ID(s) / Tag | The effects that you will be immune to. | true | / |
| `inverted` | (Dynamic) Value | If true, the entity will be immune to all BUT the specified effects. | false | false |

### Examples

```json
{
    "type": "kryptonite:prevent_effects",
    "effects": [
        "minecraft:poison",
        "minecraft:weakness"
    ]
}
```

This example will make the entity immune to the `minecraft:poison` & `minecraft:weakness` effects.


```json
{
    "type": "kryptonite:prevent_effects",
    "inverted": true,
    "effects": [
        "minecraft:poison",
        "minecraft:weakness"
    ]
}
```

This example will make the entity immune to everything BUT the `minecraft:poison` & `minecraft:weakness` effects.