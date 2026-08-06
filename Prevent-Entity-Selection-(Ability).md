ID: `kryptonite:prevent_entity_selection`

Prevents entities from being selected/targeted by the crosshair.

| Note |
| ---- |
| In the context of this ability, the `actor` is the player that has this ability & `target` is the selected entity. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only prevents entity selection if these conditions are fulfilled by the `target` entity. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_entity_selection"
}
```

This example will prevent the `actor` player from selecting ALL `target` entities.

```json
{
    "type": "kryptonite:prevent_entity_selection",
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:is_under_water"
        }
    }
}
```

This example will prevent the `actor` player from selecting ALL `target` entities that are under water.