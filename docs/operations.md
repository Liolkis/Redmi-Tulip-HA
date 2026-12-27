# USB Zigbee setup, recovery and health checks

[Home](../README.md) | [Kernel & power](kernel-and-power.md)

These instructions assume you have already passed the advanced kernel AND electrical checkpoints. If not, stop. The original source-guard script and host unit are preserved; the second service/script is a **parameterized public draft**, syntax-checked separately, but not deployed on the reference phone. Review actual names and privileges. Do not run these example files against a production system until verified.

## 1. Prepare the ZHA container

After supervised hardware testing, identify the coordinator:

```sh
lsusb
ls -l /dev/serial/by-id/
cat /sys/class/usb_role/*/role
```

The tested Sonoff CC2652 presented USB ID `10c4:ea60` via CP210x and `ttyUSB0`; other devices may be different. The by-id filename is installation-specific. Use the actual character-device symlink, not a copied serial number. Keep the dongle and its network keys private.

Make a current [HA backup](https://www.home-assistant.io/common-tasks/general/backups/) and separate [ZHA backup](https://www.home-assistant.io/integrations/zha/#backups-and-migration) if applicable, save copies off device, keep emergency keys separately. If migrating an existing coordinator or network, follow official migration instructions; don't reset it without a backup and explicit decision.

Stop the ordinary HA container gracefully and review its config mount. Do not run two containers using the same config directory. Change the old container restart policy to `no` if it remains on disk; never enable a second competing startup mechanism. Create the new container in the existing trusted config directory with the actual adapter path and pinned tested image digest:

```sh
# Inspect, verify and set these values for YOUR installation.
SONOFF_BY_ID=/dev/serial/by-id/REPLACE_WITH_YOUR_ADAPTER
HA_IMAGE='ghcr.io/home-assistant/home-assistant@sha256:REPLACE_WITH_VERIFIED_DIGEST'
test -c "$SONOFF_BY_ID" || exit 1
# Only with current verified backups and correct old container:
sudo docker stop -t 60 homeassistant
sudo docker update --restart=no homeassistant
# Only when new name is unused and /srv/homeassistant/config is your verified config mount.
sudo docker create --name homeassistant-zigbee --pull=never \
  --network=host --restart=no --stop-timeout 60 -e TZ=Etc/UTC \
  -v /srv/homeassistant/config:/config \
  --device="$SONOFF_BY_ID:/dev/ttyUSB0:rwm" "$HA_IMAGE"
```

Use the actual config directory if it is different. No `--privileged`, no mapping all host devices. Confirm the config bind and one running HA instance. The historical container naming differed; the examples use neutral names.

## 2. Guarded startup

- `tulip-usb-host.service`: before Docker, checks exact custom kernel release and disabled DT statuses, refuses if source-control node exists, then sets the USB data role host.
- `tulip-ha-zigbee-autostart.service`: after Docker and host role, waits for the selected character device, guards against original container running or unexpected restart policy, starts the existing configured container and checks `ttyUSB0`.

Install script copies only after reviewing them. Use `sh -n` and check for conflicting existing files. The unit expects a private root-owned config file `/etc/tulip-ha.conf`. Set the example's placeholders; omit ORIGINAL_CONTAINER only if none remains. Confirm all conflicting containers are stopped. Use the verified absolute directory for the examples:

```sh
# From review copy (not blindly on a live server):
sh -n scripts/tulip-ensure-host
sh -n scripts/tulip-start-ha-zigbee
# If destinations do not exist; otherwise manually compare, back up and reconcile.
sudo install -m 755 scripts/tulip-ensure-host /usr/local/sbin/tulip-ensure-host
sudo install -m 755 scripts/tulip-start-ha-zigbee /usr/local/sbin/tulip-start-ha-zigbee
sudo install -m 644 systemd/tulip-usb-host.service /etc/systemd/system/
sudo install -m 644 systemd/tulip-ha-zigbee-autostart.service /etc/systemd/system/
sudo install -m 600 systemd/tulip-ha.conf.example /etc/tulip-ha.conf
sudoedit /etc/tulip-ha.conf
sudo systemd-analyze verify /etc/systemd/system/tulip-usb-host.service /etc/systemd/system/tulip-ha-zigbee-autostart.service
sudo systemctl daemon-reload
sudo systemctl enable tulip-usb-host.service tulip-ha-zigbee-autostart.service
```

No unattended start or reboot until you have verified the hardware, correct custom boot, guards and power conditions. With owner approval, start the services in a controlled trial or perform a supervised reboot. Plan the coordinator's power so it returns after the phone boots. Use `systemctl is-active`, actual device state and HA UI to confirm. If the guard exits 78, resolve the inconsistency instead of deleting the guard. If the original container exists but its config cannot be compared, stop.

Once HA starts, open Settings → Devices & services → Zigbee Home Automation. Choose the supported radio, its port and your intended existing/new network. Perform onboarding from the official ZHA UI, not unreviewed scripts. Pair one noncritical device first; verify a **physical response** and the reported state/event.

**Note:** these are oneshot services with `RemainAfterExit=yes`. Active (exited) means startup completed; it does not mean a continuous watchdog is monitoring the container or radio. The observed ZHA integration restored the tested short outages on its own. Do not claim automatic recovery from all failures.

## 3. Read-only diagnostics

```sh
date -Iseconds
uptime
uname -r
cat /sys/class/usb_role/*/role
ls -l /dev/serial/by-id/
systemctl is-active tulip-usb-host.service tulip-ha-zigbee-autostart.service docker.service
systemctl --failed --no-pager
sudo docker ps
free -m
df -h /
cat /sys/class/power_supply/qcom-battery/uevent
cat /sys/class/power_supply/pm660-charger/uevent
```

Interpret microvolts and microamps as 1/1,000,000 of a volt/amp. Temperature in this driver's observations is tenths °C. The reference battery sign was positive when charging and negative during observed discharge; verify on your driver. When the PM660 charger reports Full, its driver returns zero for input voltage/current **without sampling** (see [source](https://github.com/sdm660-mainline/linux/blob/v7.2.15-sdm660/drivers/power/supply/qcom_smbx.c#L586-L602)); treat these as unavailable, not a measured physical zero. One instantaneous positive/negative sample does not establish a trend. USB input power is not wall consumption.

A future passive health dashboard could graph battery %, temperature, signed current, uptime and coordinator availability. Include sample timestamps and stale/unavailable states; do not make HA automatically switch off its own shared-power outlet. Verify data from the actual host versus container first. This dashboard is not deployed or supplied.

## 4. Controlled acceptance tests

1. Confirm real control of two noncritical paired devices; record original state. Check battery condition, charger and backup before tests.
2. **Reboot:** cleanly stop HA, disconnect the custom Y arrangement as required for safety, reboot using the verified sink-only configuration and restore safe external power after the phone starts. Verify host guard, stable by-id, actual container, HTTP response and real Zigbee device response without manual start/pairing. If a failure occurs, stop and log it.
3. **Short radio outage:** only under supervision and after the battery has demonstrated that it can keep the phone alive, interrupt/restore the approved external power arrangement without changing wiring or rebooting the phone. Check that the radio is recognized and a physical Zigbee device responds again. Don't confuse a power-on light state with an actual command. Do not reconnect if the phone restarted into unverified firmware.
4. **Network recovery:** only when other network users and important services will not be disrupted, simulate a short approved interruption. Restore connectivity, allow the phone to reconnect and verify its assigned LAN address and physical device response. Do not needlessly interrupt essential equipment.
5. Restore initial light state. Don't extrapolate these short tests to full battery depletion, cold boots without power, extended outages or every USB re-enumeration case.

Logs:
```sh
journalctl -k -b --since=-30min -o short-iso --no-pager | grep -Ei 'USB disconnect|idVendor=10c4|cp210x.*(disconnected|attached)'
journalctl -b -u NetworkManager --since=-30min -o short-iso --no-pager
sudo journalctl -b -u tulip-usb-host.service -u tulip-ha-zigbee-autostart.service --no-pager
```

Redact serials, Wi-Fi names, local addresses, device names, network keys and user-specific paths before sharing logs. Don't share HA or ZHA backup exports.

## 5. Backup and maintenance

Keep your tested sink-only boot image, matching module archive, source tree/patches, build config, DTB, own initramfs, original boot retained separately, and startup scripts outside the phone. Generate `sha256sum` manifest and check all copies. Keep the current HA backup and ZHA network backup in separate private storage with recovery keys separate. Do not publish these artifacts as-is.

Do not run system/kernel updates with custom Y power attached. Confirm what the updater changes; rebuild and verify the corresponding kernel/modules/config if necessary. Check both disabled nodes and physical VBUS again before restoring any custom powered accessories. If restoration fails, use the device-specific recovery plan with all custom power disconnected; do not relock bootloader or indiscriminately overwrite partitions.
