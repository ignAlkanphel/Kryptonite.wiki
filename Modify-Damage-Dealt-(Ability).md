ID: `kryptonite:modify_damage_dealt`

Modifies the amount of damage the entity that has this ability deals.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that has this ability & the `target` is the entity that was hit. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modifiers` | [Value Modifier](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifier-(Setting-Type)) | If specified, these modifiers will be applied to the damage dealt by the `actor` entity. | false | / |
| `self_actions` | Action, Action[] | If specified, these actions will be run on the `actor` entity whenever the modifiers apply. | false | / |
| `target_actions` | Action, Action[] | If specified, these actions will be run on the `target` entity whenever the modifiers apply. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both `actor` & `target` entities whenever the modifiers apply. | false | / |
| `target_conditions` | Condition, Condition[] | If specified, the specified actions/modifiers will only be run/applied if these conditions are fulfilled by the `target` entity. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the specified actions/modifiers will only be run/applied if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, the specified actions/modifiers will only be run/applied if these conditions are fulfilled by the damage dealt by the `actor` entity. | false | / |

### Examples

```json
{
    "type": "kryptonite:modify_damage_dealt",
    "modifiers": {
        "amount": 1,
        "operation": "set_total"
    }
}
```

This example will make the entity deal a TOTAL damage of 1.

```json
{
    "type": "kryptonite:modify_damage_dealt",
    "modifiers": {
      "amount": 4,
      "operation": "add_base_early"
    }
}
```

This example will make the entity deal 4 additional damage.

```json
{
    "type": "kryptonite:modify_damage_dealt",
    "modifiers": {
      "amount": -1,
      "operation": "multiply_base_additive"
    },
    "bientity_conditions": {
      "type": "kryptonite:owner"
    }
}
```

This example will make the entity deal 0 damage to pets.