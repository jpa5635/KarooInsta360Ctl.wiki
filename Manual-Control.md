# Manual Control

Three ways to start or stop recording by hand. Manual recordings always take priority over automatic [Triggers](Triggers).

| Method | Acts on | Alert reason |
|---|---|---|
| **INSTA CTRL** ride-page tile | All saved cameras | `via Karoo field` |
| **Toggle Camera Recording** controller action | All saved cameras | `via Karoo button` |
| Camera's own shutter button | That camera | `on cam` |
| **Start / Stop** on a camera's Configure screen | That camera | `via Config screen` |

"All saved cameras" means: if any camera is recording, stop every recording one; otherwise start every connected idle one.

## INSTA CTRL tile

Add it to any ride page and tap it. It fills red while any camera is recording. Full behaviour is on [Data Fields](Data-Fields).

## Controller button (Toggle Camera Recording)

Assign the **Toggle Camera Recording** action to a controller button in the Karoo's own button settings for control without looking at the screen.

**SRAM AXS note:** in SRAM's Configure Controls, only Karoo Actions support separate short and long press, and assigning a Karoo Action to a button removes that button's native AXS shift mapping entirely — including the "both Bonus Buttons together" combo. The usual compromise is to dedicate one Bonus Button to Karoo Actions (e.g. long press → Toggle Camera Recording) and leave the other button and both paddles on shifting.

The Control Center isn't used for this: Hammerhead hides Control Center for the whole ride.

## Camera shutter

Pressing the shutter on the camera works normally. The extension hears the camera's own recording-status notification and updates every field and alert to match.

## How manual and automatic interact

- **A manually started recording is never auto-stopped.** Only recordings the triggers started get auto-stopped, and that protection lasts the whole recording. This also covers recordings running after a **Reconnect**.
- **Manually stopping pauses that camera's triggers for a few seconds**, so they can't restart it straight away while a trigger condition is still true. The pause clears itself.
- **Triggers are paused while a camera's Configure screen is open.**
