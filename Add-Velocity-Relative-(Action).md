ID: `kryptonite:add_velocity_relative`

Adds or sets the target entity's velocity relative to the source entity.

| Note |
| ---- |
| For this action, the `source` is the entity used as the reference for calculating velocity, and the `target` is the entity receiving the velocity. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `velocity` | [(Dynamic) Vector3f Value](https://github.com/ignAlkanphel/Kryptonite/wiki/(Dynamic)-Vector-3f-Value-(Setting-Type)) | The amount of velocity to apply to the xyz axis. | false | (0.0F, 0.0F, 0.0F) |
| `space` | `"position" "rotation"` | Determines whether to use the direction from the source entity to the target entity's position or the source entity's rotation. | false | POSITION |
| `set` | Boolean / Value | If true, replaces velocity instead of adding to it. | false | false |

### Examples

```json
{
    "type": "kryptonite:add_velocity_relative",
    "velocity": {
        "z": -2.0
    }
}
```

This example will "pull" the target entity to the source entity.