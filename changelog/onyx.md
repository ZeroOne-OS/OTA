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
