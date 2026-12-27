# Installation: ordinary Linux and Home Assistant first

[Home](../README.md) | [Advanced kernel and power](kernel-and-power.md) | [Operations](operations.md)

This guide has checkpoints rather than a one-click install. Run each step in the named environment. Values in angle brackets are placeholders to replace, not commands to paste unchanged. Do **not** enter credentials into chat or put them in files for sharing.

## 0. Identify and prepare

- Confirm **Redmi Note 6 Pro**, codename `tulip`, not another Redmi Note model. Back up Android data first, even if the device appears empty.
- Inspect battery condition. Use an ordinary charger and data cable. No OTG Y cable in these steps. Keep the matching stock recovery/firmware and a known-good data cable; the stock firmware restore was not tested in this project.
- Unlock using [Xiaomi's official procedure](https://www.mi.com/global/unlock/). This erases user data. Observe the allowance for sign-ins/waiting; don't bypass restrictions.
- Install official [Android platform tools](https://developer.android.com/tools/releases/platform-tools). In Fastboot mode (power off, Volume Down + Power), run:

```sh
fastboot devices
fastboot getvar product
fastboot getvar unlocked
fastboot getvar partition-size:boot
```

**Checkpoint:** one intended device, `product: tulip`, unlocked, expected boot size 64 MiB in the reference. If different, stop. Record your own device's identifiers privately.

## 1. Prepare Nura

Use [device wiki](https://wiki.nura.eco/wiki/Xiaomi_Redmi_Note_6_Pro_%28xiaomi-tulip%29) and [pmbootstrap installation](https://docs.nura.eco/pmbootstrap/main/installation.html). The historical tested tool was pmbootstrap 3.13.1 (systemd-edge, pmaports main, xiaomi-tulip, aarch64, console, systemd enabled). A different snapshot can change kernel, layout and commands; do not assume equivalence.

On Linux, prefer a supported host. On Windows, WSL2 Ubuntu was used; install with `wsl --install -d Ubuntu` and restart Windows if requested. Check `wsl --list --verbose` (version 2). Follow official guidance if loop devices/mounts fail; a native Linux host is an alternative. The reference needed WSL HNS recovery after Windows restarted; do not change unrelated network settings.

Inside Linux:

```sh
sudo apt-get update
sudo apt-get install kpartx git
mkdir -p ~/tulip-build
cd ~/tulip-build
git clone --depth 1 --branch 3.13.1 https://gitlab.nura.eco/nura/pmbootstrap.git
./pmbootstrap/pmbootstrap.py --version
mkdir -p ~/.config
./pmbootstrap/pmbootstrap.py -c ~/.config/pmbootstrap-tulip.cfg \
  -w ~/.local/var/pmbootstrap-tulip init --shallow-initial-clone
./pmbootstrap/pmbootstrap.py -c ~/.config/pmbootstrap-tulip.cfg \
  -w ~/.local/var/pmbootstrap-tulip status
```

Choose the device/channel/init values above, enable SSH according to the prompts and use your own unique credentials. Do not publish the work directory or files containing passwords/public-key identities. Verify the current upstream device support and tool version before proceeding.

### Build a temporary SD image

```sh
./pmbootstrap/pmbootstrap.py -c ~/.config/pmbootstrap-tulip.cfg \
  -w ~/.local/var/pmbootstrap-tulip install --no-sparse --no-split
```

Follow the tool's actual output for exported locations. In the reference, the disk image was under `$HOME/.local/var/pmbootstrap-tulip/chroot_native/home/pmos/rootfs/xiaomi-tulip.img` and the paired boot image under `chroot_rootfs_xiaomi-tulip/boot/boot.img`. Copy both into a new private directory with distinct names and compute your own `sha256sum`. Inspect the image partition table with `fdisk -l xiaomi-tulip.img`.

**Do not use the project author's images.** The boot command line/root identifiers and initramfs are specific to your image.

Use a trusted SD writer (the reference: [Rufus](https://rufus.ie/), raw/DD mode). Match the card by capacity, connection and physical identity, not a hardcoded drive letter/disk number. Writing the raw image destroys all data on that card. Verify the resulting GPT/Linux partitions; do not format them when Windows says it cannot read them. Eject safely.

Insert the card while the phone is off. Enter Fastboot with Volume Down + Power, reconnect a normal data cable and verify product and unlock again. Check the SHA of your own paired boot image. Temporarily boot; do not flash here:

```sh
fastboot boot boot.img
```

**Checkpoint:** Nura console appears. If it does not, disconnect and troubleshoot; do not replace the internal boot partition in an attempt to fix a temporary boot.

## 2. Establish SSH and Wi-Fi

Nura may expose a USB CDC NCM Ethernet interface with a default phone address of 172.16.42.1. On Windows, WSL2 may need [usbipd-win](https://learn.microsoft.com/en-us/windows/wsl/connect-usb); use its current installation guide and bind/attach only the verified USB device. Run `usbipd list` and identify the correct bus ID from the device listing. WSL must already be running. Do not attach storage devices or the Zigbee radio accidentally.

Inside Linux, inspect `ip -br link` and `ip -br addr`; only if the confirmed new USB network interface needs it, set its address with `sudo ip link set dev <USB_IFACE> up` and `sudo ip address add 172.16.42.2/24 dev <USB_IFACE>`. The reference used that subnet; verify it is correct and does not conflict locally.

Create a dedicated SSH key without overwriting an existing one. Verify the host fingerprint on the console. Use the actual Nura login username (the example uses `user`, the default chosen by this installation). Enter passwords locally.

```sh
ssh-keygen -t ed25519 -f ~/.ssh/tulip_server
ssh-copy-id -i ~/.ssh/tulip_server.pub user@172.16.42.1
ssh -i ~/.ssh/tulip_server user@172.16.42.1
findmnt -no SOURCE,FSTYPE /
findmnt -no SOURCE,FSTYPE /boot
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
uname -r
df -h /
```

**Checkpoint:** prove that root is the external SD card, not eMMC; reference root was `/dev/mmcblk2p2` but the names may differ. Do not assume the names are universal.

Configure Wi-Fi locally (on the phone):

```sh
nmcli device status
nmcli device wifi list --rescan yes
sudo nmcli --ask device wifi connect "YOUR_SSID"
nmcli device status
ip -br addr
```

Use the actual SSID. `--ask` lets you enter the passphrase at the prompt rather than in command history. Reserve the assigned LAN address in your router using the phone's stable Wi-Fi MAC. A 5 GHz BSSID pin helped in the tested setup but restricts roaming; only use it for proven association problems. Use your own BSSID privately and leave autoconnect enabled. Test SSH over Wi-Fi before unplugging USB. Retain the SSH key privately; do not disable host verification. A separate verified alias can distinguish SD and eMMC SSH keys.

## 3. Internal eMMC installation (optional; destructive)

SD is a safer trial. Internal installation replaces Android userdata and modifies vbmeta and boot. It is not necessary to proceed if the SD trial is sufficient. Back up all data, verify recovery files, power state, target and actual Nura device/flasher documentation. Explicitly decide to erase Android. Stop Home Assistant and shut down the SD system cleanly first; remove the SD card when off.

Historically, to build internal images using the same profile:

```sh
cd ~/tulip-build/pmbootstrap
./pmbootstrap.py -c ~/.config/pmbootstrap-tulip.cfg \
  -w ~/.local/var/pmbootstrap-tulip install --no-split --sparse --add docker,docker-systemd
./pmbootstrap.py -c ~/.config/pmbootstrap-tulip.cfg \
  -w ~/.local/var/pmbootstrap-tulip chroot --add android-tools-avbtool -- avbtool make_vbmeta_image --flags 2 --padding_size 4096 --output /home/pmos/rootfs/vbmeta-tulip.img
```

The above uses the recorded vbmeta method, which disables verification; confirm current device instructions and security consequences. If mount setup fails, shut down the **pmbootstrap build environment** and retry once after reviewing the error. Export three paired images (sparse userdata, boot.img and vbmeta-tulip.img) into a private directory. Generate a SHA256 manifest and re-check. Keep stock recovery files separately.

Connect only the intended tulip via normal data cable in Fastboot. Check `fastboot devices`, product, unlock status, partition sizes `userdata`, `boot`, `vbmeta`, battery and max-download-size. Reference: boot 64 MiB, vbmeta 64 KiB, userdata ~51.4 GiB. If different or uncertain, stop rather than apply these commands. Do not relock the bootloader.

**Destructive checkpoint: the following is a reference sequence, not a script to run blindly.** The example assumes you substituted your verified serial in all three commands, confirmed partition names against the device and chose to erase userdata. Use the device's official flasher workflow if it differs.

```sh
fastboot -s <VERIFIED_SERIAL> -S 256M flash userdata xiaomi-tulip-sparse.img
# STOP unless sending and writing succeed
fastboot -s <VERIFIED_SERIAL> flash vbmeta vbmeta-tulip.img
# STOP unless OKAY
fastboot -s <VERIFIED_SERIAL> flash boot boot.img
# STOP unless OKAY
fastboot -s <VERIFIED_SERIAL> reboot
```

Re-establish SSH and Wi-Fi using your new system's console/host key. Verify:

```sh
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -h /
cat /sys/block/loop0/loop/backing_file
```

Reference eMMC root was `/dev/loop0p2` ext4, backed by the verified userdata partition. The partition expanded automatically while the filesystem remained small. Only if the actual block device is verified to be the mounted ext4 root, the larger partition is already visible, and the backup is safe, use `sudo resize2fs <VERIFIED_EXT4_ROOT_DEVICE>`, then `sync` and `df -h /`. Never blindly repartition mmcblk devices or change a UUID. If the partition did not grow, stop and inspect the actual layout independently.

## 4. Home Assistant Container, ordinary charger

Follow [HA Container](https://www.home-assistant.io/installation/linux/) and your distro instructions. Ensure room for the image and database. On the tested Nura system:

```sh
sudo apk add docker docker-systemd
sudo systemctl enable --now docker
sudo systemctl status docker --no-pager
```

The reference used a host-network-only Docker setup. If Docker's default bridge fails, inspect the existing daemon configuration; do not replace an existing config or flush the firewall. The tested host-only configuration was `{"bridge":"none","iptables":false,"ip6tables":false,"ip-forward":false,"ip-masq":false,"log-driver":"local"}`. Only use this as a deliberate dedicated host-only design; it disables Docker's normal bridge networking. Validate with `dockerd --validate --config-file /etc/docker/daemon.json`. This is not appropriate for arbitrary Docker users.

Select a maintained HA image compatible with this host; record and pin its digest. Tested historical ARM64 digest for HA 2026.12.3: `sha256:fa89e5dd48140095bf5294949a4c8fdf5fd1bcf25bd2ef5b94638a68a140bbae`. The example below uses your chosen digest and local timezone.

```sh
HA_IMAGE='ghcr.io/home-assistant/home-assistant@sha256:REPLACE_WITH_VERIFIED_DIGEST'
sudo docker pull "$HA_IMAGE"
sudo install -d -m 755 /srv/homeassistant/config
sudo docker run -d --name homeassistant --pull=never --network=host \
  --restart=unless-stopped --stop-timeout 60 -e TZ=Etc/UTC \
  -v /srv/homeassistant/config:/config "$HA_IMAGE"
sudo docker ps
```

Do not create a duplicate container if this name or config directory is in use. Set the actual timezone if required. The container uses host networking, not a published Docker port. With an existing host firewall, restrict TCP 8123 access to your trusted LAN/interface; inspect and validate your actual nftables rules, then persist only the intended rule. Do not open the port to the internet. This rule must match your firewall table and input chain; do not blindly paste another person's subnet or flush the ruleset.

From a client on your LAN open `http://<PHONE_LAN_IP>:8123`. Complete onboarding privately or restore your own backup. Confirm that the dashboard works when the PC is unplugged, then perform a supervised graceful reboot with normal power. A working HTTP response is not enough to prove Zigbee or integration health.

**Checkpoint:** Linux and HA work without the PC; backup HA using [official backups](https://www.home-assistant.io/common-tasks/general/backups/). Keep the export and its recovery key separately, off-device and private.

At this point the simpler installation is complete. For the advanced wired coordinator/charging hardware, proceed to [kernel and power](kernel-and-power.md). Do not use any experimental Y cable with the original kernel.
