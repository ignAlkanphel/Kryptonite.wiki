ID: `kryptonite:glowing`

Makes entities glow like the `minecraft:glowing` effect. <br><br>
Use `self` mode to make the ability holder glow for others, `target` mode to make other entities glow for the ability holder.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `mode` | `"self" "other"` | `self` means the ability holder glows for others & `target` means the ability holder sees others glow. | false | SELF |
| `entity_conditions` | Condition, Condition[] | If specified, filters which entities see the glow for `self` & which entities glow for `other`. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the bi conditions filter. In the context of this field, the `actor` is the entity that has this ability & the `target` is the other entity. | false | / |
| `use_teams` | (Dynamic) Value | If true, the team color overrides the glow color when applicable. | false | true |
| `color` | [(Dynamic) RGB Value](https://github.com/ignAlkanphel/Kryptonite/wiki/(Dynamic)-RGB-Value-Modifiers-(Setting-Type)) | The RGB glow color to use. | false | / |

### Examples

```json
{
    "type": "kryptonite:glowing",
    "use_teams": true,
    "color": {
        "red": 0.85,
        "green": 1,
        "blue": 0.1
    }
}
```

```json
{
    "type": "kryptonite:glowing",
    "mode": "other",
    "use_teams": false,
    "color": {
        "red": {
            "type": "palladium:float_data_attachment",
            "attachment": "test:glow_red",
            "fallback": 1
        },
        "green": {
            "type": "palladium:float_data_attachment",
            "attachment": "test:glow_green",
            "fallback": 1
        },
        "blue": {
            "type": "palladium:float_data_attachment",
            "attachment": "test:glow_blue",
            "fallback": 1
        }
    }
}
```

This example uses [data attachments](https://docs-preview.threetag.net/docs/advanced/data-attachments).