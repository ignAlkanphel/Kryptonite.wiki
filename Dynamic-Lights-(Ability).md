ID: `kryptonite:dynamic_lights`

Allows the entity to emit light.

| Note |
| ---- |
| See also: https://modrinth.com/mod/lambdynamiclights |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `luminance` | (Dynamic) Value | The value (int) of the light level to emit at the location of the entity. This field requires the LambDynamicLights mod to function. | false | 0 |
| `model_light` | (Dynamic) Value | The value (int) of the light for the entity model itself without emitting light to your surroundings). | false | 0 |

### Examples

```json
{
    "type": "kryptonite:dynamic_lights",
    "luminance": 7,
    "model_light": 0
}
```

```json
{
    "type": "kryptonite:dynamic_lights",
    "luminance": 15,
    "model_light": 0,
    "properties": {
        "animation_timer": {
            "max": 15,
            "easing": "in_out_cubic"
        }
    }
}
```

```json
{
    "type": "kryptonite:dynamic_lights",
    "luminance": {
        "type": "palladium:integer_data_attachment",
        "attachment": "test:luminance"
    },
    "model_light": 0
}
```
