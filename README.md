# F1 Sign – OTA firmware

This is the **public firmware distribution repository** for F1 Sign devices.

It contains compiled firmware binaries and the public update manifest consumed by devices. It does not contain the firmware source code.

## Repository contents

- `manifest.json` – current release metadata.
- `firmware/latest.bin` – stable URL for the latest production firmware binary.

## OTA endpoint

Devices should retrieve the manifest over HTTPS from:

`https://raw.githubusercontent.com/BradleyDeLar/f1-sign/main/manifest.json`

The manifest will identify the firmware version, target board, binary URL and SHA-256 checksum. A device should only install an update when the manifest marks a release as available, the target is compatible, and the downloaded binary passes checksum verification.

## Release status

No firmware release has been published yet. The manifest currently reports `available: false`; there is deliberately no placeholder firmware binary.

## Publishing a release

1. Build and test the firmware from the private [f1-sign-source](https://github.com/BradleyDeLar/f1-sign-source) repository.
2. Copy the compiled binary to `firmware/latest.bin`.
3. Calculate its SHA-256 checksum.
4. Update `manifest.json` with the release version, binary URL, checksum and release notes.
5. Commit both changes together.

Never publish source files, Wi-Fi credentials, MQTT credentials, private keys or signing secrets here.
