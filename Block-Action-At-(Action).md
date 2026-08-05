ID: `kryptonite:block_action_at`

Runs block actions at the entity's position.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_actions` | Block Action, Block Action[] | The block actions to run. | true | / |

### Examples

```json
{
    "type": "kryptonite:block_action_at",
    "block_actions": {
        "type": "kryptonite:bone_meal"
    }
}
```

This example will run the [Bone Meal](https://github.com/ignAlkanphel/Kryptonite/wiki/Bone-Meal-(Block-Action)) block action on the block at the entity's position.