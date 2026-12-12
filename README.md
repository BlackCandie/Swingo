# Swingo

Pick a sound, swing your phone, and the sound plays. Whips, sword swooshes, laser shots, or any sound you add yourself.

Android 6.0 or newer · about 924 KB · works fully offline

## Download

Get the latest version from the [Releases page](https://github.com/BlackCandie/Swingo/releases/latest). Pick `Swingo-vX.X.apk`, or `Swingo-vX.X.zip` if your browser refuses the APK. Install steps are below.

## Features

**Sounds**
- Plays a sound when you swing or shake your phone (accelerometer and gyro), or when you tap the big circle
- Built-in sounds (whip, gunshot, sword, laser) and your own sounds, saved inside the app
- Import many sounds at once from a `.zip` file
- Custom names, and emoji or photo icons, for sounds and presets
- Trim sounds on a zoomable waveform. Keep the original and remember the trim, or save the cut version as a file in `Downloads/Swingo Sounds`

**Sound shaping**
- Pitch, speed and echo, with optional random pitch and speed on every swing
- Sensitivity and cooldown, plus a choice of what happens when you swing again while a sound is playing (wait, restart or overlap)
- Presets: save your settings and switch between them from a slide-up tray
- A Sounds tray for quick switching

**Extras**
- Score and best score on the home screen
- Stop button (stops everything immediately) and Mute button (silences only the app, so scores still count)
- Flashlight flash on every sound
- Play with the screen off (shows a notification while it runs)

**Customization**
- Themes: System, Light, Dark, AMOLED black and Material You
- 15 accent colors, including an animated rainbow
- 16 app icon colors, each with 16 inner colors
- 13 languages: English, Hungarian, Spanish, German, French, Portuguese, Italian, Russian, Turkish, Korean, Chinese, Japanese and Hindi

## How to install

1. Download `Swingo-vX.X.apk` from the release page. If your browser refuses to download it or shows a scary file-type warning, download `Swingo-vX.X.zip` instead and extract it. It contains the same APK.
2. Open `Swingo-vX.X.apk` from your Files or Downloads app.
3. If Android says it can't install apps from this source, tap **Settings** and switch on **Allow from this source** (for the app you downloaded with, such as Chrome or Files). Then go back and press Install.
4. If **Play Protect** shows "This app is unsafe" or "Blocked", tap **More details** (it's a small link, and that's where the install button hides), then **Install anyway**.
5. Open Swingo, choose a sound, press **Start motion**, and swing.

Updating: install the newer APK over the old one. Your sounds and presets are kept.

## Quick guide

- **Home screen:** the big circle shows your current sound. Tap it to play, or press **Start motion** and swing your phone. **Stop** ends all sounds, **Mute** silences the app.
- **Preset menu:** add and trim sounds, shape them (pitch, speed, echo), save presets, and set the motion options.
- **Trays:** the **Presets** and **Sounds** buttons at the bottom slide up a row to switch quickly. The phone's back button closes a tray, and goes back to the home screen from other pages.
- **Settings:** language, theme, accent color, app icon colors and a link to this repository.

## Tips and troubleshooting

- **No sound:** check your phone volume and that the app isn't muted (the speaker button turns colored when muted).
- **Swings don't trigger:** raise **Sensitivity** or lower **Cooldown** in the Preset menu.
- **Screen-off mode stops after a while:** some phones (Samsung, Xiaomi, OnePlus and others) stop background apps. Set Swingo's battery usage to **Unrestricted** in the phone's app settings.
- **Long sounds:** in motion mode, sounds are limited to the first 10 seconds. Trim long sounds first.
- **Zip import:** encrypted zips and very large (ZIP64) archives aren't supported. Up to 100 files per zip, each under 40 MB.

## Why does Android warn me?

Swingo is a hobby project that isn't published on Google Play. The warning means "I don't recognize this app", not "I found a virus". Specifically:

- **It isn't on Google Play,** so Play Protect has no record of it or its developer.
- **It's signed with a personal key,** not one tied to a registered Google developer account. I chose not to create one.
- **It targets an older Android version,** so newer phones may also show a "built for an older version of Android" notice. That one is harmless.

## What the app can access

- **No internet permission.** It cannot send anything anywhere. Everything stays on your phone.
- **Flashlight:** only for the optional flash option.
- **Keep awake and foreground service:** only for the optional "play with the screen off" mode, which shows a notification while running. Newer Android versions may ask whether Swingo may show notifications.
- **Storage:** only on Android 9 and older, and only when you use "Save cut as file", to write into Downloads/Swingo Sounds. Newer Android versions need no storage permission for this.
- **Your files:** the app can only read the sounds and images you pick yourself through Android's file picker.
- Motion sensors need no permission on Android.

## Good to know

- The notification icon is the app's built-in (orange) icon. Android doesn't let an app change it, so it doesn't follow the launcher icon color you choose.
- Material You here means a tinted theme that follows your phone's light or dark mode. It doesn't take colors from your wallpaper.
- Right-to-left languages such as Arabic aren't supported yet.

The source code will be published in this repository soon.

## Heads-up about the future

Google has announced "developer verification", which asks developers to register apps. It started in some countries on 30 September 2026 and is planned to expand worldwide from 2027. Unregistered apps can still be installed with adb or through Google's "advanced flow" in the system settings. If your phone ever blocks the install outright, look for that.

## Check your download

Each release page lists the SHA-256 checksum of its APK. Compare it with the output of `sha256sum Swingo-vX.X.apk` (or any hash tool) to confirm the file wasn't changed.
