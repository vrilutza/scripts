# scripts
> **CONVENȚII** · ce e în depozitul ăsta și cum se folosește. Starea reală a lucrului e în [TODO.md](TODO.md).

Setup scripts for **MacBook Pro 13" 2017 (A1708)** running **Debian trixie (stable), forky (testing) or sid
(unstable)**. Older releases are not supported. Daily use and full testing are on forky; on trixie,
read the note under [Usage](#usage) first.

## Prerequisites — fresh Debian install

Before running this script:

1. **Install Debian with non-free firmware enabled** — the Debian installer must include
   `firmware-iwlwifi`, `firmware-brcm80211` and friends. Since Debian 12, the official images, such as the
   [netinst ISO](https://www.debian.org/CD/netinst/), include the non-free firmware packages; the installer
   installs the firmware packages it loads and adds the `non-free-firmware` section to APT's `sources.list`
   ([Installation Guide, 6.4](https://www.debian.org/releases/trixie/amd64/ch06s04.en.html)). Without these,
   WiFi/Bluetooth will not work even after this script runs.
2. **Boot into GNOME, open a terminal**, then install `git`:
   ```bash
   sudo apt update
   sudo apt install -y git
   ```
3. **(Optional) If Bluetooth doesn't come up:** perform an SMC Reset (see Bluetooth section below).
   Note this is *not* a one-time migration step — on this hardware the Bluetooth controller fails to
   initialise on roughly **14% of boots** (measured: 27 of 195). Most boots are fine; when one isn't,
   a full power-off fixes that boot.

## Usage

```bash
git clone https://github.com/vrilutza/scripts.git
cd scripts
chmod +x macbook-debian-setup.sh
./macbook-debian-setup.sh
sudo reboot
```

> ⚠️ **trixie: the audio driver does not build for trixie's own 6.12 kernel yet, and the setup stops
> at Stage 2.** Stage 2 builds for every kernel with headers installed, and trixie has the 6.12 headers
> by default; the stages after it do not run. The fix is upstream, in the still open
> [snd_hda_macbookpro PR #233](https://github.com/davidjo/snd_hda_macbookpro/pull/233); with it, the
> driver builds for 6.12 and for 7.3.4 from trixie-backports. Details in [Tested on](#tested-on).

> ⚠️ **forky, kernel 7.3.6 and later: the audio driver does not build either, so the setup stops at Stage 2.**
> The kernel changed its headphone/microphone jack table and the driver's `master` has not followed yet: on
> 2027-01-01 it failed to compile for the current forky kernel, 7.3.11. The fix is in the still open
> [PR #238](https://github.com/davidjo/snd_hda_macbookpro/pull/238), which is what the MacBook runs now.
> Until then, the USB 3 fix of Stage 5a can be [added by hand](#adding-the-parameter-by-hand).

## After reboot — quick stability check

| What to test | How |
|---|---|
| Audio (speakers + headphones jack) | Play any sound; toggle output in GNOME Settings → Sound |
| Camera | `cheese` or any video-call app — `/dev/video0` should exist |
| Backlight | `Fn+F1` / `Fn+F2` — slider should respond smoothly; brightness must then **stay where you set it** (auto-brightness + idle-dim disabled by Stage 5h) |
| WiFi | Connect to your network from GNOME |
| Bluetooth | Pair a device from GNOME Settings → Bluetooth (SMC reset first if needed) |
| Touchpad | Tap, swipe, two-finger scroll — cursor should be smooth |
| VA-API (video accel) | `vainfo` should print supported profiles |
| Suspend | **Fully blocked by design** (sleep targets masked — S3 unreliable on this hardware). Lid close only locks the screen; lid open no longer powers the machine on by itself (firmware `AutoBoot=%00`, optimize step 17). See "Suspend / sleep / hibernation" below. |
| Reboot | `sudo systemctl reboot` should reset cleanly (`reboot=pci`). If it ever hangs at "Rebooting.", see the reboot note below. |
| USB 3 on the USB-C ports | With nothing plugged in, wait a minute, then plug in a USB 3 stick or drive: it should show up by itself. If it doesn't, see [USB 3 on the USB-C ports](#usb-3-on-the-usb-c-ports--device-not-detected-fixed-by-stage-5a). |
| DKMS rebuild | `sudo dkms status` — `snd_hda_macbookpro` and `facetimehd` should show `installed` |

## Diagnostics & monitoring per subsystem

Commands you can come back to without remembering anything — open this section, copy what you need. All read-only unless noted. Some commands need extra tools; the `apt install` hint is shown where relevant.

### Audio (Cirrus CS8409)

```bash
sudo dkms status snd_hda_macbookpro      # DKMS module installed + built for current kernel?
lsmod | grep cs8409                      # Codec module loaded right now?
cat /proc/asound/cards                   # ALSA sees the card?
aplay -l                                 # Playback devices visible to ALSA?
```

Quick live test: from GNOME Settings → Sound, toggle output between Speakers and Headphones; both should respond. If audio dies after a kernel upgrade, run `sudo dkms status` first — DKMS rebuilds the module automatically against the new headers and a missing rebuild is the usual culprit.

> ℹ️ **Historical:** kernel `7.0.10` briefly broke the CS8409 codec (an in-tree HDA parser change,
> **not** a DKMS failure); fixed upstream in `7.0.12`. That series is long gone from Debian — kept
> here only so the symptom is searchable. Background in [TODO.md](TODO.md).

### Camera (FaceTime HD)

```bash
ls -la /dev/video*                                   # Device node present after boot?
lsmod | grep facetimehd                              # Driver loaded right now?
sudo dkms status facetimehd                          # DKMS state (installed against current kernel)?
ls -la /usr/lib/firmware/facetimehd/firmware.bin     # ~1.4 MB firmware in place?
sudo modinfo facetimehd | head -10                   # Driver metadata (version, deps)
```

Quick live test: `sudo apt install cheese && cheese` — webcam preview should appear in 1-2 seconds. If `/dev/video0` is missing right after boot, try `sudo modprobe facetimehd` manually.

> ⚠️ **Known issue: apps that go through PipeWire can freeze on the first frame.** GNOME Snapshot is
> the usual victim: the viewfinder shows one frame and stops, recordings come out empty. The camera
> itself is fine. To check it without PipeWire, through V4L2 directly:
> `sudo apt install guvcview && guvcview -d /dev/video0`.
>
> The fixes (the `pipewiresrc` changes !2935, !2941 and !2951) are in PipeWire `master`, not in the
> stable releases checked so far: 1.6.9, 1.6.11 and 1.6.12 (forky on 2027-01-01) do not have them. The freeze
> has not been re-measured on those versions. Cause, the investigation, and the state of every patch:
> [TODO.md, Starea pe componente](TODO.md#starea-pe-componente) and
> [section 3](TODO.md#3--camera-facetime-hd--partajare-de-buffere-nesigură).

### System fixes (backlight, suspend, lid behavior)

```bash
cat /proc/cmdline                                                                # Kernel boot params (expect acpi_backlight=native, reboot=pci, mem_sleep_default=deep, nvme.noacpi=1, i915.enable_dc=0, nvme_core..., and pcie_ports=native while a kernel older than 7.5 is installed)
grep -o reboot=pci /proc/cmdline                                                  # reboot fix active? (prevents "Rebooting." hang)
sudo journalctl -k -b -g 'OS native features'                                    # USB 3 hotplug fix active? (expect 'PME+'; 'PME-' = a sleeping USB 3 controller is never woken)
systemctl is-enabled sleep.target suspend.target hibernate.target suspend-then-hibernate.target  # all should be 'masked' (suspend fully blocked)
ls -la /usr/lib/systemd/system-sleep/                                            # Sleep hooks (facetimehd, brcmfmac) present (moot while masked)
gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-ac-type     # Should be 'nothing'
gsettings get org.gnome.settings-daemon.plugins.power sleep-inactive-battery-type # Should be 'nothing'
cat /etc/systemd/logind.conf.d/macbook-no-suspend.conf                           # Lid switch override (HandleLidSwitch=lock)
od -An -tx1 -j4 /sys/firmware/efi/efivars/AutoBoot-7c436110-ab2a-4bbb-a880-fe41995c9f82   # '00' = no self power-on at lid-open/power-connect — the switch non-T2 Intel Macs honor (optimize step 17)
tail -c +5 /sys/firmware/efi/efivars/auto-boot-7c436110-ab2a-4bbb-a880-fe41995c9f82; echo  # 'false' = same, ASCII T1/T2 variant (also step 17; inert on this model but kept in sync)
gsettings get org.gnome.settings-daemon.plugins.power ambient-enabled            # Should be 'false' (Stage 5h — no auto-brightness)
gsettings get org.gnome.settings-daemon.plugins.power idle-dim                   # Should be 'false' (Stage 5h — no dimming on idle)
```

To test the backlight keys: `Fn+F1` / `Fn+F2` — slider in GNOME panel should slide smoothly without jumps.

**Brightness stays where you set it (Stage 5h).** This MacBook has an ambient light sensor
(`acpi-als`, next to the camera) read by `iio-sensor-proxy`; with GNOME's "Automatic Screen
Brightness" enabled, the backlight drifts darker/brighter on its own as room light changes — it can
also *look* like the colors shift warmer/cooler, but that's just the backlight (the 2017 panel has
no True Tone). The script disables both auto-brightness and dimming-on-idle. To toggle manually:

```bash
# re-enable / disable auto-brightness (GNOME Settings → Power → Automatic Screen Brightness)
gsettings set org.gnome.settings-daemon.plugins.power ambient-enabled true   # or false
# re-enable / disable screen dimming after inactivity
gsettings set org.gnome.settings-daemon.plugins.power idle-dim true          # or false
```

### Video acceleration (VA-API)

```bash
LIBVA_DRIVER_NAME=iHD vainfo 2>&1 | head -10    # iHD driver (Kaby Lake native) profiles
vainfo 2>&1 | grep VAProfile                    # All profiles available (any driver)
dpkg -l 'intel-media-va-driver*'                # iHD installed (main, or -non-free if you had it)?
```

Browser-side check: open `chrome://gpu` in Chrome/Chromium and look for **Video Decode: Hardware accelerated**. In Firefox, `about:support` → search "Decoder" → should show VAAPI for H.264/HEVC.

### Touchpad UX

```bash
# Current GNOME settings — should all return 'true'
gsettings get org.gnome.desktop.peripherals.touchpad tap-to-click
gsettings get org.gnome.desktop.peripherals.touchpad natural-scroll
gsettings get org.gnome.desktop.peripherals.touchpad disable-while-typing

# Touchpad device known to libinput  (apt install libinput-tools if missing)
sudo libinput list-devices | grep -A 6 -i touchpad
```

To live-debug events (e.g., "did my tap register as click?"): `sudo libinput debug-events` then touch the trackpad; Ctrl+C to stop. To check libinput discarding bad touchpad events (the "Touch jump detected" messages): `journalctl -k --since "1 hour ago" | grep -i "touch jump"`.

### Thermal management

```bash
# Live temps + fan speed (Ctrl+C to exit)
watch -n 1 'sensors | grep -E "Core|fan"'

# Fan floor active? (should be 3500; SMC auto-ramps above it under load)
# On 7.3.5 the fan attributes sit on applesmc's hwmon device; on 7.2.15 they were
# directly under /sys/devices/platform/applesmc.768/.
cat /sys/devices/platform/applesmc.768/hwmon/hwmon*/fan1_min
cat /sys/devices/platform/applesmc.768/hwmon/hwmon*/fan1_input   # current RPM
systemctl status macbook-fan-floor.service          # writes the floor at boot
cat /etc/udev/rules.d/99-macbook-fan.rules          # starts that service

# One-shot read of all sensors (CPU, battery, ambient)
sensors

# RAPL limits currently active (constraint_0 = PL1, constraint_1 = PL2)
grep . /sys/class/powercap/intel-rapl:0/constraint_*_power_limit_uw

# Recent thermal throttle events
journalctl --since "1 hour ago" | grep -iE "throttle|thermal"

# Is thermald running + did the udev rule fire its reinit service?
systemctl is-active thermald macbook-rapl-thermald.service

# The udev rule that sets RAPL on device appearance
cat /etc/udev/rules.d/99-macbook-rapl.rules

# How thermald picks up RAPL each boot: the first thermald instance starts
# before the powercap device and logs "NO RAPL sysfs present" (2 lines, expected),
# then the udev rule sets RAPL and restarts thermald. Confirm the restart happened
# *after* RAPL was set — the running thermald instance is the one that sees RAPL:
journalctl -u thermald -u macbook-rapl-thermald.service -b 0 | tail -8
# Expected tail: "...reinit... Finished", immediately followed by thermald "Started".
```

**Expected ranges on i5-7360U with PL1=22W / PL2=30W:**

| Scenario | Temperature |
|---|---|
| Idle / light browsing | 40-60°C |
| YouTube / Netflix HD (VA-API active) | 60-75°C |
| Sustained heavy load (build, video encode) | 80-92°C — PL1 22W cap engages |
| Brief burst (app launch, short compile) | up to ~95°C — PL2 30W, transient |

**Red flags worth investigating:**

- **Idle persistent over 70°C** — RAPL may not be applied (`grep .` command above) or thermald is down (`systemctl is-active thermald`).
- **Sustained over 95°C with fan maxed** — PL1 is too aggressive for this thermal solution. To lower it, edit the two `ATTR{constraint_*_power_limit_uw}` values in `/etc/udev/rules.d/99-macbook-rapl.rules` (change `22000000` to e.g. `18000000`), then `sudo udevadm control --reload && sudo udevadm trigger --action=add /sys/class/powercap/intel-rapl:0`. No reboot needed.

**Why a udev rule (not tmpfiles / `.service` / `.path`)?** This repo went through four iterations:

1. **v1 — `tmpfiles.d`**: wrote RAPL limits at early boot. Failed because `intel_rapl_msr` loads via udev later in boot and overwrote our values with Apple EFI defaults (100W / 125W).
2. **v2 — `.service` with `ConditionPathExists`**: worked on kernel 7.0.7 (100% of boots) but **failed on ~37.5% of boots on kernel 7.0.9** due to a ~110 ms race condition: systemd evaluated the condition *just before* the kernel's udev probe exposed the sysfs file. Worse, `thermald` itself initialised without RAPL on the same failed boots (logged `NO RAPL sysfs present`) — and its 4-second polling does *not* rediscover cooling devices.
3. **v3 — `.path` unit + `.service`**: also failed. `.path` units use **inotify**, and sysfs does *not* reliably emit inotify creation events — so the trigger only fired when the file already existed at `.path` start time (still a race). Plus `After=thermald.service` on a `.path` unit created an ordering cycle (paths.target is ordered *before* basic.target, thermald *after*).
4. **v4 (current) — udev rule**: `ACTION=="add", SUBSYSTEM=="powercap", KERNEL=="intel-rapl:0"` writes the limits directly via `ATTR{constraint_*_power_limit_uw}=`. udev fires on the kernel's *real* device-add uevent (reliable, unlike inotify on sysfs), so the values are set deterministically the moment the device appears — on any kernel. `TAG+="systemd"` + `ENV{SYSTEMD_WANTS}+="macbook-rapl-thermald.service"` pulls in a tiny oneshot that `try-restart`s thermald so it reinitialises and discovers RAPL. Verified empirically: `udevadm trigger --action=add` re-applies 100W→22W, and thermald restarted after RAPL is set no longer logs `NO RAPL sysfs present`.

**Fan floor (`fan1_min=3500`).** The Apple SMC's stock fan curve is silence-first to a fault — it
keeps the single exhaust fan at its floor (~1200 RPM) even at 80°C. The script raises the floor to
3500 RPM (the noise sweet spot on the A1708). `fan1_min` only appears once applesmc has probed, after
the device's `add` event, so writing it from udev races at boot. Instead a udev rule starts
`macbook-fan-floor.service`, which waits up to 5 s for the attribute and then writes the floor:

```
ACTION=="add", SUBSYSTEM=="platform", KERNEL=="applesmc.768", TAG+="systemd", ENV{SYSTEMD_WANTS}+="macbook-fan-floor.service"
```

Crucially this only raises the *floor* — `fan1_manual` stays `0`, so the SMC keeps full automatic
control and still ramps **above** 3500 (up to 7200) under load. It is *not* a fixed-speed override
(`fan1_manual=1` would pin the fan and disable the safety ramp — never do that). Measured on
MacBookPro14,1:

| Phase | Fan | Package temp |
|---|---|---|
| Baseline (stock floor 1200) | 1197 RPM | 80°C |
| Floor 3500, idle | ~3500 RPM | 74°C (−6°C) |
| Floor 3500, 4-core load | ramps 3500 → 4525 → 5400+ | peaks ~94°C, **no throttle** |

So the floor keeps the common idle/light case noticeably cooler (and reduces heat soak into the
worn battery — heat is the #1 killer of lithium cells), while the SMC's auto-ramp above the floor
keeps heavy load safe. One honest caveat: the SMC reacts *slowly*, so a sudden 100% load still
spikes to ~94°C for ~20-30 s before the fan ramps meaningfully — that lag is inherent to the SMC,
not the floor, and it stays under TJmax (100°C). To change the floor, edit the value in
`/usr/local/sbin/macbook-fan-floor` then `sudo systemctl restart macbook-fan-floor.service`. To
revert to stock: set it back to `1200` (or just
`echo 1200 | sudo tee /sys/devices/platform/applesmc.768/hwmon/hwmon*/fan1_min` — resets on reboot
anyway).

**Hot-weather fingerprint (measured 2026-07-19, ~3h PSI/thermal monitoring, Chrome+Firefox).**
With high summer ambient the chassis heat-soaks: the fan sat at max (≥7000 RPM) ~85% of a 3-hour
browsing session even at ~60°C package — that is poor heat *evacuation* (time to clean the
fan/heatsink), not a control problem. The SMC-lag caveat above bites harder in summer: one 2-minute
burst caught the fan near its floor (~3900 RPM) and cost ~115 throttle events at 89-95°C. Note the
UI stutter with two browsers open is primarily **2C/4T CPU saturation** (PSI-CPU spiking to 54%,
GPU pinned at 1000 MHz), *not* thermal and not memory (PSI-mem ≈0; swap on the NVMe absorbs cleanly)
— so a turbo cap or zswap would not help; a fan/heatsink cleaning and closing the one
permanently-busy Chrome tab do.

```bash
lsmod | grep brcmfmac           # WiFi driver loaded?
nmcli device wifi               # Visible networks + current connection
nmcli device status             # All network interfaces state
systemctl status bluetooth      # Bluetooth daemon running?
bluetoothctl show               # Adapter info; expect "Powered: yes"
rfkill list bluetooth           # Blocked? expect "Soft blocked: no" (Stage 5f keeps it unblocked)
systemctl status bluetooth-rfkill-unblock.service   # Boot unblock ran? expect status=0/SUCCESS
iw dev wlp2s0 get power_save    # expect "Power save: off" (Stage 5g — BCM4350 firmware stability)
cat /proc/sys/kernel/panic      # expect 10 — auto-reboot 10s after a panic (Stage 5g)
journalctl -g 'Invalid packet id' --no-pager   # brcmfmac firmware desync counter (see WiFi section)
```

Live BT debug: `journalctl -u bluetooth -f`, then try to pair from GNOME Settings — watch for `BCM: Reset failed` (means you need the SMC Reset described in [Bluetooth section below](#bluetooth)). If `bluetoothctl show` reports `Powered: no` and `rfkill` shows it soft-blocked, that's the rfkill soft-block trap — see [Bluetooth](#bluetooth).

### General health — anything failing this boot?

```bash
journalctl -p err -b --no-pager            # All errors since boot
systemctl --failed                          # Any failed unit?
sudo dkms status                            # All DKMS modules state (both snd_hda_macbookpro and facetimehd should show 'installed')
uptime                                      # Boot time + load avg
```

If `systemctl --failed` lists anything, drill in with `systemctl status <unit>` and `journalctl -u <unit>` for that specific unit.

## Scripts — what each one does

### `macbook-debian-setup.sh`

Full setup for MacBook Pro 13" 2017 on a fresh Debian install. Runs in 9 stages, each with auto-verification before proceeding.

| Stage | What it does |
|---|---|
| 1 — Dependencies | `build-essential`, `linux-headers-amd64`, `dkms`, `git`, `patch`, `wget`, `curl`, `cpio`, `xz-utils`, `libssl-dev`, `rfkill`, `iw` |
| 2 — Audio driver | [davidjo/snd_hda_macbookpro](https://github.com/davidjo/snd_hda_macbookpro) — Cirrus CS8409 patched driver via DKMS, versioned from git (`0.1-<commit>`) and built for every kernel with headers |
| 3 — Camera firmware | [patjak/facetimehd-firmware](https://github.com/patjak/facetimehd-firmware) — extracted from Apple OS X driver |
| 4 — Camera driver | [patjak/facetimehd](https://github.com/patjak/facetimehd) — kernel module via DKMS, versioned from git and built for every kernel with headers |
| 5 — System fixes | Backlight (`acpi_backlight=native`) + `reboot=pci` + USB 3 hotplug (`pcie_ports=native`, [see below](#usb-3-on-the-usb-c-ports--device-not-detected-fixed-by-stage-5a)) + sleep targets masked (suspend/hibernate blocked — see below) + Bluetooth rfkill unblock at boot + `AutoEnable` ([see below](#bluetooth)) + WiFi stability: power-save off + `kernel.panic=10` ([see below](#wifi-bcm4350--chronic-firmware-desync--the-july-2026-kernel-panic-mitigated-by-stage-5g)) + fixed brightness: ALS auto-brightness + idle-dim off (5h) |
| 6 — VA-API | `intel-media-va-driver` + `vainfo` — hardware video acceleration for Intel Iris Plus 640; an installed `intel-media-va-driver-non-free` (adds encoding and video processing) is kept |
| 7 — Touchpad UX | `tap-to-click` + `natural-scroll` + `disable-while-typing` via gsettings — macOS-like out of the box |
| 8 — Thermal management | `thermald` + `lm-sensors` + RAPL PL1=22W / PL2=30W (Apple-like) via udev rule + thermald reinit + fan floor (`fan1_min=3500` RPM) |
| 9 — Cosmetic / journal | GNOME media-keys (`hibernate`/`playback-repeat`) + `usb-protection` off + `applespi fnmode=1` — silences benign per-boot log errors |

The two DKMS modules (audio, camera) auto-rebuild on kernel updates. On a re-run, each stage checks what
is already in place, and Stages 2 and 4 update both drivers to their project's current `master`:
- `master` is fetched from the project's official GitHub repository (the URL is in the script) into the
  script's own repository, `~/macbook-setup/git-oficial/<project>.git`, and exactly that commit is
  built. Only the `master` branch is fetched, no tags. For each driver the log records the full SHA, the
  commit date and the fetch time (UTC), then the DKMS version installed and the kernels it is installed
  for: what a bug report needs. Clones you keep yourself are not used or touched. The commit is read
  and exported without your git configuration, the git attributes files outside the commit (yours and
  `/etc/gitattributes`) and `git replace` objects, so
  only the commit decides what is built. Stage 3 does the same when the camera firmware is not
  installed yet;
- if the fetch fails, the stage first finishes or reverts an interrupted earlier run from what is
  already on disk. A driver that is then installed and verified on every kernel is kept, the other
  stages run, and the script lists the update as not done and exits with status 1. Without such a
  driver (a fresh install, or a kernel left without one) it stops at that stage;
- the DKMS version changes with the commit, so `sudo dkms status` shows which code is installed
  (`0.1-<sha>` for audio; for the camera, the commit count padded to six digits, then `-g<sha>`, which
  DKMS sorts above the `0.7.2` versions kept on this MacBook); the source is exported from that commit;
- the new version is built for every kernel with headers before anything is replaced; if a build
  fails, nothing on the kernels is changed;
- each installed module file is compared with the one DKMS built, so a missing or changed `.ko` is not
  reported as installed. A file counts as missing only when a directory listing shows it is not there.
  If the check itself cannot be made (`dkms status`, `find`, `cmp` or `sudo` fails, or DKMS has no built
  copy to compare with), the script stops before replacing or reinstalling anything and keeps its notes
  for a re-run. Every kernel is checked before the first one is changed, so such an error stops the
  script before any kernel is touched. That check also makes sure, by asking `dkms status`, that DKMS
  still has the built modules it needs: the new version's, and the active version's, which a revert
  reinstalls. A revert after an interrupted run checks the same before it uninstalls anything. An error
  that shows up only after an install stops it there, with the new version left installed and noted.
  Only one run of the script at a time: a second run stops at the start, before Stage 1, since the
  kernel headers it installs can start `dkms autoinstall` (lock: `/run/lock/macbook-setup.lock`). An
  `apt` run outside the script is not held back by it;
- before replacing the version on a kernel, the script asks DKMS which version is active there (and
  stops if that query fails) and notes it in `~/macbook-setup/dkms-stare/`. If the new one cannot be
  installed and verified there, it tries to put the noted version back, then reports which version each
  kernel has and stops. After an interrupted run, a re-run first puts the noted version back on any
  kernel left without a verified module, before building anything, but not over another version found
  active and verified there by then. If the noted version cannot be put back, the script stops;
- once the new version is installed and verified everywhere, the versions it replaced on a kernel
  (whichever was active there) are removed, unless one is still installed on a kernel without
  headers. They stay listed in `dkms-stare/` until removed, so a run interrupted before that point
  removes them on the next run. A version this script registered and could not install is removed,
  so that DKMS cannot pick it for the next kernel; registered versions that were not active (a reserve
  kept by hand) are left alone and only listed. A version is removed only after `dkms status` has
  answered that it is not installed anywhere; if that query fails, nothing is removed.
- after a run that stopped half-way, two versions can stay registered (the new one on some kernels,
  the old one on others). Until a re-run completes, `dkms autoinstall` picks between them by version
  string, and a kernel upgrade, including one pulled in by Stage 1 on that re-run, can trigger it
  before Stage 2 checks the state.

### `macbook-debian-optimize.sh`

Companion script — turns off services that do nothing on this hardware/usage. Measured after a day
of real use (2026-07-13): **boot 16s → 9.9s** (kernel 3.9→1.15s, userspace 12.1→8.8s),
**system services (system.slice) 862 → 223 MB**, swap 3.7 GB → 0, plus **~280 MB** freed from the
GNOME session by steps 13-16. Every step was verified individually against the live system (apt
removal simulations, package dependencies, docker restart policies, socket units) before being
included — nothing here affects stability. Idempotent, safe to re-run.

| Step | What | Gain | Revert |
|---|---|---|---|
| 1 | System (rootful) Docker stopped and disabled: `docker.socket`, `docker.service`, `containerd`. Docker runs **rootless**, started by hand (`systemctl --user start docker`), and the step leaves it alone. If the system daemon is running with containers up, the script stops instead of interrupting them | ~770 MB + 3.2s | `systemctl enable --now docker.socket` |
| 2 | `NetworkManager-wait-online` off (nothing needs network-online at boot after steps 1/4/8) | 3.6s | `systemctl enable` it back |
| 3 | Plymouth removed + `quiet` dropped from GRUB — service messages visible at boot instead of a splash | ~4s wait | `apt install plymouth` |
| 4 | `gnome-software` masked (user unit) — **not** apt-removed, which would drag the `gnome`/`gnome-core` metapackages away; updates via `apt` | ~30 MB | `systemctl --user unmask` |
| 5 | `localsearch-3` masked + autostart hidden — file indexing off (Files search becomes limited) | ~55 MB | unmask + delete override |
| 6 | `ModemManager` disabled (no WWAN modem; package kept — NM references it) | 2-10 MB | `systemctl enable --now` |
| 7 | `fwupd` masked + refresh timer off (LVFS ships nothing for 2017 Macs) | 6-15 MB + 1.2s | unmask + enable timer |
| 8 | CUPS on-demand: service+browsed+**path** disabled, **only the socket stays enabled** — CUPS starts through the socket when a component asks for it. In GNOME it may start automatically after login (seen on every boot, 27–30 Nov 2026; exact cause not confirmed). (`cups.path` watches `/var/cache/cups/org.cups.cupsd`, which persists across reboots, so it was starting cupsd at *every* boot) | ~5 MB | `systemctl enable --now cups cups.path` |
| 9-12 | `switcheroo-control` (single GPU), `iio-sensor-proxy` (its only consumer, auto-brightness, is off per Stage 5h), `networking.service` (ifupdown legacy, only `lo`), `e2scrub` (LVM-only, no LVM here) | ~2 MB + ~1s | enable/unmask each |
| 13 | Evolution Data Server masked (3 user units + alarm-notify autostart hidden) — no online accounts configured (GOA empty), so it served nothing. Shell calendar shows no events; GNOME Contacts/Calendar need an unmask | ~207 MB | `systemctl --user unmask evolution-source-registry evolution-calendar-factory evolution-addressbook-factory` + delete the autostart override |
| 14 | `packagekit` masked + its apt hook (`20packagekit`) dpkg-diverted. The hook gdbus-poked the daemon after every `apt update`/dpkg run (that's what started packagekitd at every boot, via apt-daily) and, with the unit masked, printed a harmless `Error: ... UnitMasked` after each `apt update`. Its only real client (gnome-software) is masked by step 4; `apt` doesn't use PackageKit | ~21 MB | `systemctl unmask packagekit && dpkg-divert --rename --remove /etc/apt/apt.conf.d/20packagekit` |
| 15 | Remmina tray applet autostart off (`Hidden=true`) — the app itself stays installed, launch it when needed | ~53 MB | set `Hidden=false` back in `~/.config/autostart/remmina-applet.desktop` |
| 16 | gvfs monitors masked (user): `afc` (iPhone mounting — no iPhone) + `goa` (online accounts — none). **`mtp` and `gphoto2` stay** — the Samsung phone over USB shows up via MTP (files) or PTP (photos) | ~16 MB | `systemctl --user unmask` both |
| 17 | Firmware `AutoBoot=%00` + `auto-boot=false` — 2016+ MacBooks power themselves on at lid-open **and** at power-connect, hence unwanted boots while carried with the lid closed. On **non-T2 Intel** Macs the switch the SMC honors is the *binary* `AutoBoot` variable (macOS `nvram AutoBoot=%00`); the ASCII `auto-boot` is the T1/T2 variant — verified live 2026-07-19: `auto-boot=false` alone persisted in NVRAM but did **not** stop lid-open boot on MacBookPro14,1. The step writes both (harmless overlap). After this the machine starts **only from the power button** | no surprise power-ons | reverse writes printed by step 17 (`true` / `%03`) |

Deliberately untouched (in active use): `bluetooth` + `mpris-proxy` (Apple/Sony headphones, Logitech
mouse), `avahi-daemon` (SSH/`.local` to a second PC), `gvfs-mtp`/`gphoto2` (Samsung phone over USB),
`bolt`/`udisks2` (needed, and parallel to the boot critical path anyway).

Options at the top of the script: `OPT_DOCKER=0` skips step 1 (system Docker is left as it is),
`OPT_LOCALSEARCH=0` skips step 5 (keep file search), `OPT_EDS=0` skips step 13 (keep Shell calendar
events). Without Docker installed, step 1 is skipped on its own. Run it, then `sudo reboot`; measure with `systemd-analyze && free -h`.

## Touchpad — no patch needed

Previous versions of this script shipped an out-of-tree `applespi-fix/` DKMS patch with a velocity
filter to catch SPI-bus coordinate glitches before they reached libinput. Real-world testing showed
the patch reduced touch-jump frequency only marginally (it only caught the case where finger count
stayed constant between frames), and **libinput already discards these events in userspace** —
the cursor does not visibly jump.

The patch has been removed. libinput's own `tp_motion_history` detection handles all glitch cases
cleanly. The `kernel bug: Touch jump detected and discarded` messages still appear in the journal
when libinput discards a bad event, but that is the protection mechanism working as designed, not
a defect.

Root cause is hardware-level SPI bus instability on Apple T1/T2 systems — there is no software-only
cure. libinput's secondary filtering is sufficient.

## Hardware

- MacBook Pro 13" 2017 — Model A1708 (no Touch Bar)
- CPU: Intel Core i5-7360U (Kaby Lake)
- GPU: Intel Iris Plus Graphics 640
- Audio: Cirrus Logic CS8409 / CS42L83
- Camera: Broadcom 720p FaceTime HD [14e4:1570]
- WiFi/Bluetooth: Broadcom BCM4350 (WiFi) / BCM4350C0 (Bluetooth, UART on serial0/ttyS4)

## Suspend / sleep / hibernation — why it's blocked, not fixed

**Short version: S3 sleep and hibernation cannot be made reliable on this MacBook, so the script
blocks all sleep entirely. The laptop is meant to run always-on; closing the lid only locks the
screen.**

### Why S3 (suspend-to-RAM) can't be fixed

S3 "deep" suspend does not wake reliably on MacBookPro14,1 (Apple proprietary NVMe + Apple EFI).
The kernel enters `PM: suspend entry (deep)` fine, but the hardware often never generates a wake
event — the machine stays frozen and only a forced power-off recovers it (data-loss risk). This
was tested with every standard fix and none make it dependable:

- `mem_sleep_default=deep` (S3 instead of the s2idle that crashes Apple NVMe)
- `nvme.noacpi=1`, `nvme_core.default_ps_max_latency_us=0` (Apple NVMe power-state quirks)
- `i915.enable_dc=0` (Intel display C-states crash on resume)
- brcmfmac PCI-unbind sleep hook

Result: short suspends sometimes wake, longer ones (>20 min) freeze. It is a firmware/hardware
limitation of how Apple implements power management — there is no software-only cure.

### Why hibernation (S4, suspend-to-disk) won't save you either

Hibernation is a *different* mechanism (write RAM to swap, power off, restore on next boot), so
it's tempting to think it sidesteps the S3 wake problem. In practice it doesn't, on this hardware:

1. **It inherits the same Apple resume path** — restoring from hibernation still goes through the
   Apple EFI + NVMe bring-up that's unreliable.
2. **It needs swap ≥ RAM** set up as a resume device, plus a `resume=` kernel param — extra config
   that this minimal setup doesn't ship.
3. **The Apple NVMe quirks** (`nvme.noacpi`, PS0 pinning) that we apply for stability also work
   against the clean low-power state hibernation expects.

So chasing hibernation here is a dead end. That's the honest answer: **don't try to "enable
hibernation" on this MacBook — it will cost you hours and still not be dependable.**

### What the script does instead (Stage 5)

Since sleep is unfixable, the script *prevents* it so the machine can never hang trying:

- GNOME `sleep-inactive-ac-type` / `sleep-inactive-battery-type` → `nothing` (no idle auto-suspend)
- logind override `/etc/systemd/logind.conf.d/macbook-no-suspend.conf`: `HandleLidSwitch=lock`
  (+ ExternalPower=lock, Docked=ignore) — lid close locks the screen, does not suspend
- **`systemctl mask sleep.target suspend.target hibernate.target suspend-then-hibernate.target`**
  — the bulletproof layer. gsettings + lid alone proved insufficient: a `suspend-then-hibernate`
  still fired once on long idle (lid closed, on battery) and hung S3. Masking the sleep targets
  makes *any* suspend/hibernate impossible — nothing can trigger it.
- `reboot=pci` in GRUB — the default reset method does not reliably reset Apple hardware (reboot
  hangs at "Rebooting."); `reboot=pci` forces a reset via PCI port 0xcf9. Tested working on
  MacBookPro14,1. (If a future kernel breaks it, alternatives are `reboot=efi` / `reboot=acpi`;
  change the value in the script too, because it stops when it finds another one.)
- Firmware auto power-on off (optimize step 17: binary `AutoBoot=%00` — the switch non-T2 Intel
  Macs honor — plus ASCII `auto-boot=false`) — since the machine never sleeps, the way to carry it
  around is a plain shutdown; with the factory default it would then power itself back on at
  lid-open or power-connect (even inside a bag). Now it stays off until the power button.

The screen still blanks/locks after idle; the laptop just stays running. The sleep hooks
(facetimehd, brcmfmac) remain installed but are now moot while sleep is masked — they only matter
if you ever `unmask` the targets to experiment.

**To experiment with suspend anyway** (knowing it may hang):
`sudo systemctl unmask sleep.target suspend.target hibernate.target suspend-then-hibernate.target`

## USB 3 on the USB-C ports — device not detected (fixed by Stage 5a)

**Symptom:** a USB 3 stick or drive plugged into a USB-C port does not appear at all: nothing in `lsusb`,
nothing in the kernel log. USB 2 devices use a different controller; a YubiKey was detected with and without the
fix below.

**Cause:** the USB 3 controller inside the Thunderbolt chip (`07:00.0`) sleeps when nothing is connected. When
a device is plugged in, it sends a wake-up signal (PCIe PME), but on Macs the kernel never starts the service
that listens for it, so the controller stays asleep.

**Fix:** the kernel is corrected in Linux 7.5 (commit
[`2d89ca89b01f`](https://git.kernel.org/linus/2d89ca89b01f), "ACPI: PCI: take native PME control on Apple
machines"). Until then, Stage 5a adds `pcie_ports=native` to the GRUB command line, which starts the same
service. New kernels get the parameter automatically, because it lives in `/etc/default/grub`.

The script first reads `/etc/default/grub`. It stops without changing anything, and says why, if the file already has
another value, such as `pcie_ports=compat`, or anything other than simple `NAME=value` lines. It edits the file and runs
`update-grub` only after that, then checks every normal entry that Debian's `10_linux` wrote in `grub.cfg`. Recovery
entries and entries of your own, such as those in `40_custom`, are not checked. A problem that shows up only there,
usually from a file in `/etc/default/grub.d/`, also stops the script, but the changes stay in place. Fix that file and
run the script again.

Measured on 2027-01-01 on MacBookPro14,1, kernel 7.3.11, on both ports, with a USB 3 stick:

| | Detected by itself |
|---|---|
| without the parameter | 0 of 14 |
| with `pcie_ports=native` | 8 of 8 |

One more check after the parameter became permanent, in the port next to the screen: detected.

- The kernel logs `pcieport ...: PME: Spurious native interrupt!` when a USB 3 device is plugged in. The device is
  detected anyway.
- The parameter acts on all PCIe ports, not only on Thunderbolt: here it also starts the PME service on the ports
  of the SSD, the WiFi card and the camera. No problem was seen on the first day.
- To wake the controller by hand, until the next reboot:
  `echo on | sudo tee /sys/bus/pci/devices/0000:07:00.0/power/control`
- **When to remove it:** once every installed kernel is 7.5 or newer, the fallback one included; before that, the
  script adds it back. Do remove it then, because it overrides what the kernel itself decides about PCIe services.
  The script says when it is no longer needed, but does not remove it: delete it from `/etc/default/grub`, run
  `sudo update-grub`, reboot, and check that the log still shows `PME+`.
- Not tested: Thunderbolt (PCIe) devices, power use on battery, and sleep, which is blocked here on purpose.

### Adding the parameter by hand

1. Check that nothing sets another value: `grep -rn 'pcie.ports' /etc/default/grub /etc/default/grub.d/`. Remove a
   `pcie_ports=compat` if there is one: with both, the kernel obeys `compat`.
2. In `/etc/default/grub`, add `pcie_ports=native` inside the quotes of `GRUB_CMDLINE_LINUX_DEFAULT="..."`, after what
   is already there. If that line contains a `--`, add it before the `--`. If `GRUB_CMDLINE_LINUX="..."` contains one,
   add it there, before the `--`: that line comes first, and everything after the first `--` goes to init, not to the
   kernel.
3. Run `sudo update-grub` and reboot.
4. Check: `grep -o 'pcie.ports=[a-z-]*' /proc/cmdline` prints only `pcie_ports=native`, and
   `sudo journalctl -k -b -g 'OS native features'` shows `PME+`.

## Bluetooth

The Bluetooth chip (BCM4350C0) communicates over UART, not USB. Linux initializes it at 115200 baud,
but macOS leaves it at 3 Mbaud at shutdown — so after migrating from macOS the chip doesn't respond
and `hci0` fails to initialize:

```
Bluetooth: hci0: command 0xfc18 tx timeout
Bluetooth: hci0: BCM: Reset failed (-110)
```

**Fix — SMC Reset (one time only, after first boot from macOS):**

1. Shut down completely: `sudo systemctl poweroff -i` (on this logind setup `shutdown -h now` may be refused; `-i` ignores inhibitors)
2. Hold **Shift left + Control left + Option left + Power** simultaneously for 10 seconds
3. Release all keys, then press **Power** to boot normally

The SMC Reset power-cycles the chip back to 115200 baud. After that Linux initializes it correctly
and resets it to 115200 on every shutdown — so subsequent boots work without SMC Reset.

### "Bluetooth won't turn on at all" — rfkill soft-block persisted across boots (fixed by Stage 5f)

The most common everyday failure here isn't hardware — it's a stuck rfkill soft-block. If you ever
disable Bluetooth from GNOME (a natural reaction when a device won't pair), `systemd-rfkill` saves
that "blocked" state to `/var/lib/systemd/rfkill/` and **restores it on every boot**. Result:
`bluetoothctl show` reports `Powered: no`, GNOME shows Bluetooth off, and it stays dead across
reboots.

`AutoEnable=true` in `/etc/bluetooth/main.conf` does **not** fix this on its own — verified with a
controlled A/B test on this hardware. `systemd-rfkill` restores the block *before* `bluetoothd`
starts, and a soft-blocked adapter cannot be powered on:

```
systemd-rfkill.service   → restores soft=1 (from the saved "blocked" state)
bluetooth.service        → bluetoothd starts; AutoEnable can't power a blocked adapter → Powered: no
```

**Fix (Stage 5f, automatic):** a oneshot unit `bluetooth-rfkill-unblock.service` runs
`rfkill unblock bluetooth`, ordered `After=systemd-rfkill.service` and `Before=bluetooth.service`,
so it clears the block in the window between the restore and `bluetoothd`. Together with
`AutoEnable=true`, Bluetooth comes up `Powered: yes` every boot regardless of any saved block.

Manual commands, if you ever need them:

```bash
rfkill list bluetooth                                # "Soft blocked: yes" = the trap
sudo rfkill unblock bluetooth                        # clear it now
bluetoothctl power on                                # power the adapter on
systemctl status bluetooth-rfkill-unblock.service    # did the boot unblock run? (status=0/SUCCESS)
cat /var/lib/systemd/rfkill/*bluetooth               # persisted state: 0 = unblocked, 1 = blocked
```

**Trade-off:** Bluetooth now always comes up available at boot — a deliberate *persistent* disable
won't survive a reboot (disabling it within a session still works). On this hardware there's no
working suspend and the laptop runs on AC, so this costs nothing. To opt out:
`sudo systemctl disable bluetooth-rfkill-unblock.service`.

> Note: this rfkill soft-block is a **software** state and is distinct from the two hardware issues
> above (UART baudrate / SMC reset, and the `Reset failed (-110)` at boot). Soft-block =
> `Powered: no` with a clean adapter; hardware = `hci0` timing out or `DOWN`.

### WiFi/Bluetooth can come up unresponsive

WiFi (BCM4350 on PCIe) and Bluetooth (BCM4350C0 on UART) are the **same physical Broadcom combo
chip**. A warm reboot (`sudo reboot`) does **not** fully power-cycle this chip. Either side can come up
unresponsive:

- **WiFi**: `brcmfmac: brcmf_chip_recognition: MMIO read failed: 0xffffffff` → `brcmf_pcie_probe: failed` (chip returns all-ones on PCIe = not responding)
- **Bluetooth**: `command 0xfc18 tx timeout` → `BCM: Reset failed (-110)` (chip times out on UART), `hci0` stays `DOWN`

This is a **hardware-level limitation, not a software bug** — none of this repo's hooks run on
reboot.

⚠️ **For Bluetooth, re-measurement says warm reboot is not the cause.** In July, across 173 boots, a
fast restart (<45 s gap) looked like it doubled the risk of a dead controller — 21% vs 10%, `p = 0.055`,
found on the same data the idea came from. Re-measured on 13 September across all 264 boots with
Bluetooth init: on the boots **after** that analysis the effect did not repeat — 9% after a fast
restart vs 17% after a long power-off — and across all boots it is 18% vs 13%, `p = 0.21`. What
stays true: on about **one boot in seven** the chip does not answer its very first command, before
any firmware is read, with no known correlate. Full analysis in
[TODO.md, section 1.3](TODO.md#13-teoria-warm-reboot--măsurată-nu-presupusă-27-iul).

**Recovery: a full power-off, not a warm reboot.**

```bash
sudo systemctl poweroff -i    # 'shutdown -h now' may be refused on this logind setup; -i ignores inhibitors
# wait ~10 seconds, then power on
```

A complete power-off de-powers the Broadcom chip so it comes up clean. Re-running the setup script
does **not** help — there is no software fix for an unresponsive chip. (Tip: the distinction shows in
the log — error `-16` / EBUSY means the chip still answered and BT worked; error `-110` / timeout
means the chip is fully unresponsive and needs the power cycle.)

## WiFi (BCM4350) — chronic firmware desync & the July 2026 kernel panic (mitigated by Stage 5g)

On 2026-07-07 this machine kernel-panicked (`Kernel panic - not syncing: Fatal exception in
interrupt`) after ~63 minutes of uptime under normal WiFi load (streaming + Docker). The full chain
was captured in the EFI pstore crash dump (archived to `/var/lib/systemd/pstore/`):

1. `DMAR: [DMA Write] Request device [02:00.0] ... PTE Write access is not set` — the WiFi chip
   attempted a DMA write to memory it doesn't own; the IOMMU (VT-d) blocked it.
2. `brcmfmac: brcmf_msgbuf_get_pktid: Invalid packet id 48 (not in use)` — the firmware↔driver
   message ring desynced.
3. A corrupted skb escaped into the network stack claiming **125 fragments in a 17-slot array**
   (two UBSAN out-of-bounds warnings in `skbuff.h`).
4. `memcpy` dereferenced a garbage frag pointer → general protection fault in softirq context
   (`irq/65-brcmf_pc`) — unrecoverable in interrupt context → panic.

This is **not** a kernel regression: the precursor (`Invalid packet id`, usually paired with a DMAR
fault from the same device `02:00.0`) has fired **93 times between May 20 and Aug 8**, across both
7.0.x and 7.1.x kernels. The driver normally recovers silently; on Jul 7 the corruption reached the
network stack before recovery. Root cause: the generic Broadcom firmware (Nov 2015, from
`firmware-brcm80211`) running without Apple's board-specific NVRAM/CLM data — the same gap behind
the `failed to load ...MacBookPro14,1.txt/.clm_blob` boot messages and the 2.4 GHz channel limit.

**Mitigations (Stage 5g, automatic):**

- WiFi power management **off** — `wifi.powersave = 2` in
  `/etc/NetworkManager/conf.d/wifi-powersave-off.conf` (the laptop always runs on AC, so this costs
  nothing). ⚠️ **Measured: this did not reduce the desync rate.** 23 events in the ~50 days before
  it, 70 in the ~31 days after — the rate went *up*, tracking usage rather than the setting. It is
  kept because it costs nothing, not because it works. See [TODO.md, section 2.2](TODO.md#22-datele-reale--mitigarea-din-8-iulie-nu-a-oprit-desincronizarea).
- `kernel.panic = 10` in `/etc/sysctl.d/99-panic-reboot.conf` — if it ever panics again, the
  machine reboots itself after 10 s instead of freezing until someone holds the power button.
- The IOMMU stays **on**. Do **not** use `intel_iommu=off` to silence the DMAR faults — the IOMMU
  is exactly what blocks the chip's rogue DMA writes; without it they become silent memory
  corruption.

Manual checks:

```bash
iw dev wlp2s0 get power_save                     # expect "Power save: off"
cat /proc/sys/kernel/panic                       # expect 10
journalctl _TRANSPORT=kernel --since "30 days ago" -g 'Invalid packet id' \
  | grep -c 'Invalid packet id'                  # desync frequency (~2/day is the current normal)
                                                 # NOTE: plain 'journalctl -k' implies -b = this boot only
sudo ls -la /var/lib/systemd/pstore/             # archived EFI crash dumps, if any new panic happened
```

**The Apple firmware files do not exist** — investigated Jul 2026 (see `TODO.md`): upstream
linux-firmware and every community source only carry the generic `.bin`; on **non-T2** Macs, macOS
itself has no separate nvram/CLM files either — calibration lives in the chip's OTP (which brcmfmac
already reads) and regulatory data is embedded in Apple's own "bmac" firmware, which is
architecturally incompatible with brcmfmac. The practical impact is near zero: despite the
"limited channels" boot message, the full 5 GHz channel set (36–165) is enabled and 5 GHz networks
are visible in scans — if you're stuck on 2.4 GHz, check the **router's** 5 GHz band, not this
machine. The chronic desync remains a generic-firmware quirk, handled by the Stage 5g mitigations.

## Tested on

**Debian forky, on the MacBook.** Currently (2027-01-01) `7.3.11+deb14-amd64`, with `7.3.9+deb14-amd64` kept
installed as a fallback. DKMS modules, built for both:
- `facetimehd/000340-g4159eef064` (patjak `master` of 20 Nov 2026);
- `snd_hda_macbookpro/0.1-cdb49479dd`: not `master`, but the head of the open
  [PR #238](https://github.com/davidjo/snd_hda_macbookpro/pull/238), installed by hand on 30 Nov 2026. `master`
  (still `1931615d72`) fails to build for 7.3.6 and for 7.3.11. Until #238 is merged, re-running the setup on these kernels
  stops at Stage 2.

Checked with PR #238 on 2026-11-30, on 7.3.6: playback through the speakers and the internal microphone.
Measured on 2026-11-23, on 7.3.5, with `master`: a 1 kHz tone played through the speakers reaches the internal
microphone at −30.6 dBFS, against −30.5 dBFS with the driver before it. **The headphone jack was not tested**
with either.

**Debian trixie: build-tested only**, in clean chroots (mmdebstrap) with the headers of trixie's
6.12 kernel and, from trixie-backports, 7.3.4. `facetimehd` builds for both. The audio driver from
upstream `master` builds for 7.3.4 but **not for 6.12**: its `dkms.conf` now expects the source
layout of 6.17 and later. With [PR #233](https://github.com/davidjo/snd_hda_macbookpro/pull/233) (open) it builds
for 6.12 and 7.3.4 alike, one DKMS version built for both kernels side by side. Until #233 is merged, the audio
driver does not install on trixie's own kernel.

**Debian sid:** not tested separately. On 2026-11-23 it has the same kernel as forky (7.3.5).

> DKMS builds a module only for the kernels it is installed against. Stages 2 and 4 install the audio
> and camera drivers for every kernel with headers; anything replaced by hand covers only the kernels
> it was installed against. Check that `dkms status` lists **every** kernel you might boot: on 2026-09-12
> `facetimehd` was briefly present for `7.1.13` only, which would have left the fallback kernel
> without a camera. `sudo dkms install -m <module> -v <version> -k <kernel>` fills the gap.

Nothing in this repo is pinned to a kernel version. Since May 2026 the machine has run kernels from
`7.0.x` to `7.3.11`; the DKMS modules rebuild themselves on upgrade, as long as their source supports the new kernel
(see the audio driver above). The camera stack was re-verified
end to end after `7.1.3 → 7.1.6` (identical `v4l2-compliance` result, capture working from 320x240 to
1296x736).

> ⚠️ **The audio DKMS build needs kernel.org at every kernel upgrade.** The driver's install script
> downloads the kernel's sound sources from kernel.org for each kernel it builds against. That fails
> for `-rc` kernels, which are not in the release directory it downloads from (kernel.org has them
> only as git snapshots), and while kernel.org is unavailable, as during the 3–4
> July 2026 outage ([#195](https://github.com/davidjo/snd_hda_macbookpro/issues/195),
> [#196](https://github.com/davidjo/snd_hda_macbookpro/issues/196)). End-of-life series are still
> served. When the build fails, the kernel package is left half-configured (no initramfs, no GRUB
> entry); `sudo dpkg --configure -a` re-runs the build and the rest of the kernel installation.
> [PR #189](https://github.com/davidjo/snd_hda_macbookpro/pull/189) would make the script use the
> local `linux-source-<X.Y>` package instead; until it lands, the setup neither installs nor uses `linux-source`.
