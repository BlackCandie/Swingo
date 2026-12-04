# Swingo

Pick a sound, swing your phone, and the sound plays. Whips, sword swooshes, laser shots, or any sound you add yourself.

**Version 1.6** · Android 6.0 or newer · about 50 KB · works fully offline

## Download

Get the latest version from the [Releases page](https://github.com/BlackCandie/Swingo/releases/latest). Pick `Swingo-vX.X.apk`, or `Swingo-vX.X.zip` if your browser refuses the APK. Install steps are below.

## Features

- Plays a sound when you swing or shake your phone (accelerometer and gyro)
- Built-in sounds, plus your own sounds saved inside the app, with custom names, emoji or photo icons
- Pitch, speed and echo controls, with optional random pitch/speed on every swing
- Presets: save your sound settings and switch between them from a slide-up tray
- Sounds tray, scores (current and best), flashlight flash, and play with the screen off
- Themes (including AMOLED black and Material You), 8 app icon colors, 8 languages

## How to install

1. Download `Swingo-vX.X.apk` from the release page. If your browser refuses to download it or shows a scary file-type warning, download `Swingo-vX.X.zip` instead and extract it. It contains the same APK.
2. Open `Swingo-vX.X.apk` from your Files or Downloads app.
3. If Android says it can't install apps from this source, tap **Settings** and switch on **Allow from this source** (for the app you downloaded with, such as Chrome or Files). Then go back and press Install.
4. If **Play Protect** shows "This app is unsafe" or "Blocked", tap **More details** (it's a small link, and that's where the install button hides), then **Install anyway**.
5. Open Swingo, choose a sound, press **Start motion**, and swing.

Updating: install the newer APK over the old one. Your sounds and presets are kept.

## Why does Android warn me?

Swingo is a hobby project that isn't published on Google Play. The warning means "I don't recognize this app", not "I found a virus". Specifically:

- **It isn't on Google Play,** so Play Protect has no record of it or its developer.
- **It's signed with a personal key,** not one tied to a registered Google developer account. I chose not to create one.
- **It targets an older Android version,** so newer phones may also show a "built for an older version of Android" notice. That one is harmless.

## What the app can access

- **No internet permission.** It cannot send anything anywhere. Everything stays on your phone.
- **Flashlight:** only for the optional flash option.
- **Keep awake and foreground service:** only for the optional "play with the screen off" mode, which shows a notification while running.
- **Your files:** the app can only read the sounds and images you pick yourself through Android's file picker.
- Motion sensors need no permission on Android.

The source code will be published in this repository soon.

## Heads-up about the future

Google has announced "developer verification", which asks developers to register apps. It started in some countries on 30 September 2026 and is planned to expand worldwide from 2027. Unregistered apps can still be installed with adb or through Google's "advanced flow" in the system settings. If your phone ever blocks the install outright, look for that.

## Check your download

Each release page lists the SHA-256 checksum of its APK. Compare it with the output of `sha256sum Swingo-vX.X.apk` (or any hash tool) to confirm the file wasn't changed.
