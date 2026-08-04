# Action Result

Used to indicate the result of a certain action.

## Settings

| Setting | Description |
| ----------- | ----------- |
| success | Indicates that the action is performed and the actor's hand is swung on the client. |
| success_server| Indicates that the action is performed and the actor's hand is swung on the server. |
| consume | Indicates that the action is performed but the actor's hand is not swung. |
| fail | Indicates that the action is not performed and prevents other actions from performing. |
| pass | Indicates that the action is not performed but allows other actions to perform. |
| try_with_empty_hand| placeholder |

***

# Destruction Type

Determines how an explosion affects the terrain.

## Settings

| Setting | Description |
| ----------- | ----------- |
| none | The explosion will not destroy nor drop blocks. |
| block | The explosion will act like a bed explosion. |
| mob | The explosion will act like a creeper explosion. |
| tnt | The explosion will act like a tnt explosion. |
| trigger | The explosion will act like a wind charge. |

***

# Fluid Handling

Determines how raycasts will handle fluids.

## Settings

| Setting | Description |
| ----------- | ----------- |
| none | The ray will ignore fluids. |
| source_only | The ray will only stop at source fluids. |
| any | The ray will stop at both flowing & source fluids. |
| water | The ray will only stop at water. |

***

# Shape

Determines the shape of an area, which can be used for block positions and/or entities.

## Settings

| Setting | Description |
| ----------- | ----------- |
| cube | Determines the area to be shaped like a fixed cube. |
| star | Determines the area to be shaped like a diamond. |
| sphere | Determines the area to be shaped like a sphere. |

***

# Shape Type

Determines how raycasts will handle blocks.

## Settings

| Setting | Description |
| ----------- | ----------- |
| cube | The ray will only stop at blocks with collision. (e.g: blocks that cannot be walked through) |
| star | The ray will take the shape of the block into account, only stopping if the ray has hit a face of a block. |
| sphere | The ray will only stop at blocks that are not considered transparent. (e.g: blocks that aren't see-through) |
