ID: `kryptonite:prevent_teleport`

Prevents teleporting by the specified sources for the entity that has this ability.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity upon teleportation being prevented. | false | / |
| `from_dimension_conditions` | Dimension Condition, Dimension Condition[] | If specified, these conditions must be fulfilled for when the entity is teleporting from the dimension. | false | / |
| `to_dimension_conditions` | Dimension Condition, Dimension Condition[] | If specified, these conditions must be fulfilled for when the entity is teleporting to the dimension. | false | / |
| `min_distance` | (Dynamic) Value | The minimum teleport distance required for prevention. Doesn't work for the `dimension_travel` source. | false | / |
| `max_distance` | (Dynamic) Value | The maximum teleport distance required for prevention. Doesn't work for the `dimension_travel` source. | false | / |
| `source` | [Teleport Source](https://github.com/ignAlkanphel/Kryptonite/wiki/Teleport-Source-(Setting-Type)) | The teleportation source to prevent. | true | / |

### Examples

```json
{
    "type": "kryptonite:prevent_teleport",
    "source": "ender_pearl"
}
```

This example will prevent the entity from teleporting via ender pearls.

```json
{
    "type": "kryptonite:prevent_teleport",
    "from_dimension_conditions": {
        "type": "kryptonite:dimension",
        "dimension": "minecraft:overworld"
    },
    "to_dimension_conditions": {
        "type": "kryptonite:dimension",
        "dimension": "minecraft:the_nether"
    },
    "source": "dimension_travel"
}
```

This example will prevent the entity from teleporting to the Nether dimension if they are in the Overworld dimension.