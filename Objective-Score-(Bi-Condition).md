ID: `kryptonite:objective_score`

Compares the scoreboard objective scores of the actor & target entities.

| Note |
| ---- |
| Scoreboards are NOT synced to the client unless displayed. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | The comparison operator used between both scores. | false | EQUALS |
| `actor_objective` | String | The scoreboard objective to get from the actor entity. | true | / |
| `target_objective` | String | The scoreboard objective to get from the target entity. | true | / |

### Examples

```json
{
    "type": "kryptonite:objective_score",
    "actor_objective": "actor_obj",
    "target_objective": "target_obj",
    "comparator": ">"
}
```

This example will check if the score of the actor in the `actor_obj` scoreboard objective is equal to the score of the target in the `target_obj` scoreboard objective.