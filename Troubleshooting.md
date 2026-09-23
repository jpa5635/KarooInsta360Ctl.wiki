# Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Distance field is blank | Dark field theme on a light ride page | Uncheck **Dark theme for this extension's data fields** ([App Settings](App-Settings)) |
| Nothing records automatically | No active profile, or the camera isn't ticked in it | Main screen should show `Active profile: <name>`; open the profile and tick the camera |
| Wrong thresholds used on a ride | Wrong profile active | Check the active profile; set **Default for Karoo Profile** ([Profiles](Profiles)) |
| Linked profile never switches | Name doesn't match the launcher's ride profile | Check spelling; case and outer spaces don't matter |
| Recording starts and stops repeatedly | Start and stop thresholds equal, or stop seconds too short | Lower the stop threshold; lengthen stop seconds ([Triggers](Triggers)) |
| HR+Power recording stops while one is still high | Effort latch stops on **either** metric | Enable only the metric that should decide |
| Trigger won't stop a recording I started by hand | By design — manual recordings are never auto-stopped | Stop it manually |
| Recording didn't restart right after I stopped it | Manual stop briefly pauses triggers | Expected; resumes after a few seconds |
| HR/power/speed stopped triggering late in a ride | Low-battery cut-off reached | Expected; manual and radar still work ([Triggers](Triggers#low-battery)) |
| Recording ended with `lost …` | Sensor went silent past Data Source Loss | Check the sensor; adjust or set 0 ([App Settings](App-Settings)) |
| Camera missing from scan | Not advertising a name | Use **Add by Address** |
| Battery shows `--%` | Not reported yet, or no reading for 5+ minutes | Wait ~1 min after connecting; check the connection |
| Speed/radar threshold behaves oddly after a unit change | Units don't convert | Re-enter the value in the new unit |

Unsure whether it's the camera or the triggers? Use **Start / Stop** on the camera's Configure screen first ([Cameras](Cameras)).
