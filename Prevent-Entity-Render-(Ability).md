ID: `kryptonite:prevent_entity_render`

Prevents entities from rendering and/or changing their opacity for the player that has this ability. <br<br>
Warning that these condition fields evaluate client-side.

| Note |
| ---- |
| In the context of this ability, the `actor` is the player/viewer that has the ability & the `target` is the entities whose rendering have been modified. <br><br> This ability supports Animation Timers! |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `target_opacity` | (Dynamic) Value | The opacity value that the entities will render with. A value of 0 will explicitly cause entities to no longer render rather than have their opacity change. | false | 0 |
| `entity_conditions` | Condition, Condition[] | If specified, only entities that fulfill these conditions will be affected. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, these conditions must be fulfilled by either or both `actor` & `target` entities. | false | / |

### Examples

```json
{
    "type": "kryptonite:prevent_entity_render",
    "target_opacity": 0
}
```

This example will prevent the rendering of all entities.

```json
{
    "type": "kryptonite:prevent_entity_render",
    "target_opacity": 50
}
```

This example will make all entities 50% translucent.

```json
{
    "type": "kryptonite:prevent_entity_render",
    "target_opacity": 0,
    "bientity_conditions": {
        "type": "kryptonite:target_condition",
        "conditions": {
            "type": "palladium:entity_type",
            "entity_type": "minecraft:creeper"
        }
    }
}
```

This example will prevent the rendering of `minecraft:creeper` entities.

```json
{
    "type": "kryptonite:prevent_entity_render",
    "target_opacity": 0.25,
    "properties": {
        "list_index": -1,
        "animation_timer": {
            "max": 10,
            "easing": "in_expo"
        }
    }
}
```

This example will use an Animation Timer to gradually have the entity become a 25% translucent instead of the change being instant.