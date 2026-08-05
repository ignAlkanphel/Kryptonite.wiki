ID: `kryptonite:has_effect`

Checks if the entity has the specified (potion) effect(s). Omitted fields will be ignored.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `effect` | Mob Effect ID(s) / Tag | IDs or tags of the required mob/potion effect | true | / |
| `min_duration` | (Dynamic) Value | Minimum duration in ticks the effect should have left. For this field, -1 is explicitly infinite duration. | false | / |
| `max_duration` | (Dynamic) Value| Maximum duration in ticks the effect should have left. | false | / |
| `min_amplifier` | (Dynamic) Value| Minimum amplifier the effect should have. | false | / |
| `max_amplifier` | (Dynamic) Value| Maximum amplifier the effect should have. | false | / |
| `hidden_particles` | (Dynamic) Value| If true, the effect must have particles hidden. | false | / |
| `match_all` | (Dynamic) Value| If true, the `effect` field will act as an `AND` instead of an `OR`. | false | / |

### Examples

```json
{
    "type": "kryptonite:has_effect"
}
```

This example will check if the entity has an effect in general.

```json
{
    "type": "kryptonite:has_effect",
    "min_amplifier": 1
}
```

This example will check if the entity has any effect with at least an amplifier of 1.

```json
{
    "type": "kryptonite:has_effect",
    "effect": [
        "minecraft:slowness",
        "minecraft:mining_fatigue"
    ]
}
```

This example will check if the entity has the `minecraft:slowness` OR `minecraft:mining_fatigue` effect.

```json
{
    "type": "kryptonite:has_effect",
    "effect": [
        "minecraft:slowness",
        "minecraft:mining_fatigue"
    ],
    "match_all": true
}
```

This example will check if the entity has the `minecraft:slowness` AND `minecraft:mining_fatigue` effect because the `match_all` field is true.

