ID: `kryptonite:attacker`

Checks whether the damage source is from an entity.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `conditions` | Condition, Condition[] | If specified, the attacker entity must fulfill these conditions. | false | / |

### Examples

```json
{
    "type": "kryptonite:attacker",
    "conditions": {
        "type": "palladium:entity_type",
        "entity_type": "minecraft:iron_golem"
    }
}
```

This example will check if the attacker entity is a Zombie, via the [`palladium:entity_type`](https://docs-preview.threetag.net/docs/logic/conditions#palladiumentity_type) condition.
