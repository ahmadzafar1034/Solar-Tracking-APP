# Helios Sentinel Companion (Android)

The phone app for **Helios Sentinel**, the DS2001 autonomous solar observatory at FAST-NUCES
Islamabad. It works with the project's real firmware, `HeliosSentinel_4Day.ino` (v5): live
monitoring over **WiFi or Bluetooth**, remote commands, and data-science analytics on the logged data.
It can even analyse the SD card log with no WiFi at all.

## Screens

**Overview**
- Big status header in the colour of the board's RGB LED: Tracking (green), Night (blue),
  Rain (cyan), Low battery (amber), Fault (red), Shut down
- **Sun-path chart** for today at your location, with sunrise/sunset, where the sun is now,
  and where the panel's elevation servo points
- Panel power (V, mA, mW), last-hour power trend, **energy collected today**
- **Climate gauges**: panel, inside and outside temperature, humidity, rain plate
- **Animated enclosure**: the panel tilts with the elevation servo, the door and vents swing
  with their servos, the fan spins, the light glows, rain falls when the plate is wet
- **Tracking**: azimuth/elevation, the ideal angles for the real sun, **how many degrees off
  target** the panel is, a sky map, a 4-LDR light grid and the daylight sensor
- **Health**: the firmware's 9 fault flags decoded into plain advice, plus app-side checks
  (an LDR wired wrong or shaded, a saturated sensor, an overheating panel or box, very high
  humidity), with a one-tap **Reset fault**
- Controller status: INA219 / clock / SD card OK, uptime, phones connected

**Control**: Storm stow (= Serial `S`), Reset fault (= Serial `R`) and Locate beep. Each button
is enabled only when the firmware would accept the command. Below them, a colour-coded guide to
everything the observatory does on its own.

**Analytics**: 1 h / 6 h / 24 h / 7 days / all
- Energy, peak power, average and worst tracking error, rain events, faults
- **Mode timeline**: a colour ribbon showing when it tracked, parked, stowed for rain or faulted
- Charts: power, temperatures, humidity and rain wetness, tracking error, servo angles, all light sensors
- Data: fetch the board's last hour, **download the whole SD log over WiFi**,
  **import helios.csv** from a file, **export CSV** for pandas/Excel (all firmware columns plus
  sun position, ideal angles, tracking error and fault names), clear

**Settings**: choose **WiFi or Bluetooth**; find the observatory on the WiFi (mDNS) or scan for it
over Bluetooth; address, location (or use the phone's GPS), the panel's compass direction,
alerts, background logging, refresh speed.

**Bluetooth vs WiFi**: both give live data, alerts, commands and the board's last hour.
Bluetooth needs no WiFi network (about 10 m range). Downloading the *whole* SD log needs WiFi;
otherwise copy `helios.csv` off the card and use Import.

**Alerts** (notifications): offline, rain, fault, low battery, shutdown, sensor problems, overheating.

## 1 · Add WiFi + Bluetooth to the firmware

The v5 firmware has no wireless link. Add the **HeliosWiFi** add-on (v1.1): one file plus three
small edits, with no change to any tracking or safety logic, and set the partition scheme to
"16M Flash (3MB APP…)". Step-by-step: **[firmware/README.md](firmware/README.md)**.

The board then makes a hotspot **HeliosSentinel** (password `sentinel123`) at `192.168.4.1`
and advertises over Bluetooth as **HeliosSentinel**.

### Using the bench board (`Helios_App.ino`) instead

The app also understands the bench sketch's own WiFi API, with **no firmware change**. It recognises
it automatically from `/api/status` (the `angleX` field). Connect the phone to the board's WiFi,
choose **WiFi** in Settings and enter the board's address. Then:

- **Overview** shows the two servo angles, the four LDRs, panel power, panel/air temperature,
  humidity and rain, with Tracking / Dark / Night / Rain / Manual states.
- **Control** gets two sliders (base and tilt), **Centre** and **Auto tracking**, sent to
  `/api/control`. The observatory-only parts (enclosure, stow/reset/beep, board history) are hidden.
- Bluetooth needs the observatory firmware plus the add-on; the bench sketch has no Bluetooth.

> No time to change the firmware? The app still works for analysis: copy `helios.csv` from the
> SD card to your phone and use **Analytics → Import**.

## 2 · Build the app (no Android Studio needed)

GitHub builds the APK for free in the cloud:

1. On the repository page click **Add file → Upload files**. Open this folder in File Explorer,
   press **Ctrl+A**, and **drag** everything onto the page. Don't use "choose your files": that
   picker can't select folders, so only the loose files would upload. Check the list shows
   `app/…` and `firmware/…` paths before committing.
2. If `.github/workflows/build-apk.yml` didn't upload (browsers skip hidden folders), create it
   with **Add file → Create new file**, name `.github/workflows/build-apk.yml`, and paste its contents.
3. **Actions** tab → wait for the green tick (~4 min) → **Artifacts → HeliosSentinel-APK**.
4. Install `app-debug.apk` on the phone (allow "Install unknown apps").

If a build fails (red ✗), open the failed step and copy its error lines. With Android Studio,
just open the folder: the Gradle 8.7 wrapper is included.

Toolchain: AGP 8.5.2, Gradle 8.7, Kotlin 1.9.24, Compose compiler 1.5.14, Compose BOM 2024.02,
compileSdk/targetSdk 34, minSdk 26 (Android 8.0+). No API keys or Google Play Services.

## 3 · Set up the sun features

In **Settings**, enter your location (or tap *Use this phone's location*) and the compass
direction the panel faces when the azimuth servo is at 90° (180 = south). The app then knows
where the real sun is, so it can show the ideal servo angles and measure how accurately the
LDRs track it. That accuracy figure is a strong metric for the DS2001 report.

The rig's limits come from the firmware: azimuth 10–170°, elevation 5–85°, night park (40°, 20°),
rain stow at 5°.

## What has been verified

| Check | Result |
|---|---|
| Sun position vs NREL SPA (pvlib) at 7 locations, plus sunrise/sunset for Islamabad | within 0.005°, and 6 min respectively |
| App unit tests (`app/src/test`): SD-log parsing (real firmware format, `nan`, `-127`, `# boot`, no-clock logs, pasted Serial output), energy, mode timeline, stats, health checks, CSV export, rig angle limits, Bluetooth protocol (using lines produced by the real firmware add-on) | **26/26 pass** |
| Data layer (incl. the Bluetooth transport), repository and all 4 ViewModels compiled with the real Kotlin compiler against stand-in Android/Bluetooth/OkHttp/DataStore/NSD APIs | no errors, no warnings |
| Compose screens: automated scans for unresolved names and missing imports, plus manual API review | clean |
| Bench-board protocol (`Helios_App.ino` JSON → app): 26 checks on angles, LDRs, power, temperatures, rain flag, all 5 states, missing sensors | **26/26 pass** |
| Firmware add-on: compiled with `g++ -Wall -Wextra` against the v5 globals and stand-in ESP32 libraries; 18 WiFi + 20 Bluetooth checks; JSON validated | no warnings, 38/38 |
| Full Android build of v4/v5 | runs on GitHub Actions when you upload (v3 built green there) |
| Real phone ↔ real board over Bluetooth | needs the hardware: test on the bench |

## Project structure

```
app/src/main/java/com/heliossentinel/companion/
├── data/
│   ├── model/      Telemetry, SystemMode, FaultFlag, Rig limits, DeviceInfo, TrackerCommand
│   ├── remote/     TrackerTransport, TrackerApiService (WiFi), BleTransport (Bluetooth), TrackerDiscovery (mDNS)
│   ├── local/      HistoryStore (JSON Lines, merges live + board history + SD imports)
│   ├── prefs/      AppSettings, SettingsRepository (DataStore)
│   ├── location/   LocationHelper
│   └── repository/ TrackerRepository: polling, logging, alerts, commands, imports
├── domain/         pure Kotlin, unit-tested: SolarCalculator, SdLogParser, TrackingAnalytics,
│                   AnomalyDetector, CsvExporter, BleProtocol
├── notifications/  AlertNotifier
├── service/        MonitorService (optional background logging)
└── ui/             theme (dark observatory palette), components (sun path, enclosure,
                    gauges, charts, sky map, mode timeline), Overview / Control / Analytics / Settings
firmware/HeliosWiFi/HeliosWiFi.h   WiFi + Bluetooth add-on for HeliosSentinel_4Day.ino (v5)
.github/workflows/build-apk.yml    cloud build
```
