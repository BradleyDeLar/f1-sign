# F1 Sign – OTA firmware

This is the **public firmware distribution repository** for F1 Sign devices.

It contains compiled firmware binaries and the public update manifest consumed by devices. It does not contain the firmware source code.

## Repository contents

- `manifest.json` – current release metadata.
- `firmware/latest.bin` – stable URL for the latest production firmware binary.

## OTA endpoint

Devices should retrieve the manifest over HTTPS from:

`https://raw.githubusercontent.com/BradleyDeLar/f1-sign/main/manifest.json`

The manifest identifies the firmware version, target board, minimum compatible installed version, binary URL and SHA-256 checksum. The ESP32-C3 checks `available`, validates board and version compatibility, downloads the HTTPS binary and verifies SHA-256 before installing. The manifest is checked every six hours.

## Release status

No firmware release has been published yet. The manifest currently reports `available: false`; there is deliberately no placeholder firmware binary.

## Publishing a release

1. Build and test the firmware from the private [f1-sign-source](https://github.com/BradleyDeLar/f1-sign-source) repository. Select an ESP32-C3 partition scheme that supports OTA (two application slots).
2. Copy the compiled `.bin` to `firmware/latest.bin`.
3. Calculate the SHA-256 checksum of that exact binary.
4. Update `manifest.json`: set `available` to `true`, set the new version, `board` to `ESP32-C3`, set `minimum_version` to the oldest installed firmware allowed to update directly (or `null` if unrestricted), set `firmware_url` to `https://raw.githubusercontent.com/BradleyDeLar/f1-sign/main/firmware/latest.bin`, and set `sha256` to the 64-character checksum.
5. Add release notes and commit the binary and manifest together.
6. Keep `available` set to `false` until a tested binary and matching checksum are ready.

Never publish source files, Wi-Fi credentials, MQTT credentials, private keys or signing secrets here. Also ensure the compiled firmware binary does not contain reusable credentials: binaries in this public repository can be downloaded and inspected by anyone.
