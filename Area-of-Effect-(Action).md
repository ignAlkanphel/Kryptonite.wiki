ID: `kryptonite:area_of_effect`

Runs bi actions on all entities within a specified radius. <br>

| Note |
| ---- |
| In the context of this action, the `actor` is the entity that ran the action & the `targets` are the entities within the specified radius. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions` | Bi Action, Bi Action[] | These actions will be run on each entity in range. | true | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the entities must fulfill these conditions for the actions to run on them. | false | / |
| [`shape`](https://github.com/ignAlkanphel/Kryptonite/wiki/Shape-(Setting-Type)) | `"cube" "star" "sphere"` | The shape of the area. | false | CUBE |
| `radius` | (Dynamic) Value | The radius of the area. | false | 16 |
| `include_actor` | (Dynamic) Value | If the `actor` entity should be included as a target. | false | 16 |

### Examples

```json
{
    "type": "kryptonite:area_of_effect",
    "bientity_actions": {
        "type": "kryptonite:target_action",
        "actions": {
            "type": "palladium:set_on_fire",
            "duration": 60
        }
    },
    "radius": 10,
    "include_actor": false
}
```

This example will set the `target` entities on fire if they are within a radius of 10 without also setting fire to the `actor` entity.