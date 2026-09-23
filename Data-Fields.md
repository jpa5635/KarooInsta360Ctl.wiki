# Data Fields

Three fields you can add to any ride page. Find them in the Karoo field picker under the extension's name (**Insta360 Camera**).

| Field | Type | Tappable | Shows |
|---|---|---|---|
| **INSTA CTRL** | Graphical tile | Yes | Recording state, optional per-camera battery colour |
| **Distance** | Graphical | No | Ride distance + per-camera battery %, blinking red while recording |
| **INSTA REC** | Numeric (native) | No | `1` while any camera records, `0` otherwise |

All three work in **full-width and half-width** cells — the layout adapts to the cell you drop the field into. There's no per-placement setting.

## INSTA CTRL

A large tap target for manual control and an at-a-glance indicator.

| State | Appearance |
|---|---|
| Nothing recording | `Tap to Start` on the theme background |
| Recording, battery known | Filled red, `REC @ 87%` — one level per recording camera |
| Recording, battery unknown | Filled red, `REC` |

**Tap** starts every connected camera, or stops every recording one (see [Manual Control](Manual-Control)).

**Alignment:** follows the ride page's Left / Center / Right field alignment, like Karoo's own fields.

**Text size:** sized to the cell, using one or two lines — whichever reads larger.

### Battery colour mode

Turn on **Colour the Recording Control tile by camera battery level** in [App Settings](App-Settings):

- Each **recording** camera gets an equal vertical stripe coloured by its battery band.
- Cameras that aren't recording get no stripe, so "coloured = recording" still holds.
- Up to three cameras are shown. A camera that drops out loses its stripe and the rest widen.
- A recording camera with an unknown level shows plain recording red, never a colour that could read as "not recording".

| Level | Colour |
|---|---|
| 80–100% | green |
| 60–79% | yellow-green |
| 40–59% | yellow |
| 20–39% | orange |
| 10–19% | red |
| 0–9% | purple |

During a ride the colour only ever gets worse, so a level bouncing on a boundary can't make the tile flicker. It improves again only if the camera reports charging or the level genuinely rises (e.g. running off a battery pack).

## Distance

A drop-in replacement for Karoo's stock **Distance** field, so the recording indicator costs no extra page space.

- **Value:** ride distance in your Karoo units, matching the stock field's size and position.
- **Header:** the `DISTANCE` label plus each **connected** camera's battery %.
- **Recording:** a camera's percentage **turns red and blinks** while *that* camera is recording.
- **Alignment:** label and value follow the page's alignment. Percentages sit on the side opposite the label (on the left when centred).
- **Label size:** native size, shrinking only as much as needed to fit the percentages.

| Camera state | Header shows |
|---|---|
| Not connected | Nothing |
| Connected, level not yet reported | `--%` |
| Connected, idle | `87%` in normal text colour |
| Recording | `87%` red, blinking |

With no cameras connected it's just a plain distance field. Here red only ever means **recording** — battery is always a number, never a colour.

> **Light pages:** this field has no background. In the default dark theme it draws white text, which is invisible on a light page — the field looks empty. Uncheck the dark theme in [App Settings](App-Settings).

## INSTA REC

A plain numeric field: `1` while any saved camera is recording, `0` when none are. Karoo draws it like any native field, so it follows your page alignment and theme automatically. Use it if you'd rather build your own layout. (Named *Insta360 Recording* in versions before 1.0.1.)

## Theme

INSTA CTRL and Distance render light or dark from one app-wide setting — see [App Settings](App-Settings). Changes appear on the ride page within about a second, no restart needed.
