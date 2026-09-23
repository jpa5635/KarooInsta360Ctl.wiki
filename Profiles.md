# Profiles

A profile is a named set of trigger configuration. It decides:

- **which saved cameras** are considered at all, and
- **each included camera's trigger settings** for that profile.

Exactly **one profile is active** at a time, and only the active profile drives automatic recording. The active profile is shown at the top of the main screen — if it reads `Active profile: none`, nothing automatic will happen.

The point of profiles is fast switching: a *Road* profile and a *Gravel Race* profile become one tap (or zero taps — see below) instead of re-entering every threshold.

## Creating and applying

1. **Create New Profile** and give it a name.
2. Open it. **Tick each camera** the profile should use.
3. Use **Configure Triggers** on each ticked camera to set its [Triggers](Triggers).
4. Back on the main screen, **Apply** the profile.

Unticking a camera **doesn't erase its settings** — they're kept for when you tick it again. A camera newly ticked starts from the defaults listed on [Triggers](Triggers).

An applied profile stays applied across rides and reboots.

## Default for Karoo Profile

Links the extension profile to a Karoo ride profile so it's applied automatically.

| | |
|---|---|
| **Field** | Free text, e.g. `Road`, `Gravel`, `MTB` — the name exactly as it appears on the Karoo launcher |
| **Matching** | Case-insensitive, and leading/trailing spaces are ignored (`road`, `Road` and ` Road ` all match) |
| **Blank** | Not linked. Any number of profiles can be unlinked. |
| **When it applies** | When that ride profile is selected on the launcher — before a ride, or mid-ride if you switch ride profiles |
| **Uniqueness** | Two extension profiles can't claim the same Karoo ride profile. **Save** is refused and the message names the profile that already holds it. |
| **No match** | If the selected ride profile matches nothing (a typo, or an unlinked ride profile), the currently active extension profile simply stays active. Nothing is cleared. |

It's a text field rather than a picker because the Karoo gives extensions no way to list your ride profiles — only which one is currently selected. Spelling is therefore on you.

You can still **Apply** a profile by hand at any time; the next ride-profile change overrides it.
