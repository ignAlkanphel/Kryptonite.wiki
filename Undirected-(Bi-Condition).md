ID: `kryptonite:undirected`

Checks if these conditions are true before or after swapping the actor & target context.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `conditions` | Bi Condition, Bi Condition[] | The bi conditions that must be fulfilled. | true | / |

### Examples

```json
"bientity_conditions": {
    "type": "kryptonite:undirected",
    "conditions": {
        "type": "kryptonite:owner"
    }
}
```

This example will check if the actor entity is the owner of the target entity, or if the target entity is the owner of the actor entity.