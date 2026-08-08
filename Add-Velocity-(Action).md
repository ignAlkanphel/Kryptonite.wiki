ID: `kryptonite:add_velocity`

Adds or sets velocity to the entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `velocity` | [(Dynamic) Vector3f Value](https://github.com/ignAlkanphel/Kryptonite/wiki/(Dynamic)-Vector-3f-Value-(Setting-Type)) | The amount of velocity to apply to the xyz axis. | false | (0.0F, 0.0F, 0.0F) |
| `space` | [Space](https://github.com/ignAlkanphel/Kryptonite/wiki/Space-(Setting-Type)) | How the direction of the velocity to add/set will be calculated. | false | WORLD |
| `set` | (Dynamic) Value | If true, replaces velocity instead of adding to it. | false | false |

### Examples

```json
{
    "type": "kryptonite:add_velocity",
    "velocity": {
        "x": 0,
        "y": 0.9,
        "z": 0
    }
}
```

This example will launch the entity with an additive velocity of `0.9` on the y-axis.