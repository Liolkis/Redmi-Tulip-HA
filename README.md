# Turn a Redmi Note 6 Pro into a Home Assistant server

**Draft for review — experimental, not ready for unattended deployment.**

Reuse an old Redmi Note 6 Pro (codename **tulip**) as a small ARM64 Linux server. The reference build ran Nura (formerly postmarketOS), Docker and Home Assistant Container on the phone's internal eMMC, with a battery and an externally powered Sonoff Zigbee USB coordinator.

[Read in Lithuanian](README.lt.md) · [Installation](docs/installation.md) · [Kernel & safety](docs/kernel-and-power.md) · [Startup & recovery](docs/operations.md) · [Validation](docs/validation.md) · [Build provenance and review](docs/build-provenance.md)

## Start here

| Phase | Goal | Do not proceed until |
| --- | --- | --- |
| 0 | Identify the phone, save data and prepare a recovery path | Fastboot reports `tulip`; the battery is sound; backups are verified |
| 1 | Boot Linux temporarily from microSD | Linux root really is on the SD card, and SSH works |
| 2 | Install to internal eMMC (optional, destructive) | You accept the loss of Android/userdata, and verified device-specific images exist |
| 3 | Run Home Assistant with a normal charger and no special cable | The dashboard works across a reboot |
| 4 | Advanced: rebuild the sink-only OTG kernel | Temporary boot works, matching modules and both disabled VBUS nodes are verified |
| 5 | Advanced: test external USB power and Sonoff | Qualified electrical review, physical measurements, no competing sources, adequate voltage/current |
| 6 | Enable guarded startup, create HA and ZHA backups, test recovery | A real paired device responds after a supervised reboot and a short radio outage |

You can stop after phase 3. The advanced USB arrangement is not required for a useful HA server; a separately supported network coordinator is another possibility.

## Reference configuration

- Xiaomi Redmi Note 6 Pro, Snapdragon 636, ARM64, 4 GB RAM / 64 GB eMMC.
- Nura systemd edge, console only; base kernel 7.2.15-sdm660; custom release `7.2.15-sdm660-tulip-otg1`.
- Home Assistant Container 2026.12.3, Docker with host networking, no privileged container; ZHA + Sonoff Zigbee 3.0 USB Dongle Plus (CC2652, CP210x).
- The initial 5 V USB experiment used an SR240 Schottky diode and a sink-only device tree. On 2026-12-28 the reference owner removed that added diode and observed improved charging. The kernel remained unchanged. **This is an experimental observation, not a recommendation to remove reverse-current protection or an electrical guarantee.** The shared VBUS rail, boot-stage behavior and reverse-current risk remain important. See [the updated power notes](docs/kernel-and-power.md#2026-12-28-update-reference-cable-without-sr240).
- The observed system started automatically after a reboot and regained control of two paired lamps after three short power/radio/network interruption tests. One observed run reached about 20.5 hours with 100% indicated battery and about 30°C. These are limited test results, not long-term battery health or energy guarantees. See [validation](docs/validation.md).

## What is and is not included

- A step-by-step installation guide, an advanced kernel/power explanation, the source-level sink-only patch and matching kernel configuration, configurable example service files, and verification/recovery procedures.
- No prepared boot images, firmware ROMs, device-specific initramfs, private logs, credentials, network identifiers, HA/ZHA backup files or user data. Generate images for **your** installation; its root identifiers and initramfs are installation-specific.
- No automatic destructive installer. The kernel patch applies to an exact historical source tree; the public source-level combination of the patch and disabled nodes still needs a fresh test on hardware. The reference machine used the same modified source plus a final DTB edit.

## Requirements

A confirmed tulip phone with a healthy battery, a reliable data cable, a computer, an expendable microSD card and reader (16 GB was used), a stable local Wi-Fi network, official Xiaomi unlock capability and enough disk space for builds. A Linux build computer is preferred; the reference used Ubuntu under WSL2 on Windows 10 Pro. For the advanced USB route, electronics experience and suitable measurement/protection equipment are essential.

## Safety and support

Unlocking and flashing can permanently erase files or leave the phone unbootable. This is not an official Xiaomi, Nura or Home Assistant guide. Do not copy partitions, UUIDs, serial paths, network values, or power assumptions from a different phone. Never remove the original battery or use a direct battery-terminal power supply as part of this guide. A software setting does not guarantee isolation during firmware boot or faults. Stop if the battery is swollen, damaged, unusually hot, or the cable/charger behaves unexpectedly.

This is a historical reference, not a recommendation to deploy old packages on an internet-facing network. Review upstream support/security updates before choosing versions, and never blindly upgrade a kernel that safeguards your USB power arrangement.

Read [the operator/AI checklist](AGENTS.md) before modifying a device. Publication approval is still pending. Independent scripts use MIT, project documentation CC BY 4.0, and kernel-derived material retains upstream licensing; see [license notes](LICENSE-NOTICE.md).
