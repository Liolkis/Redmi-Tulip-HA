# Advanced: USB host without sourcing VBUS

[Home](../README.md) | [Installation](installation.md) | [Operations](operations.md)

**Read this before touching the wiring.** The reference device originally operated as USB peripheral. The project separated USB data role (host) from the phone's VBUS power source. This document describes a measured experimental topology, not a certified accessory design. An original/intermediate OTG boot image may source power. An updated or fallback image may not retain the safeguard. No software check can guarantee safe isolation during every reset or electrical fault.

## 1. What was built

The reference used a modified mainline-derived Linux 7.2.15-sdm660 source, with the exact config saved in [kernel/config-7.2.15-sdm660-tulip-otg1](../kernel/config-7.2.15-sdm660-tulip-otg1). The source patch incorporates a PM660 regulator compatibility change, removal of duplicated charger OTG software-select configuration, the USB OTG data role and the two disabled device-tree nodes. The public patch deliberately omits the intermediate enabled test mode. This final source-level combination reproduces the intended node statuses; **it has not been built and boot-tested from this public draft**. The tested implementation built the intermediate source and applied a final disabled-node DTB edit, then verified the packed image. This distinction matters.

Source: [sdm660-mainline/linux tag v7.2.15-sdm660](https://github.com/sdm660-mainline/linux/tree/v7.2.15-sdm660). The reference source tarball SHA-256 was `a47b8a86790682be8fc253b673b7f5015fa096e1d5ff61cf38031bfddfaf9d3c` (266,272,479 bytes); independently verify the intended tag/commit rather than download an unknown mirror. The patch comments preserve upstream contributor attribution; see [license notes](../LICENSE-NOTICE.md).

### Offline build (on Linux workstation, not the phone)

Use a known clean source tree and toolchain with LLVM/Clang, make, bc, flex, bison, libssl-dev, libelf-dev, pahole, zstd, cpio, kmod, dtc/fdtget/fdtput, Android mkbootimg/unpack_bootimg. Install appropriate packages for your build distro. Preserve the running device's own `/proc/config.gz`, original boot image, original module tree and matching initramfs. Never expose or distribute an initramfs from a live installation without reviewing embedded keys and root identifiers.

```sh
# Set these to paths to your new, verified source tree and this draft.
REPO=/path/to/redmi-tulip-home-assistant
cd /path/to/linux-7.2.15-sdm660
patch --dry-run -p1 < "$REPO/kernel/0001-tulip-otg1.patch"
# Unless every hunk applies cleanly, stop.
patch -p1 < "$REPO/kernel/0001-tulip-otg1.patch"
cp "$REPO/kernel/config-7.2.15-sdm660-tulip-otg1" .config
make ARCH=arm64 LLVM=1 olddefconfig
make -j8 ARCH=arm64 LLVM=1 Image.gz qcom/sdm636-xiaomi-tulip.dtb modules
cat include/config/kernel.release
# Expected 7.2.15-sdm660-tulip-otg1; do not assume if different.
make ARCH=arm64 LLVM=1 INSTALL_MOD_PATH="$PWD/../modules-tulip" modules_install
```

Check module format and BTF compatibility. `MODULE_ALLOW_BTF_MISMATCH` must **not** be enabled to hide incompatibility. The reference built 775 matching modules, including CP210x. Archive the matching release directory (exclude the build/source links) and compute a SHA-256. Verify the archive before deployment. Preserve older kernel modules separately; **never overwrite a different release's module tree**.

Verify the built DTB:

```sh
DTB=arch/arm64/boot/dts/qcom/sdm636-xiaomi-tulip.dtb
fdtget -t s "$DTB" /soc@0/spmi@800f000/pmic@0/usb-vbus-regulator@1100 status
fdtget -t s "$DTB" /tulip-usb-vbus-test status
# Both must be disabled.
fdtget -t s "$DTB" /soc@0/usb@a8f8800/usb@a800000 dr_mode
fdtget -t s "$DTB" /soc@0/usb@a8f8800/usb@a800000 role-switch-default-mode
# otg; peripheral
```

If either disabled check fails, stop. The historical verified DTB was made by setting **both** statuses to disabled with `fdtput`; do not use any older VBUS-enabled DTB. Power never depends solely on a kernel release string.

### Installation-specific boot image and initramfs

The tested image was Android boot header v0, page size 4096, kernel = compressed Image.gz concatenated with the verified DTB. The root command line and boot UUID came from that installation's original Nura boot image. Do not copy someone else's boot image. Use your own `unpack_bootimg --boot_img boot.img --out original` (verify the installed tool's syntax); inspect the original mkbootimg reconstruction arguments (the reference used `--format=mkbootimg`). Preserve them, including page size, version, base, offsets, cmdline, ramdisk and device-specific root selection.

The original initramfs in the reference was zstd-packed newc CPIO. It contained early-boot modules and `/usr/lib/modules/initramfs.load`. Merely swapping Image.gz while keeping mismatched modules caused failures. Rebuild the initramfs using the distro's supported mkinitfs tooling for the matching custom kernel **if supported**. Otherwise, a qualified operator needs to unpack a private copy and inspect the actual CPIO file list, replace the old release's early-boot modules and metadata with the equivalent matching new-release modules from the staged installation, preserve ownership/modes, loading list, symlinks, root UUID and unrelated files, omit from the load list drivers now built into the kernel (reference: qcom_smbx), and repack using the same compression and CPIO format. Verify the new archive contents and that required storage, firmware and USB paths are present. Do not unpack arbitrary CPIO archives as root.

The reference manually replaced 31 files/modules and metadata in the original initramfs, then repacked it with zstd; matching kernel and ramdisk were repacked with mkbootimg. The original boot header had unused second_addr bytes at 28–31 that the version of mkbootimg changed; these were restored from the verified original only after confirming header version and byte-for-byte reconstruction of the unmodified baseline. **Do not blindly patch boot header offsets**. The exact universal initramfs-rebuild or repack script is intentionally not supplied: it depends on your actual original image and distro version. Check generated boot size against the actual boot partition and unpack again to compare the concatenated kernel and ramdisk, headers and original command line. Record SHA-256. A successful build alone is not proof of bootability.

### Temporary boot and deployment

Before flash, copy the new validated modules archive to the phone while it runs the original system, verify its digest and extract only into the new release directory under `/lib/modules/`, preserving ownership/mode. Stop if that directory exists or files do not match. Keep the original module directory. The reference used a separate tar file with 775 modules and root-owned installation.

Disconnect the experimental Y cable and all external USB power sources before entering bootloader mode, using only a normal data cable to the PC. Back up the original boot and verify Fastboot's exact one-device identity. Use **temporary boot** of YOUR generated image first (`fastboot boot <YOUR_SINK_ONLY_BOOT_IMAGE>`). Confirm console, storage, Wi-Fi, Docker, no module format/BTF errors, both DT statuses physically on the running device, and absence of the diagnostic source-control interface. Disconnect PC cable; verify electrically that VBUS is not sourced in each tested mode. No Y cable during the temporary boot: a reboot falls back to the original flashed image.

Only after temporary verification and the owner's explicit approval, with the Y cable still disconnected, the reference wrote ONLY the boot partition (`fastboot -s <VERIFIED_SERIAL> flash boot <YOUR_SINK_ONLY_BOOT_IMAGE>`). Do not flash userdata/vbmeta again for this step. After normal reboot, verify the same electrical/software checks again before considering any power arrangement.

Read-only checks on the phone:

```sh
uname -r
tr -d '\000' </sys/firmware/devicetree/base/soc@0/spmi@800f000/pmic@0/usb-vbus-regulator@1100/status; echo
tr -d '\000' </sys/firmware/devicetree/base/tulip-usb-vbus-test/status; echo
test ! -e /sys/bus/platform/devices/tulip-usb-vbus-test/state
cat /sys/class/usb_role/*/role
systemctl --failed --no-pager
```

Before enabling host role, independently verify both statuses and the missing test interface. If the role path differs, inspect and stop (do not guess). The included guarded [tulip-ensure-host](../scripts/tulip-ensure-host) is specific to the tested release and DT layout. It must not be used to bypass a physical electrical review.

## 2. External power: reference topology, NOT a build-ready certified design

The **initial reference experiment (before 2026-12-28)** used a regulated nominal 5 V source, a series SR240 Schottky diode in the charger's positive branch (anode to source, marked cathode to shared load), shared ground, D+/D- only between phone and Sonoff. Charger data lines were disconnected and individually insulated. The source diode protects against reverse current into the charger, **not** against two sources fighting on the phone/dongle rail.

```text
             single regulated 5 V supply
                         |
             reverse-current diode (source branch)
                         |
                  shared 5 V rail
                   /            \
              phone VBUS        Sonoff VBUS
             phone D+/D- <----> Sonoff D+/D-
                   common GND to source
```

This is a conceptual topology, not a pinout or wiring instruction. A qualified operator must identify connectors/pins from their own hardware (orientation matters), verify polarity, insulation, shorts, a suitable current limit/fuse and hardware isolation/reverse-current behavior, and use a regulated source under known loads. Never use an elevated QC/PD or arbitrary boost voltage to compensate for diode drop; do not bypass the diode, charger protection or AICL; do not cut/replace the lithium battery. Do not attach an external power source to a phone sourcing VBUS. Never attach the PC while the shared Y power is active. When any part is uncertain, use the conventional charger-only configuration or purpose-designed alternative instead.

The original diode-equipped prototype exhibited significant voltage drop (~4.62 V at the meter with the phone, ~4.53 V reported by the phone). The PM660 charger reduced input current to roughly 0.2–0.3 A through AICL; this limits power margin and is not a recommendation to force current higher. It was able to charge with Sonoff + HA under observed light load, but reliable long-term power margin and safe fault isolation are not established. The exact manufacturer characteristics should be independently verified ([SR240 datasheet family](https://www.hygroup.com.tw/upfiles/ADUpload/all_/SR220%20THRU%20SR2100%28DO-15%29.pdf), [Sonoff hardware specification](https://dongle.sonoff.tech/guide/zbdongle-p/hardware_specification-2/)).

Before any combined operation, verify with an isolated, separate load and a suitable power meter, without the phone attached. Use proper guarded measurement leads; do not probe arbitrary USB pins live. Check unloaded and loaded voltage, maximum expected load, polarity and temperature. A lamp alone is not a quantitative load test. Observe VBUS with no external supply during boot and host mode; a regular multimeter may miss a transient. A qualified electrical review is required to establish safety beyond the observed conditions. If the protection cannot be verified, do not connect the custom power circuit.

After individually verified hardware and software tests, supervised operation should confirm both data communication and adequate charging with the actual expected load. Watch for unusual heat, odour, battery swelling, excessive voltage or instability; disconnect if observed. Do not leave an experimental assembly or old battery unattended based on this guide.

### 2026-12-28 update: reference cable without SR240

The owner removed the added series SR240 diode from the reference Y cable on 2026-12-28, following a negative battery-energy balance with the charger still connected. The modified **sink-only Linux kernel was unchanged**. This describes an observed single-device experiment, not an instruction to bypass protection.

The current reference cable uses one original nominal 5 V Xiaomi charger and a common VBUS/GND rail shared by the phone and Sonoff. The USB data pair remains between phone and dongle; the charger data lines remain disconnected. Unlike the preceding diagram, the positive charger branch no longer includes the series SR240. That change removes the independent diode-based block against reverse current into the charger. The diode did not itself isolate the phone from the dongle.

Measured/observed before and after (different measurement points and operating states):

| Condition | USB input / battery outcome |
| --- | --- |
| With SR240, morning incident | PM660 input limit ~150 mA; battery fell from 97% to 69% despite charger detected |
| Separate DC-DC source, old Y path | 4.97 V before the cable, 4.51–4.52 V after the diode/cable path; ~0.45 V total path loss, not an isolated diode Vf measurement |
| After removing SR240, meter at Y output | 5.10 V unloaded, 4.84 V with phone attached |
| After removal, phone + Sonoff + HA | PM660 ~4.67 V, ~483 mA input, ~500 mA limit; battery +329 mA at 88%, ~28°C |
| Later at full indicated capacity | Transition from Charging at 100% to Full, ~+1.953 mA indicated battery current (near zero), ~29°C; HA reachable and Sonoff detected |

A subsequent observed charger interruption on 2026-12-29 removed external power and the USB dongle together; the phone remained running on its battery, HA remained reachable and both power and the dongle were subsequently detected. These observations establish improved charging in the observed conditions, but not the sole cause, automatic resumption after an extended Full state, or safe/continuous long-term operation. At Full, the PM660 driver may return zero for unsampled input voltage/current even while ONLINE=1; do not interpret those numbers as a physical measurement.

**Important:** software VBUS suppression applies to the tested running kernel, not necessarily bootloader/firmware, early boot, fallback images, crashes or faults. Transient VBUS sourcing and reverse-current behavior have not been independently measured. Do not copy the diode-free configuration as a certified design, leave experimental wiring unattended, increase supply voltage, force current, disable AICL, or perform a reboot with the experimental cable attached. Qualified electrical review and a verified hardware isolation solution are required before combined operation; default to ordinary charger-only operation if uncertain. No claim is made that the charger or phone has independently verified reverse-current protection.

## 3. Upgrade risk

On the reference device, `/usr/share/deviceinfo/device-xiaomi-tulip` contained `deviceinfo_flash_kernel_on_update="true"`. No active automatic package-update timer or cron was found at the check. A later manual package upgrade can still replace the custom boot image or matching files. The old and custom test variants share a kernel release string, so check both node statuses and the source-control interface, not just `uname -r`.

Before updating, disconnect the custom Y cable, make a private recovery set, verify licensing/source pairing for any redistributed artifacts, and plan a supervised test. Keep non-kernel security maintenance separate, rather than blindly freezing all packages. Read [deviceinfo documentation](https://docs.nura.eco/pmaports/main/packaging/device-packages/deviceinfo-reference.html). Hardware and software safety checks must be repeated after any boot/kernel changes.
