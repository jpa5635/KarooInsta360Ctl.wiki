# App Settings

App-wide settings on the extension's main screen. These apply to every camera and profile. Per-camera trigger settings are on [Triggers](Triggers).

Settings are stored on the Karoo itself. A second head unit starts at the defaults.

## Reference

| Section | Setting | Default | Effect |
|---|---|---|---|
| Ride Page Fields | **Dark theme for this extension's data fields** | On (dark) | Light or dark rendering for INSTA CTRL and Distance |
| Ride Page Fields | **Colour the Recording Control tile by camera battery level** | Off | Per-camera battery stripes on INSTA CTRL while recording |
| Data Source Loss | **Minutes** | 10 | How long a trigger tolerates a silent sensor before releasing |
| Notifications | **Notify when a camera starts or stops recording** | Off | Status-bar notifications for every start/stop |

## Dark theme for this extension's data fields

The Karoo doesn't tell extensions whether your ride pages are light or dark, so this must match your pages by hand.

- **Checked (default):** matches Karoo's default dark field design.
- **Unchecked:** use this if your ride pages are light.

If it's wrong: **Distance** looks completely empty on a light page (white text, no background), and **INSTA CTRL** still works but won't match its neighbours. **INSTA REC** is unaffected — Karoo draws it.

Applies to every page and every copy of the fields. Takes effect within about a second.

## Colour the Recording Control tile by camera battery level

- **Off:** INSTA CTRL turns solid red while any camera records.
- **On:** each recording camera gets a stripe coloured by battery band.

Colour bands and behaviour are on [Data Fields](Data-Fields#battery-colour-mode).

## Data Source Loss

Triggers hold the **last known value** of their sensor through brief dropouts, so a flaky strap can't reset a sustain timer. The downside is that if the source disappears for good — a strap left at home, a dead sensor, lost radar — the last value sits there and a recording that trigger is holding open would never stop.

This sets how many minutes a trigger's own data source can go without a fresh reading before that trigger is treated as lost and released.

- Only the trigger whose source went quiet is released. Any other trigger on the same camera still receiving live data can keep recording.
- **0** disables this and waits forever.
- The alert reason reads `lost …` (see [Notifications](Notifications)).

## Notifications

Posts a status-bar notification for every start and stop — automatic, manual, or from a camera's test buttons — for all saved cameras. On Android 13+ you're asked for notification permission the first time you turn it on.

In-ride alerts are separate and always on; see [Notifications](Notifications).
