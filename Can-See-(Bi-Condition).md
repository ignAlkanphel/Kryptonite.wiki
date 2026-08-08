ID: `kryptonite:can_see`

Checks if the straight path from the actor entity's eyes to the target entity's eyes is unobstructed.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `shape_type` | `"collider" "outline" "visual" "falldamage_resetting"` | Determines how the raycast will handle blocks. | false | VISUAL |
| `fluid_handling` | `"none" "source_only" "any" "water"` | Determines how the raycast will handle fluids. | false | NONE |