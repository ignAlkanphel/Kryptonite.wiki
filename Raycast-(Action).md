ID: `kryptonite:raycast`

Performs a raycast in the direction the entity is looking.

| Note |
| ---- |
| In the context of this action, the `actor` is the entity that ran this action & the `target` is the entity hit by the raycast. |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `pre_actions` | Action, Action[] | The actions to run before the raycast is performed. | false | / |
| `hit_actions` | Action, Action[] | The actions to run when the raycast hits something. | false | / |
| `miss_actions` | Action, Action[] | The actions to run when the raycast misses. | false | / |
| `bientity_conditions` | If specified, only entities fulfilling these conditions will be considered as valid raycast targets. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both the `actor` or `target` entities. | false | / |
| `block_actions` | Block Action, Block Action[] | If specified, these action will be run on the block the raycast has hit. | false | / |
| `shape_type` | [Shape Type](https://github.com/ignAlkanphel/Kryptonite/wiki/Shape-Type-(Setting-Type)) | How the raycast handles blocks. | false | OUTLINE |
| `fluid_handling` | [Fluid Handling](https://github.com/ignAlkanphel/Kryptonite/wiki/Fluid-Handling-(Setting-Type)) | How the raycast handles fluids. | false | ANY |
| `direction` | Vector 3D | If specified, determines the direction of the raycast. Otherwise, defaults to the direction at the entity is facing (basically "local"). | false | / |
| `space` | [Space](https://github.com/ignAlkanphel/Kryptonite/wiki/Space-(Setting-Type)) | How the direction will be calculated. Only used if direction is specified. | false | WORLD |
| `entity_distance` | Double | The raycast distance for entities when the `entity` field is true. If this field is omitted, uses the `distance` field & ENTITY_INTERACTION_RANGE attribute. | false | / |
| `block_distance` | Double | The raycast distance for blocks when the `blocks` field is true. If this field is omitted, uses the `distance` field & BLOCK_INTERACTION_RANGE attribute. | false | / |
| `distance` | Double | The maximum distance the raycast will travel. | false | / |
| `action_at_hit` | Action, Action[] | The actions to run upon the block/entity the raycast has hit. | false | / |
| `action_hit_offset` | Double | The offset of the actions specified in the `action_at_hit` field. | false | / |
| `action_along_ray` | Action, Action[] | The actions to run for each step of the raycast. | false | / |
| `action_step` | Double | The step size of the raycast (in blocks). | false | 1.0D |
| `action_along_ray_only_on_hit` | (Dynamic) Value | If true, the `action_along_ray` field will run those actions ONLY if the raycast hits blocks/entities. | false | false |
| `include_entities` | (Dynamic) Value | If true, the raycast will include entities. | false | true |
| `include_blocks` | (Dynamic) Value | If true, the raycast will include blocks. | false | true |