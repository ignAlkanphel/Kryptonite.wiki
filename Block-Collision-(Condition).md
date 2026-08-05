ID: `kryptonite:block_collision`

Checks whether the bounding box of the entity collides with a block.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `block_conditions` | Block Condition, Block Condition[] | If specified, these conditions must be fulfilled for the colliding block. | false | / |
| `offset_x` | Float | The bounding box size should the box be offset in the X direction (e.g.: 0 = no offset, 1 = offset of exact width, 2 = offset of twice the width of the bounding box) | false | / |
| `offset_y` | Float | The bounding box size should the box be offset in the Y direction (e.g.: 0 = no offset, 1 = offset of exact height, 2 = offset of twice the height of the bounding box) | false | / |
| `offset_z` | Float | The beounding box size offset in the Z direction (e.g.: 0 = no offset, 1 = offset of exact depth, 2 = offset of twice the depth of the bounding box) | false | / |