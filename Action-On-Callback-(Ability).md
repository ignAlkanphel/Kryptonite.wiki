ID: `kryptonite:action_on_callback`

Runs actions on the entity with this ability & power based on the lifecycle of a power instance.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `on_spawn` | Action, Action[] | Runs these actions right after the player respawns & this power is usable. | false | / |
| `on_load` | Action, Action[] | Runs these actions when this power is loaded onto the player (e.g. on login & respawn). | false | / |
| `on_unload` | Action, Action[] | Runs these actions when this power is unloaded from the player (e.g. on logout & death). | false | / |
| `on_gain` | Action, Action[] | Runs these actions when this power is added to the player for the first time. | false | / |
| `on_loss` | Action, Action[] | Runs these actions when this power is removed from the player for the last time. | false | / |