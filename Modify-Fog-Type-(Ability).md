ID: `kryptonite:modify_fog_type`

Allows you to view the world as if inside a fluid.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `from` | `"lava" "water" "powder_snow" "atmospheric" "none"` | If specified, only this submersion type will be modified. | false | / |
| `to` | `"lava" "water" "powder_snow" "atmospheric" "none"` | Which submersion type to change to. | true | / |

### Examples

```json
{
    "type": "kryptonite:modify_fog_type",
    "to": "water"
}
```

This example will make it look as if you were under water.

```json
{
    "type": "kryptonite:modify_fog_type",
    "from": "lava",
    "to": "water"
}
```

This example will make it look like you are under water if you are under lava.