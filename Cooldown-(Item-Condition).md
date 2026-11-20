ID: `kryptonite:cooldown`

Checks and compares the remaining cooldown duration of the item stack in ticks for the holding player.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | [Comparator](https://github.com/ignAlkanphel/Kryptonite/wiki/Comparator-(Setting-Type)) | Comparison operator being used | true | / |
| `compare_to` | Integer (Dynamic) Value (0 ~ 2147483647) | Cooldown duration in ticks to compare against. | true | / |