<!-- SPDX-License-Identifier: MIT -->

# `omamobile-device-redfin`

Device support package for the Google Pixel 5 (`redfin`, Snapdragon 765G, SM7250).

Version 0.2.0 holds what the first installed phone was given by hand on 2026-12-10, so a fresh image needs no hand provisioning beyond the owner's own firmware files (below). 0.2.0 was installed on that phone the same day and works: the modem, Wi-Fi, the firmware path and the `by-partlabel` links. Version 0.3.0 adds what the phone was then given by hand: the clock once the RTC registers, the Bluetooth address, sound, the charge log and cut-off, the choice between the kernel's and the userspace pd-mapper, no boot splash, and a stable Wi-Fi address. **Nothing new in 0.3.0 has run on a phone as a package yet**: it was built and its tests pass on a laptop. "Checked on the phone" below says what ran by hand.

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
| `60-omamobile-redfin-clock.rules`, `omamobile-redfin-clock-rtc.service` | `/usr/lib/udev/rules.d/`, systemd | Restores the clock again once the RTC has registered and set it back to 1970 ("The clock and the RTC") |
| `redfin-pd-mapper-needed`, `10-redfin-pd-mapper.conf` | `/usr/lib/omamobile/`, `pd-mapper.service.d/` | Starts the userspace pd-mapper only on a kernel whose own mapper does not serve this SoC ("pd-mapper") |
| `ucm2/conf.d/sm7250/Google-Pixel-5.conf`, `ucm2/Google/redfin/HiFi.conf` | `/usr/share/alsa/ucm2/conf.d/sm7250/Google Pixel 5.conf`, `/usr/share/alsa/ucm2/Google/redfin/` | UCM2 for the sound card. alsa-lib finds the first by the card's driver and long name, so its installed name has the spaces (the folder here has none) |
| `50-redfin-audio.conf` | `/usr/share/wireplumber/wireplumber.conf.d/` | Software volume only, and the microphone pinned to S16LE / 48 kHz |
| `redfin-audio-setup`, `omamobile-redfin-audio.service` | `/usr/lib/omamobile/`, systemd | Once per boot: the amplifiers at -20 dB (657) with their protection DSP bypassed, the RT5514 DSP firmware, the routes for plain `aplay`/`arecord`. Never fails the boot. Off switch: `/etc/omamobile/redfin-audio-disable` |
| `redfin-adsp-start`, `omamobile-redfin-adsp.service` | `/usr/lib/omamobile/`, systemd, **not enabled** | Starts the ADSP if the kernel has not. The kernel boots it itself (measured on the phone), so the unit is for a phone where it does not: `systemctl enable omamobile-redfin-adsp` |
| `redfin-bt-addr`, `omamobile-redfin-bt-addr.service` | `/usr/lib/omamobile/`, systemd | The Bluetooth controller comes up unconfigured at every boot; this gives it a locally administered address derived from the machine-id, with ten tries (the first at boot raced bluetoothd) |
| `redfin-charge-watch`, `omamobile-redfin-charge-watch.service` | `/usr/lib/omamobile/`, systemd | One line a minute to `/var/log/redfin-charge.log`, and USB input cut (`0` into the charger's `status`) above 4.46 V, above 45 C at the charger's sensor, or on a health of Overheat, Dead or "Unspecified failure". Input comes back once the battery is under 4.40 V, the sensor under 40 C and the health Good. The log is kept to its last 2000 lines |
| `20-omamobile-redfin-mac.conf` | `/usr/lib/NetworkManager/conf.d/` | `wifi.cloned-mac-address=stable`: ath10k finds no MAC address and picks a random one at every boot |
| `10-redfin-no-plymouth.conf` | `plymouth-start.service.d/` | No boot splash unless the command line has `plymouth.graphical` ("Boot splash") |
| `20-usb-gadget.network`, `10-omamobile-usb.conf`, `sshd-omamobile.conf`, `sshd.sysusers`, `omamobile-mirrorlist` | systemd-networkd, NetworkManager, sshd, pacman | USB networking (`172.16.42.1`), key-only SSH, the `[omamobile]` channel (as in 0.1.0) |

Enabled by the package (vendor `wants` links): `systemd-networkd`, `sshd`, `rmtfs`, `tqftpserv`, `pd-mapper` (which skips itself on a kernel that serves the mapper), `omamobile-redfin-firmware`, `omamobile-redfin-modem`, `omamobile-redfin-clock`, `omamobile-redfin-audio`, `omamobile-redfin-bt-addr` and `omamobile-redfin-charge-watch`. `omamobile-redfin-clock-rtc` is started by its udev rule. `omamobile-redfin-adsp` is installed and not enabled. To keep the modem (and so Wi-Fi) off from the next boot, create `/etc/omamobile/redfin-modem-disable`.

Depends on `qrtr`, `rmtfs`, `tqftpserv` and `pd-mapper` (the modem's userspace, all in `packages/`), on `mesa` and `vulkan-freedreno` (the Adreno 620's drivers; "Graphics" below), on `alsa-utils` (`amixer`, for the sound setup) and on `bluez-utils` (`btmgmt`, for the Bluetooth address). `modemmanager` is an optional dependency only: no device package depends on it, a modem stack comes with a device's board packages (`ROOTFS_PACKAGES` in `device/<codename>/device.conf`), and those come from `[omamobile]`, which has no ModemManager. So a fresh image has none, and calls, texts and mobile data need `pacman -S modemmanager` and `systemctl enable --now ModemManager` until the project decides how a Qualcomm phone's image gets it. On the first phone, ModemManager 1.24.2 from Arch Linux ARM's `extra`, installed by hand, finds the modem (plugin `qcom-soc`); with no SIM in the tray, registration is untested.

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

## The clock and the RTC

`omamobile-redfin-clock.service` restores the saved time at `sysinit.target`. The PMIC's RTC driver (`rtc-pm8xxx`) is a module and registers about 5 s into boot, and its `hctosys` then sets the system clock to the RTC's own count, which starts in 1970 ("setting system clock to 1970-01-01T20:18:13 UTC"). The RTC keeps counting across reboots (its count rose over six reboots on 2026-12-10), so once it is there, its reading plus the saved difference is the time. `60-omamobile-redfin-clock.rules` starts `omamobile-redfin-clock-rtc.service` when `rtc0` is added, and that runs `redfin-clock restore` again, forwards only.

A first hand-made rule ran `redfin-clock restore` straight from udev (`RUN+=`), and on the phone it failed ("Process ... failed with exit code 1"): `systemd-udevd.service` has `CapabilityBoundingSet=~CAP_SYS_TIME` and `SystemCallFilter=~@clock`, and a program udev starts inherits both. The rule here hands the restore to systemd (`TAG+="systemd"`, `SYSTEMD_WANTS`), as the second hand-made rule and its unit (`redfin-clock-after-rtc.service`) did; that pair set the clock right on three boots of the phone.

The kernel's `hctosys` runs right after the RTC's device is added, in the same call, and the unit starts only after udev and systemd have handled that device, so the restore runs after `hctosys` in practice. [I] From `drivers/rtc/class.c`; not measured on the phone.

## pd-mapper: the kernel's or the daemon

The modem and the ADSP ask for the protection-domain locator (QRTR service 64). Two things can answer: the userspace `pd-mapper`, and the kernel's `qcom_pd_mapper`, which answers only for a SoC in its table. linux-omamobile's has no SM7250 entry, and the owner's kernel has one (commit "soc: qcom: pd-mapper: Add SM7250"). With the kernel serving, the userspace daemon fails, and its unit's `Restart=always` restarts it without end.

`redfin-pd-mapper-needed` is `pd-mapper.service`'s `ExecCondition`. The kernel's mapper is an auxiliary driver (`qcom-pdm-mapper`). Each remote processor adds an auxiliary device `qcom_common.pd-mapper.N` when it is prepared to start, and the driver's probe returns success only after it has registered service 64 (`qmi_add_server`), and `-ENODEV` when its table lacks the SoC. So a device with a `driver` link means the kernel serves. The check waits up to 30 s for such a device (the ADSP boots itself about 5 s into boot), then:

- a device bound to the driver: exit 1, and systemd skips the daemon without failing or restarting the unit (`Restart=always` does not restart after a skipped `ExecCondition`; checked with a transient unit under systemd 262);
- the driver loaded and no device bound: the kernel has no entry, so the daemon starts;
- the driver neither loaded nor known to `modprobe`: the daemon starts;
- nothing decided after 30 s: the daemon starts, as on a kernel without the mapper.

How sure: the binding rule is read from `drivers/soc/qcom/qcom_pd_mapper.c` and `drivers/remoteproc/qcom_common.c`, and the tests run the script against a made-up `/sys/bus/auxiliary`. It has not run on the phone. The one case it gets wrong is a kernel that serves but has prepared no remote processor within 30 s (the ADSP's firmware missing at boot): the daemon starts and loops as before.

The first phone has `pd-mapper.service` masked by hand. The package leaves that mask alone. To test the condition there: `systemctl unmask pd-mapper`, reboot, then `systemctl status pd-mapper` should say the condition failed, with the script's line "is bound to the kernel's mapper" in `journalctl -b -u pd-mapper`, and `systemctl show -p NRestarts pd-mapper` should be 0.

## Boot splash

The bootloader appends `console=null`, so `/proc/consoles` is empty, and `plymouthd` segfaults at every boot (a strcmp from `main`). raven's bootloader does the same, and there plymouthd crashed reading `/proc/consoles`; raven boots with `plymouth.graphical`, which skips that check (`device/raven/device.conf`). That is the only fix in this repository, and it lives on the command line, which this package does not set. So `10-redfin-no-plymouth.conf` gives `plymouth-start.service` the condition `ConditionKernelCommandLine=plymouth.graphical`: no splash and no crash on today's command line, and the splash comes back by itself if the redfin descriptor gains raven's words. Whether plymouth then works on this phone's display is not known.

## Moving the hand-provisioned phone to this package

Installing the package removes the hand-made copies it replaces, and only those: `/etc/systemd/system/redfin-{firmware,modem,bt-addr,charge-watch}.service` with their `wants` links, `/usr/local/sbin/redfin-{firmware,modem-start,bt-addr,charge-watch}`, `/etc/udev/rules.d/60-redfin-clock.rules`, `/etc/systemd/system/redfin-clock-after-rtc.service`, `/etc/NetworkManager/conf.d/20-redfin-stable-mac.conf`, the sound tree's two `wants` links in `/etc` where they lead to the package's units, and `/etc/systemd/system.conf.d/10-redfin-watchdog.conf` if it holds exactly the hand-written setting. It stops and starts nothing: a running modem stays up, and the package's units take over at the next boot. The firmware files injected into `/usr/lib/firmware` of the first image, and the links there into `/run/modem-fw`, stay and keep working (the mount point is the same); a fresh image has the staged tree under `/usr/lib/firmware/updates` instead.

### The sound files: one step before 0.3.0

The sound tree's installer wrote its seven files to the same `/usr` paths this package owns, so pacman refuses 0.3.0 with "exists in filesystem". pacman checks this before the package's install script runs, so the script cannot remove them. First compare them with the package's files (`PKG` is the 0.3.0 package file); only `omamobile-redfin-audio.service` should differ, by the `Wants=` line 0.3.0 dropped so that the ADSP unit stays off:

```sh
for p in "usr/share/alsa/ucm2/conf.d/sm7250/Google Pixel 5.conf" usr/share/alsa/ucm2/Google/redfin/HiFi.conf \
  usr/share/wireplumber/wireplumber.conf.d/50-redfin-audio.conf usr/lib/omamobile/redfin-audio-setup \
  usr/lib/omamobile/redfin-adsp-start usr/lib/systemd/system/omamobile-redfin-audio.service \
  usr/lib/systemd/system/omamobile-redfin-adsp.service; do
  bsdtar -xOf "$PKG" "$p" | cmp -s - "/$p" && echo "same: /$p" || echo "DIFFERS: /$p"
done
```

Keep a copy of any other file that differs (an edit made on the phone), then install with those seven paths named, and only those:

```sh
pacman -U --overwrite '/usr/share/alsa/ucm2/conf.d/sm7250/Google Pixel 5.conf' \
  --overwrite /usr/share/alsa/ucm2/Google/redfin/HiFi.conf \
  --overwrite /usr/share/wireplumber/wireplumber.conf.d/50-redfin-audio.conf \
  --overwrite /usr/lib/omamobile/redfin-audio-setup --overwrite /usr/lib/omamobile/redfin-adsp-start \
  --overwrite /usr/lib/systemd/system/omamobile-redfin-audio.service \
  --overwrite /usr/lib/systemd/system/omamobile-redfin-adsp.service "$PKG"
```

A fresh image has none of these files, and needs neither step.

## Not in this package

- **Display scale.** A new user's scale is seeded by `omamobile-setup-user` (`omamobile-shell`), which gives the Pixel 5 `2.25`: 1080x2340 becomes 480x1040 logical, the reference phone's size. The first installed phone was set up before that and keeps the scale it has until it is changed in `~/.config/hypr/monitors.lua` (`local omarchy_monitor_scale = 2.25`).
- **GPU frequency rules.** The msm driver's default devfreq governor is already `simple_ondemand`, and there are no load or temperature measurements from this phone to justify a floor or a cap.
- **The test panel** (`server.py`, `index.html` in the bring-up folder): a bring-up tool.
- **ModemManager:** an optional dependency only (above).
- **Speaker protection firmware:** the amplifiers stay capped at -20 dB; raising the cap is the owner's decision.
- **Suspend:** kernel work that is not done.

## Checked on the phone, and not

Checked by hand on 2026-12-10 (kernel `7.3.0-rc6-omamobile-push1-gf0245f95cc58-dirty`), with the hand-made files this package replaces: the modem starts with rmtfs (read-only), tqftpserv and pd-mapper running and `wlan0` appears; the modem partition mounts read-only; `RuntimeWatchdogSec=30s` is accepted; freedreno renders the session.

0.2.0 as a package, installed on 2026-12-10: the modem and Wi-Fi start, the firmware path and the `by-partlabel` links work.

Run by hand on the phone on 2026-12-10, before 0.3.0: the Bluetooth address script and its unit (from `/usr/local/sbin`), the charge watch and its unit, the sound tree (by its own installer, to the same paths), the clock's udev rule and unit (the same as this package's, under other names; right on three boots), NetworkManager's stable Wi-Fi address, ModemManager (it finds the modem; no SIM), and `pd-mapper.service` masked on the owner's kernel. The ADSP was seen to boot by itself.

Not run on a phone: 0.3.0 as built; `redfin-pd-mapper-needed`; the plymouth condition; Mesa 1.5's freedreno.
