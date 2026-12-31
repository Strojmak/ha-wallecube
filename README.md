# WalleCube UPS for Home Assistant

Unofficial Home Assistant integration for **WalleCube** DC mini-UPS units (W150, W120).
It reads live telemetry from the WalleCube cloud, the same data the WalleCube mobile app shows.

> This project is not affiliated with or endorsed by WalleCube.
> The cloud API is undocumented; it was studied from the official app and may change without notice.

## What you get

Every UPS in your WalleCube account becomes a device in Home Assistant. Units added to the account later show up automatically.

| Entity | Notes |
|---|---|
| Battery | State of charge, % |
| Input voltage / current / power | Power is calculated from voltage × current |
| Output voltage / current / power | |
| Battery voltage / current | Current as reported by the cloud: positive while charging, negative while discharging |
| Battery power | **Positive while discharging, negative while charging**, ready for power-flow cards |
| Time left | Runtime estimate from the UPS. It tends to be optimistic |
| Temperature | Battery temperature |
| Energy delivered | Total output energy, kWh. Works with the Energy dashboard |
| Input power, Charging, Discharging, Overload | Binary sensors |
| Online | Diagnostic: the cloud sees the unit and its data is fresh |
| Battery health, cycles, cell voltage spread, last report | Diagnostic |
| Cell 1–4 voltage, adapter voltage / current settings | Diagnostic, disabled by default |
| Power-off judgment voltage, charge stop input voltage, charging input current limit | Diagnostic, disabled by default (see below) |

The cloud is polled once a minute. One request covers all units; an account whose list spans several pages needs one request per page. A unit whose last report is older than 10 minutes is shown as unavailable.

- **Online** stays available while the cloud answers, and turns off when the unit is offline or its data is stale. When the cloud itself cannot be reached, Online becomes unavailable too, so an old state is never shown as current.
- **Last report** keeps the last known time even while the cloud is unreachable.

Use these two entities for alerts.

## Requirements

- The UPS is connected to Wi-Fi and added to an account in the **WalleCube** app.
- You know the e-mail of that account and can read its mail. Login is by a one-time code; the app has no password.

## Installation

### Marketplace (Home Assistant 2026.11 and newer)

Starting with 2026.11, HACS is built into Home Assistant as the **Marketplace**. There is nothing to install first.

1. Go to **Settings → Marketplace**. On first use, accept the warning; until you do, nothing can be installed.
2. In the upper-right corner, select **Add from link**.
3. Under **GitHub link**, enter `Strojmak/ha-wallecube` and select **Add**. If you are asked for a type, choose the integration type and select **Add** again.
4. Adding a repository from a link needs a GitHub connection. Home Assistant shows a code and a link. Open the link, sign in to GitHub, enter the code and approve. The connection gets no access to private repositories and cannot change anything on GitHub.
5. Open **WalleCube UPS**, select **Install**, check the version and select **Install** again.
6. Home Assistant may need a restart. If it does, a repair under **Settings → System → Repairs** tells you so and can restart for you.

### HACS (Home Assistant 2026.10 and older)

1. HACS → ⋮ → **Custom repositories** → add `https://github.com/Strojmak/ha-wallecube`, type **Integration**.
2. Install **WalleCube UPS** and restart Home Assistant.

### Manual

Copy `custom_components/wallecube` into `<config>/custom_components/` and restart Home Assistant.

## Setup

**Settings → Devices & services → Add integration → WalleCube UPS**, then either:

- **Sign in with a code sent by e-mail**: enter the account e-mail and type in the code from the letter.
- **Enter an access token**: paste a bearer token you already have.

When the cloud stops accepting the token, Home Assistant shows a **Reconfigure / re-authenticate** prompt for the integration. Sign in again the same way; entities and history are kept.

## Known quirks

- The cloud updates roughly every 30 seconds; Home Assistant shows values up to about a minute old.
- *Time left* comes from the UPS firmware and is usually longer than the real runtime.
- *Battery* (%) from the cloud is real. The USB HID / NUT driver of the same UPS reports a fixed 100 %.

## Adapter thresholds

Besides the adapter voltage and current you enter in the app, the cloud reports three thresholds the unit works out from them. They are read-only here; change the adapter settings in the WalleCube app (then press the reset hole).

| Sensor | Cloud field | Meaning |
|---|---|---|
| Power-off judgment voltage | `pwrokDectLim` | Input below this counts as a power failure and the battery takes over (documented by WalleCube; calculated automatically). |
| Charge stop input voltage | `stopChargeLim` | Not documented. It sits a little above the power-off threshold; most likely charging pauses when the adapter sags below it under load. |
| Charging input current limit | `enChargeLimit` | Not documented. 70 % of the adapter current on every unit seen so far; a unit recharging after an outage drew just this much from its adapter. |

The meanings of the two undocumented fields are inferred from their names and from observed behaviour.

## Removing a unit

When a unit is removed from the WalleCube account, its device stays in Home Assistant and becomes unavailable. Delete it from the device page (**⋮ → Delete**). This is deliberate: the integration never deletes devices on its own, so a glitch in the cloud cannot wipe entities and their settings.

## Local alternative

The UPS also has a USB port that works with Network UPS Tools (`usbhid-ups`, VID `04d8`, PID `d005`). That path works without the cloud, but several fields are wrong on current firmware.

## Diagnostics

**Settings → Devices & services → WalleCube UPS → ⋮ → Download diagnostics** gives the raw cloud data with the token, e-mail, IMEI, MAC and IP addresses removed. Please attach it to bug reports.

## License

MIT
