ID: `kryptonite:modify_damage_taken`

Modifies the amount of damage the entity that has this ability takes.

| Note |
| ---- |
| In the context of this ability, the `actor` is the entity that did the attacking & the `target` entity is the entity that has this ability. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `modifiers` | [Value Modifier](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifier-(Setting-Type)) | If specified, these modifiers will be applied to the damage taken by the `target` entity. | false | / |
| `self_actions` | Action, Action[] | If specified, these actions will be run on the `target` entity whenever the modifiers apply. | false | / |
| `attacker_actions` | Action, Action[] | If specified, these actions will be run on the `actor` entity whenever the modifiers apply. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both `actor` & `target` entities whenever the modifiers apply. | false | / |
| `apply_armor_conditions` | Condition, Condition[] | If specified, armor will only be applied to the damage taken if these conditions are fulfilled by the `target` entity. | false | / |
| `damage_armor_conditions` | Condition, Condition[] | If specified, worn armor will only be damaged if these conditions are fulfilled by the `target` entity. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, the specified actions/modifiers will only be run/applied if these conditions are fulfilled by either or both `actor` & `target` entities. | false | / |
| `damage_conditions` | Damage Condition, Damage Condition[] | If specified, the specified modifiers and/or actions will only apply if the taken damage fulfills these conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:modify_damage_taken",
    "modifiers": {
      "amount": -1,
      "operation": "multiply_base_additive"
    },
    "bientity_conditions": {
      "type": "kryptonite:actor_condition",
      "conditions": [
        {
          "type": "palladium:item_in_slot",
          "item": "minecraft:netherite_sword",
          "slot": "mainhand"
        },
        {
          "type": "palladium:has_effect",
          "effect": "minecraft:glowing"
        }
      ]
   }
}
```

This example will make it so if the entity that has this ability gets attacked by an entity that is holding a `minecraft:netherite_sword` item in their `mainhand` slot along with having the `minecraft:glowing` effect, then they will deal no damage.