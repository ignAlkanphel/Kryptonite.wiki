ID: `kryptonite:cooldown_relative`

Checks and compares the current cooldown progress of the item stack relative to its total cooldown by percentage. <br><br>
The formula is `remainingCooldown / totalCooldown`.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `comparator` | `"=" "!=" "<" ">" "<=" ">="` | Comparison operator being used | true | / |
| `compare_to` | (Dynamic) Value | Value that is being compared against | true | / |