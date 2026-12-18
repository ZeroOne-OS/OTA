# ZeroOne OS 17 for POCO F7 (onyx): flashing guide

In the commands below, `<date>` is the build date (for example `20261203`), `<type>` is `OFFICIAL` or `UNOFFICIAL`, and `<hash>` is the short SHA-256 code at the end of the zip name. Use the exact file names from the build's download folder.

## Pre-installation

- Unlocked bootloader
- HyperOS 4 Global firmware (`OS4.0.2.0.XOLMIXM`) is already included in the ROM — no separate firmware flash is needed
- Pixel Google apps (GMS) are already included in the ROM — no separate GApps package is needed
- A PC with the latest Android platform-tools (`adb` and `fastboot`)

> **Recovery note:** Flashing with the included **ZeroOne recovery** (`adb sideload`) or the built-in **System Updater** is recommended. Installing via **OrangeFox (Ofox)** is also reported working, as long as you **do not switch A/B slots or modify partitions mid-flash** and let the flash finish normally before rebooting.

## First time installation (clean flash)

Coming from HyperOS, Evolution X, DerpFest, or any other ROM? Perform a clean flash.

1. Download all required files from the build's download folder:
   - `ZeroOne-v17-<date>-onyx-<type>-<hash>.zip`
   - `boot-<date>.img`, `dtbo-<date>.img`, `init_boot-<date>.img`, `vendor_boot-<date>.img`, `recovery-<date>.img`
2. Power off the device and boot into Fastboot mode: hold **Volume Down + Power** until `FASTBOOT` appears.
3. Flash the required partition images:
   ```
   fastboot flash boot boot-<date>.img
   fastboot flash dtbo dtbo-<date>.img
   fastboot flash init_boot init_boot-<date>.img
   fastboot flash vendor_boot vendor_boot-<date>.img
   fastboot flash recovery recovery-<date>.img
   ```
4. Reboot into recovery:
   ```
   fastboot reboot recovery
   ```
   If the device does not boot into recovery automatically: power off the device, then hold **Volume Up + Power** until the MI logo appears and release.

   > Touch input works in recovery on most devices. If touch does not respond, use Volume keys to navigate and Power to confirm.
5. In recovery, select **Factory Reset** → **Format data / factory reset**, and confirm.
   This removes encryption and wipes internal storage cleanly for first boot.
6. Return to the main menu, select **Apply Update** → **Apply from ADB**, then sideload the ROM:
   ```
   adb sideload ZeroOne-v17-<date>-onyx-<type>-<hash>.zip
   ```
   > The sideload progress may stop around 47% on the host PC — this is normal A/B sideload behavior.
7. Reboot to system.

## Updating from a previous ZeroOne OS 17 build (OTA / Dirty Flash)

1. Open **Settings → System → System updates**. When a newer build is published, tap **Download**, then **Install**, and **Reboot** once finished (recommended).
2. Alternatively, download the zip manually and install via **Local update** in the Updater app, via `adb sideload` in **ZeroOne recovery**, or via **OrangeFox (Ofox)** without formatting data (do not switch slots/partitions mid-flash).

The A/B update installs the ROM and included firmware atomically to the inactive slot while you continue using your phone. If anything fails to boot, the device automatically rolls back to the previous working slot.

## Verify your download (optional)

Verify all downloaded files against `SHA256SUMS` in the same download folder:

```
sha256sum -c SHA256SUMS
```
