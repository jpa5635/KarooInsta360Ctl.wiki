# Cameras

Cameras are the devices the extension controls. Saving a camera only tells the extension it exists — **no automatic recording happens until a [profile](Profiles) includes the camera and is applied.**

## Adding a camera

Switch the camera on with Bluetooth enabled. There is no pairing mode to enter and nothing to pair in Android's Bluetooth settings: the extension connects directly over BLE and authorises with the camera's own handshake.

| Control | What it does |
|---|---|
| **Scan for Cameras** | Lists every nearby Bluetooth device that advertises a name — not just Insta360 cameras. Tap **Add** on yours. |
| **Add by Address** | Adds a camera by its BLE MAC address (`AA:BB:CC:DD:EE:FF`). Use this if the camera doesn't advertise a name and so never appears in the scan. |
| **Camera name** | Optional friendly name, e.g. `Chest` or `Handlebar`. This is the name used in alerts and logs. |

The Ace Pro 2 advertises itself as `Ace Pro 2`.

## Camera Configure screen

Tap a saved camera on the main screen to open it.

| Control | What it does |
|---|---|
| **Save Name** | Renames the camera. |
| **Start** / **Stop** | Manually starts or stops *this* camera only. Use it to confirm the connection works before configuring triggers — it separates "my thresholds are wrong" from "the camera isn't connected". |
| **Remove This Camera** | Deletes the saved camera. |
| **Reconnect** (main screen) | Forces a fresh connection attempt to a saved camera. |

While this screen is open, **automatic triggers are paused for that camera**, so a test Start/Stop can't be immediately overridden by a trigger. A recording started from here counts as manual and is never auto-stopped (see [Manual Control](Manual-Control)).

Trigger settings are **not** on this screen — they live on a profile.

## Multiple cameras

Add as many as you like. Each camera gets its own trigger settings within each profile, so different cameras can react to different things (e.g. a bar camera on radar only, a rear camera on speed and radar).

Manual controls — the INSTA CTRL tile and the controller button — always act on **all** saved cameras at once.

## Battery reporting

Each connected camera reports its battery level over Bluetooth. The extension asks roughly once a minute and again straight after connecting. A reading more than five minutes old is treated as unknown and shown as `--%`. Battery level feeds the [Data Fields](Data-Fields), the [Notifications](Notifications), and the low-battery option in [Triggers](Triggers#low-battery).
