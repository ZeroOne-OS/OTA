## 2026-12-28

*Changes since the 22 December OTA release.*

### Highlights
- **Android 17 QPR2** with the December 2026 security patch.
- **One new design** for Settings, ZeroOne Hub, ZeroEngine, ZeroLog, ZeroDolby, Updater and the launcher settings.
- **Lock Studio** now fills the whole screen, also while you choose a style.
- **Wi-Fi Calling works** on `onyx`.
- **Eleven charging animations**, with a calm version on the lock screen while the phone charges.
- **Lock screen info**: battery, volume, speeds and temperature under the clock.
- **Four new Quick Settings styles**, and four more redrawn.
- **Frame generation** and a **root switch**, both off by default.

### Before You Update
- **Going back**: returning to an older build after this one needs a data wipe, because of the newer security patch level.
- **Phones without encryption (DFE)**: install this build once from ZeroOne Recovery (**Install → ADB Sideload**), without formatting. Later updates are meant to work from the Updater again.
- **DFE from another zip**: run **Wipe / DFE → Migrate legacy DFE (keep data)** in our recovery first. Without it, the update can turn encryption on over your data.

### Important Fixes
- **Wi-Fi Calling (`onyx`)**: the phone dropped every packet the modem sent over Wi-Fi, so it could never connect. Your operator still has to support it. The status bar now shows its icon as well.
- **Volume in WhatsApp and other VoIP calls (`onyx`)**: the volume keys now change the earpiece volume.
- **Microphone in VoIP calls**: fixed the microphone going silent when the screen turned off during a call.
- **Black screen on incoming calls (`onyx`)**: a wrong reading of the proximity sensor can no longer hide the call.
- **Late notifications on Wi-Fi**: some routers drop quiet connections after about 90 seconds, so messages came minutes late. The phone now notices such networks and keeps the connection alive, only there.
- **Smart Pixels** no longer blocks touches in apps.
- **Scrambled PIN layout**: the switch in the Hub now works.
- **Flashlight** works right after a restart, without opening the camera first.
- **Fast charging (`onyx`)**: a charger that loses contact for a moment is checked again, instead of staying slow until you replug it.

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
- Less empty space between status bar icons.

### Dynamic Island
- Text stays readable on a see-through card, whatever is behind it.
- The width slider now works over its whole range.

### Games & ZeroEngine
- **Frame generation** (experimental): makes a 30 fps game look like 60, or 60 like 120. For OpenGL games, turned on per game. Controls react about one frame later, and it is not offered for games against other players.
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

### Root
- **ZeroOne Hub → System → Root** turns KernelSU-Next on or off without a PC. It asks for your fingerprint or screen lock, and takes a restart.
- Read the notes on that page first: banking apps may stop working.

### Audio & Bluetooth (POCO F7 / `onyx`)
- **LHDC 5.0**: fixed earbuds playing no sound. The Dolby effect does not run while LHDC is playing.
- **aptX Adaptive and Lossless**: addressed crackling.
- The developer option that turns off Bluetooth hardware offload now survives a restart.

### Performance & Battery
- **Smoother scrolling (`onyx`)**: the processor now also helps apps that draw their frames late, not only games.
- **Settings and our everyday apps** open faster after an update.
- **Wireless debugging** no longer keeps waking the phone while the screen is off.
- Turned off a Xiaomi drop sensor that ran all the time (`onyx`).

### Kernel & Platform
- **Kernel 6.12.123** with Qualcomm KERNEL.PLATFORM.5.0.r1-21700 and Google's latest `android16-6.12` fixes.
- Synced with **LineageOS 24.2**.

### Known Issues
- **CN units (SIA91xx amps)**: the earpiece may still crackle now and then in WhatsApp and other VoIP calls. Please report if it still happens on this build.
- **aptX Lossless**: please report if you still hear crackling, with the name of your earbuds.

## 2026-12-22

*Changes since the 19 December OTA release.*

### Highlights
- **Lock Studio** redesigned as a full-screen lock screen editor, with cleaner depth cutouts.
- **QS Studio**: build your own Quick Settings panel with a live preview.
- **Over 40 new tools in ZeroOne Hub** for power, privacy, network, display, sound and gestures.
- **Ad blocking for the whole phone**, without a VPN.
- **Phone, Messages, Contacts and Gallery** redesigned.
- **ZeroLog**, a new app to record logs without a PC.
- **Smoother floating windows** that stay live while you resize them.
- Important fixes for **video codec crashes** and for **calls that could not be answered after a restart**.

### Important Fixes
- **Video codec crashes (`onyx`)**: fixed a memory error that crashed the hardware video codec again and again, cutting off video playback, recording and video calls.
- **Calls before the first unlock**: fixed the Phone app crashing on an incoming call after a restart, before the phone was unlocked. The call could not be answered.
- **Incoming calls with Dynamic Island on**: fixed calls that did not show on screen.
- **GPU recovery (`onyx`)**: added two Qualcomm fixes that help the phone recover from a GPU error instead of freezing.
- **Contacts backup**: a backup now holds everything about a contact. Older ones only had names, numbers and mail addresses, so **please make a new backup**.
- **Auto brightness**: the light sensor is no longer restarted every 3 seconds in steady light.
- **Black text in dark theme**: fixed unreadable titles and icons in ZeroOne Hub, Settings, ZeroEngine, ZeroDolby, AppLocker, Bypass Charging, Contacts, Gallery and floating windows.

### Lock Screen & Lock Studio
- **New Lock Studio**: starts with a gallery of lock screens on your own wallpaper. **Customize** opens a full-screen editor: tap the clock to change its font, weight, color and finish, drag or pinch it into place, swipe to change the photo style. Cancel brings everything back.
- **Better depth cutouts**: sharper edges, fewer holes and stray pieces, and **Refine cutout** tools to fix the rest by hand. The clock now stays readable when the subject covers too much of it.
- **10 new clock presets**.
- **Long-press the lock screen** to open Lock Studio. The phone has to be unlocked first.
- The **large clock** now stays large when notifications are only shown as icons.
- Fixed the depth wallpaper staying on screen for a moment after unlocking.
- The charging line shows the **real current and voltage**, and "Use device controls without unlocking" now works with the customizable lock screen.
- A tap on a pulsing notification now wakes the screen reliably.

### Quick Settings & Status Bar
- **QS Studio**: tile shape, size, spacing, rim, corners, transparency and colors, ready-made recipes, undo, and a comparison with the original style.
- **QS info widget** with three modes: power and heat, agenda and alarm, or network and storage.
- **8 new battery icons**: iOS capsule, HyperOS, One UI, Upright, Segments, Gauge, Prism and Squircle. The level inside them is larger and easier to read.
- **Battery bar**: now part of the status bar, 0.5 to 5 mm thick, and it no longer stays on top of full-screen games.
- Fixed tile layouts with an odd number of columns, duplicated cards, and the media player in the Nothing OS style.

### Dynamic Island
- Hidden while you play a game; calls and alarms still show.
- Shows the **group name** for WhatsApp and other chat apps.
- Fixed the blur that stayed behind after a notification closed, notifications that showed twice, the cut-off call timer and dark corners around the cards.
- Regular heads-up notifications work again when the island is off.

### Ad Blocking
- Blocks ads and trackers in all apps, right on the phone: no VPN and no other company's server. Off by default, in **ZeroOne Hub → Privacy → Ad blocking**.
- **Three levels** with HaGeZi's lists, updated once a day on Wi-Fi. You can add your own lists and rules.
- **Pause** it, leave single apps out, or check whether blocking is why an app does not work.
- A record of what was blocked is kept for one day and can be switched off. There is also a Quick Settings tile.

### ZeroOne Hub: New Tools
- **App rules**: every per-app setting on one page. Refresh rate, orientation, reading mode, app and text size, firewall (without a VPN), VPN bypass, autostart, freezing, motion sensors (stops shake-to-open ads), clipboard, private keyboard, empty data and hiding in Recents.
- **Battery**: Charging History, Idle Drain & Deep Sleep, Sleep Mode, performance profiles (Eco, Balanced, Turbo), ZeroFreeze, wakelock blocker and charge level alerts.
- **Privacy & security**: Privacy Radar, Notification Vault, clipboard history with automatic clearing, USB data block and power-off protection while the phone is locked.
- **Network**: Smart 5G, Hotspot Guard, a different Private DNS for Wi-Fi and mobile data, and automatic Wi-Fi, Bluetooth and NFC off.
- **Display**: brightness curve editor, color calibration, always-on display hours, extra dim at night, Smart Pixels, and a battery line or camera ring.
- **Sound & calls**: play two apps at once, more volume steps, vibration strength per type, mono sound, volume limit and auto-answer for headphones, blocked number prefixes, turn face down to silence.
- **Gestures**: back tap, edge swipes, chop twice for the flashlight, face down for Do Not Disturb, and volume and power button actions.
- **Device care**: clear app caches, find files over 50 MB, and a weekly restart.
- **Profile backup**: export, share and import your Hub setup. Keyboxes and passwords are never included.
- **Notification filter**, **Quick Note** and new Quick Settings tiles.

### ZeroEngine
- **Expert mode**: fixed frequency limits that looked unchanged, GPU values shown as "0 MHz" and the GPU minimum being reset by scrolling. Each card now shows the live clock. Tap **Keep** within 15 seconds to confirm a new limit.
- Your Expert mode maximums now also hold in Balanced and Battery games.
- Fixed CPU and GPU limits that stayed on after a game and lowered performance until the next restart.
- **New for games**: benchmark scorecard you can share, crosshair overlay, visual filters, footstep EQ, live ping, and a black AFK screen.
- Kernel tuning now runs in its own service, so limits are lifted even if the app stops during a game.

### Floating Windows & Recents
- **Live resize**: the app keeps running instead of freezing into a stretched picture, and the corner follows your finger.
- Dragging a window no longer lags behind, and touches reach the app more evenly.
- Videos and games that ask for landscape now turn the window correctly.
- Fixed the sidebar crashing whenever WebView was updated.
- **Clear all** is now also there when Recents is opened from a landscape app.
- New **Recents card corner styles**, launcher dock corner radius, icon label backdrop and a real-time blur switch.

### Phone
- **Slide to answer**, so a pocket can't pick up. The two buttons can be brought back in the settings.
- **Fewer buttons in a call**: mute, speaker and keypad stay in place, the rest is behind **More**.
- **After a call**: send a message, take a note, set a reminder or call again. Can be turned off.
- **Dialpad**: suggests people by name or number while you type, and closes with a swipe down. Hold a key for speed dial.
- **Swipe a call** to delete it, with undo, or to write a message. Hold it to select several.
- New look for call details, favorites and conference calls.

### Messages
- **Chats, Codes and Vault** in a bottom bar, and a button to copy a code right from the list.
- **Search** looks through all messages, and can be narrowed to links, pictures or places.
- **Spam** has its own list, with the reason for each chat. Contacts and people you answered are never marked as spam.
- Move a scheduled message to another time, retry a failed one or send it with the other SIM, and attach recent pictures or a place.
- **Vault**: hidden chats no longer show up in the archive, the widget and the share list, and stay out of screenshots.

### Contacts
- **Contacts, Groups and Tidy up** in a bottom bar. Swipe right to call, left to write a message.
- **Tidy up** shows people saved twice side by side, and can make a backup every month.
- Write to a whole group, show any contact as a QR code, and undo a deletion.
- The country code now follows your SIM. It was always +62.

### Gallery
- **Photos, Albums and Clean up** in a bottom bar. Pinch to change the columns, hold and slide to select many.
- **Clean up** shows what takes space and lets you choose what to delete, instead of moving everything to the trash at once.
- **Videos** have a timeline, and play at double speed while you hold them.
- **Sharing** asks about the place and camera data. If they can't be removed, the picture is no longer sent.

### Other Apps
- **ZeroLog** (new): live system and kernel logs, automatic capture, a rolling buffer for problems that just happened, and a privacy scrubber before you share. It can also **keep the log through a freeze or sudden restart** (System → Auto, off by default).
- **Phone, Messages, Contacts and Gallery** are now available in 20 languages.
- **ReVanced guard**: blocks store updates of YouTube and YouTube Music while ReVanced is on, so they no longer switch it off. Can be turned off in the Hub.
- **Dual Apps**: clones get the permissions the original app already has.
- Music no longer starts by itself after you leave TikTok, Reels or Shorts for another media app.
- Long-press shortcuts in the launcher always fit the screen.

### Recovery & Updater
- **ZeroOne Recovery** explains why an install failed and what to do, and shows real progress.
- **Updater** checks a local zip when you pick it, so a damaged or wrong file is rejected before the install starts.
- New shortcut: **About phone → System updates**.

### Audio, Haptics & Touch (POCO F7 / `onyx`)
- **CN units with SIA91xx amps**: the factory speaker calibration is now used, and the speaker is protected against crackling at high volume when the battery voltage drops.
- **VoIP calls on the earpiece** now use the same audio setup as stock and play at full level again.
- **Analog USB-C earphones and adapters** are detected again.
- **LHDC 5.0**: addressed earbuds playing no sound.
- Stronger keyboard vibration, a click when you tap a notification, and **High touch sensitivity** now really turns on glove mode.

### Kernel & Platform
- **Kernel 6.12.122** with Qualcomm KERNEL.PLATFORM.5.0.r1-21600 and security fixes for the GPU and secure drivers.
- Several device services were rewritten in **Rust** for better memory safety.
- **Play Integrity**: the daily fingerprint refresh and RKP renewal run again.
- Synced with **LineageOS 24.0** (20 December).

### Known Issues
- **CN units (SIA91xx amps)**: the earpiece may still crackle now and then in WhatsApp and other VoIP calls. Please report if it still happens on this build.
- **Wi-Fi Calling** may not connect on `onyx`. Under investigation.

## 2026-12-19

*Changes since the 18 December OTA release.*

### Offline Charging (`onyx` & Qualcomm DRM `libminui`)
- **Fixed Offline Charging Stuck on POCO Logo (`onyx`)**: Enabled Qualcomm atomic DRM `libminui` (`target_recovery_uses_qti_drm`) with `RGBX_8888` pixel format and charger suspend (`ro.charger.enable_suspend`), added `charger_vendor` SELinux permissions for Xiaomi power, Qualcomm battery, display backlight, and graphics sysfs nodes, and added automatic `power_off_mode` re-arming so offline charging works reliably across power-off, unplug/replug, and screen wake/sleep scenarios.
- **QTI DRM `libminui` Crash Fix**: Fixed an out-of-bounds crash in `MinuiBackendDrmQti::DisableNonMainCrtcs()` on multi-connector Qualcomm SDE displays and hardened atomic plane selection.

### LMOFreeform 120 Hz & Floating Window Fixes
- **True 120 Hz Floating Window Smoothness**: Replaced `TextureView` with direct hardware-backed `SurfaceView` rendering (`RGBX_8888`, synchronized `SurfaceControl` alpha & `FLAG_SECURE`), preserved batched high-rate touch history for fluid scrolling and flings, engaged 120 Hz pacing while floating windows are active (and released when docked, minimized, or closed), paused virtual display composition when docked to a bubble, and fixed virtual display resize metadata synchronization.
- **Fullscreen Keyboard (IME) Fix**: Fixed an issue where the keyboard failed to open after maximizing or moving a floating app to fullscreen by clearing `FLAG_ALT_FOCUSABLE_IM` prior to reparenting and fixing cross-display WindowManager/IME focus handoff.

### Play Integrity, Keybox & Auto-Renewing Device RKP
- **Play Integrity UI/UX Polish**: Refined the **Play Integrity** screen in **ZeroOne Hub** under the **Serene Editorial Material 3 Expressive** style with a live status hero card, 3 frosted status tiles, one-tap **Restart Play Services**, an interactive **Certificate Chain Inspector**, and tap-to-copy fingerprint and serial numbers.
- **Remove Keybox (Restore Device Default)**: Added a **Remove keybox** button with confirmation dialog to cleanly remove custom/imported keyboxes and revert to native device hardware attestation.
- **Automatic Device RKP Renewal**: Hardened **Duck RKP** background auto-renewal to recover automatically from network timeouts or interrupted attempts, paired with a daily background CRL revocation and certificate expiry check so RKP stays valid hands-free.

### Zero Lock Studio
- **Sharp Depth Wallpaper Cutouts**: Fixed blurry subject cutouts and ghosting when enabling **Depth Wallpaper** by saving native-resolution U2-Net-P cutouts with sharp alpha-only edge feathering.

### Audio & SmartPA (POCO F7 / `onyx`)
- **Boot-Time No-Sound Fix**: Fixed a concurrent shared-GPIO (`-EBUSY`) probe race between the `aw882xx` and `sia91xx` smartPA kernel drivers on boot so speakers initialize reliably after updates.
- **CN Variant Voice Call Crackling Fix**: Aligned **SIA91xx** voice call speaker protection (`SP`), `VI`, `MFC`, `VCPM`, and stop order in PAL with stock CN HyperOS 4 to resolve voice call crackling on Chinese (`onyx`) units.

## 2026-12-18

*Changes since the 16 December OTA release.*

### Zero Lock Studio (Native Lockscreen Clock & Depth Engine)
- **Native SystemUI & ThemePicker Integration**: Embedded **Zero Lock Studio** directly into Android's `ClockRegistry` (`ZEROONE_LOCK_STUDIO`) and `SceneContainer` (`Clock.Large` / `Clock.Small`) with seamless **Wallpaper & Style** sync, live wallpaper-change detection, and 1:1 preview-to-lockscreen rendering across both normal and compact notification states (zero notification overlap or Smartspace clipping).
- **14 Clock Layouts & 26 Curated Presets**: Added **Split Bar**, **Analog Hybrid**, **Dot Matrix**, **Word Clock**, **Magazine Cover**, and **Spatial Orbit** alongside stacked/editorial/bleed layouts, organized with **Simple** and **Advanced** UX modes, pinned live preview, 2-finger pinch-to-zoom, drag-to-reposition, Undo, fullscreen preview, on-device **Magic Wallpaper Palette**, and 1-tap **Magic Remix**.
- **11 GPU AGSL Materials**: Added **Liquid Mercury Chrome**, live animated **Aurora Plasma Silk**, and **Frosted Acrylic** alongside **Liquid Glass**, **Gyro Metallic**, **Iridescent**, **Neon**, **Duotone**, **Hollow**, **Gradient**, and **Solid**, with centered shader coordinates and live hardware gyro tilt.
- **On-Device AI Depth & Scene Effects**: Integrated on-device **U2-Net-P** subject cutout (with stale-cutout guard when changing wallpapers), **Backdrop Art** (**Color-Pop B&W**, **Cinema**, **Duotone Poster**, **Matte Frame**), and awake-only **Live Ambient FX** (**Floating Bokeh**, **Starlight**, **Aurora**, **Rain**) with zero AOD battery drain.

### Serene Editorial Redesign (ZeroDolby, ZeroEngine, ZeroOne Hub & Settings)
- Renamed `LunarisDolby` to **ZeroDolby** and unified **ZeroDolby**, **ZeroEngine**, **ZeroOne Hub** (including category tabs & **About OS**), **About Phone**, and the **Settings** homepage hero under the new **Serene Editorial Material 3 Expressive** design across both Dark and Light modes.
- Standardized **Settings** bento summary card heights uniformly across rows and columns.

### Zero Launcher & LMOFreeform 120 Hz
- **Expandable Folders**: Added HyperOS 4-style free drag-resize expandable folders on the Home screen with live neighbor reflow, tap-outside dismissal, and a concentric bottom-right corner grip matching the folder's curve.
- **Multi-Drag Fix**: Dropping a multi-dragged icon stack onto **Remove from home** now removes every stacked item instead of only the first, and dropping into an open folder adds the full batch cleanly.
- **LMOFreeform 120 Hz**: Enabled full **120 Hz** refresh rate rendering for floating windows, redesigned the floating window frame chrome, and added a **Minimize** button to send floating windows to Recents instead of closing them.

### SystemUI, Quick Settings, Lockscreen Security & Display
- **Universal Dolby Vision Toggle**: Added an instant, no-reboot **Dolby Vision** switch under **Settings → Display → Color** (automatically shown only on Dolby Vision-capable displays), filtering disabled HDR formats across both `Display.getHdrCapabilities()` and Android 14+ `Display.Mode.getSupportedHdrTypes()`.
- **Quick Settings & Dynamic Island**: Unified Quick Settings and Dual Shade backdrop blur tint, unlocked **5 and 6 columns** in separate Dual Shade mode, and aligned **Dynamic Island** panel width and padding to Quick Settings across all DPIs.
- **Lockscreen Security**: Closed remaining secure lockscreen bypasses for **Quick Settings** and **Power menu** when restricted, and clarified the lockscreen Power menu toggle wording.
- **Dual ALS & Universal Device Flags**: Fixed **Dual Ambient Light Sensor** torch suppression on multi-camera devices so turning on the flashlight no longer spikes screen brightness, and gated device-specific policies (`BoostFramework`, `Dual ALS`, maintainer overlay) behind universal ZeroOne build flags.

### Audio, Bluetooth & POCO F7 (`onyx`) Calibration
- **Dolby Vision White-Point Calibration (`onyx`)**: Calibrated `dolby_vision.cfg` `TPrimaries` white point to Display P3 **D65** (`0.3127 0.3290`) to eliminate the double-warm yellow cast during Dolby Vision playback, aligned `ro.vendor.display.dolbyvision.support=true` to stock, and mapped **Natural (Colorimetric)** in `ColorService`.
- **No-Sound & Voice Call Fixes (`onyx`)**: Fixed the 3-channel TDM no-sound race on `VIRT` playback (`PCM device 39`) in `aw882xx`, added Xiaomi `SP_Profile` CKV and **SIA91xx** VI/Rdc calibration support in PAL for CN variants, and switched VoIP speaker playback to the `Voice` smartPA profile to eliminate full-volume glitches.
- **Bluetooth Streaming Stability**: Fixed audio interrupts and session state corruption when codec configuration is bypassed during Bluetooth streaming.

## 2026-12-16

*Changes since the 13 December OTA release.*

### New ZeroOne `0ne` Identity & Bootanimation
- Introduced the new slashed-zero **`0ne`** brand emblem across the **Settings** homepage hero, **ZeroOne Hub**, and **About phone**.
- Replaced the default boot animations with the new **60 fps `0ne Signature` Dynamic Monet** boot animation in both **Pure White** and **AMOLED Dark** variants, adapting to your active wallpaper Monet accent colors.

### Settings & ZeroOne Hub Redesign
- **Settings Homepage**: Joined the device hero card and **ZeroOne Hub** card at the top, replaced the legacy 10-card grid with a compact **2×2 Live Status Bento** (**Network** with live **5G NSA** detection, **Battery**, **Storage**, and **Display**), and organized the remaining tiles into clean semantic groups (**Device**, **Personal**, **Privacy & security**, **System**).
- **Monet-Harmonized Bento Cards**: Dynamic Bento card palettes now gently harmonize toward your active wallpaper's Monet seed (including subtle monochrome scaling on neutral wallpapers), with icon backdrops matching the active global icon shape.
- **Settings Layout Editor**: Added a top-right tune button opening a **ModalBottomSheet** with a live mini-wireframe preview for Homepage style, Columns, Card colour, and Icon shape, while keeping power-user options under **Advanced layout & cards**.
- **About Phone**: Refined editorial hero banner with diagonal stripes, dynamic **Official** badge, editable device name, three tonal stat pills (**Android**, **Patch**, **Kernel**), quick **Copy info** & **Open Hub** pills, 2×2 hardware spec grid, clean storage bar, and dedicated copy buttons on **Kernel** and **Build number** (preserving 7-tap Developer Options).
- **ZeroOne Hub**: Replaced the bulky top banner with an editorial header and circular back/search buttons, upgraded **System look** with mini QS wireframe previews (**M3 Expressive**, **Liquid Glass**, **Liquid Acrylic**, plus **Custom** badge), compacted **Active Now** into a live-refreshing 2×2 status grid with a Play Integrity status indicator, and grouped **All Hub Settings** into three dynamic-count category sub-screens (**Interface & look**, **Privacy & apps**, **System & about**).

### Zero Launcher
- Added **iOS-style multi-touch dragging** on the Home screen:
  - Hold an icon with one finger and **swipe left/right with a second finger** to switch workspace pages smoothly (automatically creating a new empty page at the end when needed).
  - While holding an icon, **tap additional Home/Hotseat app icons with a second finger** to stack them together (with fly-in animation, haptic feedback, peeking preview stack, and a Monet count badge) and drop the entire batch atomically into vacant cells or directly into a new or existing folder.

### SystemUI, Lockscreen, Display & Accessibility
- **Lockscreen Date, Weather & Clocks**: Restored **Lockscreen Date**, **Weather**, and **Next Alarm** in `SceneContainer`, and added **6 built-in ZeroOne lockscreen clock styles** (**Cupertino**, **Editorial Serif**, **Tall Condensed**, **Terminal Mono**, **Evolve**, and **Cyber Play**).
- **Landscape Dual Shade**: Automatically falls back from separate Dual Shade overlays to a combined side-by-side landscape shade on phones so Quick Settings and Notifications are accessible in one pull-down.
- **Quick Settings Stability**: Fixed intermittent Quick Settings / Dual Shade freezes (motion snapshot iteration, idle loop cleanup, overlay mirror/edit cleanup on hide, gated blur, vertical slider pointer handling, and media pager listener).
- **Heads-Up & Dynamic Island**: Fixed **Heads-Up notification** alert card background/text color mismatch across light and dark themes, and tightened **Dynamic Island** pill width per content type (`72–180 dp`, default `96 dp`) so status bar and notification icons are no longer crowded out.
- **Screen-On Animation & Fingerprint Ring**: Gated custom screen-on reveal shaders strictly to interactive display wakes (`POLICY_BRIGHT` / `POLICY_DIM`), fixing the issue where the screen-on reveal animation fired every time the screen-off fingerprint ring or an ambient pulse lit up, while still playing smoothly when unlocking or waking directly from an active ring.
- **Adaptive Refresh Rate & Min/Max Hz**: Enabled SurfaceFlinger idle (`800 ms`) and display power (`1000 ms`) timers so Adaptive refresh rate properly steps down when idle instead of staying locked at 120 Hz, and replaced the single refresh-rate selector with separate **Minimum** and **Maximum refresh rate** controls (`60`, `90`, `120 Hz`).
- **Live Caption & Live Translate**: Fixed the **Live Caption** button re-appearing on the volume panel after a reboot (added a dedicated toggle in ZeroOne Hub and blocked background re-enable), and updated Android 17 `DeviceConfig` flags so **Live Translate** can be cleanly turned off.

### Play Integrity & Duck RKP (POCO F7 / onyx)
- Pinned the stock pre-fix HyperOS 2 **KeyMint V3 TA** (`OS2.0.204.0.VOLMIXM` `keymaster.img`) alongside HyperOS 4 firmware so **on-device Duck RKP Keybox generation** works out of the box with lockscreen intact on both Global and CN `onyx` units.
- Updated **ZeroOne Hub** Play Integrity auto-fetch to pull active major/QPR Pixel preview builds directly from Google FlashStation.

### Linux 6.12 Kernel & Virtual A/B Compression (POCO F7 / onyx)
- **Upgraded default kernel to Linux 6.12.121 (`android16-7-ZeroKernel`)**: Full SM8735 / `onyx` bring-up with WALT dynamic `task_struct` allocation, LLCC/SPS/clock/IOMMU fastmap/UFS H8 clock fixes, DRM/KGSL 6.12 compatibility (`vma_set_file`, `FOP_UNSIGNED_OFFSET`, `cont_splash` backlight restore), SSR ramdump stability & `ramoops` preservation, `/odm/firmware` search path fix, `hal_camera_default` SELinux `cgroup` read permission (eliminating continuous audit spam), and clean `datarmnet` pool allocation—while carrying forward BBRv3 + FQ, `kcompressd`, ZSTD 1.5.6, `ntsync`, Gunyah AVF fixes, KProfiles/cpu_boost fixes, and HyperOS 4 PPS / 22.5W reverse charging.
- **Virtual A/B Compression (VABC + LZ4)**: Enabled LZ4 userspace snapshots (`vabc_features.mk`) and `snapuserd` in recovery to prevent legacy `dm-snapshot` COW overflows during local and OTA updates.
  - *Upgrade note:* Users updating from pre-VABC builds (`20261213` or older) may need a one-time **Recovery sideload** (or `fastbootd` flash) to transition cleanly to VABC; all subsequent local & OTA updates will work seamlessly.

### Touch Responsiveness & ZeroEngine
- **Dual Daily / Gaming Touch Tuning**: Raised Novatek SPI clock to 48 MHz (100 MHz QUP ceiling), added dynamic NT36532 IRQ CPU-affinity switching between daily and gaming sampling rates, tuned the THP game profile while preserving battery-friendly 120 Hz daily defaults, synced `MOVE_JITTER` (`mode 206`) across profiles in ZeroEngine, and tightened `frameworks/native` touch resampling for snappier 120 Hz input.
- **Xiaomi SMotion SuperCore & SuperAlgo**: Added opt-in per-game switches and level sliders (`1–3`, default OFF) in **ZeroEngine** via `ITouchFeature` HAL, with automatic reset on game exit and live A/B testing toggles in Touch Test.

### Audio & Bluetooth (POCO F7 / onyx)
- **Voice Call Crackling**: Aligned `vendor.audio_hal.period_size` to stock `480`, eliminating crackling/static audio on speaker and earpiece during voice calls (IMO, WhatsApp, and other VoIP/voice apps).
- **LHDC 5.0 Playback**: Fixed LHDC V5 DSP offload channel split mode, quality index, and audio PAL session bitwidth tagging on device switch and compress offload so LHDC TWS earbuds play reliably without going silent.

## 2026-12-13

*Changes since the 12 December OTA release.*

### Dynamic Island & Heads-Up Studio
- Added **5 customizable Heads-Up variants** (Default Island, Expressive Card, Liquid Glass, Minimal Ticker, and Split Bubble) with custom corner radius, action/app-name toggles, swipe gestures (media & torch), open animations, and live activity controls.
- Fixed **Heads-Up Blur** across both standard AOSP heads-up notifications and all 5 Dynamic Island alert variants, with live **Blur Intensity (0–200%)** and **Opacity (0–100%)** controls.

### Animation, Sound & Font Live Preview Studio
- Added **12 Screen-Off** and **12 Screen-On** GPU shader animations, **12 OEM App Open/Close** & **10 Activity** transitions (ColorOS, iOS, HyperOS, OneUI, OriginOS, Pixel, Nothing, plus full-window Slide, Bounce & Depth), and **RR8 Scrolling Animations** (12 styles × 8 interpolators) across both `AbsListView` and modern `RecyclerView` apps.
- Shipped **10 Lock & Unlock sound packs** with live reload.
- Added interactive live previews in **Animation Studio** and real typeface previews in **System Fonts**.

### Lockscreen Security, Gestures, Volume & ZeroOne Hub
- Added a **Lock screen security** section in ZeroOne Hub: **Disable Quick Settings on lock screen** (supports both Classic and Dual Shade), **Power menu on lock screen**, **Scramble PIN layout**, **Quick PIN unlock** (supports 4–5+ digit PINs), and **Show/hide Emergency button**.
- Exposed **Per-app volume control** directly inside **Volume Panel Studio**.
- Added **Gestures & quick actions** (three-finger swipe screenshot, double-tap to sleep on status bar & lock screen, long-press Power for torch with auto-off timeout) and **Gesture navigation bar** customization (hide pill, width, and thickness).
- Cleaned up duplicate/overlapping settings across ZeroOne Hub and synced **Launcher3**'s App Open Style with ZeroOne Hub.

### Status Bar, Telephony & Launcher
- Ported **ColorOS VoLTE, VoNR, Vo5G, and VoWiFi** status bar icons (credits: Ghosuto / Lunaris-AOSP).
- Added **5G SA NR badge fallback** when data RAT reports `UNKNOWN` while registered on NR (credits: Sachin / Onyx-Odyssey).
- Fixed a WMShell edge case with unavailable per-profile SystemUI contexts, and set the Launcher3 dock search bar to open Google Search by default.

### Onyx Kernel, Performance & ZeroEngine
- Fixed a permanent QoS boost latch in `cpu_boost`/`kprofiles`, made KProfiles mode 0 true-off, and restricted display per-frame CPU/bus boost (`msm: sde`) to KProfiles mode 5 with an opt-in `frame_boost` toggle to eliminate sustained high thermals.
- **ZeroEngine**: disabled KProfiles in game profiles so Qualcomm `perfd`/WALT manages clocks freely, added a toggleable **Frame Boost** switch (default ON) for **Ultra Bypass**, and added a **Where Winds Meet** profile.
- Raised **ZRAM to 8 GiB** on 12 GB RAM `onyx` units for smoother multitasking.

## 2026-12-12

*Cumulative changelog for all changes since the 9 December OTA (10–12 December).*

### ZeroOne Recovery 2.0 & DFE
- Redesigned **ZeroOne Recovery 2.0** with **Dark** and **Light** modes.
- Added **Wipe → Migrate legacy DFE (keep data)** for users who previously flashed the legacy DFE zip. Recovery verifies that `userdata` is already unencrypted before migrating to built-in DFE so your data stays intact and future OTA updates keep DFE automatically without flashing a separate zip.
- New users who want DFE can use **Wipe → Format data & change encryption** directly in ZeroOne Recovery (no external DFE zip needed; the choice survives future OTAs).

### ZeroOne Gallery
- Shows up to 48 recent photos and videos while the full library loads. Grid refreshes preserve your scroll position, and opening a photo uses the tapped thumbnail while the sharper image loads.
- Added **Camera** and **Downloads** filters next to **Screenshots**, search by file name, album or date, and a dated timeline with a month scrubber.
- Pinch zoom follows your fingers and lets you pan in every direction. Drag past the edge of a zoomed photo to move to the next or previous item in one gesture. Double-tap and drag for one-handed zoom.
- Tap a photo to hide the controls, or drag down on a fitted photo to return to the same spot in the grid. Rotation keeps the zoomed area in view, and deep zoom loads more detail from the original photo where supported.
- Added an optional thumbnail filmstrip for jumping between nearby items, plus a preview frame when swiping to a video.

### Zero App Suite & Settings
- Redesigned **ZeroOne Phone**'s incoming, outgoing, active and on-hold call screens with a floating controls dock, clearer SIM and call status, a recording timer, and quick access to call notes. Call Details and Phone Settings now follow the ZeroOne 2.0 theme and Pure Black.
- Updated the **Contacts** editor and settings and the **Messages** archive, blocked list, conversation options, forwarding and settings screens to match ZeroOne 2.0 and Pure Black.
- Redesigned **About phone** with a hardware overview, build date, and separate Android and vendor patch levels. Fixed the duplicate empty ZeroOne version row. Onyx now uses the **OS4.0.2.0.XOLMIXM** build fingerprint and reports vendor patch level **2026-11-01**, matching the bundled HyperOS 4 vendor image.

### SystemUI, Display & ZeroOne Hub
- Integrated **ZeroOne Hub** directly into Settings, added search across Hub features, and completed the Indonesian translation.
- Added **ColorOS 17 Liquid Acrylic** styles for Control Center, the notification shade, Dynamic Island and the lock screen. The **Master System Style** picker can apply the matching styles together.
- Refined **HyperOS 3** Control Center with the updated squircle layout, Smart Hub and media card. Redesigned **Nothing OS 3.0** Quick Settings with a monochrome palette, selective red accents and four rows per page.
- Control Center edit mode now matches the selected preset. Fixed swipe-up dismissal and horizontal switching in **Dual Shade**, plus rapid slider updates in the volume panel.
- Added a **Back Arrow** studio with 16 styles, live previews and custom colours, and optional status bar brightness gestures for the unlocked screen and lock screen.
- Added a **Limit to 60 Hz in battery saver** switch (enabled by default; turning it off lets Battery Saver retain the configured refresh rate) and an opt-in **Record audio from all apps** setting for screen recording (including games using AAudio MMAP).
- Dynamic Island keeps a consistent width when switching between chips.
- The Keybox manager now explains **Duck RKP HTTP 444** when the device TEE is unregistered with Google RKP, and skips unnecessary Keybox setting lookups for non-system apps.

### Onyx Kernel, Audio, Performance & ZeroEngine
- Updated the kernel to **Linux 6.6.164** and merged Qualcomm platform, display, graphics, camera and WLAN updates.
- Matched **perfd**, BoostFramework and the workload classifier to **HyperOS 4 OS4.0.2.0.XOLMIXM**, including the classifier data required at startup. Disabled PreKill, which could evict cached apps when launching heavier ones.
- Fixed auto-brightness switching into and out of the foreground game's display profile, and moved manual **WALT sched_boost** to Expert mode so the Heavy game profile keeps Qualcomm's automatic scheduling pipeline.
- Fixed an audio HAL failure when starting **LHDC** DSP playback and kept the Bluetooth codec active when switching between game and media audio.
- **ZeroEngine** now auto-hides **Bypass Charging**, **Battery Hold** and **Wet Touch** when the device lacks the required controls, supports `disabled_features` in `device.json`, and no longer falls back to BBR on kernels without it.

## 2026-12-09

### Introducing Zero App Suite
- **Zero App Suite**: ZeroOne OS's own core apps, designed together and built into the ROM (**ZeroOne Phone**, **Messages**, **Contacts** and **Gallery**), with one look in **Material 3 Expressive** or **Soft Depth**, one wallpaper-based colour palette, one **Pure black** switch and the same floating dock in every app. OTP detection, spam filtering, private vaults, local voicemail and backups all run on the phone with no cloud account
- **ZeroOne Messages**, **Contacts** and **Gallery** are now the default SMS, contacts and gallery apps next to ZeroOne Phone; **Google Messages**, **Google Contacts**, **Google Photos** and **Google Maps** are no longer preinstalled (all can still be installed from the Play Store; apps that embed Google Maps keep working through Play services)
- All four apps follow **Settings → Display → Dark theme → Pure black** (fully black toolbars, lists and dialogs); the style switch moved into each app's settings, and **swipe left/right switches categories** in Phone Recents, Contacts, Messages and Gallery
- Lists end just above the floating dock with gestures or 3-button navigation

### ZeroOne Phone 2.0
- Redesigned in M3 Expressive and Soft Depth: editorial header with Call Vault shortcut, floating capsule navigation, detached dialpad button and a sculpted dialpad sheet
- **Recents** with filter chips (All, Missed, Incoming, Outgoing, Recordings), grouped day cards, call note previews and quick actions (WhatsApp, Telegram, Note, Copy)
- Added **Local Voicemail**, an on-device answering machine: auto-answer after 10–30 s or with a one-tap **Voicemail** button, offline TTS or recorded greetings (**Greeting Studio**), a live banner with one-tap **Pick Up**, and a **Voicemails** inbox in the Call Vault
- **Contacts** tab with one-tap call buttons, refreshed Speed Dial tiles, Call Vault and in-call Monet call poster; fixed the search bar and dialpad drawing under the status bar

### ZeroOne Messages 2.0
- Redesigned inbox with instant search, smart filters (All, Unread, OTP, Personal, Spam), pinned conversations, reshaped bubbles and a floating composer with **Quick Reply** chips
- **One-tap Copy OTP** (English and Indonesian) in the notification, inbox and bubbles, plus one-tap copy for courier tracking numbers and VA / booking codes
- **Private Vault** (fingerprint or PIN, hidden notification previews), auto-delete old OTPs after 24 h or 7 days, auto-silence and archive keyword spam
- **Scheduled SMS** (kept across reboots), **Undo Send**, Dual-SIM quick switch, Starred Messages, Mark all read, pinch-to-zoom text and local **SMS backup & restore**

### ZeroOne Contacts 2.0
- Redesigned with search pill, filter chips (All, Favorites, Google, Local, Duplicates), **My Card** with offline QR vCard, Favorites strip and account badges (Google, CardDAV, SIM, Local)
- New **Groups** page with member counts and **New group**; **Quick Contact** with call (preferred SIM), SMS, WhatsApp and Telegram actions
- Added **Fix & Manage** hub: per-account sync overview with **Sync now**, lossless duplicate merge, Indonesian number normaliser (08xx → +62 8xx) and offline vCard backup & restore

### ZeroOne Gallery 2.0
- New photo timeline (2/3/4 columns, filters for Favorites, Videos, HDR/RAW, Screenshots), album grid with pinning and a camera shortcut in the dock
- **Viewer** with zoom, video trim, EXIF sheet, Favorite, Vault and **Privacy Share** (strips location and EXIF); deleting now moves to the next photo
- **Select multiple photos** (long-press, then tap) to share, trash or select all
- **Utilities**: biometric **Private Vault**, duplicate & burst cleaner, old screenshot sweeper and the 30-day **Recycle Bin**; **Studio editor** with 6 film presets, sliders, rotate, Auto Enhance and non-destructive **Save copy**

### Bluetooth & Audio
- **aptX Adaptive & aptX Lossless** are back for Snapdragon Sound earbuds (up to 96 kHz / 24-bit, offloaded to the DSP) instead of falling back to plain aptX
- **LHDC 5.0** is now encoded on the DSP, so **Dolby Atmos works with LHDC** (before, Dolby was silently bypassed while LHDC played) and LHDC uses less CPU
- Codec choice per headphone is remembered across reconnects; fixed call volume dropping a step at low levels, Bluetooth resets after repeated reconnects, AVRCP reconnect and startup noise; faster transfers to iPhones, better AirPods and REDMI Buds 8 Pro compatibility; Bluetooth no longer turns itself back on by default
- **Dolby volume leveler** now only works on media: notification, ringtone and alarm sounds are no longer made louder

### Security & Upstream
- **December 2026 security patch** (`2026-12-01`), synced with LineageOS: AAC no longer goes silent on headsets that advertise more bit rate than their link carries (e.g. Jabra Evolve2 75), and the lock-screen PIN pad accepts digits from non-QWERTY hardware keyboards

### Camera, Recovery & Encryption
- Fixed **all cameras failing** ("camera disconnected", 0 cameras) on units with the second-source camera modules (AAC IMX882 / Sunny OV08F / Sunny OV20B40, mostly CN hardware) since build 20261206
- Fixed **installing ROM zips from internal storage** in ZeroOne Recovery ("Error exit from the fuse process")
- Added **Wipe → Format data & change encryption** to turn forced encryption off (**DFE**) or back on without a separate zip; the choice survives later formats and OTA updates
- Fixed the recovery back icon and an f2fs `linear_lookup` permission error

### SystemUI, Fonts & Personalization
- **100 new font styles** (AxionOS font pack) in Wallpaper & style and ZeroOne Hub → System fonts: Inter, JetBrains Mono, OnePlus Sans, SamsungOne, Ndot, HarmonyOS Sans, Ubuntu, Oswald, Nunito and more
- **Custom fonts** (ZeroOne Hub) now offer a restart after install or reset so the status bar, home screen and open apps switch too, and no longer crash SystemUI when installed or switched
- Added **Colored notification icons** toggle in ZeroOne Hub → Icon packs (full-colour status bar icons, like HyperOS)
- Fixed a **SystemUI crash loop** with non-vector icon packs (e.g. OOS, Acherus, Filled); Wi-Fi & signal icons from RRO icon packs now apply to the status bar
- Fixed App Lock / Cloax crash risk with the new shade, Recents hiding previews after fingerprint unlock with the screen off, and double outlines with the **Monet Outline** and **Frosted Glass** shade styles

### System & ZeroEngine
- Play Store no longer auto-installs the Tensor-only **Pixel Camera** on a clean flash (Play certification intact; GCam mods can still be installed manually)
- **Dual Apps**: fixed an app picker loop when opening links or files, and the chosen copy is now remembered
- **HeatGuard**: the emergency confirmation now shows above the main card

### Known Issues
- LHDC 1000 kbps and fixed 320 kbps still play without Dolby (they are encoded on the CPU)
- by.U (Telkomsel) VoLTE does not register on the OS4 firmware (XL and other carriers work normally)

## 2026-12-07

### Security & Upstream
- Merged latest **LineageOS 24.0** upstream updates including **December 2026 Android Security Bulletin (`2026-12-01`)** forks (`CellBroadcastService`, `CrashRecovery`, `Media`, `system/apex`, `system/zygote`, `frameworks/av`), audio product strategy caching fix, and `WallpaperPicker2` landscape & two-pane Settings improvements

### Firmware, Kernel, Charging & Audio (POCO F7 / onyx)
- Updated firmware and vendor blobs (camera, display, sensors, IMS) to HyperOS 4 **OS4.0.2.0.XOLMIXM** (bundled in the OTA, no separate firmware flash needed; anti-rollback level is unchanged so going back to OS3 firmware remains possible)
- Fixed USB-PD / PPS fast charging on HyperOS 4 firmware (aligned ADSP PD property IDs and charge pump vendor sync after GLINK ready)
- Added **22.5W wired Reverse Charging** support with a toggle in **Settings → Battery** and a Quick Settings tile, plus HyperOS 4 USB OTG notification ID and xHCI host startup unwind fixes
- Fixed speaker playback on the OS4 audio stack (preserves 3 TDM slots with single Awinic amp and re-binds smartpa TDM DAI links on deferred probes for SIA91xx / dual amps) and bypassed Dolby DAP during voice calls and earpiece playback
- Tuned HyperOS haptic waveforms for crisp AOSP feedback across long-press, gestures, and alerts
- Added automatic matching **KernelSU-Next v3.4.0 custom LKM (`.ko`)** builds alongside non-root releases (compiled directly against `-ZeroKernel` with matching CFI/ThinLTO/seccomp; ROM zip stays 100% clean non-root)

### ZeroOne Dialer (Default Phone App)
- Shipped redesigned **ZeroOne Dialer** in Material 3 Expressive UI as the default phone app (replacing Google Dialer while keeping Google Messages)
- Added built-in **Call Recording** unlocked for all countries with selective Auto-Record (all / non-contacts / specific numbers), Auto-Prune, and an inline **Recordings** player (dropped standalone BCR to prevent audio source conflicts)
- Added smart calling features: flashlight on ring, TTS caller announcer, proximity auto-speaker, local anti-spam blocker (prefix/non-contact/VIP whitelist with 5-minute emergency repeat-caller bypass), call notes, direct WhatsApp/Telegram actions, and Speed Dial 2–9

### Personalization, ZeroOne Hub & Apps
- Added **Custom Bootanimation `.zip` Importer** in ZeroOne Hub: import standard Android `bootanimation.zip` files from other ROMs with live full-color preview, validation, atomic install, and safe fallback to built-in animations
- Enabled **Floating Apps Sidebar** (`LMOFreeformSidebar`) with shortcuts in ZeroOne Hub and **Settings → Apps**
- Integrated rootless **YouTube & YouTube Music ReVanced** (`vendor_revanced`) with a dedicated toggle screen in ZeroOne Hub and automatic Play Store auto-update protection while enabled
- Added **Icon Packs & Online Theme Store** (5 built-in offline ZeroOne status bar packs + Axion Theme Store catalog with per-scope apply: Everywhere / Status Bar / Wi-Fi / Signal)
- Added **Status Bar** & **Network Speed Indicator** editors in ZeroOne Hub (6 battery styles, battery percentage placement, clock seconds/date/bold, and live network speed preview with 0–200 KB/s threshold)
- Added **Weather** page in ZeroOne Hub (quick widget add + lock screen toggle) and fixed **Lock Screen Weather** display via Smartspace with full-color icons
- Added **ZeroOne Glass** Control Center preset, **Notification Shade card styles** (M3 Expressive, Frosted Glass, HyperOS Clean, Monet Outline), unified tile drag editor across all shade modes, reorderable Quick Style previews with per-preset module layouts, and Dual Shade horizontal swipe fixes
- Added **Heads-Up** blur & corner radius slider, fixed Dynamic Island light-mode readability, clipped call card shadow, DND/ongoing notification hijack, Edge Light notification override, and added **Orbit** charging animation

### Display, Settings & ZeroLauncher
- Added global **Refresh Rate** selector (Adaptive 60–120 Hz, fixed 120 Hz, fixed 60 Hz; overrides per-app choices in fixed modes), AOD **Clock Style** picker, fluent HyperOS-like **Screen-off UDFPS ring** (tap/lift when AOD is off, aligned to sensor bounds), fixed **Pure Black** theme, unlock ripple with AOD off, and SystemUI clock plugin reload loop
- Completed Settings homepage card customization (resize, reorder, Monet/background-aware contrast colors, icon packs), fixed occasional unclickable homepage items, preserved expressive back arrow on resume, refreshed expressive palette live on theme changes, and fixed preference toggle card height jumps (e.g. Reverse Charging)
- Upgraded **ZeroLauncher**: immediate launch preview, parallel icon flights, snappier close springs, shared folder icon & panel background color, high-res folder mini-cluster icons, 2x2 folder direct-launch tap haptics, `PageTransitionEffect` `Float.NaN` crash guard, and fixed missing icons in 2x2 folder previews after launching an app

### ZeroEngine & Battery
- Added 39 °C skin-temperature PI thermal loop for Balanced & Battery game profiles and dedicated Xiaomi videochat thermal scenario for video calls (including PiP)
- Fixed HeatGuard reliability, redesigned Charging Management with **Adaptive ≤ 42 °C** fast charging, and ensured heads-up notifications stay suppressed when in-game DND or Danmaku is active

### Known Issues
- by.U (Telkomsel) VoLTE does not register on the OS4 firmware (XL and other carriers work normally)

## 2026-12-03

### Quick Settings & Control Center
- Overhauled Control Center with full-bleed hardware blur backdrop and authentic per-OEM headers (removed legacy AOSP box & duplicate toolbar buttons)
- Upgraded OxygenOS 16 style: frosted smoked glass, white semantic icon discs (tap icon to toggle, tap label for details), column-aligned vertical Brightness & Volume sliders, Row-3 dual wide pills, and 2-line circular tile labels
- Upgraded HyperOS 3 style: POCO F7 OS3.0.303.0 smoked glass tokens, semantic active icon colors, Smart Hub connected devices strip, vertical 4-column tile grid, and centered bottom Edit pill
- Added Nothing OS Control Center style: matte obsidian circles, 2x2 Bluetooth/device widget card, 3-way Ringer pill (Ring/Vibrate/Silent), Nothing Red active accent, horizontal Brightness slider, and full-width bottom Media player
- Added OxygenOS 16 Modular Edit Mode: add/remove modular cards (Media player, Sliders, 3-Way Ringer, 2-Wide Row, Smart Hub) with `(-)` badges, dashed `[+]` slots, tap-to-swap reordering, and "Tap a tile or module to add" tray
- Added Evolution X-style Shade Layout selector (Combined vs Split with visual phone illustrations + Quick settings swipe zone 10%–90% slider) in ZeroOne Hub, and eliminated HorizontalPager conflicts for smooth sideways Notifications <-> QS swiping
- Added 9 total Control Center styles (ZeroOne, OxygenOS 16, HyperOS 3, Nothing OS, ColorOS 16, iOS 26 Liquid Glass, OriginOS 6, ZeroOne Prism, M3 Expressive, Soft Depth) with unified QQS styling and 120fps media handoff

### Dynamic Island & Notifications
- Redesigned Dynamic Island 2.0 as Fluid Obsidian Capsule with 6 live-switchable themes (Obsidian, Liquid Glass, Material You, HyperOS, Neon Glow, Minimal Light)
- Added separate toggles for Dynamic Island (Center cutout capsule) and Dynamic Bar (Side chip with Pill/Circle styles)
- Reserved status bar center space around camera cutout to prevent notification icon clipping and positioned expanded cards cleanly below cutout
- Fixed notification alert double top inset and stopped outside-touch/keyboard taps from auto-dismissing incoming notification banners

### Volume Panel & Audio
- Added 6 live Volume Panel styles (Stock, Expandable, One UI, MyUI, ColorOS, HyperOS) with zero-relayout 120fps expand animation and left/right edge placement
- Enabled system default RingtonePickerActivity (`com.android.soundpicker`) to fix Call & Notification ringtone picker crash
- Shipped Dolby Atmos + Sound Lab (DDC, EQ, aptX Lossless) and BCR call recording

### ZeroOne Hub & Personalization
- Built ZeroOne Hub with shared Material 3 Expressive design system (`ZeroOneExpressiveUI`) and consolidated homepage UX (2x2 live-status Bento grid + 3 clean groups, merging sub-pages without duplicate rows)
- Added Monet Engine studio (theme styles, custom accent, luminance, chroma, background tint & UI gradients), Custom Fonts importer (`.ttf`/`.otf`/`.zip`), Status Bar Lyrics (karaoke timing & auto-translation), Heads-Up manager, and QS Layout/Header image editor
- Added 60fps Dynamic Monet Boot Animations (Fluid Capsule, Prism Ribbon, Expressive Bloom, Obsidian Pulse) with AMOLED Black / White / System theme override
- Shipped `UdfpsAnimations` (38 fingerprint animations) and fixed Wallpaper & Style (`ThemePicker`) UDFPS animation & icon pickers
- Added configurable global icon badge shapes (Star, Circle, Squircle, Rounded, Clean) and Settings homepage layout editor (Bento, Compact, List)

### ZeroLauncher & Windowing
- Added HyperOS home folder style with 2x2 direct-launch preview, unified folder long-press menu, and fluent mini-cluster/2x2 open/close animations
- Refined App Drawer horizontal padding for cleaner 5-column spacing and crisp multi-word app labels
- Shipped LMOFreeform floating windows and per-app refresh rate controls with Refresh Rate QS tile

### Privacy, Integrity & Developer Tools
- Added Play Integrity & Keybox manager in ZeroOne Hub (auto-fetched Pixel canary/stable fingerprints, Pixel profile picker, JSON/XML keybox import & download, Google CRL revocation check, and per-app device attestation exclusions)
- Added Cloax privacy sandbox, App Lock, Dual Apps, and Per-App GPU & CPU spoofing
- Added Override mock location restriction toggle under Developer options (Location) while keeping internal GNSS HAL intact

### System, Performance & Device (POCO F7 / onyx)
- Initial ZeroOne OS 17 release built on LineageOS 24.0 (Android 17) with Pixel GMS included
- SurfaceFlinger GPU floor & early QTI perf HAL wakeup, CLO BoostFramework, ThermalBreak, ZeroEngine (game panel, CPU/GPU control, HeatGuard, bypass charging), Leica Camera, Dual-ALS auto-brightness, HyperOS haptics calibration, VoWiFi, and Debian Linux Terminal on Gunyah hypervisor
- Redesigned Settings, About Phone, and System Updater (`Updater`) in ZeroOne Material 3 Expressive UI with official build verification and `/data/zero_updates` A/B OTA support

## 2026-11-30

### Initial Bring-Up
- ZeroOne OS on LineageOS 24.0 (Android 17), version 17 rolling release
- Rebranded Settings, About Phone, SystemUI, Updater, ThemePicker, and ZeroEngine to ZeroOne OS (`ro.zeroone.*`)
- Initial ZeroOne Hub with Play Integrity, Keybox manager, Boot animation picker, System animation styles, and in-app Changelog
