# AirPlay Receiver for Android TV

Standalone, always-on AirPlay receiver setup and prebuilt APK package for Android TV / Sony BRAVIA TVs (tested on Sony BRAVIA 4K GB / Android 9).

> **Upstream Credit**: Built on the open-source [`jqssun/android-airplay`](https://github.com/jqssun/android-airplay) (`io.github.jqssun.airplay`) AirPlay receiver.

## Features

- **Screen Mirroring & Video Casting** from iPhone, iPad, and Mac directly to your Android TV over local Wi-Fi.
- **Standalone & Always-On** — Runs independently of your media player app so your TV stays discoverable in Apple's AirPlay / Screen Mirroring menu.
- **Lightweight** — Runs cleanly on low-RAM Android TVs (Android 9+, `armeabi-v7a` / `arm64-v8a`).

## Download & Install on Android TV

1. Download **`AirPlay_Receiver_TV.apk`** from the **Releases** tab of this repository.
2. Enable **Developer Options → ADB Debugging** (or Network Debugging) on your Android TV.
3. Install via ADB from your PC (both PC and TV on the same Wi-Fi network):

```bash
adb connect <TV_IP>:5555
adb install -r AirPlay_Receiver_TV.apk
```

4. Launch **AirPlay** once on your TV (or start it via ADB) and grant network/overlay permissions if prompted:

```bash
adb -s <TV_IP>:5555 shell monkey -p io.github.jqssun.airplay -c android.intent.category.LAUNCHER 1
```

5. Open **Control Center → Screen Mirroring** on your iPhone/iPad/Mac and select your TV.

## Troubleshooting

- **TV doesn't appear in Screen Mirroring**: Make sure both your Apple device and Android TV are on the same local Wi-Fi subnet (not guest Wi-Fi / AP isolation) and open the AirPlay app once after a TV reboot.
- **No sound / black screen**: Check that the AirPlay receiver service isn't being battery-optimized by Android TV (`Settings → Apps → Special app access → Energy optimization`).
