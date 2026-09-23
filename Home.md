# Karoo Insta360 — Wiki

A [Hammerhead Karoo](https://www.hammerhead.io) extension that starts and stops Insta360 cameras over Bluetooth, automatically from live ride data or manually from the head unit, and shows on your ride pages whether a camera is actually rolling.

This wiki is the reference for **what every setting does and how every data field behaves**. The [README](https://github.com/jpa5635/KarooInsta360Ctl#readme) covers installing and building; the [Releases](https://github.com/jpa5635/KarooInsta360Ctl/releases) page covers what changed in each version.

## How it fits together

```
Cameras  ──►  Profiles  ──►  Triggers (per camera, per profile)
  saved once    one active       HR / Power / Speed / Radar / Low battery
                at a time
                                      │
Manual control (tile, button, shutter)│──►  Camera records  ──►  Data fields + alerts
```

1. **[Cameras](Cameras)** — add each camera once. A camera on its own does nothing automatic.
2. **[Profiles](Profiles)** — a profile picks which cameras it uses and holds all their trigger settings. Exactly one profile is active.
3. **[Triggers](Triggers)** — the automatic start/stop rules, configured per camera inside a profile.
4. **[Manual Control](Manual-Control)** — the ride-page tile, the controller button, and the camera's own shutter. These always win over triggers.
5. **[Data Fields](Data-Fields)** — INSTA CTRL, Distance and INSTA REC for your ride pages.
6. **[App Settings](App-Settings)** — the app-wide options: field theme, battery colouring, data source loss, notifications.
7. **[Notifications](Notifications)** — what the in-ride alerts say and why.
8. **[Troubleshooting](Troubleshooting)** — common symptoms and what causes them.

## Quick start

1. Open the app on the Karoo and grant Bluetooth permissions.
2. If your ride pages use the **light** theme, uncheck **Dark theme for this extension's data fields** under **Ride Page Fields**. See [App Settings](App-Settings).
3. Switch the camera on with Bluetooth enabled, tap **Scan for Cameras**, and **Add** it.
4. Open the camera and use **Start** / **Stop** to confirm control works.
5. **Create New Profile**, tick the camera, **Configure Triggers**, then **Apply** the profile.
6. Add **INSTA CTRL** or **Distance** to a ride page.

> **Keeping this wiki current:** each page describes behaviour, not a release. If a release changes a setting, update the page it lives on and note it in that release's notes rather than here.
