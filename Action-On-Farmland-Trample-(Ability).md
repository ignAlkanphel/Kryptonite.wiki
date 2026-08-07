ID: `kryptonite:action_on_farmland_trample`

Runs actions when the entity tramples a farmland block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `entity_actions` | Action, Action[] | The actions to run on the entity that trampled the farmland. | false | / |
| `block_actions` | Block Action, Block Action[] | The block actions to run on the trampled farmland block. | false | / |
| `block_conditions` | Block Condition, Block Condition[] | If specified, only runs the actions if the farmland block fulfills these conditions. | false | / |