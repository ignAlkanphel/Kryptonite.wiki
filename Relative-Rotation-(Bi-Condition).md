ID: `kryptonite:relative_rotation`

Compares the rotation angle of the actor entity to the target entity.

| Note |
| ---- |
| Scoreboards are NOT synced to the client unless displayed. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `actor_rotation` | `"head" "body"` | Determines the initial point of the rotation for the actor. | false | HEAD |
| `target_rotation` | `"head" "body"` | Determines the initial point of the rotation for the target. | false | BODY |
| `axes` | `"x" "y" "z"` | The axes to get the angle values to calculate, and compare to. | false | [x, y, z] |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Determines how the calculated angle value should be compared to the specified value. | true | / |
| `compare_to` | (Dynamic) Value | The value at which the calculated angle value will be compared to. | true | / |

### Examples

```json
{
    "type": "kryptonite:relative_rotation",
    "actor_rotation": "head",
    "target_rotation": "body",
    "comparator": ">=",
    "compare_to": -0.8
}
```

This example will check if the actor and target are essentially facing each other.

```json
{
    "type": "kryptonite:relative_rotation",
    "actor_rotation": "head",
    "target_rotation": "body",
    "comparator": ">=",
    "compare_to": 0.4
}
```

This example will check if the actor's head is essentially facing the same way as the target's body.