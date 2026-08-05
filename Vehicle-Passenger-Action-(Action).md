ID: `kryptonite:vehicle_passenger_action`

Runs actions on the passenger of the entity/entities being ridden.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `actions` | Action, Action[] | If specified, runs the actions on the passenger of the entity/entities being ridden. | false | / |
| `bientity_actions` | Bi Action, Bi Action[] | If specified, runs these actions on the passenger of the entity/entities being ridden. | false | / |
| `bientity_conditions` | Bi Condition, Bi Condition[] | If specified, only runs the actions if these conditions are fulfilled. | false | / |
| `recursive` | (Dynamic) Value | If set to true, the specified actions will run on all entities that are passengers. | false | false |

### Examples

```json
{
    "type": "kryptonite:vehicle_passenger_action",
    "actions": {
        "type": "palladium:heal",
        "amount": 2
    },
    "recursive": true
}
```

This example will heal all entities that are currently riding the entity that run the 'actions'.