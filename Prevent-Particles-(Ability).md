ID: `kryptonite:prevent_particles`

Prevents the entity that has this ability from spawning certain particles created during certain vanilla events.

## Settings

| Key | Type | Description | Required | Fallback |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| `event_particles` | `"death" "landing" "sprinting" "drowning" "sweep_attack" "critical_hit" "magical_critical_hit" "damage_indicator"` | The particle events to prevent the spawning of. | false | / |

```json
{
    "type": "kryptonite:prevent_particles",
    "event_particles": "death"
}
```

This example will prevent the entity that died from spawning the "poof" particles.

```json
{
    "type": "kryptonite:prevent_particles",
    "event_particles": [
        "sprinting",
        "landing"
    ]
}
```

This example will prevent the entity from causing particles upon sprinting and landing from a tall height.