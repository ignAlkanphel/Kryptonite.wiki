ID: `kryptonite:modify_damage_tint`

Modifies the damage tint color of the entity that has this ability.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `color` | [(Dynamic) RGBA Value](https://github.com/ignAlkanphel/Kryptonite/wiki/(Dynamic)-RGBA-Value-Modifiers-(Setting-Type)) | The RGBA color values. | false | / |

### Examples

```json
{
    "type": "kryptonite:modify_damage_tint",
    "color": {
        "red": 0.0,
        "green": 0.0,
        "blue": 1.0
    }
}
```

This example will make the damage tint for the entity that has this ability look blue.

```json
{
    "type": "kryptonite:modify_damage_tint",
    "color": {
        "alpha": 0
    }
}
```

This example will make the damage tint for the entity that has this ability look invisible due to `alpha` being `0`.