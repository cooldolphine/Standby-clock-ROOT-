[README.md](https://github.com/user-attachments/files/35902149/README.md)[Up# StandBy Clock

An iPhone-StandBy-style **lock-screen clock for rooted Android**. Lock your phone, lay it down in landscape, and a full-screen clock with two swipeable widget stacks fades in over the lock screen. Unlock it, turn it upright, or double-tap and it goes away again.

> Built and used daily on a Realme GT 2 (Android 15, Realme UI 6.0, rooted). Other phones should work but are untested.
> This is an independent hobby project. It is not affiliated with Apple, and "StandBy" is Apple's name for their feature.

## Screenshots :-
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_39_32_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/26c1f678-1f3c-47bd-846c-1dce6a4ffc18" />
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_43_37_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/1e617492-81ad-4d98-ba53-932ba44bcb7b" />
<img width="2400" height="1080" alt="6088969269073876993" src="https://github.com/user-attachments/assets/52e1e4d3-3098-4165-b128-2bf2de6ae6ae" />
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_21_51_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/e0fd9f01-f4bf-4b64-8732-31cc4ab2acd8" />
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_05_31_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/d260b6c3-71d0-414c-9a48-5d9f637e0521" />
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_12_63_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/fd2de8f4-a7f2-4e37-89a1-91b0dd06b59e" />
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_30_25_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/0028249a-04c4-4392-b52a-95ae2d572b14" />
<img width="2400" height="1080" alt="Screenshot_2026_12_02_12_16_34_41_cd73159b2b6bd14edaacb7621b930c5b" src="https://github.com/user-attachments/assets/693f7138-6665-4364-9d68-a71df4342bc7" />

## Highlights

- **Appears when you double-tap the lock screen** to turn the screen off while the phone is locked and lying in landscape (optionally only while charging). Pressing the power button or the screen timeout does not bring it up. It fades and zooms in, and fades out before the screen turns off after your chosen time (default 60 s). A setting switches back to "whenever locked in landscape".
- **Two widget stacks**, left and right. Swipe up/down to change the widget, left/right inside Stocks, Now playing, Timer and Stopwatch.
- **9 clock faces** and **16 widgets** (lists below), each can be put in the left stack, the right stack, or switched off. You choose the order.
- **Phone notifications over the clock** as a big card (sender, message, app icon), with app filters, masking of sensitive text, quiet hours and an unread-icons row.
- **Smart extras:** contextual profiles (Bedside, Desk, Car), smart-stack rules, ready-made layouts, night mode with red tint, burn-in protection, backup and restore.
- **No ads, no analytics, no accounts.** Settings and caches stay on the phone.

## Requirements

| | |
|---|---|
| Android | 8.0 (API 26) or newer. Built against API 35. |
| Root | Needed for the one-tap permission setup and for turning the screen on/off by itself. Any root that provides `su` should work (Magisk, KernelSU, FolkPatch/APatch...). |
| Lock screen | A swipe, PIN, pattern or fingerprint lock. With "None" the phone is never "locked", so the clock never appears. |

## Install

1. Download `StandBy-vX.Y.apk` from the [latest release](../../releases/latest) and open it on your phone. Allow "Install unknown apps" if asked.
2. Open the app and tap **1  Grant permissions (root)**, then allow the root prompt. This grants location, calendar, notifications, battery-optimisation and notification access in one go.
3. Tap **2  Start StandBy**. (Do this again after a reboot or an update if the clock does not appear.)
4. Lock the phone and lay it in landscape. The clock appears about a second later. **Preview now** shows it without locking.

If a green tick does not appear next to *Notification access*, tap that line and switch the app on in Android's settings.

## Using the clock

| Gesture | What it does |
|---|---|
| Swipe up / down | Next / previous widget in that half of the screen |
| Swipe left / right | Stocks: next stock. Now playing: next / previous track. Timer: change minutes. Stopwatch: lap |
| Tap | Zooms that widget to the whole screen. Tap again to go back. While zoomed, a widget's own buttons still work with a tap (timer, stopwatch, music controls, reminder items, smart-home buttons) |
| Double-tap | Back to the phone's lock screen. Can be changed to open the widget's app (Calendar, Clock, Weather, Chrome for stocks...), which asks you to unlock first |
| Triple-tap | Turns the screen off (not the lock screen) |
| Hold | Shows the lock screen (on Timer / Stopwatch it resets) |
| Two fingers up / down | Brightness |
| Wave over the proximity sensor | Dismiss a notification card or snooze a ringing timer |
| Unlock, or turn the phone upright | The clock fades out |

## Clock faces

Round (world-clock style), Square, Minimal, Digital, Stacked, Flip, **Solar** (a sun that is dim and orange at sunrise, turns bright yellow and grows rays towards midday, and fades back to orange at sunset; at dusk it melts into tonight's real moon phase, orange when low and white at midnight, then back into the sun at dawn), Float, Day & year rings.

## Widgets

Date, Calendar (month), Calendar events, Weather (with air quality), Stocks, Now playing, Reminders, Countdown, Quote of the day (found automatically every day), Smart home buttons (GET/POST webhooks, e.g. Home Assistant or IFTTT), Battery & charging, Next alarm, World clock, Cricket scores, Stopwatch, Timer.

### Stocks: just type the name

In **Settings > Widget Configuration > Stocks to show** type names or symbols, separated by commas (up to 6): `nifty, bank nifty, reliance, tcs, bitcoin`. Index, crypto, gold and currency names are built in; other names are looked up once and remembered, preferring NSE, then BSE, then other exchanges. Exact symbols such as `AAPL`, `RELIANCE.BO` or `^NSEI` are used as typed. A line under the box shows what each name resolved to.

## Notifications on the clock

A full-screen card shows the app, sender and message. In settings you can hide or allow specific apps, mask OTP / banking / messaging text, set quiet hours and turn the unread-icons row on or off. Call notifications are deliberately ignored.

## Profiles, smart stack and presets

- **Profiles:** Car (a chosen Bluetooth device is connected), Bedside (a time window), Desk (a chosen Wi-Fi network). If several match: Car, then Bedside, then Desk.
- **Smart stack:** optional rules that flip a stack to a widget (for example to Calendar events shortly before a meeting, or to the timer when it is about to ring). Rules never flip a stack within 30 seconds of you touching it.
- **Presets:** Minimalist, Trader Desk, Bedside Nightstand, Productivity.
- **Night mode** (light sensor or schedule): red tint, picture dimming and lower backlight. **Burn-in protection** drifts the picture a few dp very slowly.
- **Backup & Restore** exports your settings to a file.

## Permissions, and why

| Permission | Used for |
|---|---|
| Internet, network state | Weather, air quality, stocks, cricket (see *Network* below) |
| Location (coarse) | Weather and sun position for your area. A city can be typed instead |
| Location (fine) + Wi-Fi state | Only to read the Wi-Fi name for the Desk profile |
| Calendar | Calendar and Calendar events widgets |
| Notifications | The service notification and timer alerts |
| Notification access (set in Android settings) | Showing notifications on the clock, unread icons, music controls |
| Foreground service, wake lock | Watching charger / orientation / lock state, and waking the screen |
| Exact alarms, vibrate | Timer |
| Display over other apps | Lets the clock open from the background |
| Bluetooth connect | Car profile |
| Query all packages | App names and icons for notifications and "open the app" |

## Root commands

The app runs root commands only from a fixed allowlist, and refuses anything else (`Root.kt`):
`pm grant/revoke`, `appops set`, `cmd notification allow_listener`, `dumpsys deviceidle whitelist +<package>`, `am start` / `am start-foreground-service` for its own components, a read-only `getevent -lq` stream (see below), `settings put system screen_brightness[_mode] <0-255>`, and the two key events `KEYCODE_WAKEUP` / `KEYCODE_SLEEP`.

### Touch and power-key watcher

To tell a **double-tap on the lock screen** from the **power button** and from the **screen timeout**, the app keeps a root `getevent -lq` stream open while the clock trigger is set to "After a double-tap screen-off". It uses it for exactly two time stamps: when the screen was last touched and when the power key was last pressed. Touch coordinates and all other keys are never read, stored or sent anywhere. Settings > *Clock appears* shows what the last screen-off was detected as, and whether the watcher is running. Choose "Whenever locked in landscape" to switch the watcher off.

## Network

| Host | Used for |
|---|---|
| `api.open-meteo.com`, `air-quality-api.open-meteo.com`, `geocoding-api.open-meteo.com` | Weather, air quality, city lookup |
| `query1/query2.finance.yahoo.com` | Stock charts and name search (an unofficial, unauthenticated Yahoo endpoint: it can change or rate-limit without notice) |
| `hs-consumer-api.espncricinfo.com` | Live cricket scores |
| `zenquotes.io`, `dummyjson.com` | The automatic quote of the day (fetched once a day and saved) |
| Your own URLs | Smart home buttons (plain `http` is allowed so LAN devices work) |

Nothing is sent anywhere else. Crash notes stay on the phone.

## Build from source

Requirements: Android Studio (Koala or newer) or Gradle 8.9, JDK 17, Android SDK platform 35.

```bash
# Android Studio: File > Open the project folder, wait for the sync, then Build > Build APK(s)
# or from a terminal with Gradle installed:
gradle assembleDebug
# result: app/build/outputs/apk/debug/app-debug.apk
```

A GitHub Actions workflow (`.github/workflows/build.yml`) builds the debug APK on every push, which is a quick way to check that the code still compiles. For a release APK use **Build > Generate Signed App Bundle / APK** with your own keystore, and keep that keystore private.

## Troubleshooting

- **The clock never appears:** check that the service is started, the phone has a screen lock, and that the app is not battery-restricted. Realme / Oppo / Xiaomi phones also have an "auto-launch" or "background activity" switch for the app.
- **No notifications or music on the card:** switch Notification access on (see Install, step 4).
- **A stock shows "Not found":** type the exact Yahoo symbol, for example `RELIANCE.NS`.
- **Weather is empty:** allow Location, or type a city under *Weather city*.
- **Screen does not turn off by itself:** root was not granted. Tap *Grant permissions (root)* again.

## License

MIT License. See [LICENSE](LICENSE). (Change this line if you pick a different license.)
loading README.md…]()




