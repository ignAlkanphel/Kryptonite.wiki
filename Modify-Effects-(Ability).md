ID: `kryptonite:modify_effects`

Modifies the amplifier or duration for effects applied to the entity that has this ability.

| Note |
| ---- |
| See also: https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type) |

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `mode` | `"amplifier", "duration"` | Mode(s) to use for the ability. | true | / |
| `modifiers` | [Value Modifier (amount*, operation*)](https://github.com/ignAlkanphel/Kryptonite/wiki/Value-Modifiers-(Setting-Type)) | The modifiers to apply for the effects. | false | / |
| `effects` | Mob Effect ID(s) / Tag | If specified, only modifies the listed effects upon them being added. If none specified, applies to all effects. | false | / |