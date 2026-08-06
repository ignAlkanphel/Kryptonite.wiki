ID: `kryptonite:prevent_item_pickup`

Prevents the entity that has this ability from picking up items.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `bientity_actions_thrower` | Bi Action, Bi Action[] | If specified, theseactions will be run on either or both `actor` & `target` entities. In the context of this field, the `actor` is the entity that threw the item & `target` the entity about to pick up the item. | false | / |
| `bientity_actions_item` | Bi Action, Bi Action[] | If specified, these actions will be run on either or both `actor` & `target` entities. In the context of this field, the `actor` is the entity about to pick up the item & `target` the item entity to be picked up. | false | / |
| `item_actions` | Item Action, Item Action[] | If specified, these actions will be run on the item that was attempted to be picked up. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, prevention will only happen if these conditions are fulfilled by either or both the `actor` & `target` entities. In the context of this field, the `actor` is the entity that threw the item & `target` the entity about to pick up the item. | false | / |
| `item_conditions` | Item Condition, Item Condition[] | If specified, prevention will only happen if these conditions are fulfilled by the item about to be picked up. | false | / |
| `priority` | Integer | The run priority of this ability. Higher priorities of this ability run first. | false | 0 |

### Examples

```json
{
    "type": "kryptonite:prevent_item_pickup"
}
```

This example will prevent the entity from picking up items in general.