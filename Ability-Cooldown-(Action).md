ID: `kryptonite:ability_cooldown`

Triggers the cooldown of the specified ability if it has one.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `ability` | Ability Reference | Ability to trigger its cooldown on. | true | / |

### Examples

```json
{
    "type": "kryptonite:ability_cooldown",
    "ability": "ability_key"
}
```

```json
{
    "type": "kryptonite:ability_cooldown",
    "ability": "example:power#ability_key"
}
```