ID: `kryptonite:light_level`

Checks and compares the light level at the block's position.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `light_type` | `"sky" "block"` | Value that is being compared against | false | / |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | If specified, checks and compares a specific type of light. | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |