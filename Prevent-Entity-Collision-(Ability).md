ID: `kryptonite:prevent_entity_collision`

Prevents the entity from colliding with other entities.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & `target` is the colliding entity. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only prevents entity collision when these conditions are fulfilled. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_entity_collision"
}
```

This example will prevent the `actor` entity from colliding with ALL `target` entities.

