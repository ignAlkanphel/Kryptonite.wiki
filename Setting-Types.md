Explanation of some JSON fields that are used in abilities, conditions, and actions.

# List
- [Action Result](https://github.com/ignAlkanphel/Kryptonite/wiki/Action-Result-(Setting-Type))

***

# Action Result

> Used to indicate the result of a certain action.

## Settings

| Setting | Description |
| ----------- | ----------- |
| success | Indicates that the action is performed and the actor's hand is swung on the client. |
| success_server| Indicates that the action is performed and the actor's hand is swung on the server. |
| consume | Indicates that the action is performed but the actor's hand is not swung. |
| fail | Indicates that the action is not performed and prevents other actions from performing. |
| pass | Indicates that the action is not performed but allows other actions to perform. |
| try_with_empty_hand | I have no idea. |

***

# Destruction Type

> Determines how an explosion affects the terrain.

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

> Determines how raycasts will handle fluids.

## Settings

| Setting | Description |
| ----------- | ----------- |
| none | The ray will ignore fluids. |
| source_only | The ray will only stop at source fluids. |
| any | The ray will stop at both flowing & source fluids. |
| water | The ray will only stop at water. |

***

# Shape

> Determines the shape of an area, which can be used for block positions and/or entities.

## Settings

| Setting | Description |
| ----------- | ----------- |
| cube | Determines the area to be shaped like a fixed cube. |
| star | Determines the area to be shaped like a diamond. |
| sphere | Determines the area to be shaped like a sphere. |

***

# Shape Type

> Determines how raycasts will handle blocks.

## Settings

| Setting | Description |
| ----------- | ----------- |
| cube | The ray will only stop at blocks with collision. (e.g: blocks that cannot be walked through) |
| star | The ray will take the shape of the block into account, only stopping if the ray has hit a face of a block. |
| sphere | The ray will only stop at blocks that are not considered transparent. (e.g: blocks that aren't see-through) |

***

# Space

> Determines which coordinate system is used for directions.

## Settings

| Setting | Description |
| ----------- | ----------- |
| world | The axes are global: x points to west (negative) or east (positive), y points to bottom (negative) or top (positive) and z points to north (negative) or south (positive). |
| local | The axes are local to the entity: x points to its left side and is always horizontal, y points to the top of the entity's head and z points to the direction the entity is facing. |
| local_horizontal | Same as local, except it considers the vertical length of the direction of the entity is facing to be 0, resulting in z being projected (flattened out) onto the horizontal plane, making it shorter. x and y also become shorter by the same amount and y always points upwards. The axes shrink as the direction the entity is facing diverges from being horizontal. (e.g: if the entity is looking straight up or straight down, the axes will have a length of 0, akin to forcing x, y and z to be 0) |
| local_horizontal_normalized | Same as local_horizontal, except the axes are normalized. (e.g: the axes' length are brought back to its previous length of 1 if it's of non-zero length) |
| velocity | The axes are local to the entity's velocity, similar to local. If the velocity is purely vertical, the way the entity is pointing is used to determine the direction of x and y instead of the velocity. The axes scale based on how fast the entity is moving. (e.g: if the entity is not moving, the axes will have a length of 0, akin to forcing x, y and z to be 0) |
| velocity_normalized | Same as velocity, except the axes are normalized. (e.g: the axes' length are brought back to its previous length of 1 if it's of non-zero length, making it not depend on the speed of the entity's movement, only as long as the entity is moving) |
| velocity_horizontal | Same as velocity, except the vertical velocity is considered to be 0. |
| velocity_horizontal_normalized | Same as velocity_horizontal, except the axes are normalized. (e.g: the axes' length are brought back to its previous length of 1 if it's of non-zero length) |

![alt](https://origins.readthedocs.io/en/latest/img/space_coordinate_systems.gif)

***

# Usage Phase

> Determines the phase when interacting with a block. The listed values are ordered by priority, with "block" being first and "item" being last.

## Settings

| Setting | Description |
| ----------- | ----------- |
| block | Determines that the player interacts with a block. |
| item | Determines that the player used an item to interact with a block. |

***

# Value Modifiers

> The operation used by modifier types. The listed values are ordered based on the order of priority; with add_base_early being applied before the other modifiers and set_total being applied last.

## Base Phase

| Operation | Formula | Description |
| ----------- | ----------- | ----------- |
| add_base_early | NewBase = Base + Value | Adds the modifier value to the base value. |
| multiply_base_additive | NewBase = Base + (Base * Value) | Adds the base value multiplied by the modifier value to the current base value. |
| multiply_base_multiplicative | NewBase = Base * (1 + Value) | Multiplies the current base value by 1 plus the modifier value. |
| add_base_late | NewBase = Base + Value | Adds the modifier value to the base value, after multiplicative base modifiers. |
| min_base | NewBase = max(Base, Value) | Sets the bigger value between the base value and the modifier value as the new base value. |
| max_base | NewBase = min(Base, Value) | Sets the smaller value between the base value and the modifier value as the new base value. |
| set_base | NewBase = Value | Sets the modifier value as the new base value. |

## Total Phase

| Operation | Formula | Description |
| ----------- | ----------- | ----------- |
| add_total_early | NewTotal = Total + Value | Adds the modifier value to the total value. |
| multiply_total_additive | NewTotal = Total + (TotalBase * Value) | Adds the total base value multiplied by the modifier value to the current total value. |
| multiply_total_multiplicative | NewTotal = Total * (1 + Value) | Multiplies the total value by 1 plus the modifier value. |
| add_total_late | NewTotal = Total + Value | Adds the modifier value to the total value, after multiplicative total modifiers. |
| min_total | NewTotal = max(Total, Value) | Sets the bigger value between the total value and the modifier value as the new total value. |
| max_total | NewTotal = min(Total, Value) | Sets the smaller value between the total value and the modifier value as the new total value. |
| set_total | NewTotal = Value | Sets the modifier value as the new total value. |

