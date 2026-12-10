<!-- SPDX-License-Identifier: MIT -->

# `omamobile-device-redfin`

Device support package for the Google Pixel 5 (`redfin`, Snapdragon 765G, SM7250).

Version 0.2.0 holds what the first installed phone was given by hand on 2026-12-10, so a fresh image needs no hand provisioning beyond the owner's own firmware files (below). **Nothing in 0.2.0 has run on a phone as a package yet**: it was built and its tests pass on a laptop. What ran on the phone are the hand-made files it replaces; "Checked on the phone" below says which those are.

## Layout

| File(s) | Destination | Purpose |
|---|---|---|
| `src/reboot-to.c` | `/usr/bin/reboot-to` | Reboot with a reason (`reboot-to bootloader`). The same file as the Pixel 7 Pro's; `test/all` compares them |
| `10-omamobile-storage.rules` | `/usr/lib/udev/rules.d/` | The storage guard in Arch: no access to a whole-disk node of the main LUN, Android partitions hidden from desktop tools, and `/dev/disk/by-partlabel` links for every partition |
| `10-redfin-watchdog.conf` | `/usr/lib/systemd/system.conf.d/` | `RuntimeWatchdogSec=30s` on the SoC's watchdog |
| `omamobile-redfin.tmpfiles` | `/usr/lib/tmpfiles.d/omamobile-redfin.conf` | `/var/lib/rmtfs/{modemst1,modemst2,fsg,fsc}`, links to the partitions of those names |
| `10-redfin-rmtfs.conf` | `rmtfs.service.d/10-redfin.conf` | rmtfs waits for those four partitions (systemd device units) and does not start without them |
| `redfin-firmware`, `omamobile-redfin-firmware.service` | `/usr/lib/omamobile/`, systemd | Mounts the running slot's modem firmware partition read-only on `/run/modem-fw`, and sets `firmware_class.path` to one directory of links (`/run/omamobile/firmware`) |
| `10-redfin-firmware-path.conf` | `pd-mapper.service.d/`, `tqftpserv.service.d/` | Both start after the firmware path is set |
| `redfin-modem-start`, `omamobile-redfin-modem.service` | `/usr/lib/omamobile/`, systemd | Starts the modem's remote processor once per boot; Wi-Fi runs inside the modem |
| `redfin-clock`, `omamobile-redfin-clock.service` | `/usr/lib/omamobile/`, systemd (`sysinit.target`) | Carries the wall clock across reboots |
| `20-usb-gadget.network`, `10-omamobile-usb.conf`, `sshd-omamobile.conf`, `sshd.sysusers`, `omamobile-mirrorlist` | systemd-networkd, NetworkManager, sshd, pacman | USB networking (`172.16.42.1`), key-only SSH, the `[omamobile]` channel (as in 0.1.0) |

Enabled by the package (vendor `wants` links): `systemd-networkd`, `sshd`, `rmtfs`, `tqftpserv`, `pd-mapper`, `omamobile-redfin-firmware`, `omamobile-redfin-modem` and `omamobile-redfin-clock`. To keep the modem (and so Wi-Fi) off from the next boot, create `/etc/omamobile/redfin-modem-disable`.

Depends on `qrtr`, `rmtfs`, `tqftpserv` and `pd-mapper` (the modem's userspace, all in `packages/`), and on `mesa` and `vulkan-freedreno` (the Adreno 620's drivers; "Graphics" below).

## Why `/dev/disk/by-partlabel` had no links for `sda`

udev's own rule makes those links from `ID_PART_ENTRY_NAME`, which its `blkid` builtin fills in. For a partition, libblkid reads the name from the partition table, and to do that it opens the **whole-disk node**. The initramfs's storage guard removes `/dev/sda` on purpose, so that nothing can write across partitions, and udev never creates device nodes. libblkid then finds no disk, sets none of the `ID_PART_ENTRY_*` properties, and every partition of the main LUN (`boot_b`, `modem_b`, `persist`, `userdata`) went without a link. The other LUNs keep their disk nodes, read-only, which is why `modemst1` and `fsg` (on `sdf`) had links all along.

The kernel reports each partition's GPT name itself, as `PARTNAME` in the uevent, with no disk node needed. The rule here makes the link from that. It gives no access the partition did not have: the guard's read-only flags and the missing `/dev/sda` are untouched. [I] This follows from reading `initramfs/init`, udev's `60-persistent-storage.rules` and libblkid's partition probing; `udevadm verify` accepts the rule, and it has not run on the phone.

## The modem start

The modem asks for three services the moment it starts, over QRTR: its file system (`rmtfs`, service 14), its protection-domain maps (`pd-mapper`, 64) and its files (`tqftpserv`, 4096). The hand-made unit waited two seconds and hoped. On 2026-12-10 the modem was started while rmtfs had no partitions to serve, crashed, and the kernel restarted it 16 times.

`redfin-modem-start` now does this, in order, and its header says the same:

1. **A hang marker** (`/var/lib/omamobile/redfin-modem-bringup-started`), written and synced before the hardware is touched and removed when the start has finished either way. A boot that finds it leaves the modem off; `/usr/lib/omamobile/redfin-modem-start --retry` clears it.
2. **rmtfs's four links each lead to a read-only partition.** Linux never writes the modem's NV partitions: `rmtfs.service` runs with `-r` (every modem write stays in RAM) and refuses a partition that is not read-only, and this script checks again.
3. **`modem.mdt` is under the firmware path.**
4. **The three services are registered with QRTR**, asked with `qrtr-lookup` once a second for up to 60 s. No fixed delay; without all three the modem is not started.
5. **Crash recovery is off during the start** (`recovery` in the remote processor's sysfs), so a modem that crashes stays down, and it is put back to what it was once the modem has stayed in `running` for 15 s.

The unit runs once per boot and has no `Restart=`. After a failure, read the log (`journalctl -b -u omamobile-redfin-modem`) and reboot.

## Firmware

Three programs look for files, each in its own way: the kernel (`firmware_class.path`, then `/usr/lib/firmware/updates`, then `/usr/lib/firmware`), `tqftpserv` (the same three), and `pd-mapper` (`firmware_class.path` if it is a directory, else `/usr/lib/firmware` alone). `redfin-firmware` points `firmware_class.path` at `/run/omamobile/firmware` and links two things into it: the entries of the modem partition's `image/` directory, and every `*.jsn` map under `/usr/lib/firmware` and `/usr/lib/firmware/updates`. Everything else is found in `/usr/lib/firmware/updates` with no link.

The files themselves are Google's and Qualcomm's and are never in this repository or in the package. Stage them from your own factory image, on the laptop:

```sh
tools/extract-vendor-firmware -d redfin -l <linux-firmware tree> -o out/vendor-firmware redfin-<build>-factory-<hash>.zip
tar -C out/vendor-firmware -cf - usr | tools/phone-ssh 'tar -C / -xf -'
```

`-l` gives the three files that must come from linux-firmware instead: `qcom/a650_sqe.fw` (the vendor's microcode is version 0x093 and the kernel refuses anything before 0x095), `qcom/a650_gmu.bin`, and `ath10k/WCN3990/hw1.0/firmware-5.bin`. They are staged uncompressed, because this kernel is built without `CONFIG_FW_LOADER_COMPRESS` and so cannot read the `.zst` files of the `linux-firmware-*` packages. The tool's header lists every file and the name it gets.

The modem's own firmware is not in the factory image's vendor partition. It is read from the phone's `modem_a` or `modem_b` partition, whichever slot is running.

## Graphics

`[omamobile]`'s Mesa was built for Mali GPUs only, so on this phone Hyprland stopped at `eglInitialize`. `packages/mesa` 1:26.2.4-1.5 adds Gallium freedreno and the `vulkan-freedreno` split (Turnip), and this package depends on both names. A root image built from a repository that holds Mesa 1.5 needs nothing by hand.

The first installed phone runs Arch Linux ARM's own `mesa`, `vulkan-freedreno` and `vulkan-mesa-implicit-layers` instead (installed by hand, with an `IgnorePkg` line in `/etc/pacman.conf`). They satisfy this package's dependencies, and nothing here changes them. To move that phone to `[omamobile]`'s build once its repository has 1.5: remove the three names from `IgnorePkg`, then `pacman -S omamobile/mesa omamobile/vulkan-freedreno omamobile/vulkan-mesa-implicit-layers` (a downgrade from Arch Linux ARM's newer version, which pacman asks about), and restart the session.

## Moving the hand-provisioned phone to this package

Installing the package removes the hand-made copies it replaces, and only those: `/etc/systemd/system/redfin-{firmware,modem}.service` with their `wants` links, `/usr/local/sbin/redfin-{firmware,modem-start}`, and `/etc/systemd/system.conf.d/10-redfin-watchdog.conf` if it holds exactly the hand-written setting. It stops and starts nothing: a running modem stays up, and the package's units take over at the next boot. The firmware files injected into `/usr/lib/firmware` of the first image, and the links there into `/run/modem-fw`, stay and keep working (the mount point is the same); a fresh image has the staged tree under `/usr/lib/firmware/updates` instead.

## Not in this package

- **Display scale.** A new user's scale is seeded by `omamobile-setup-user` (`omamobile-shell`), which gives the Pixel 5 `2.25`: 1080x2340 becomes 480x1040 logical, the reference phone's size. The first installed phone was set up before that and keeps the scale it has until it is changed in `~/.config/hypr/monitors.lua` (`local omarchy_monitor_scale = 2.25`).
- **GPU frequency rules.** The msm driver's default devfreq governor is already `simple_ondemand`, and there are no load or temperature measurements from this phone to justify a floor or a cap.
- **Charger, battery gauge, sound, Bluetooth, cellular, suspend:** kernel work that is not done.

## Checked on the phone, and not

Checked by hand on 2026-12-10 (kernel `7.3.0-rc6-omamobile-push1-gf0245f95cc58-dirty`), with the hand-made files this package replaces: the modem starts with rmtfs (read-only), tqftpserv and pd-mapper running and `wlan0` appears; the modem partition mounts read-only; `RuntimeWatchdogSec=30s` is accepted; freedreno renders the session.

Not run on a phone: this package as built; the `by-partlabel` rule; rmtfs's wait on the device units; the firmware link directory and `firmware_class.path` (the hand-made setup linked the files into `/usr/lib/firmware` instead); the QRTR wait, the hang marker and the recovery switch in `redfin-modem-start`; `redfin-clock`; `reboot-to`; Mesa 1.5's freedreno.
