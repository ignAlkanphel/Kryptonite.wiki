ID: `kryptonite:modify_knockback`

Modifies knockback dealt or received.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that deals knockback & the `target` is the entity that receives knockback. <br><br> For the `apply_to` field, `self` and `other` refer to the entity that has this ability. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `apply_to` | `"self" "other"` | Whether this ability modifies knockback received to your `self` or knockback dealt to the `other` entity. | false | OTHER |
| `strength_modifiers` | [Value Modifier](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifier-(Setting-Type)) | If specified, the modifiers applied to knockback strength. | false | / |
| `ratio_x_modifiers` | [Value Modifier](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifier-(Setting-Type)) | If specified, the modifiers applied to knockback X ratio. | false | / |
| `ratio_z_modifiers` | [Value Modifier](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifier-(Setting-Type)) | If specified, the modifiers applied to knockback Z ratio. | false | / |
| `target_actions` | Action, Action[] | If specified, these actions will run on the `target` entity upon being knocked back. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both the `actor` & `target` entities. Only used with "other". | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only applies when these conditions are fulfilled by the `actor` & `target` entities. Only used with `other`. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, only applies when the damage matches these damage conditions. Only used with `other`. | false | / |

### Examples

```json
{
    "type": "kryptonite:modify_knockback",
    "apply_to": "other",
    "strength_modifiers": {
        "amount": 0.75,
        "operation": "add_base_early"
    },
    "ratio_x_modifiers": {
        "amount": 0,
        "operation": "add_base_early"
    },
    "ratio_z_modifiers": {
        "amount": 0,
        "operation": "add_base_early"
    }
}

```

This example will make it so the entity that has this ability can knockback other entities further.

```json
{
    "type": "kryptonite:modify_knockback",
    "apply_to": "self",
    "strength_modifiers": {
        "amount": 0.75,
        "operation": "add_base_early"
    },
    "ratio_x_modifiers": {
        "amount": 0,
        "operation": "add_base_early"
    },
    "ratio_z_modifiers": {
        "amount": 0,
        "operation": "add_base_early"
    }
}

```

This example will make it so the entity that has this ability is knocked back further when other entities attack it.