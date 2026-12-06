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
