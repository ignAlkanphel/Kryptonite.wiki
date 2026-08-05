ID: `kryptonite:add_velocity`

Adds or sets velocity to the entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `velocity` | (Dynamic) Vector3f Value | The amount of velocity to apply to the xyz axis. | false | (0.0, 0.0, 0.0) |
| `space` | `"world" "local" "local_horizontal" "local_horizontal_normalized" "velocity" "velocity_normalized" "velocity_horizontal" "velocity_horizontal_normalized"` | How the direction of the velocity to add/set will be calculated. | false | WORLD |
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