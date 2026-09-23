# Notifications

## In-ride alerts

Always on. An alert appears on every recording start and stop, formatted as:

```
Recording started
<camera> <battery%> · <reason>
```

e.g. `Ace Pro 2 38% · Speed`. If the battery level isn't known, only the camera name is shown.

On a **stop** alert, the battery level is what you have left for the rest of the ride.

### Reasons

| Reason | Meaning |
|---|---|
| `HR` | Heart rate trigger |
| `Pwr` | Power trigger |
| `HR+Pwr` | Both crossed in the same tick |
| `Speed` | Speed trigger |
| `Radar` | Radar trigger |
| `via Karoo field` | INSTA CTRL tile tapped |
| `via Karoo button` | Toggle Camera Recording controller action |
| `via Config screen` | Start/Stop on the camera's Configure screen |
| `on cam` | Camera's own shutter button |
| `lost …` | A trigger's data source went silent past the [Data Source Loss](App-Settings#data-source-loss) limit |

A stop alert names the trigger that was holding the recording until that moment.

Wording is terse on purpose — longer text was truncated on the head unit. The full reason, including thresholds and measured values, is written to logcat.

## Status bar notifications

Optional; see [App Settings](App-Settings#notifications).
