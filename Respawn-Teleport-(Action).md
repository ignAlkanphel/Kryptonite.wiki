ID: `kryptonite:respawn_teleport`

Teleports the player to either their "local" spawn (e.g. bed/respawn anchor), or "global" spawn (where you spawn if no local spawn exists).

| Note |
| ---- |
| See also: https://minecraft.wiki/w/World_spawn |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `mode` | `"local" "global"` | The respawn mode to use. | false | LOCAL |
| `use_charge` | (Dynamic) Value | If to consume a charge on the player's respawn anchor if applicable. | false | / |
| `keep_rotation` | (Dynamic) Value | If true, the teleport will NOT reset the player's rotation. | false | true |