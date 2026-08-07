ID: `kryptonite:action_on_bone_meal`

Runs actions when the player bone meals a block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | If specified, these actions will run on the entity that bone mealed the block. | false | / |
| `block_actions` | Block Action, Block Action[] | If specified, these actions will run on the bone mealed block. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only runs the actions if the block bone meal was used on fulfills these conditions. | false | / |