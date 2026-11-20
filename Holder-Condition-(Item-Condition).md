ID: `kryptonite:holder_condition`

Checks whether the entity holding this item stack meets conditions. Returns false if the item stack has no holder.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `conditions` | Condition, Condition[] | Condition(s) the holding entity must meet. If empty, returns true when a holder exists. | false | / |