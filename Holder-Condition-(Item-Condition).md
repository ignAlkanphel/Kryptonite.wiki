ID: `kryptonite:holder_condition`

Checks whether the entity holding this item stack fulfills the specified conditions. Returns false if the item stack has no holder.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `conditions` | Condition, Condition[] | If specified, these condition must be fulfilled by the holding entity. If omitted, it returns true when a holder exists. | false | / |