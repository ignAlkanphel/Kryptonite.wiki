ID: `kryptonite:last_location_teleport`

Teleports the player to their last (saved) location.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `async` | Boolean  Value | If true, pre-loads the last (saved) location chunk before teleportation, unless already loaded. | false | true |
| `reset_fall_distance` | Boolean  Value | If true, resets the player's fall distance. | false | true |
| `keep_rotation` | Boolean  Value | If true, keeps the player's current rotation. | false | false  |
| `keep_mount` | Boolean  Value | If true, keeps the player mounted. | false | false  |
| `action_on_success` | Action, Action[] | Action(s) performed once the teleport succeeds. | false | / |
| `action_on_fail` | Action, Action[] | Action(s) performed once the teleport fails; no last location, no loaded dimension, or chunk fails to load. | false | / |