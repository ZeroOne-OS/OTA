## 2026-12-20

*Changes since the 19 December OTA release.*

### Audio (POCO F7 / `onyx`)
- **Speaker calibration on CN units**: Fixed the factory speaker calibration being ignored on units with **SIA91xx** amps. Their calibration file is shorter than PAL expected, so it was rejected and every speaker session got default values, with the temperature reference and coefficient left at 0. The measured values are now read the same way stock HyperOS reads them.
- **Speaker crackling at high volume on CN units**: Added the **SIA91xx speaker monitor** from stock HyperOS. While the speaker plays, it reads the battery voltage every 10 seconds and lowers the amp output step by step as the battery sags (100% down to 63%), to reduce crackling when loud audio pulls the battery voltage down. It only runs on SIA91xx units; Awinic units are unchanged.
- **Analog USB-C earphones and adapters work again**: on the 6.12 kernel the audio switch never moved to the earphone path, so a USB-C to 3.5 mm adapter was not detected and sound stayed on the speaker.
- **LHDC 5.0**: Addressed LHDC playing no sound over the DSP encoder. The offload now sends the channel split mode the way the upstream port does.

### Recovery & Updater
- **Clear install errors in ZeroOne Recovery**: a failed install now shows a status card with the reason and a "What to do" line, instead of a raw `status 1` error. During sideload or an install from internal storage, the card shows the current step, the overall percentage, a progress bar and the elapsed time.
- **Real install progress in recovery**: the progress bar now moves as the update is written, instead of sitting at the start of each step and then jumping to the end.
- **Updater checks local packages at import**: a local zip is now checked when you pick it (a valid A/B OTA, made for this device and not older than the installed build), so a damaged or partial download is rejected up front instead of failing part way through. More install errors now get a plain explanation.
- **About phone → System updates**: opens the Updater directly from About phone.

### SystemUI & Lock Screen
- **Live charging info on the lock screen**: the charging line now shows the real current and battery voltage while charging, instead of the charger's fixed rated values.
- **Device controls without unlocking**: "Use device controls without unlocking" now works with the customizable lock screen; controls that need authentication still ask for it.
- **Tap to wake on pulsing notifications**: a tap on a notification that lights up the screen now wakes the device reliably (before, often only the power key worked).
- **Notification haptics**: tapping a notification plays a click, and expanding or collapsing one plays a tick. The system Touch feedback setting still applies.
- **Dynamic Island**: removed the dark corner squares around the media, screen record, live score, flashlight, stopwatch, alarm and ongoing popup cards.

### Haptics & Touch
- **Stronger keyboard haptics**: keyboard taps now vibrate at the same strength as other taps (they were played at medium intensity).
- **Glove mode**: the **High touch sensitivity** switch now really turns on glove detection; before, the touch firmware received the command but kept the glove module disabled.

### ZeroEngine & System Services
- **zeroengined**: ZeroEngine's kernel writes (game thermal loop, CPU/GPU caps, thermal scenario, KProfiles) now run in a separate Rust daemon. If the ZeroEngine app stops during a game, the caps are restored right away instead of staying until the app starts again. Each game session is logged for future tuning.
- **Device daemons and HALs rewritten in Rust**: thermalbreak, gameaffinity and the light, vibrator, touch, micharge and hypsys services now run as memory-safe Rust ports with the same behaviour as before, and crashes are logged with their reason.
- **Play Integrity**: fixed the daily fingerprint refresh and RKP renewal check no longer running, because a job left by the old standalone Hub app blocked the new one.

### Apps
- **ReVanced update guard**: while ReVanced is on, store updates for YouTube and YouTube Music are refused, so an update no longer silently turns ReVanced off. The guard is a switch in **ZeroOne Hub → ReVanced**; ADB installs always go through.
- **Dual Apps**: clones now get the runtime permissions the original app already has, instead of asking for each one again.
- **Zero App Suite in 20 languages**: Phone, Messages, Contacts and Gallery are now translated into Arabic, German, Spanish, French, Hindi, Italian, Japanese, Korean, Malay, Dutch, Polish, Brazilian Portuguese, Russian, Thai, Turkish, Ukrainian, Vietnamese, and Simplified and Traditional Chinese. The default Messages quick replies now follow the system language.
- **ZeroOne Phone**: the speed dial hint no longer covers the digits on the in-call dialpad.
- **Zero Launcher**: long-press shortcut popups with many system shortcuts list them as rows while they fit half the screen, and the compact icon row now always fits the screen width instead of being cut off on both sides.

### Kernel & Platform
- **Kernel 6.12.122** with Qualcomm **KERNEL.PLATFORM.5.0.r1-21600**, plus security fixes in the Qualcomm modules (kgsl, qseecom, tz_log) and updated touch drivers.
- Synced with **LineageOS 24.0** (20 December).

### Known Issues
- On CN units (SIA91xx amps), **WhatsApp and other VoIP calls** can still crackle on the **earpiece** above 80% call volume; 80% and below is clean. The speaker and regular phone calls are not affected.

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
