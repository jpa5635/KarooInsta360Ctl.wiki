# Triggers

Triggers are the automatic start/stop rules. They are configured **per camera, inside a [profile](Profiles)** — open a profile, tick a camera, then **Configure Triggers**. Triggers only run for cameras in the **active** profile.

The extension evaluates triggers once a second.

## How triggers combine

Triggers are grouped into three independent **latches**. Each latch decides on its own whether it wants the camera recording.

| Latch | Triggers in it | Starts when… | Stops when… |
|---|---|---|---|
| **Effort** | Heart rate, Power | **either** enabled metric meets its start condition | **either** enabled metric meets its stop condition |
| **Speed** | Speed | speed meets its start condition | speed meets its stop condition |
| **Radar** | Radar | a vehicle is close enough for long enough | no vehicle at all for long enough |

A camera records while **any** latch wants it recording, and stops only when **none** do.

Note the Effort latch works "any starts, any stops": with both HR and Power enabled, whichever metric crosses its stop condition first releases the latch, even if the other is still high. If you want one to dominate, enable only that one.

Only recordings the triggers themselves started are ever auto-stopped. A recording started manually runs until you stop it — see [Manual Control](Manual-Control).

## Heart rate, Power, Speed

Each has the same four settings:

| Setting | Meaning |
|---|---|
| **Enable** | Turns this trigger on for this camera in this profile |
| **Start threshold** | Start once the value rises to **or above** this |
| **Stop threshold** | Stop once the value falls **below** this |
| **Start seconds** | How long the value must stay at/above the start threshold first |
| **Stop seconds** | How long the value must stay below the stop threshold first |

| Trigger | Unit |
|---|---|
| Heart rate | bpm |
| Power | watts |
| Speed | mph or km/h (chosen per camera, per profile) |

**Defaults for a newly included camera:** trigger off, thresholds 0, start 5 s, stop 30 s. Speed unit defaults to mph.

### Use separate start and stop values

Set start and stop to the same number and the camera will start and stop repeatedly as the value wobbles across it. Put the stop value lower than the start (e.g. start at 150 bpm, stop below 130 bpm) to get hysteresis.

Sustain times are usually asymmetric too: short to start so you don't miss the beginning of an effort, long to stop so a brief soft-pedal doesn't cut the clip in half.

### Power: averaging and allowed spikes

Power's **stop** check uses a rolling **3-second average**, not the instantaneous reading, so a single low pedal stroke doesn't start a stop countdown. (The start check uses the live reading.)

**Allowed power spikes (0–5)** controls what happens when power briefly jumps back above the stop value while a stop countdown is running:

- Each spike is tolerated for up to **3 seconds** without resetting the countdown.
- Up to the configured number of spikes are tolerated per stop attempt.
- A spike that lasts longer than 3 seconds, or one beyond the allowance, counts as a genuine recovery and cancels the stop.
- **0** (default) means any return above the stop value cancels the stop.

This is useful for rolling terrain where you sprint over a short rise mid-recovery.

### Unit changes don't convert

Switching the speed unit (or radar unit) **does not convert** a number already entered. Re-enter the value in the new unit.

## Radar

Requires a compatible radar (e.g. Garmin Varia RTL515 / RCT715) paired to the Karoo like any other sensor.

| Setting | Meaning | Default |
|---|---|---|
| **Enable Radar trigger** | Turns the radar trigger on | off |
| **Start distance** | Start once the nearest tracked vehicle is within this distance | 100 |
| **Unit** | feet or meters | feet |
| **Start seconds** | How long a vehicle must stay within the start distance first (0 = immediately) | 0 |
| **Stop seconds** | How long radar must track **no vehicle at all** before stopping | 15 |

The stop side has **no distance**. Once radar has started a recording, any vehicle still on radar at any distance keeps it going. It ends only after radar has reported nothing for the stop duration — a car that has already passed you is still worth recording until it's gone.

## Low battery

Per camera, per profile.

| Setting | Meaning | Default |
|---|---|---|
| **Ignore HR, power and speed triggers on low battery** | Enables the cut-off | off |
| **Battery level (%)** | Below this level, HR/power/speed stop *starting* recordings | 10 |

Deliberate exceptions:

- **Radar still triggers** — catching a vehicle is worth the last few percent.
- **Manual starts always work** — tile, controller button, camera shutter.
- **A recording already running is never cut short** — it ends on its own trigger as usual.
- **Unknown battery never disables triggers** — it has no effect until the camera reports a level.

## Data source loss

If a trigger's data source stops updating entirely, see **Data Source Loss** in [App Settings](App-Settings). It's app-wide rather than per trigger.

## Worked examples

**Only record hard efforts:** Power on, start 300 W for 5 s, stop below 220 W for 30 s, 1–2 allowed spikes.

**Record fast descents:** Speed on, start 30 mph for 3 s, stop below 20 mph for 15 s.

**Evidence camera (rear):** Radar only, start within 100 ft, 0 s; stop after 15 s with nothing tracked. Leave low battery off, or on — radar ignores it either way.
