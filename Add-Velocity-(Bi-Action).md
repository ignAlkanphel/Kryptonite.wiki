ID: `kryptonite:add_velocity`

Adds or sets the velocity of the target entity, based on the direction from the actor entity to the target entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `reference` | `"position" "rotation"` | Determines whether to use the target entity's `position` or `rotation` when calculating the velocity that will be applied to the target entity. | false | WORLD |
| `set` | (Dynamic) Value | If true, replaces velocity instead of adding to it. | false | false |
| `velocity` | [(Dynamic) Vector3f Value](https://github.com/ignAlkanphel/Kryptonite/wiki/(Dynamic)-Vector-3f-Value-(Setting-Type)) | The amount of velocity to apply to the xyz axis. | false | (0.0F, 0.0F, 0.0F) |

### Examples

```json
{
    "type": "kryptonite:add_velocity",
    "velocity": {
        "x": 0,
        "y": 0.9,
        "z": 0
    },
    "set": false
}
```

This example will launch the target entity with an additive velocity of `0.9` on the y-axis.