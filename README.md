<h1 align="center">Omni Remote</h1>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-APK-3DDC84?logo=android&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub-Actions-2088FF?logo=githubactions&logoColor=white">
  <img alt="Capacitor" src="https://img.shields.io/badge/Built%20with-Capacitor-119EFF?logo=capacitor&logoColor=white">
  <img alt="No local setup" src="https://img.shields.io/badge/Setup-none-ff8a1f">
</p>

<p align="center"><b>One universal remote app for everything in the room.</b><br>
Scan for nearby TVs, air conditioners, speakers and lights, pair them, save them and reconnect automatically.</p>

---

## What the app does

| Page | What you get |
|------|--------------|
| **Devices** | Scan over Wi-Fi / Bluetooth / IR, see signal strength, pair & save, auto-connect to a saved device |
| **Remote** | Per-device control: TV (power, volume, channel, D-pad, playback, apps, input), AC (temperature, mode, fan, swing, eco, sleep timer), speaker (transport, volume, EQ), light (brightness, colour, scenes) |
| **Air mouse** | Drag the touchpad to move a pointer, tap to click, tilt-to-steer motion mode using the phone's gyroscope |
| **Keyboard** | Type on your phone and send text, plus Enter / Esc / Tab / Backspace |

Light and dark theme follow the phone's system setting, layout is one-handed portrait with safe-area paddings, and saved devices live in local storage.

> [!NOTE]
> Devices and commands are **simulated** (demo mode) — the app is a working UI/UX prototype, not a real IR/Wi-Fi driver. On phones with an IR blaster the Samsung and LG TV pages can send **real NEC IR codes** if an IR plugin is present (`Capacitor.Plugins.IrBlaster`); otherwise they stay simulated. The `TRANSMIT_IR` permission is already declared.

## Get the APK

1. Open the **Actions** tab of this repository.
2. Pick **Build APK** on the left, press **Run workflow**, then the green **Run workflow** button. Every form field can stay empty — `.github/app.json` already holds the Omni Remote settings.
3. Wait a couple of minutes until the run turns green, open it, and download **Artifacts → apk**.
4. Unzip the download and install `omni-remote.apk` on your phone (allow installs from your browser/file manager the first time).

## Project layout

```
public/index.html              the whole Omni Remote app (HTML + CSS + JS, no build step)
.github/app.json              app name, package id, version, icon colours, permissions
.github/icon.png              app icon (1024 x 1024)
.github/workflows/build-apk.yml   builds and signs the APK with Web2APK
```

## Settings (`app.json`)

| Key | Value |
|-----|-------|
| `appName` | `Omni Remote` |
| `appId` | `com.omniremote.remote` |
| `versionName` / `versionCode` | `1.0.0` / `1` |
| `webDir` | `public` (bundled inside the APK, works offline) |
| `orientation` | `portrait` |
| `permissions` | `TRANSMIT_IR` |
| `backgroundColor` / `splashColor` | `#2f5bff` / `#eef0f5` |

The **Run workflow** form can override `appName`, `appId`, `url`, `versionName` and `versionCode` without editing files. Order: form field → `.github/app.json` → Web2APK defaults.

## Updating the app later

1. Run **Build APK** again.
2. Raise **versionCode** (e.g. `2`, `3` …) and bump `versionName`.
3. Keep the same `appId`, otherwise Android treats it as a different app.
4. To install an update over the previous APK, use a fixed signing key — add `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (and optionally `KEY_PASSWORD`) as repository secrets under **Settings → Secrets and variables → Actions**. Without them every build gets a temporary key.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| APK does not install over the old one | Same `appId`, bigger `versionCode`, same signing key |
| Blank screen in the app | The bundled `public/index.html` must exist; `webDir` must be `public` |
| `appId must look like com.company.app` | At least two dot-separated parts, letters/digits only, no `-` |
| No **Run workflow** button | Enable workflows in the **Actions** tab first |

## More help

Packaging is done by [Web2APK](https://github.com/bhawan-kavinda/Web2APK) — see its documentation for every option. Licensed under MIT.
