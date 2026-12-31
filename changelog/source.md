# ZeroOne OS source changelog

What changed in ZeroOne OS on every phone. What only concerns one phone is in its own file,
`<device>.md`, next to this one. The two were one file until 22 December 2026.

## 2026-12-31

*Changes since the 28 December release. This build takes the place of the one from 30 December; what is new since that one is marked with* **(new)**.

### Highlights
- **ZeroOne Hub is easier to find your way in**: one list of 14 subjects, and every setting in one place.
- **Dynamic Island** redrawn, with two looks and more things it can show.
- **Adaptive tone**: the screen gets warmer in the dark.
- **Screen on and off animations** now run smoothly.
- **16 ZeroOne wallpapers** (new), with the blue logo as the default.
- **Fixes** for most of what was reported on the last build.

### Important Fixes
- **Keyboard**: if it does not come up after a clean flash, the phone now brings it back by itself, without a restart.
- **Touch**: the lower part of the screen could stop reacting after a quick fingerprint unlock, when a fingerprint animation was chosen.
- **Control Center** no longer freezes over a call or another app on the lock screen.
- **Colors from the wallpaper** are applied right after a clean flash. Before, the phone stayed blue until a restart.
- **Music** in the WhatsApp music picker and other AAC files played as silence or noise.
- **Dual Apps**: WeChat and other cloned apps that log in through a web page work again.
- **Fingerprint setup** shows its preview again.
- **Calls** (new): Dynamic Island and a second small pill showed the same call. Now there is one.
- **Pop-up notifications** (new): the blur no longer appears at full size before the card has opened.
- **First tap after going back** is no longer lost.
- **Flashlight**: the lowest level in Dynamic Island no longer crashes System UI.

### ZeroOne Hub
- **One list of subjects** in place of the old tabs. Prefer a bar at the bottom? Choose it in **Theme and icons → Settings and ZeroOne apps → First page of ZeroOne Hub**.
- Pages and switches are named after what they do. The search still knows the old names, and opens a page at the right setting.
- An app's **App info** now links to its ZeroOne rules.
- **Profile backup** also keeps the new settings.

### Dynamic Island
- **Two looks**: Tonal, in the colors of your theme, and Ink, all black.
- **Shows more**: calls, directions, codes, timers, recordings, charging, low battery, Bluetooth, hotspot and copied text. Choose which ones in the Hub.
- **Two things at once**: the second one waits as a small bubble. Tap it to swap.
- Press and hold for the buttons, without opening the card.
- The pill and its cards take up less space.
- **When you tap it** (new): open the full card, a compact one, or the full card below the status bar.
- **Music** (new): long tracks show their hours, and live streams no longer have a seek bar.

### Display
- **Adaptive tone** goes by the light around you and the time of day. You choose how warm it gets. Off by default, with a tile.
- **Screen on and off animations**: sharper, with even movement, and no flicker when you wake the phone right away.
- **Brightness curve**: the one you set in the Hub is no longer replaced by a learned one.

### Hotspot & Volume
- **Hotspot page** in Settings shows the connected devices, the data they used, and a data limit after which the hotspot turns off.
- **Custom limits** for data and time, and only what the hotspot used is counted.
- Only the bands that your country allows are offered.
- **Volume panel**: can show the volume as a percentage. Off by default.
- **Playing sound from several apps at once** works without a restart.

### Lock Screen & Status Bar
- Date and weather are shown only once.
- The status bar no longer moves when you unlock.
- New **VoLTE, VoNR and Wi-Fi Calling icons**, in two designs.
- **Wallpaper & style** and the launcher now show the same recent wallpapers.
- **Lock Studio** (new): the long press on the lock screen that opens it can be switched off.
- **Boot animation** (new): follows your light or dark theme.

### 0ne Sound (new)
- **ZeroDolby is now called 0ne Sound**, with a new icon. Your sound settings stay as they are.

### Updater
- Release notes for every phone and for your phone are on two pages.
- Downloads and guides open on [zerooneos.org](https://zerooneos.org).
- A download that was interrupted continues more reliably.
- Fixed a crash when an update page opened behind the lock screen.

### Platform
- Synced with **LineageOS 24.2**.

## 2026-12-28

*Changes since the 22 December release.*

### Highlights
- **Android 17 QPR2** with the December 2026 security patch.
- **One new design** for Settings, ZeroOne Hub, ZeroEngine, ZeroLog, ZeroDolby, Updater and the launcher settings.
- **Lock Studio** now fills the whole screen, also while you choose a style.
- **Eleven charging animations**, with a calm version on the lock screen while the phone charges.
- **Lock screen info**: battery, volume, speeds and temperature under the clock.
- **Four new Quick Settings styles**, and four more redrawn.

### Before You Update
- **Going back**: returning to an older build after this one needs a data wipe, because of the newer security patch level.

### Important Fixes
- **Microphone in VoIP calls**: fixed the microphone going silent when the screen turned off during a call.
- **Late notifications on Wi-Fi**: some routers drop quiet connections after about 90 seconds, so messages came minutes late. The phone now notices such networks and keeps the connection alive, only there.
- **Smart Pixels** no longer blocks touches in apps.
- **Scrambled PIN layout**: the switch in the Hub now works.
- **Flashlight** works right after a restart, without opening the camera first.

### Settings & ZeroOne Apps
- **New design** across all of them, with two looks to choose from in the Hub.
- **Settings home** starts with how the phone is doing and what needs attention: an update, a low battery or full storage. Show it as a list or as tiles.
- **About phone**: tap to copy. Phone number, SIM and IMEI stay covered until you tap them.
- **Battery**: time left, the last 24 hours and the charging mode on one page.
- **Launcher settings**: search, and a drawing of what each change does.
- **ZeroDolby** shows what shapes the sound right now, and every change can be undone.
- Bright color fields are now dark in the dark theme, and status bar icons stay readable on every page.

### Lock Screen
- **Lock Studio**: swipe through every style at full size on your own wallpaper. The editor shows one control at a time, so the lock screen stays visible.
- **Lock screen info**: three looks, and you choose what it shows. Off by default.
- **Charging animations** play for wired and wireless chargers. "None" now really means none.
- Styles with their own backdrop, such as Color-Pop, now follow the current wallpaper.
- Lock Studio no longer opens by itself after a touch in your pocket.
- The chosen clock no longer falls back to the default one after a System UI restart.

### Notifications With the Screen Off
- Notifications that arrive together are shown below each other, and stay long enough to be read.
- More messages from the same chat no longer light up the screen again and again.
- New option **Important notifications only**: just people, calls, alarms and reminders turn the screen on.

### Quick Settings & Status Bar
- **New styles**: Blocks, One UI, Nothing Stack and HyperOS Stack. The OriginOS, HyperOS, One UI and Nothing styles were redrawn, with icons of their own.
- **Sliders**: choose their size, and show or hide brightness and volume.
- **Network speed**: eight looks, download and upload apart, on the left or right side. It no longer measures while the screen is off.
- **Battery icon size** can be set, and the **battery ring** now fits the camera. Its size and position can be adjusted.
- New **adaptive brightness** tile.
- The status bar shows an icon while **Wi-Fi Calling** is in use.
- Less empty space between status bar icons.

### Dynamic Island
- Text stays readable on a see-through card, whatever is behind it.
- The width slider now works over its whole range.

### ZeroEngine
- **Session report**: corrected temperatures, the frame rate curve, and the count of throttles and drops.
- The crosshair is now shown at full strength.

### Apps & Launcher
- **App rules → Auto start**: a list of all your apps with one switch each.
- **Folder styles** now work at every folder size.
- Fixed icons of the last page staying visible with the Depth and Stack page effects.
- Status bar icons now fit a see-through app drawer.
- The navigation bar moves a little over time to prevent burn-in.
- **ZeroLog**: sharing a log to Telegram and other apps works, and a saved time window is now complete.
- **Contacts**: the edit button is no longer hidden under the status bar.
- **Dual Apps** is now the one place to clone apps. Clones made in Settings stay until you delete them.

### Performance & Battery
- **Settings and our everyday apps** open faster after an update.
- **Wireless debugging** no longer keeps waking the phone while the screen is off.

### Platform
- Synced with **LineageOS 24.2**.
