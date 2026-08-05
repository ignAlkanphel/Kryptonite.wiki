ID: `kryptonite:cooldown`

Checks and compares the remaining cooldown duration of the item stack in ticks for the holding player.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Cooldown duration in ticks to compare against. | true | / |