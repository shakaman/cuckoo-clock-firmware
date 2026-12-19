# cuckoo-clock-firmware

Release binaries for the **Coucou** owl cuckoo clock (ESP32-S3), used for its over-the-air updates.

This repository holds no source code: the firmware is built from a private repository and
published here automatically, one GitHub Release per version.

## Releases

Each release (tag `fw-X.Y`) contains two files:

| File | Content |
|---|---|
| `firmware.bin` | the application image for the ESP32-S3-DevKitC-1 N16R8 (16 MB flash, 8 MB PSRAM) |
| `version.json` | `{"version": "fw-X.Y", "url": "<link to firmware.bin>", "sha256": "<hash of firmware.bin>"}` |

Releases are created by a GitHub Action in the source repository when a `fw-*` tag is pushed.
Nothing should be uploaded here by hand.

## How the clock updates

- Every night at about 03:17 (local time), the clock reads
  `https://github.com/shakaman/cuckoo-clock-firmware/releases/latest/download/version.json`.
- If the version differs from the one it runs, it downloads `firmware.bin`, writes it to its
  spare app partition and reboots on it.
- **Rollback**: a new image must join Wi-Fi within 3 minutes of booting, otherwise the clock
  goes back to the previous image.
- Settings, Wi-Fi credentials and the alarm MP3 are kept across updates.
- A build flashed by hand over USB (version `dev`) is never replaced at night, only when
  "⟳ Vérifier" is pressed on the clock's settings page (`http://coucou.local/reglages`).

## Manual install

- **From the clock's web page**: settings page → "Installer un .bin", pick a `firmware.bin`
  from a release.
- **Over USB** (first install, or a clock that no longer boots):
  `esptool.py --chip esp32s3 write_flash 0x10000 firmware.bin`
  (the bootloader and partition table must already be in place: flash the full project once
  with PlatformIO otherwise).
