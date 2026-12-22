# yocto-ab-ota
A minimal Yocto-based Embedded Linux image with A/B partition OTA updates and automatic rollback, plus a small MQTT client and REST endpoint on the device.  Status: Version 0.1 in progress. Nothing below is verified yet. See the roadmap and the limitations.

## Goal
 
A device boots a Yocto image from slot A. An update bundle is installed to slot B, the device reboots into B, and if B does not come up healthy, it falls back to A automatically. The device publishes its status over MQTT and exposes the same status through a small REST API.
 
The project is a learning and demonstration project. It is not a production system.
 
## Hardware
 
| Part | Model | Notes |
|---|---|---|
| Board | [Raspberry Pi 4 / Compute Module 4 - enter exact model] | Target for the Yocto image |
| Storage | microSD or eMMC [enter] | Needs space for two root partitions plus a data partition |
| Fallback | QEMU (qemuarm64) | For development without hardware |
 
## Software
 
- Build system: Yocto Project (release [enter, e.g. Scarthgap]), BitBake, own layer `meta-ab-ota`
- OTA framework: [RAUC or Mender - decision pending], A/B root partitions with rollback
- Bootloader: U-Boot [to be checked: boot slot handover and boot counter]
- Messaging: MQTT client (Mosquitto client library or similar) publishing device status
- REST: small HTTP service (language to be decided) returning version, active slot and uptime
- CI: GitLab CI or GitHub Actions for build checks [optional]
 
## Quick start
 
To be added once milestone 1 is done.
 
## Roadmap
 
- [X] Milestone 0: Set up the Yocto build host, build and boot a minimal image (QEMU first)
- [ ] Milestone 1: Boot the image on the real board
- [ ] Milestone 2: Partition layout and bootloader setup for A/B slots
- [ ] Milestone 3: OTA framework integrated, first update installed from bundle
- [ ] Milestone 4: Rollback tested (failed update falls back to the previous slot)
- [ ] Milestone 5: MQTT status publishing
- [ ] Milestone 6: REST endpoint for version and active slot
- [ ] Milestone 7: Document the update flow with logs and a short demo
 
## Limitations
 
- Not started as a verified build yet. Every point in the roadmap is open.
- Security is out of scope for version 0.1. Bundle signing and secure boot are not part of the first version and would be a later extension.
- Tested hardware will be limited to the board listed above.
 
## Project structure
 
```
meta-ab-ota/    Yocto layer (recipes, image definition, configuration)
docs/           Notes, partition layout, update flow, logs
scripts/        Helper scripts for building and flashing
```
 
## Notes
 
This is a personal project. It reuses ideas from my professional Yocto work but contains no employer code or data.
 
## License
 
MIT, see LICENSE.

