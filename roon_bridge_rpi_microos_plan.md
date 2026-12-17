# Micro-Linux Roon Bridge Appliance for Raspberry Pi 4 & 5 (Schiit Yggdrasil Unison 384 + Gigabit LAN)

> **Companion document:** For **Raspberry Pi Zero 2 W** (wireless-only `wlan0`, 512 MB RAM, mandatory microSD Mode B, any class-compliant USB DAC), see [`roon_bridge_rpi0w2_microos_plan.md`](roon_bridge_rpi0w2_microos_plan.md).

## 1. Objective & Architectural Thesis

Run **official Roon Bridge (Linux ARMv8 / `.NET 10`)** directly on a **Raspberry Pi 4 Model B** or **Raspberry Pi 5** as a **single-purpose, RAM-resident Micro-Linux appliance** dedicated exclusively to **wired Gigabit Ethernet (`eth0`)** and your **Schiit Yggdrasil (Unison 384)** USB DAC—replacing the entire general-purpose Linux distribution with a minimal, purpose-built kernel + `initramfs` runtime:

- **Eliminated:** Raspberry Pi OS / Debian userland, `systemd`, `udev`/`systemd-udevd`, `dbus`, `bash`/`/bin/sh`, `coreutils`, SSH, cron, journald/syslog, package managers, Wi-Fi/Bluetooth stacks, GPU/HDMI/framebuffer drivers, HID/input subsystems, loadable kernel modules (`CONFIG_MODULES=n`), and any ext4/writable root filesystem.
- **Retained (and treated strictly as hardware/ABI firmware):** A hyper-stripped, monolithic **Linux 6.12 LTS (`PREEMPT_RT`)** kernel (`bcm2711` for RPi4 or `bcm2712` with 4 KiB pages for RPi5) acting solely as the hardware driver & ABI layer required by Roon's closed-source multi-process `.NET 10` ELF binaries (`RoonBridge`, `RoonBridgeHelper`, `RAATServer`, `processreaper`), paired with a **100% open-source, redistributable `base-initramfs8`** and a **unified static Rust PID 1 (`/init`)**.
- **Clean Licensing Split (Zero Roon Redistribution):** This project never bundles, mirrors, or redistributes Roon Labs binaries. Releases ship only open-source firmware (`kernel8.img` + `base-initramfs8` + OSS license/source manifest); users supply their own official `RoonBridge_linuxarmv8.tar.bz2` downloaded directly from Roon Labs via **FAT32 drag-and-drop**, **1-second local `roon-pack` initramfs overlay concatenation**, or **opt-in `roon.url=` network fetch**.
- **Shared Across Both Boards (~80% Identical):** Same `base-initramfs8`, same user-supplied `RoonBridge_linuxarmv8.tar.bz2`, same Debian Trixie `arm64` `glibc`/ALSA/OpenSSL closure, same `--disable-udev` netlink `libusb-1.0.so.0`, same static Rust `/init`, and same Schiit Yggdrasil Unison 384 configuration. Only the **kernel Kconfig fragment**, **DTB / boot files**, and **IRQ names** differ between RPi4 and RPi5.
- **Operational Properties:**
  - **100% RAM execution after boot:** Zero SD card reads/writes during playback (or **zero SD card installed at all** via RPi4/RPi5 SPI EEPROM network boot).
  - **Pull-the-plug safe:** Hard power cuts cannot corrupt anything.
  - **Deterministic latency:** Core-isolated `PREEMPT_RT` kernel with PCIe ASPM performance mode and dedicated CPU cores for Ethernet IRQs, USB DAC xHCI IRQs, and `RAATServer`.
  - **Fast cold boot:** ~3–5 s on RPi4 / ~2–3 s on RPi5 with concatenated zstd overlay (~7–10 s / ~4–5 s with drag-and-drop `.tar.bz2` extraction).

---

## 2. System Architecture & Board Comparison

```mermaid
flowchart TD
    EEPROM["SPI Boot EEPROM (SD FAT32 or Diskless HTTP/TFTP boot.img)"] --> BOOT["RPi4: start4cd.elf + bcm2711 DTB | RPi5: EEPROM VPU + bcm2712 DTB"]
    BOOT -->|"Loads kernel8.img + base-initramfs8 (+ optional roon-overlay)"| MEM["Pure RAM Execution (Zero Disk I/O After Boot)"]

    subgraph MEM ["Shared Appliance Runtime (4 KiB ARM64)"]
        K["Monolithic Linux 6.12 PREEMPT_RT Kernel (~3–4.5 MB Image.gz, CONFIG_MODULES=n)"]
        INIT["/init — Unified Static Rust musl PID 1"]
        TMPFS["/var/roon (64 MB Capped tmpfs + Log Watchdog)"]
        RB["User-Supplied RoonBridge (.NET 10) -> RoonBridgeHelper + RAATServer + processreaper"]

        K -->|"exec /init"| INIT
        INIT -->|"Mounts /proc /sys /dev /var/roon + Seeds UUID"| TMPFS
        INIT -->|"RTNetlink + DHCPv4 + 224.0.0.0/4 Multicast Route"| NIC["eth0 GbE (Core 0 IRQ) — RPi4: BCMGENET | RPi5: RP1 MACB"]
        INIT -->|"Resolves Payload (Overlay / RO FAT32 / Opt-In URL) + Core 2-3 execve"| RB
        RB <-->|"State & Capped Logs"| TMPFS
    end

    RB -->|"Direct ALSA hw:0,0 + Netlink libusb-1.0"| USB["USB-A xHCI (Core 1 IRQ) — RPi4: VL805 PCIe | RPi5: RP1 DWC3"]
    USB -->|"Async UAC2 PCM (16–32 bit / 44.1–384 kHz)"| DAC["Schiit Yggdrasil (Unison 384 USB-C)"]
    NIC <-->|"UDP 9003 SOOD / TCP 9200 / TCP+UDP 30000-65535"| CORE["Roon Core on LAN"]
```

### 2.1 Raspberry Pi 4 vs. Raspberry Pi 5 Comparison

| Dimension | Option 1: Raspberry Pi 4 Model B (`rpi4`) | Option 2: Raspberry Pi 5 (`rpi5`) |
| :--- | :--- | :--- |
| **SoC & CPU** | BCM2711 (4× Cortex-A72) | BCM2712 (4× Cortex-A76, ~2× faster `.NET 10` JIT startup) |
| **I/O Southbridge** | On-SoC Ethernet (`bcmgenet`) + external VIA **VL805** USB 3.0 over PCIe Gen 2 x1 | Raspberry Pi **RP1** southbridge over PCIe Gen 2 x4 (hosts both Ethernet and dual USB controllers with MSI-X) |
| **Boot Firmware on FAT32** | Requires `start4cd.elf` + `fixup4cd.dat` (selected automatically via `gpu_mem=16`) + `bcm2711-rpi-4-b.dtb` + `overlays/{disable-bt,disable-wifi}.dtbo` | **EEPROM-resident:** No `start*.elf` or `fixup*.dat` files on FAT32 at all—only `bcm2712-rpi-5-b.dtb`, `overlays/{disable-bt-pi5,disable-wifi-pi5}.dtbo`, `config.txt`, `cmdline.txt`, `kernel8.img`, `initramfs8` |
| **Kernel Page Size** | Native 4 KiB (`CONFIG_ARM64_4K_PAGES=y`) | Defaults to 16 KiB in `bcm2712_defconfig` — **explicitly override to `CONFIG_ARM64_4K_PAGES=y`** (booted as `kernel8.img`) to guarantee 100% compatibility with RoonBridge's `.NET 10` / native RAAT binaries |
| **USB Host Stack** | `USB_XHCI_PCI` (VL805) + mandatory VPU mailbox `RPI_FIRMWARE_NOTIFY_XHCI_RESET` (`RESET_RASPBERRYPI=y`) + `SWIOTLB` (3 GiB PCIe DMA ceiling) | `MFD_RP1` + `USB_DWC3` + `USB_XHCI_HCD` (**two independent xHCI host controllers**, no VL805 reset quirk, no 3 GiB DMA ceiling) |
| **Ethernet Driver & PHY** | `BCMGENET` + `MDIO_BCM_UNIMAC` + `BROADCOM_PHY` (`BCM54213PE`) | `MACB` (Cadence GEM on RP1) + `BROADCOM_PHY` (`BCM54213PE`) |
| **EEE (802.3az) Handling** | `dtparam=eee=off` in `config.txt` (appends `genet.eee=N`, preventing `BCM54213PE` LPI link flaps) | Already hard-disabled in `bcm2712-rpi-5-b.dts` (`eee-broken-1000t; eee-broken-100tx;` on `phy1` — no `dtparam` or switch-port workaround needed) |
| **Bring-Up Serial UART** | GPIO 14/15 — with `dtoverlay=disable-bt`, `serial0` routes to PL011 `uart0` (**`console=ttyAMA0,115200 earlycon=pl011,0xfe201000`**, requires `enable_uart=1`) | Dedicated 3-pin JST-SH Debug UART header (**`console=ttyAMA10,115200`**) |
| **Thermals & Power** | Cool with passive heatsink (~2.5–3 W idle) | Slightly warmer (~3–4 W idle): use a passive aluminum case (zero fan drivers needed), or keep `PWM_RP1` + `SENSORS_PWM_FAN` if using the RPi5 Active Cooler |
| **Cold Boot to Roon Ready** | ~3–5 seconds (overlay) / ~7–10 s (FAT32 `.tar.bz2`) | ~2–3 seconds (overlay) / ~4–5 s (FAT32 `.tar.bz2`) |

### 2.2 Target DAC Profile: Schiit Yggdrasil (Unison 384)

The **Unison 384** interface (Schiit's proprietary Microchip PIC32 UAC2 receiver, USB VID `0x30be`) is identical across RPi4 and RPi5 and simplifies the appliance in five concrete ways:

| Hardware Trait | Architectural Implication for This Appliance |
| :--- | :--- |
| **Pure Asynchronous UAC2, PCM-Only (up to 32-bit / 384 kHz)** | Supports `44.1 / 48 / 88.2 / 96 / 176.4 / 192 / 352.8 / 384 kHz` (`S16_LE`, `S24_3LE`, `S32_LE`). **No Native DSD or DoP** support on hardware—no DSD kernel quirks required; set Roon Core's DSD strategy to *Convert to PCM*. |
| **Zero USB HID / Zero UAC2 Hardware Mixer** | Confirms **`CONFIG_HID=n`** and **`CONFIG_USB_HID=n`** unconditionally (no USB volume/button interface; volume lives on your preamp or Forkbeard BLE). Completely avoids RoonBridge's `usbfs` HID-detach bug and ALSA mixer quirks. |
| **Electromagnetic + Electrostatic Galvanic Isolation & Own Linear PSU** | Unison 384 isolates the DAC from the Pi's USB ground/power rails and draws negligible bus power—no external powered USB hub needed. Connect directly from one Pi USB-A port to the Yggdrasil Unison 384 USB-C input with a short, shielded USB-A to USB-C data cable. |
| **Mechanical Muting Relays on Stream / Rate Transitions** | Because there are zero OS system sounds, zero PipeWire/PulseAudio idle suspend cycles, and `usbcore.autosuspend=-1` is enforced, spurious relay clicks are eliminated. Configure **Resync Delay = 250–500 ms** in Roon Core Device Setup so the relay unmutes before the first samples arrive after a clock-family switch (`44.1 kHz <-> 48 kHz`). |
| **Exclusive `card0` Binding** | With onboard audio (`SND_BCM2835`, `SND_RP1_AUDIO_OUT`), promoted virtual cards (`CONFIG_SND_DRIVERS=n`, eliminating `SND_DUMMY`/`SND_ALOOP`), and HDMI/DRM disabled, the Yggdrasil Unison 384 is deterministically ALSA **`card0` (`hw:0,0`)** on every boot on both RPi4 and RPi5. |

**Recommended Roon Core Device Setup (for this zone):**
- **Volume Control:** `Fixed Volume` *(or `DSP Volume` if you have no external preamp/Forkbeard volume)*
- **DSD Playback Strategy:** `Convert to PCM`
- **Max Sample Rate (PCM):** `Up to 384 kHz`
- **Max Bits Per Sample (PCM):** `32`
- **Resync Delay:** `250 ms` (bump to `500 ms` if the very start of a track is clipped when switching between 44.1 kHz and 48 kHz families)

### 2.3 CPU Core & Interrupt Partitioning (4-Core ARM64)

| Core | Kernel Isolation Flags | Assigned Workload (RPi4 / RPi5) | Priority / Policy |
| :--- | :--- | :--- | :--- |
| **Core 0** | Housekeeping (`irqaffinity=0`) | Ethernet RX/TX IRQs (`bcmgenet` on RPi4; `macb` / `1f00100000.ethernet` on RPi5), kernel timers, `/init` supervisor + DHCP lease renewal | Default (`SCHED_OTHER`), Ethernet IRQ `FIFO 60` |
| **Core 1** | Dedicated USB Audio I/O | USB xHCI threaded IRQ exclusively (`xhci_hcd` on RPi4; `xhci-hcd:usb*` on RPi5) | Threaded IRQ pinned to Core 1, `SCHED_FIFO 85` |
| **Core 2–3** | `isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3` | `RoonBridge`, `RoonBridgeHelper`, `RAATServer`, `processreaper` | `RAATServer` audio thread elevated (`SCHED_FIFO 75`), tickless cores |

---

## 3. Target Runtime Contract: Official Roon Bridge (Late 2026)

As of **RoonBridge 2.71 (August/September 2026)**, `RoonBridge_linuxarmv8.tar.bz2` bundles a self-contained **.NET 10** runtime. Both RPi4 and RPi5 targets share this exact contract:

| Subsystem | Hard Requirement | How This Architecture Satisfies It |
| :--- | :--- | :--- |
| **Process Tree** | `RoonBridge.exe` (launched via `.roonhost/RoonBridge` symlink, NOT the `#!/bin/sh` wrapper `Bridge/RoonBridge`) spawns `RoonBridgeHelper`, `RAATServer`, and `processreaper` via `fork`/`execve` | Standard Linux process model in kernel; `/init` acts as PID 1 reaper and watchdog without needing `/bin/sh`. |
| **C Runtime & Linker** | **`glibc >= 2.34`** (mandatory on ARM64 for `.NET 10`), `ld-linux-aarch64.so.1`, `libstdc++.so.6`, `libgcc_s.so.1`, `libz.so.1`, **`libzstd.so.1`** (required by Trixie OpenSSL 3.5 `libcrypto.so.3`) | Harvested cleanly from a pinned **Debian 13 (Trixie) `arm64`** sysroot (`glibc 2.41`, `libzstd1`). |
| **Crypto & Globalization** | `libssl.so.3`, `libcrypto.so.3` (+ `/etc/ssl/certs/ca-certificates.crt`), and `libicu` (`.NET 10` checks for `libicu`) | Include OpenSSL 3 + `libzstd.so.1` + CA bundle; drop `libicudata` (~30 MB) via `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` (verified on RoonBridge 2.71). |
| **ALSA Audio** | `libasound.so.2` (>= 1.0.29, exporting all 89 `snd_*` symbols imported by `libraatmanager.so` including **28 `snd_mixer_*`** across `@ALSA_0.9` and `@ALSA_0.9.0rc4`), `/dev/snd/*`, `/proc/asound/card0/{usbid,stream0}`, minimal `alsa.conf` | Kernel `CONFIG_DEVTMPFS_MOUNT=y` auto-creates `/dev/snd/*` with zero `udev`; onboard & virtual audio disabled so Yggdrasil Unison 384 is always `card0` (`hw:0,0`). Userspace ships a **Tier 1 stripped `hw`-only `alsa-lib` with `--enable-mixer` retained** (~518 KiB, zero `dmix`/`plug`/`rate`/MIDI/UCM), with an optional **Tier 2 direct-`ioctl` shim** (~25 KB). |
| **USB Enumeration** | `RAATServer` (`libraatmanager.so`) `dlopen()`s unversioned **`libusb-1.0.so`** and probes `/dev/bus/usb/BBB/DDD` + `/sys/bus/usb` | **Critical:** Cross-compile `libusb-1.0` with **`--disable-udev`** so it uses direct kernel `NETLINK_KOBJECT_UEVENT` instead of Debian's `libudev` build, **and ship the unversioned symlink `libusb-1.0.so -> libusb-1.0.so.0`**—preserving full Unison 384 hot-plug/power-cycle detection without `udevd`. |
| **FD Limit** | `ulimit -n 8192` minimum | `/init` calls `setrlimit(RLIMIT_NOFILE, 8192)` directly before spawning `RoonBridge`. |
| **Network Ports** | UDP `9003` + multicast `239.255.90.90:9003` (SOOD), TCP `9200` (RAAT control), dynamic TCP `30000–65535` (audio), dynamic UDP `30000–65535` (clock sync) | No firewall/netfilter in kernel; `/init` adds explicit `224.0.0.0/4 dev eth0` multicast route so SOOD works even without a default gateway. |
| **Endpoint Identity** | `/var/roon/.rmembid` (`machine_id`), `/var/roon/RoonBridge/Settings/unique_id` & `/var/roon/RAATServer/Settings/{unique_id,device_*.json}` | Seeded deterministically from the Pi's hardware serial (`/proc/device-tree/serial-number`) or hydrated from a tiny read-only FAT32 config blob. |

---

## 4. Layer-by-Layer Engineering Design

### 4.1 Layer 1: Boot Firmware, `config.txt`, and `cmdline.txt`

> [!TIP]
> **Why `kernel8.img` + separate `initramfs8` (on BOTH RPi4 and RPi5)?**
> On RPi4, VideoCore places the Device Tree Blob near `0x02600000` (~38 MiB), so embedding a large initramfs inside `kernel8.img` risks colliding with `device_tree_address`. Keeping `kernel8.img` (~3.5–4.5 MB `Image.gz`) and `initramfs8` (either open-source `base-initramfs8` ~5–6 MB or user-concatenated `base-initramfs8 + roon-overlay.cpio.zst` ~15–16 MB on RoonBridge 2.71) separate via `auto_initramfs=1` avoids DTB collisions, allows swapping RoonBridge in <1 second without relinking the kernel, and lets **RPi5 boot the exact same `kernel8.img` / `initramfs8` naming** (RPi5's EEPROM automatically falls back to `kernel8.img` + `initramfs8` whenever `kernel_2712.img` is absent). For single-file atomic deployment or diskless HTTP boot, wrap the boot directory into one raw FAT32 **`boot.img`** via `boot_ramdisk=1` (up to 180 MiB on both RPi4 and RPi5).

#### Option 1 — Raspberry Pi 4 Boot Files & Config
- **Boot files on FAT32 (7 root files + `overlays/` directory, + optional user-dropped `RoonBridge_linuxarmv8.tar.bz2` in Mode A):** `start4cd.elf`, `fixup4cd.dat`, `bcm2711-rpi-4-b.dtb`, `overlays/disable-wifi.dtbo`, `overlays/disable-bt.dtbo`, `config.txt`, `cmdline.txt`, `kernel8.img`, `initramfs8`.
- **Important RPi4 firmware rule:** Do **not** set `start_file=start4cd.elf` / `fixup_file=fixup4cd.dat` explicitly—the RPi4 bootloader rejects explicit cut-down firmware selection. Specifying **`gpu_mem=16`** alone automatically loads `start4cd.elf` + `fixup4cd.dat`.
- **UART Pin-Mux Note (`disable-bt`):** Loading `dtoverlay=disable-bt` disables `uart1` (mini-UART / 8250 at `0xfe215040`) and restores the full **PL011 UART (`uart0` / `ttyAMA0` at `0xfe201000`)** onto GPIO 14/15, so bring-up serial console uses **PL011**, not `uart8250`.

```ini
# boot/rpi4/config.txt
[all]
arm_64bit=1
gpu_mem=16
auto_initramfs=1

# Fast headless boot
disable_splash=1
boot_delay=0
camera_auto_detect=0
display_auto_detect=0

# Silence unused radios (requires overlays/{disable-wifi,disable-bt}.dtbo on FAT32),
# header buses & onboard audio so Yggdrasil is strictly ALSA card0
dtoverlay=disable-wifi
dtoverlay=disable-bt
dtparam=audio=off
dtparam=i2c_arm=off
dtparam=spi=off
dtparam=i2s=off

# Disable Ethernet EEE (appends genet.eee=N) and turn off flashing RJ45 PHY LEDs (4 = Off on Pi 4/5 BCM54213PE)
dtparam=eee=off
dtparam=eth_led0=4
dtparam=eth_led1=4

# Optional (only if CONFIG_LEDS_CLASS=y is retained): silence board ACT/PWR LEDs
# dtparam=act_led_trigger=none
# dtparam=pwr_led_trigger=none

# Uncomment ONLY during Phase 3 UART bring-up (GPIO 14/15 -> PL011 ttyAMA0 via disable-bt):
# enable_uart=1
```

```text
# boot/rpi4/cmdline.txt (single line)
quiet loglevel=3 isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0 usbcore.autosuspend=-1 pcie_aspm=off panic=5
```
*(RPi4 bring-up override with `dtoverlay=disable-bt` active: replace `quiet loglevel=3` with **`console=ttyAMA0,115200 earlycon=pl011,0xfe201000 loglevel=7`** — do NOT use `earlycon=uart8250,mmio32,0xfe215040`, because `disable-bt` disables `uart1` and switches GPIO 14/15 to PL011 `uart0` at `0xfe201000`!)*

#### Option 2 — Raspberry Pi 5 Boot Files & Config
- **Boot files on FAT32 (5 root files + `overlays/` directory, + optional user-dropped `RoonBridge_linuxarmv8.tar.bz2` in Mode A — no `start*.elf` or `fixup*.dat`):** `bcm2712-rpi-5-b.dtb`, `overlays/disable-wifi-pi5.dtbo`, `overlays/disable-bt-pi5.dtbo` *(note: generic `dtoverlay=disable-bt` / `disable-wifi` require `overlays/overlay_map.dtb` on RPi5 to remap to the `-pi5` variants; referencing `disable-*-pi5` directly avoids needing `overlay_map.dtb`)*, `config.txt`, `cmdline.txt`, `kernel8.img` (4 KiB-page `bcm2712` build), `initramfs8`.

```ini
# boot/rpi5/config.txt
[all]
auto_initramfs=1

# Fast headless boot (arm_64bit & gpu_mem are obsolete/ignored on Pi 5)
disable_splash=1
boot_delay=0
camera_auto_detect=0
display_auto_detect=0

# Silence unused radios (uses Pi 5-specific overlays; requires overlays/{disable-wifi-pi5,disable-bt-pi5}.dtbo)
# and unused header buses (Pi 5 has no onboard 3.5mm BCM audio, rp1_i2s0 defaults to disabled, and external
# pciex1 FPC slot already defaults to off in bcm2712-rpi.dtsi; internal RP1 stays on)
dtoverlay=disable-wifi-pi5
dtoverlay=disable-bt-pi5
dtparam=i2c_arm=off
dtparam=spi=off

# Turn off flashing RJ45 PHY LEDs (4 = Off on Pi 4/5 BCM54213PE)
# Note: 802.3az EEE is already hard-disabled in bcm2712-rpi-5-b.dts (eee-broken-1000t / eee-broken-100tx)
dtparam=eth_led0=4
dtparam=eth_led1=4

# Optional: disable onboard RTC if not needed, or silence Active Cooler on passive cases
# dtparam=rtc=off
# dtparam=cooling_fan=off
# dtparam=act_led_trigger=none
# dtparam=pwr_led_trigger=none

# Optional: tune RPi5 Active Cooler curve if installed
# dtparam=fan_temp0=55000,fan_temp0_hyst=5000,fan_temp0_speed=75
```

```text
# boot/rpi5/cmdline.txt (single line)
quiet loglevel=3 numa_policy=interleave isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0 usbcore.autosuspend=-1 pcie_aspm=off panic=5
```
*(RPi5 notes: `numa_policy=interleave` preserves `bcm2712-rpi.dtsi`'s 4-way fake NUMA interleaving alongside EEPROM-injected `numa=fake=4`. For bring-up serial logging, replace `quiet loglevel=3` with `console=ttyAMA10,115200 loglevel=7` and plug a 3.3V USB-TTL adapter into the dedicated 3-pin JST-SH Debug UART header.)*

- **Shared `cmdline.txt` notes (both boards):**
  - **`usbcore.autosuspend=-1`** prevents USB suspend during silence so Yggdrasil's muting relays never click spuriously.
  - **`pcie_aspm=off`** prevents PCIe link power-state transitions on the VL805 (RPi4) or RP1 (RPi5) links.
  - *Optional static IP override:* append `roon.ip=192.168.1.50/24 roon.gw=192.168.1.1 roon.host=roon-pi` (parsed directly by `/init`).
  - *Optional network payload provisioning (Mode C):* append `roon.url=http://192.168.1.10:8080/RoonBridge_linuxarmv8.tar.bz2 roon.sha256=<64-hex-sha256>` (or opt-in direct upstream HTTPS URL; see Section 4.5).

---

### 4.2 Layer 2: Hyper-Stripped Monolithic Linux Kernel (`rpi-6.12.y`)

Use the official `raspberrypi/linux` **`rpi-6.12.y`** LTS branch for both targets:
- **Mainline `PREEMPT_RT` on ARM64** (no out-of-tree patches needed).
- **Mature `snd-usb-audio` UAC2 asynchronous driver:** Schiit Unison 384 is strictly UAC2-compliant PCM up to 32-bit/384 kHz (`S16_LE` / `S24_3LE` / `S32_LE`) with zero proprietary vendor drivers or DSD quirks required.
- **Zero Loadable Modules (`CONFIG_MODULES=n`):** Every needed driver is compiled built-in (`=y`). No `/lib/modules`, no `kmod`, no `modprobe`.

#### Shared Base Kconfig Fragment (`kernel/common_roon_usbdac.fragment`)

Applied on top of `bcm2711_defconfig` (RPi4) or `bcm2712_defconfig` (RPi5) via `scripts/kconfig/merge_config.sh`:

```kconfig
# --- Monolithic, 4 KiB Pages, Real-Time & Zero DVFS Jitter ---
CONFIG_MODULES=n
CONFIG_EXPERT=y
CONFIG_ARM64_4K_PAGES=y
# CONFIG_ARM64_16K_PAGES is not set
CONFIG_PREEMPT_RT=y
CONFIG_NO_HZ_FULL=y
CONFIG_HIGH_RES_TIMERS=y
CONFIG_IRQ_FORCED_THREADING=y
CONFIG_HOTPLUG_CPU=n
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y
CONFIG_CPU_FREQ_GOV_ONDEMAND=n
CONFIG_CPU_FREQ_GOV_SCHEDUTIL=n
CONFIG_CPU_FREQ_GOV_CONSERVATIVE=n
CONFIG_CPU_FREQ_GOV_POWERSAVE=n
CONFIG_CPU_FREQ_GOV_USERSPACE=n
CONFIG_CPU_FREQ_STAT=n
# Optional (zero C-state wake latency; adds ~0.3-0.5 W idle heat — use good heatsink/case):
# CONFIG_CPU_IDLE=n

# --- Initramfs Compression (zstd only) ---
CONFIG_BLK_DEV_INITRD=y
CONFIG_RD_ZSTD=y
CONFIG_RD_GZIP=n
CONFIG_RD_BZIP2=n
CONFIG_RD_LZMA=n
CONFIG_RD_XZ=n
CONFIG_RD_LZO=n
CONFIG_RD_LZ4=n

# --- Essential Pseudo-FS & .NET 10 CoreCLR Syscalls ---
CONFIG_DEVTMPFS=y
CONFIG_DEVTMPFS_MOUNT=y
CONFIG_PROC_FS=y
CONFIG_SYSFS=y
CONFIG_TMPFS=y
CONFIG_SHMEM=y
CONFIG_FUTEX=y
CONFIG_EPOLL=y
CONFIG_EVENTFD=y
CONFIG_TIMERFD=y
CONFIG_SIGNALFD=y
CONFIG_INOTIFY_USER=y
CONFIG_POSIX_TIMERS=y
CONFIG_AIO=y
CONFIG_IO_URING=n
# Test in Phase 1 before disabling (CoreCLR uses POSIX futex/shm, not SysV IPC):
# CONFIG_SYSVIPC=n

# --- Core Platform, PCIe Performance & USB Audio (UAC2 PCM) ---
CONFIG_ARCH_BCM=y
CONFIG_ARCH_BCM2835=y
CONFIG_ARCH_BRCMSTB=y
CONFIG_BCM2835_MBOX=y
CONFIG_RASPBERRYPI_FIRMWARE=y
CONFIG_CLK_RASPBERRYPI=y
CONFIG_PCI=y
CONFIG_PCIE_BRCMSTB=y
CONFIG_PCIEASPM_PERFORMANCE=y
# CONFIG_PCIEASPM_POWERSAVE is not set
CONFIG_USB_SUPPORT=y
CONFIG_USB=y
CONFIG_USB_XHCI_HCD=y
CONFIG_USB_ANNOUNCE_NEW_DEVICES=y

# --- USB Audio Class 2.0 (Built-in, zero onboard/HDMI/I2S/OSS/virtual audio) ---
CONFIG_SOUND=y
CONFIG_SND=y
CONFIG_SND_TIMER=y
CONFIG_SND_PCM=y
CONFIG_SND_HWDEP=y
# Note: SND_USB_AUDIO selects SND_RAWMIDI automatically in Kconfig (do not force =n)
# Critical under CONFIG_MODULES=n: disable SND_DRIVERS so SND_DUMMY/SND_ALOOP (=m in defconfig)
# do not get promoted to =y and steal ALSA card0 ahead of the USB DAC!
CONFIG_SND_DRIVERS=n
CONFIG_SND_SEQUENCER=n
CONFIG_SND_OSSEMUL=n
CONFIG_SND_DESIGNWARE_PCM=n
CONFIG_SND_USB=y
CONFIG_SND_USB_AUDIO=y
CONFIG_SND_USB_UA101=n
CONFIG_SND_USB_CAIAQ=n
CONFIG_SND_USB_6FIRE=n
CONFIG_SND_USB_HIFACE=n
CONFIG_SND_USB_POD=n
CONFIG_SND_USB_PODHD=n
CONFIG_SND_USB_TONEPORT=n
CONFIG_SND_USB_VARIAX=n
CONFIG_SND_BCM2835=n
CONFIG_SND_RP1_AUDIO_OUT=n
CONFIG_SND_SOC=n
CONFIG_SND_HDA_INTEL=n

# --- Core IPv4 + Multicast Networking (SOOD & RAAT) ---
CONFIG_NET=y
CONFIG_INET=y
CONFIG_IP_MULTICAST=y
CONFIG_UNIX=y
CONFIG_PACKET=y
CONFIG_NETLINK_DIAG=n
CONFIG_NETDEVICES=y
CONFIG_ETHERNET=y
CONFIG_PHYLIB=y
CONFIG_BROADCOM_PHY=y

# --- Optional: SD FAT32 (required for Mode A FAT32 RoonBridge drop-in or roon-state.tar) ---
# Board-specific host controller lives in each board fragment (RPi4: MMC_SDHCI_IPROC; RPi5: MMC_SDHCI_BRCMSTB).
# For 100% diskless Mode B (overlay) / Mode C (roon.url=) + deterministic-UUID builds,
# set these to =n (along with CONFIG_COMMON_CLK_RP1_SDIO=n and CONFIG_BLOCK=n):
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_SDHCI=y
CONFIG_MMC_SDHCI_PLTFM=y
CONFIG_MMC_SDHCI_OF_DWCMSHC=n
CONFIG_MMC_SPI=n
CONFIG_VFAT_FS=y
CONFIG_NLS_CODEPAGE_437=y
CONFIG_NLS_ISO8859_1=y

# --- Serial Console (PL011 for both RPi4 with disable-bt and RPi5 ttyAMA10; optionally disable in final prod) ---
CONFIG_SERIAL_AMBA_PL011=y
CONFIG_SERIAL_AMBA_PL011_CONSOLE=y
CONFIG_SERIAL_8250=n
CONFIG_SERIAL_DEV_BUS=n
CONFIG_TTY_PRINTK=n

# --- Aggressive Stripping: Unused Radios, Display, Input, Storage & Promoted =m Defconfig Drivers ---
CONFIG_WLAN=n
CONFIG_WIRELESS=n
CONFIG_CFG80211=n
CONFIG_MAC80211=n
CONFIG_BT=n
CONFIG_RFKILL=n
CONFIG_DRM=n
CONFIG_FB=n
CONFIG_VT=n
CONFIG_LOGO=n
CONFIG_AUXDISPLAY=n
CONFIG_ACCESSIBILITY=n
CONFIG_MEDIA_SUPPORT=n
CONFIG_RC_CORE=n
CONFIG_LIRC=n
CONFIG_STAGING=n
CONFIG_INPUT=n
CONFIG_HID=n
CONFIG_USB_HID=n
CONFIG_USB_STORAGE=n
CONFIG_USB_UAS=n
CONFIG_USB_SERIAL=n
CONFIG_USB_MISC=n
CONFIG_USBIP_CORE=n
CONFIG_SCSI=n
CONFIG_ATA=n
CONFIG_NVME_CORE=n
CONFIG_BLK_DEV_NVME=n
CONFIG_BLK_DEV_SD=n
CONFIG_BLK_DEV_LOOP=n
CONFIG_BLK_DEV_RAM=n
CONFIG_MD=n
CONFIG_ZSWAP=n
CONFIG_EXT4_FS=n
CONFIG_BTRFS_FS=n
CONFIG_BCACHEFS_FS=n
CONFIG_F2FS_FS=n
CONFIG_OVERLAY_FS=n
CONFIG_MSDOS_FS=n
CONFIG_AUTOFS_FS=n
CONFIG_FUSE_FS=n
CONFIG_FSCACHE=n
CONFIG_FS_ENCRYPTION=n
CONFIG_CEPH_FS=n
CONFIG_NET_9P=n
CONFIG_PARTITION_ADVANCED=n
CONFIG_NETWORK_FILESYSTEMS=n

# --- Aggressive Stripping: Unused Onboard Hardware & Buses (Built-in =y in Stock Defconfigs) ---
CONFIG_USB_GADGET=n
CONFIG_USB_DWC2=n
CONFIG_USB_DWCOTG=n
CONFIG_NOP_USB_XCEIV=n
CONFIG_USB_USBNET=n
CONFIG_USB_LAN78XX=n
CONFIG_USB_NET_SMSC95XX=n
CONFIG_MICREL_PHY=n
CONFIG_MAXLINEAR_86110_PHY=n
CONFIG_BCM2835_VCHIQ=n
CONFIG_BRCM_CHAR_DRIVERS=n
CONFIG_BCM_VCIO=n
CONFIG_CMA=n
CONFIG_DMA_CMA=n
CONFIG_DMABUF_HEAPS=n
CONFIG_UDMABUF=n
CONFIG_SPI=n
CONFIG_I2C=n
CONFIG_IIO=n
CONFIG_W1=n
CONFIG_MFD_STMPE=n
CONFIG_MFD_WM5102=n
CONFIG_GPIO_STMPE=n
CONFIG_GPIO_PCA953X_IRQ=n
CONFIG_GPIO_SYSFS=n
CONFIG_BCM2835_THERMAL=n
CONFIG_LEDS_CLASS=n
# Optional: disable watchdog (or keep CONFIG_BCM2835_WDT=y so /init can auto-reset on lockup)
# CONFIG_WATCHDOG=n

# --- Aggressive Stripping: Unused Kernel Subsystems, Tracing & Network Bloat ---
CONFIG_VIRTUALIZATION=n
CONFIG_KVM=n
CONFIG_COMPAT=n
CONFIG_ARMV8_DEPRECATED=n
CONFIG_ANDROID_BINDER_IPC=n
CONFIG_ANDROID_BINDERFS=n
CONFIG_CHECKPOINT_RESTORE=n
CONFIG_BSD_PROCESS_ACCT=n
CONFIG_POSIX_MQUEUE=n
CONFIG_FANOTIFY=n
CONFIG_UEVENT_HELPER=n
CONFIG_OF_CONFIGFS=n
CONFIG_SUSPEND=n
CONFIG_NETFILTER=n
CONFIG_IPV6=n
CONFIG_MPTCP=n
CONFIG_IP_SCTP=n
CONFIG_BRIDGE=n
CONFIG_VLAN_8021Q=n
CONFIG_CAN=n
CONFIG_PPP=n
CONFIG_WIREGUARD=n
CONFIG_NETCONSOLE=n
CONFIG_HAMRADIO=n
CONFIG_IP_ADVANCED_ROUTER=n
CONFIG_IP_MROUTE=n
CONFIG_NET_SCHED=n
CONFIG_NET_CLS_ACT=n
CONFIG_NETKIT=n
CONFIG_IP_PNP=n
CONFIG_TCP_CONG_ADVANCED=n
CONFIG_NETWORK_PHY_TIMESTAMPING=n
CONFIG_SCHED_AUTOGROUP=n
CONFIG_CGROUPS=n
CONFIG_NAMESPACES=n
CONFIG_BPF_SYSCALL=n
CONFIG_BPF_JIT=n
CONFIG_SECURITY=n
CONFIG_AUDIT=n
CONFIG_SWAP=n
CONFIG_FTRACE=n
CONFIG_FTRACE_SYSCALLS=n
CONFIG_FUNCTION_PROFILER=n
CONFIG_SCHED_TRACER=n
CONFIG_STACK_TRACER=n
CONFIG_LATENCYTOP=n
CONFIG_PROFILING=n
CONFIG_KGDB=n
CONFIG_PSTORE=n
CONFIG_IKCONFIG_PROC=n
CONFIG_DETECT_HUNG_TASK=n
CONFIG_TASKSTATS=n
CONFIG_TASK_DELAY_ACCT=n
CONFIG_TASK_IO_ACCOUNTING=n
CONFIG_PSI=n
CONFIG_GENERIC_IRQ_DEBUGFS=n
CONFIG_PM_DEBUG=n
CONFIG_KALLSYMS=n
CONFIG_DEBUG_KERNEL=n
```

#### Board Fragment 1 — Raspberry Pi 4 (`kernel/bcm2711_rpi4.fragment`)
*Base defconfig:* `make ARCH=arm64 bcm2711_defconfig`

```kconfig
# --- RPi4 VL805 PCIe USB 3.0 + Rev 1.4/1.5 Mailbox Reset + 3 GiB DMA Bounce ---
CONFIG_RESET_RASPBERRYPI=y
CONFIG_RESET_BRCMSTB_RESCAL=y
CONFIG_SWIOTLB=y
CONFIG_ZONE_DMA=y
CONFIG_USB_PCI=y
CONFIG_USB_XHCI_PCI=y
CONFIG_USB_DWC3=n

# --- RPi4 On-SoC Gigabit Ethernet (BCMGENET + BCM54213PE via BROADCOM_PHY) ---
# Note: BCMGENET automatically selects BCM7XXX_PHY and MDIO_BCM_UNIMAC in Kconfig
CONFIG_NET_VENDOR_BROADCOM=y
CONFIG_BCMGENET=y
CONFIG_MDIO_BCM_UNIMAC=y
CONFIG_MACB=n

# --- RPi4 microSD Controller (emmc2 -> sdhci-iproc; set both =n for 100% diskless builds) ---
CONFIG_MMC_SDHCI_IPROC=y
CONFIG_MMC_SDHCI_BRCMSTB=n

# --- RPi4 Thermal Monitoring & Board-Specific Stripping (No RTC, No RP1/PWM Fan, No NUMA) ---
CONFIG_THERMAL=y
CONFIG_BCM2711_THERMAL=y
CONFIG_HWMON=n
CONFIG_NUMA=n
CONFIG_PWM=n
CONFIG_PWM_BRCMSTB=n
CONFIG_PWM_RP1=n
CONFIG_RTC_CLASS=n
# Note: With dtoverlay=disable-bt active, GPIO 14/15 routes to PL011 uart0 (already enabled in
# common_roon_usbdac.fragment via CONFIG_SERIAL_AMBA_PL011=y); 8250 mini-UART stays disabled.
```

*RPi4-specific pitfalls handled:*
1. **VL805 Firmware Sideloading (Pi 4B Rev 1.4/1.5+):** Newer Pi 4Bs omitted the VL805's dedicated SPI flash chip; `CONFIG_RASPBERRYPI_FIRMWARE=y`, `CONFIG_BCM2835_MBOX=y`, `CONFIG_RESET_RASPBERRYPI=y`, and `CONFIG_PCIE_BRCMSTB=y` ensure `RPI_FIRMWARE_NOTIFY_XHCI_RESET` (`0x00030058`) sideloads VL805 firmware from the main EEPROM.
2. **3 GiB PCIe DMA Limit (4 GB / 8 GB Pi 4B):** `CONFIG_SWIOTLB=y` + `CONFIG_ZONE_DMA=y` keep VL805 xHCI bounce buffers healthy.

#### Board Fragment 2 — Raspberry Pi 5 (`kernel/bcm2712_rpi5.fragment`)
*Base defconfig:* `make ARCH=arm64 bcm2712_defconfig`

```kconfig
# --- RPi5 BCM2712 Core + RP1 Southbridge (PCIe Gen 2 x4 + MSI-X) ---
CONFIG_BCM2712_IOMMU=y
CONFIG_BCM2712_MIP=y
CONFIG_PINCTRL_BCM2712=y
CONFIG_MFD_RP1=y
CONFIG_COMMON_CLK_RP1=y
CONFIG_PINCTRL_RP1=y

# --- RPi5 Dual Independent USB xHCI Controllers (behind RP1) ---
CONFIG_USB_DWC3=y
CONFIG_USB_DWC3_HOST=y
CONFIG_USB_XHCI_PLATFORM=y
CONFIG_USB_XHCI_PCI=n

# --- RPi5 Gigabit Ethernet (Cadence GEM / MACB behind RP1 + BCM54213PE PHY) ---
CONFIG_NET_VENDOR_CADENCE=y
CONFIG_MACB=y
CONFIG_BCMGENET=n

# --- RPi5 microSD Controller (sdio1 -> sdhci-brcmstb; set both =n for 100% diskless builds) ---
CONFIG_MMC_SDHCI_BRCMSTB=y
CONFIG_MMC_SDHCI_IPROC=n

# --- RPi5 Fake NUMA (4-way SDRAM bank interleaving — keep enabled for memory bandwidth) ---
CONFIG_NUMA=y
CONFIG_NUMA_EMU=y

# --- RPi5 Thermals & Active Cooler ---
# If passively cooled (no Active Cooler), set CONFIG_PWM=n, CONFIG_PWM_RP1=n, CONFIG_SENSORS_PWM_FAN=n:
CONFIG_THERMAL=y
CONFIG_BCM2711_THERMAL=y
CONFIG_HWMON=y
CONFIG_PWM=y
CONFIG_PWM_RP1=y
CONFIG_SENSORS_PWM_FAN=y
# Optional: disable RPi5 onboard RTC if wall-clock persistence across reboots isn't needed
# CONFIG_RTC_CLASS=n
```

*RPi5-specific pitfalls handled:*
1. **4 KiB Page Override:** `bcm2712_defconfig` enables `CONFIG_ARM64_16K_PAGES=y` by default; `common_roon_usbdac.fragment` flips this to `CONFIG_ARM64_4K_PAGES=y` so closed-source `.NET 10` / RAAT binaries never trip on 16 KiB ELF alignment or allocator assumptions.
2. **RP1 MSI-X & Clock Tree:** `CONFIG_BCM2712_MIP=y`, `CONFIG_MFD_RP1=y`, `CONFIG_COMMON_CLK_RP1=y`, and `CONFIG_PINCTRL_RP1=y` are all strictly required built-in (`=y`) so RP1 Ethernet and USB probe with `CONFIG_MODULES=n`.
3. **Thermal Sensor Naming:** BCM2712 reuses `CONFIG_BCM2711_THERMAL=y` in `rpi-6.12.y`; `CONFIG_SENSORS_PWM_FAN` defaults to `=m` in `bcm2712_defconfig` and must be promoted to `=y` if using the RPi5 Active Cooler.

#### Do-Not-Disable Traps (Look Unused, Actually Required)

| Kconfig Symbol(s) | Why It Must Stay Enabled |
| :--- | :--- |
| `CONFIG_PM=y` & `CONFIG_RASPBERRYPI_POWER=y` | Even with `CONFIG_SUSPEND=n`, `PM_GENERIC_DOMAINS` is used by VPU firmware to power up PCIe/USB/Ethernet blocks at boot. |
| `CONFIG_REGULATOR=y`, `CONFIG_REGULATOR_FIXED_VOLTAGE=y` *(+ `REGULATOR_GPIO=y` on RPi4 SD)* | Required by Device Tree power rails for PCIe, USB, and SDIO. |
| `CONFIG_DMADEVICES=y` (`DMA_BCM2835` / `DW_AXI_DMAC`) | Used internally by SoC and RP1 peripheral engines. |
| `CONFIG_HW_RANDOM=y` | Prevents `getrandom()` from stalling `.NET 10` / OpenSSL startup during a fast ~2–3 s headless boot. |
| `CONFIG_MFD_SYSCON=y` | Required dependency of `CONFIG_BCM2711_THERMAL` and SoC syscon registers. |
| `CONFIG_NUMA=y` / `CONFIG_NUMA_EMU=y` *(RPi5 only)* | Pi 5 uses 4-way fake NUMA (`numa=fake=4`) to interleave allocations across BCM2712's SDRAM banks for higher memory bandwidth. Safe to turn off on RPi4. |
| `CONFIG_ARM64_ERRATUM_*=y` | Cortex-A72/A76 silicon errata mitigations—always keep enabled. |

> [!NOTE]
> Because Schiit Yggdrasil Unison 384 exposes **zero USB HID interfaces** (pure UAC2 audio only), **`CONFIG_HID=n` and `CONFIG_USB_HID=n` are unconditionally safe** on both boards—saving kernel size and completely eliminating the known RoonBridge 2.60+ `libusb` bug where `RAATServer`'s USB scan detaches `usbhid` drivers.

---

### 4.3 Layer 3: Unified Static Rust PID 1 (`/init`)

Compiled once statically for `aarch64-unknown-linux-musl` (~250 KB stripped with embedded `bzip2`/`zstd`/`tar` + LAN HTTP support, or ~850 KB if compiled with `rustls` + `webpki-roots` for opt-in upstream HTTPS), the **exact same `/init` binary** runs on both RPi4 and RPi5, replacing `systemd`, `udev`, `dhcpcd`, `bash`, and Roon's `start.sh`.

```mermaid
stateDiagram-v2
    [*] --> MountFS: Kernel executes /init (PID 1)
    MountFS --> HardwareTune: Mount /proc /sys /dev/shm /tmp & 64M tmpfs /var/roon
    HardwareTune --> NetBringUp: Auto-pin NIC IRQ->Core0, xHCI IRQ->Core1, RLIMIT_NOFILE=8192
    NetBringUp --> WaitLink: lo UP + eth0 UP via RTNetlink
    WaitLink --> AcquireIP: Carrier detected (poll/netlink)
    AcquireIP --> MulticastRoute: Static IP (cmdline) OR Embedded DHCPv4
    MulticastRoute --> ResolvePayload: Add 224.0.0.0/4 dev eth0 + sethostname
    ResolvePayload --> SeedState: Overlay /opt/RoonBridge -> RO FAT32 tar -> Opt-in roon.url
    ResolvePayload --> IdleWait: No payload found (log UART message, no crash loop)
    SeedState --> SpawnBridge: Seed deterministic UUIDs + .rmembid / load roon-state.tar
    SpawnBridge --> SuperviseLoop: chdir Bridge + exec .roonhost/RoonBridge (Cores 2-3)
    SuperviseLoop --> SuperviseLoop: Reap zombies (waitpid), renew DHCP T1/T2, cap logs, handle link bounce
    SuperviseLoop --> SpawnBridge: RoonBridge exited (backoff restart)
```

#### Concrete Responsibilities of Each Module in `init/`

1. **`fs.rs` — Virtual Filesystems & RAM Safety**
   - Mount `/proc` (`proc`), `/sys` (`sysfs`), `/dev/shm` (`tmpfs`), `/tmp` (`tmpfs`, `size=16M`), `/run` (`tmpfs`, `size=4M`), and `/var/roon` (`tmpfs`, `size=64M`).
   - Create `/var/roon/RoonBridge/{Settings,Logs}` and `/var/roon/RAATServer/{Settings,Logs}`.
   - **OOM Protection:** Run a periodic timer inside PID 1's event loop (every 30 min) checking `/var/roon/*/Logs`; truncate oldest log files whenever total log size exceeds 4 MiB so months of uptime never exhaust RAM.
2. **`net.rs` — Wired LAN (`eth0`) via RTNetlink + Embedded DHCPv4**
   - Bring `lo` UP (`127.0.0.1/8`) and `eth0` UP using raw Linux `NETLINK_ROUTE` messages (no `ip` binary needed).
   - Check `/proc/cmdline` for `roon.ip=<cidr>` (optional static mode).
   - Otherwise run a clean RFC 2131 DHCPv4 client over raw `AF_PACKET` / UDP `68->67` socket:
     - `DISCOVER -> OFFER -> REQUEST -> ACK`
     - Apply IPv4 address, prefix length, default gateway (via RTNetlink), and write `/run/resolv.conf` (symlinked from `/etc/resolv.conf`).
     - Schedule **T1 (50%) / T2 (87.5%) lease renewal** in PID 1's `epoll`/`timerfd` loop so playback never interrupts on lease expiry.
     - Watch `RTM_NEWLINK` carrier events: if the Ethernet cable is unplugged and plugged back in, re-acquire/rebind DHCP cleanly without needing a reboot.
   - **Always install explicit multicast route `224.0.0.0/4 dev eth0`:** guarantees SOOD (`239.255.90.90:9003`) joins and transmits even on an isolated LAN segment with no default router.
   - Set hostname via `sethostname("roon-pi")` (or `roon.host=` from `cmdline.txt`).
3. **`irq.rs` — Board-Agnostic Core Isolation & Audio Priority**
   - Parse `/proc/interrupts` automatically for **either board**:
     - **Ethernet IRQs -> Core 0:** Match `eth0`, `bcmgenet` (RPi4), or `1f00100000.ethernet` / `macb` (RPi5); write `"0"` to `/proc/irq/<n>/smp_affinity_list`.
     - **USB xHCI IRQs -> Core 1:** Match `xhci_hcd` (RPi4) or `xhci-hcd:usb` (RPi5); write `"1"` to `/proc/irq/<n>/smp_affinity_list`.
   - Under `PREEMPT_RT`, locate the matching kernel `irq/<N>-xhci*` thread(s) in `/proc/*/comm` and boost them to `SCHED_FIFO` priority `85` via `sched_setscheduler`.
4. **`payload.rs` — User-Supplied `RoonBridge` Payload Loader (3 Modes, Zero Redistribution)**
   - Resolves `/opt/RoonBridge/Bridge/RoonBridge.exe` in deterministic priority order:
     1. **Pre-unpacked overlay (Mode B):** If `/opt/RoonBridge/Bridge/RoonBridge.exe` already exists in initramfs rootfs, return immediately (zero extraction time).
     2. **Read-only FAT32 drop-in (Mode A):** Mount `/dev/mmcblk0p1` read-only at `/mnt/boot`, check for `roonbridge.tar.zst` (fast path) then `RoonBridge_linuxarmv8.tar.bz2`, stream-extract directly into an executable `tmpfs` (`size=160M,mode=0755`, **no `noexec`**) mounted at `/opt/RoonBridge` using embedded static Rust `bzip2`/`zstd` + `tar`, and immediately `umount /mnt/boot`.
     3. **Opt-in network fetch (Mode C):** If `/proc/cmdline` specifies `roon.url=http://...` (or opt-in `https://...`), fetch into RAM after `eth0` DHCP completes, verify `roon.sha256=<hex>` if provided (aborting on mismatch), and stream-extract into `/opt/RoonBridge` `tmpfs`. For `https://` when system clock is pre-2025 (RPi4 or RPi5 with `dtparam=rtc=off`), run a tiny (~50 LOC) UDP SNTP query before TLS validation.
     4. **Missing payload:** Log clear provisioning instructions to UART and idle cleanly rather than reboot-looping.
   - **Extraction hygiene:** Strip the leading `RoonBridge/` tar prefix, preserve `0755` executable mode bits and symlinks, and reject unsafe archive entries (`..`, absolute paths, device nodes).
5. **`state.rs` — Zero-Corruption Persistent Endpoint Identity**
   - *Mode 1 — Pure Stateless / Zero-Write (Recommended):* Read the Pi's factory-burned 64-bit hardware serial from `/proc/device-tree/serial-number`, derive deterministic UUIDv5 strings (`machine_uuid`, `rb_uuid`, `raat_uuid`), and write them to `/var/roon/.rmembid`, `/var/roon/RoonBridge/Settings/unique_id`, and `/var/roon/RAATServer/Settings/unique_id`. Optionally copy a pre-captured `device_*.json` baked into `/etc/roon-defaults/` into `/var/roon/RAATServer/Settings/`. **Zero SD writes ever.**
   - *Mode 2 — Boot-Partition State Snapshot (Optional):* Mount `/dev/mmcblk0p1` read-only at `/mnt/boot`, extract `/mnt/boot/roon-state.tar` into `/var/roon` if present, and immediately `umount /mnt/boot` before starting audio.
6. **`supervisor.rs` — Direct `RoonBridge` Lifecycle**
   - Call `setrlimit(RLIMIT_NOFILE, 8192)`.
   - Set environment variables:
     - `ROON_DATAROOT=/var/roon`
     - `ROON_ID_DIR=/var/roon`
     - `HOME=/var/roon`
     - `DOTNET_EnableDiagnostics=0` *(eliminates CoreCLR diagnostic IPC pipe/thread)*
     - `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` *(verified on RoonBridge 2.71 — drops ~30 MB `libicudata`)*
     - `ALSA_CONFIG_PATH=/etc/alsa/alsa.conf`
   - Pin child process CPU affinity to Cores 2–3 (`sched_setaffinity(0, mask(2|3))`).
   - `chdir("/opt/RoonBridge/Bridge")` and directly exec `/opt/RoonBridge/Bridge/.roonhost/RoonBridge` (symlink to `../RoonBridge.exe` preserving `/proc/PID/comm == "RoonBridge"`, falling back to `/opt/RoonBridge/Bridge/RoonBridge.exe` — **do not** exec `Bridge/RoonBridge`, which is a `#!/bin/sh` wrapper script that fails with `ENOENT` when no `/bin/sh` exists).
   - Once `RAATServer` appears in `/proc`, optionally boost its real-time audio thread priority (`SCHED_FIFO 75`).
   - Run the PID 1 event loop: reap all exited children (`waitpid(-1, WNOHANG)`), restart `RoonBridge` with capped exponential backoff if it exits unexpectedly, and trigger `reboot(LINUX_REBOOT_CMD_RESTART)` on unrecoverable failure.

---

### 4.4 Layer 4: Surgical Minimal `base-initramfs8` (100% Open Source, Shared by RPi4 & RPi5)

Everything we distribute in userspace lives inside one **100% open-source `base-initramfs8`** (**~5–6 MB** zstd-compressed single-frame CPIO). No shell, no package database, no `libudev`, no unused libraries, and **zero Roon Labs binaries**. Because RoonBridge bundles its own `.NET 10` runtime and native libraries inside `/opt/RoonBridge/Bridge/` and only links system libs already indexed in `/etc/ld.so.cache`, `base-initramfs8` stays completely decoupled from RoonBridge versions.

```text
/
├── init                              # Unified static Rust musl PID 1 (includes payload.rs)
├── dev/                              # Populated automatically by devtmpfs
├── proc/
├── sys/
├── tmp/
├── run/
├── mnt/boot/                         # Transient read-only FAT32 mountpoint (Mode A / state snapshot)
├── var/roon/                         # Mountpoint for 64 MB capped tmpfs
├── opt/RoonBridge/                   # Empty in base-initramfs8; populated at boot or via Mode B overlay
├── etc/
│   ├── passwd                        # Single line: root:x:0:0:root:/var/roon:/sbin/nologin
│   ├── group                         # Single line: root:x:0:
│   ├── hosts                         # 127.0.0.1 localhost roon-pi
│   ├── nsswitch.conf                 # hosts: files dns
│   ├── resolv.conf -> /run/resolv.conf
│   ├── ld.so.cache                   # Pre-generated via aarch64 ldconfig -r
│   ├── ssl/certs/
│   │   └── ca-certificates.crt       # Root CA bundle for OpenSSL / .NET 10 TLS
│   ├── alsa/
│   │   └── alsa.conf                 # Stripped direct hw: ALSA config (~4 KB)
│   └── roon-defaults/                # Optional baked device_*.json
└── lib/aarch64-linux-gnu/            # Exact glibc >= 2.34 closure (Debian Trixie arm64)
    ├── ld-linux-aarch64.so.1         # (+ relative symlink at /lib/ld-linux-aarch64.so.1)
    ├── libc.so.6
    ├── libm.so.6
    ├── libdl.so.2
    ├── libpthread.so.0
    ├── librt.so.1
    ├── libresolv.so.2
    ├── libnss_files.so.2
    ├── libnss_dns.so.2
    ├── libstdc++.so.6
    ├── libgcc_s.so.1
    ├── libz.so.1
    ├── libzstd.so.1                  # Hard NEEDED dependency of Debian Trixie OpenSSL 3.5 libcrypto.so.3
    ├── libssl.so.3
    ├── libcrypto.so.3
    ├── libasound.so.2                # Tier 1: cross-compiled hw-only alsa-lib WITH --enable-mixer (~518 KiB)
    ├── libusb-1.0.so.0               # Cross-compiled with --disable-udev (netlink hotplug!)
    ├── libusb-1.0.so -> libusb-1.0.so.0  # Mandatory: libraatmanager.so dlopen()s unversioned libusb-1.0.so
    └── [libicu*.so.*]                # Omitted via DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1
```

*(Ship a `LICENSES/` + pinned upstream source-URL manifest alongside every open-source release to satisfy GPLv2/LGPLv2.1 obligations cleanly for `linux`, `glibc`, `alsa-lib`, `libusb`, `zstd`, and `openssl`.)*

#### Critical Detail: Custom Netlink `libusb-1.0.so.0`
Debian's stock `libusb-1.0-0` package links against `libudev.so.1` and relies on `systemd-udevd` to deliver USB hot-plug notifications. Because we have **no `udevd`**, cross-compile `libusb` 1.0.27+ cleanly inside our build container:
```bash
./configure \
  --host=aarch64-linux-gnu \
  --disable-udev \
  --disable-static \
  --enable-shared \
  --prefix=/usr
make -j"$(nproc)"
```
Result: `libusb-1.0.so.0` depends **only on `libc.so.6`**, enumerates devices directly via `/sys/bus/usb` + `/dev/bus/usb`, and receives live hot-plug events directly from kernel `NETLINK_KOBJECT_UEVENT`—so power-cycling or unplugging/replugging your Yggdrasil works seamlessly without `udev`. **Be sure to include the unversioned symlink `libusb-1.0.so -> libusb-1.0.so.0`**, because `libraatmanager.so` calls `dlopen("libusb-1.0.so")`.

#### Critical Detail: Tier 1 Stripped `hw`-Only `libasound.so.2` (Baseline)
Instead of harvesting Debian's full `libasound2` (~1.1 MB + ~200 KB of plugin configs), cross-compile `alsa-lib` from source with software PCM resampling, `dmix`, MIDI, UCM, and topology compiled out — while **keeping `--enable-mixer` and `--with-versioned` enabled**:
```bash
./configure \
  --host=aarch64-linux-gnu \
  --with-pcm-plugins=hw \
  --with-ctl-plugins=hw \
  --with-max-cards=1 \
  --enable-mixer \
  --disable-aload \
  --disable-rawmidi \
  --disable-hwdep \
  --disable-seq \
  --disable-ucm \
  --disable-topology \
  --disable-mixer-modules \
  --disable-python \
  --disable-static \
  --enable-shared \
  --prefix=/usr
make -j"$(nproc)"
```
*(Why `--enable-mixer` is mandatory even for Fixed Volume DACs like Schiit Yggdrasil: empirical `readelf -Ws` inspection of RoonBridge 2.71's `libraatmanager.so` confirms **89 unresolved `snd_*` ELF symbols** [`84 @ALSA_0.9` + `5 @ALSA_0.9.0rc4`], including **28 `snd_mixer_*` symbols**. Compiling with `--disable-mixer` breaks `RAATServer` at load time. Keep `--with-versioned` at its default `yes` so `@ALSA_0.9` / `@ALSA_0.9.0rc4` symbol versions match.)*

- **Bit-perfect zero-copy path:** Produces a **~518 KiB** stripped thin pass-through directly to `hw:0,0` (`/dev/snd/pcmC0D0p`) with zero `dmix`, `plug`, `rate`, `softvol`, MIDI, or UCM code compiled into the binary. `RAATServer` writes raw integer PCM (`S16_LE` / `S24_3LE` / `S32_LE`) straight into the kernel `mmap` ring buffer (dynamically sized by `RAATServer` per sample rate—up to ~307 KB for 100 ms at 384 kHz / 32-bit), and kernel `snd-usb-audio` (~250–350 KB) packs those exact bytes unchanged into UAC2 asynchronous isochronous URBs inside Core 1's isolated `PREEMPT_RT` xHCI IRQ.
- **Minimal `/etc/alsa/alsa.conf`:** Strip out `dmix`, `dsnoop`, `plug`, `pulse`, `pipewire`, and multi-card routing, keeping only the minimal `defaults.ctl.*`, `defaults.pcm.*`, and `pcm.hw` / `ctl.hw` definitions (~4 KB).

#### Optional Follow-Up: Tier 2 Minimal Direct-`ioctl` `libasound.so.2` Shim
Once Phase 1 captures the negotiated `/proc/asound/card0/pcm0p/sub0/hw_params` alongside the 89 `snd_*` symbols imported by `libraatmanager.so`, `alsa-lib` and `/etc/alsa/alsa.conf` can optionally be replaced entirely by a **~400–600 LOC C/Rust `libasound.so.2` shim (~25 KB)** issuing raw `SNDRV_PCM_IOCTL_*` + `mmap()` calls directly on `/dev/snd/pcmC0D0p` and `/dev/snd/controlC0` (stubbing the 28 `snd_mixer_*` entry points for Fixed Volume):
- **Identical bit-perfection & kernel path** to Tier 1, eliminating `alsa-lib` and its config parser completely.
- **Key implementation requirement:** Faithfully implement `snd_pcm_delay()` and `snd_pcm_status()` hardware timestamps (`htstamp`), which RAAT relies on for DAC-master clock synchronization and multi-room grouping.
- **Why we keep kernel `snd-usb-audio` (avoiding a `CONFIG_SOUND=n` userspace `usbfs` UAC2 rewrite):** Keeping kernel `snd-usb-audio` avoids fragile `/proc/asound/card0/usbid` `openat` spoofing inside `.NET 10`, avoids per-URB userspace `ioctl`/copy overhead every 125 µs–1 ms, and keeps isochronous USB packet pacing inside the `PREEMPT_RT` Core 1 IRQ.

---

### 4.5 Redistribution-Safe User Provisioning (`RoonBridge_linuxarmv8.tar.bz2`)

Because Roon Labs' `RoonBridge_linuxarmv8.tar.bz2` is proprietary software that cannot be redistributed in pre-built images or releases, users download it directly from Roon Labs (`https://download.roonlabs.net/builds/RoonBridge_linuxarmv8.tar.bz2`) and supply it using whichever of three modes fits their setup:

| Dimension | Mode A: FAT32 Drop-In | Mode B: `base` + `roon-overlay` Concat (`roon-pack`) | Mode C: Opt-In `roon.url=` Net Fetch |
| :--- | :--- | :--- | :--- |
| **User friction** | Drag-and-drop official `.tar.bz2` onto SD card | Run 1-command `roon-pack` on PC (no Docker/root) | Add `roon.url=` (+ `roon.sha256=`) to `cmdline.txt` |
| **Cold boot time (RPi4 / RPi5)** | ~7–10 s / ~4–5 s (~4–6 s / ~2–3 s bzip2 extract) | **~3–5 s / ~2–3 s** (kernel unpacks zstd directly) | +network fetch + 2–6 s |
| **100% Offline boot** | Yes | Yes | LAN HTTP mirror only (not upstream HTTPS) |
| **Diskless (`CONFIG_MMC=n`)** | No (mounts FAT32 read-only once at boot) | **Yes** (`boot.img` HTTP/TFTP) | **Yes** |
| **RoonBridge upgrade** | Replace 1 file on FAT32 | Re-run `roon-pack` (~1 s) | Replace file on LAN server / update SHA-256 |

- **Mode A (FAT32 Drag-and-Drop — Best Zero-CLI UX):** Flash the open-source Base SD image (`initramfs8` = `base-initramfs8`), drop unmodified `RoonBridge_linuxarmv8.tar.bz2` (or optional repacked `roonbridge.tar.zst` for <0.4 s extraction) onto the FAT32 partition alongside `config.txt`. `/init` mounts FAT32 **read-only**, extracts straight into RAM `tmpfs` `/opt/RoonBridge`, and immediately `umount`s FAT32—zero SD writes ever.
- **Mode B (Concatenated Single-Frame Zstd Initramfs Overlay — Fastest & Truly Diskless):** Verified directly in `raspberrypi/linux@rpi-6.12.y` (`init/initramfs.c` `unpack_to_rootfs()` + `lib/decompress_unzstd.c`): the Linux kernel natively unpacks consecutive zstd-compressed CPIO archives sequentially into the same rootfs, provided each layer ends with a valid CPIO `TRAILER!!!`, is compressed as a **single zstd frame** (`zstd --single-thread` / `-T1`, avoiding multi-frame chunks that fail with `state != Reset`), and the second archive starts on a **4-byte boundary** (0–3 trailing NUL padding bytes after `base-initramfs8`). Ship a tiny cross-platform static Rust CLI (`roon-pack` for macOS/Windows/Linux) that converts the user's downloaded `RoonBridge_linuxarmv8.tar.bz2` into `roon-overlay.cpio.zst` (rooted at `/opt/RoonBridge`, ~9.8 MB for RoonBridge 2.71), NUL-pads `base-initramfs8` to a 4-byte multiple, and appends the overlay:
  ```bash
  roon-pack --base base-initramfs8 --roon RoonBridge_linuxarmv8.tar.bz2 --out initramfs8
  # Manual equivalent (only safe once base-initramfs8 is NUL-padded to a 4-byte multiple):
  # cat base-initramfs8-padded roon-overlay.cpio.zst > initramfs8
  ```
- **Mode C (Opt-In Network Fetch):** Append `roon.url=http://<lan-host>/RoonBridge_linuxarmv8.tar.bz2 roon.sha256=<hex>` to `cmdline.txt` (or explicitly opt into Roon Labs' upstream HTTPS URL). Never fetch proprietary binaries automatically without explicit user configuration; always recommend `roon.sha256=` pinning so an unexpected upstream `.NET`/`glibc` bump cannot silently break an otherwise stable appliance. Note that direct `https://` adds ~600 KB (`rustls` + `webpki-roots`) to `/init` and requires a tiny UDP SNTP time sync before TLS validation on boards without an active RTC.

---

### 4.6 Deployment Modes: Single FAT32 SD Card vs. Diskless Network Boot

Both deployment modes work identically on **RPi4** and **RPi5**:

#### Mode 1: Single-Partition FAT32 microSD (Simplest)
- Partition 1: 128 MB FAT32 containing the board's open-source boot files (7 root files + `overlays/{disable-wifi,disable-bt}.dtbo` on RPi4; 5 root files + `overlays/{disable-wifi-pi5,disable-bt-pi5}.dtbo` on RPi5), where `initramfs8` is either `base-initramfs8` + user-dropped `RoonBridge_linuxarmv8.tar.bz2` (**Mode A**) or user-concatenated 4-byte-aligned `base-initramfs8 + roon-overlay.cpio.zst` (**Mode B**).
- **No partition 2.** Once the bootloader (and Mode A's one-time read-only extract, if used) finishes loading into RAM, the SD card is never touched again.
- Updates: swap `RoonBridge_linuxarmv8.tar.bz2` (Mode A) or `initramfs8` (Mode B) on the FAT32 card.

#### Mode 2: Truly Diskless Boot (No SD Card Installed)
Pack the target board's boot files (using Mode B concatenated `initramfs8`, or `base-initramfs8` + Mode C `roon.url=`) into a single raw FAT32 **`boot.img`** (**~20–25 MB** with Mode B overlay on RoonBridge 2.71, or ~10–12 MB base-only—well under the 180 MB `boot_ramdisk` limit on both RPi4 and RPi5) and configure the SPI EEPROM once via `rpi-eeprom-config`:

- **Option 2a — HTTP Boot (Single-File `boot.img`, Fastest & Cleanest):**
  Host `boot.img` (and `boot.sig` if required by your EEPROM config, or `SIGNED_BOOT=0`) on a lightweight HTTP server running on your Roon Core machine:
  ```ini
  # SPI EEPROM config (sudo rpi-eeprom-config --edit)
  [all]
  BOOT_ORDER=0xf71
  HTTP_HOST=roon-boot.lan
  HTTP_PORT=8080
  HTTP_PATH=rpi-bridge
  NET_INSTALL_ENABLED=0
  SIGNED_BOOT=0
  ```
  *(Note: use a local DNS name rather than a bare private IP for `HTTP_HOST`, as older RPi4 EEPROM revisions ignore bare IPv4 literals in `HTTP_HOST`.)*
- **Option 2b — Classic TFTP/PXE Boot (`BOOT_ORDER=0xf21`):**
  Serve the boot directory (or `boot.img` with `boot_ramdisk=1`) via TFTP + DHCP Option 66/43 from your router or Roon Core host. Remove the microSD card completely.

---

## 5. Repository Layout & Reproducible Build Pipeline

A single repository produces **100% open-source base firmware** for either board via `just base rpi4` or `just base rpi5` inside one Linux x86_64 Docker/Podman container (`debian:trixie` host with `gcc-aarch64-linux-gnu` + Rust `aarch64-unknown-linux-musl`), plus a standalone cross-platform `roon-pack` CLI so end users assemble their own overlay locally with zero Docker or root privileges:

```text
roon-pi-appliance/
├── Justfile                           # `just base rpi4|rpi5`, `just roon-pack`, `just qemu`, `just sdcard-base rpi4|rpi5`, `just bootimg rpi4|rpi5 <tar.bz2>`
├── Dockerfile.builder                 # Reproducible x86_64 -> arm64 cross-compilation environment
├── kernel/
│   ├── common_roon_usbdac.fragment    # Shared stripped 6.12 PREEMPT_RT + 4 KiB pages + UAC2 base
│   ├── bcm2711_rpi4.fragment          # RPi4: VL805 xHCI PCI + BCMGENET + MMC_SDHCI_IPROC + PL011 UART
│   ├── bcm2712_rpi5.fragment          # RPi5: RP1 MFD + DWC3 xHCI + MACB + MMC_SDHCI_BRCMSTB + optional PWM fan
│   └── build.sh                       # Accepts BOARD=rpi4|rpi5, emits Image.gz + board .dtb + overlays/*.dtbo
├── init/                              # Unified static Rust PID 1 (aarch64-unknown-linux-musl)
│   ├── Cargo.toml                     # Minimal crates: libc/rustix, bzip2/zstd/tar, optional rustls; no async runtime bloat
│   └── src/
│       ├── main.rs
│       ├── fs.rs                      # Virtual mounts + 64 MB /var/roon tmpfs + log-cap watchdog
│       ├── net.rs                     # RTNetlink + DHCPv4 state machine + 224.0.0.0/4 multicast route + optional SNTP
│       ├── irq.rs                     # Auto-detects RPi4 (bcmgenet/xhci_hcd) & RPi5 (macb/xhci-hcd:usb*) IRQs
│       ├── payload.rs                 # 3-mode RoonBridge resolver: overlay -> RO FAT32 tar -> opt-in roon.url (+ sha256)
│       ├── state.rs                   # Deterministic serial->UUIDv5 (.rmembid + unique_ids) + optional FAT32 state loader
│       └── supervisor.rs              # RLIMIT_NOFILE, env setup, Core 2-3 affinity, chdir + exec .roonhost/RoonBridge + reaper
├── tools/
│   └── roon-pack/                     # Standalone static Rust CLI (macOS/Windows/Linux): tar.bz2 -> single-frame roon-overlay.cpio.zst + 4-byte-aligned concat
├── libs/
│   ├── build-libusb-netlink.sh        # Cross-compiles libusb-1.0.so.0 with --disable-udev (+ libusb-1.0.so symlink)
│   └── build-alsa-hwonly.sh           # Tier 1: cross-compiles hw-only libasound.so.2 (--with-pcm-plugins=hw --enable-mixer)
├── rootfs/                            # 100% open-source base shared by both RPi4 & RPi5 (zero Roon files)
│   ├── harvest-trixie-sysroot.sh      # Extracts exact glibc/OpenSSL/libzstd/CA closure + runs ldconfig + generates LICENSES manifest
│   ├── assemble-base-initramfs.sh     # Builds deterministic single-frame zstd base-initramfs8 (`zstd -19 -T1`)
│   └── etc/
│       ├── passwd
│       ├── group
│       ├── hosts
│       ├── nsswitch.conf
│       └── alsa/alsa.conf
└── boot/
    ├── fetch-rpi4-firmware.sh         # Fetches matching start4cd.elf + fixup4cd.dat (RPi4 only)
    ├── rpi4/
    │   ├── config.txt
    │   └── cmdline.txt
    ├── rpi5/
    │   ├── config.txt
    │   └── cmdline.txt
    ├── pack-sdcard-base.sh            # Emits redistributable single-FAT32-partition base .img for BOARD=rpi4|rpi5 (including board overlays/)
    └── pack-bootimg.sh                # Local user helper: emits single-file boot.img for RPi4/RPi5 boot_ramdisk / HTTP boot
```

---

## 6. Phased Execution & Verification Plan

### Phase 1: Empirical Dependency & Syscall Audit (Reference Pi 4 or Pi 5 + Yggdrasil)
*Run once on a stock 64-bit Debian Trixie / Raspberry Pi OS install on your target Pi with your Schiit Yggdrasil Unison 384 connected via USB-A to USB-C, so every assumption is grounded in measurements.*

1. **Snapshot Yggdrasil Unison 384 USB & ALSA descriptors:**
   ```bash
   cat /proc/asound/cards
   cat /proc/asound/card0/usbid
   cat /proc/asound/card0/stream0
   ```
   - Confirm VID:PID (`0x30be:xxxx`), supported altsets (`S16_LE`, `S24_3LE`, `S32_LE`), full sample-rate table (`44100` through `384000`), and absence of HID interfaces.
2. **Inspect RoonBridge 2.71+ layout & scripts:**
   - Extract your local `RoonBridge_linuxarmv8.tar.bz2` and inspect `start.sh`, `Bridge/RoonBridge` (POSIX `#!/bin/sh` wrapper), and `check.sh` to confirm the native apphost path (`Bridge/.roonhost/RoonBridge` -> `../RoonBridge.exe`), env vars, and restart exit codes.
3. **Capture exact ELF dynamic dependency closure & ALSA `snd_*` symbol imports:**
   ```bash
   find /opt/RoonBridge -type f -executable -o -name '*.so*' \
     | xargs -r readelf -d 2>/dev/null | grep NEEDED | sort -u
   find /opt/RoonBridge -type f \( -executable -o -name '*.so*' \) \
     | xargs -r nm -D --undefined-only 2>/dev/null | grep -E ' snd_' | sort -u
   ```
   - Confirms the exact `snd_*` symbol table (`libraatmanager.so` in RoonBridge 2.71 imports 89 `snd_*` symbols including 28 `snd_mixer_*`, confirming `--enable-mixer` is mandatory in Tier 1 `alsa-lib`) and produces the symbol list needed if building an optional Tier 2 direct-`ioctl` `libasound.so.2` shim.
4. **Trace full lifecycle, playback & negotiated ALSA `hw_params`:**
   ```bash
   strace -f -e trace=execve,openat,ioctl,socket,bind,setsockopt \
     -o /tmp/roon.strace /opt/RoonBridge/start.sh
   ```
   - Perform cold start -> Roon Core discovery -> 44.1/16 PCM -> 48/24 PCM -> 192/24 PCM -> 384/32 PCM -> Yggdrasil USB unplug/replug (or rear power toggle).
   - Capture `cat /proc/asound/card0/pcm0p/sub0/hw_params` during both 44.1 kHz and 384 kHz playback to record the exact `buffer_size` and `period_size` `RAATServer` negotiates.
   - Verify whether **any** child calls `/bin/sh` or external binaries, and record exact `/etc/*`, `/usr/share/alsa/*`, `/proc/*`, `/sys/*`, and `/dev/*` paths opened.
5. **Test `libicu` elimination & diagnostics suppression:**
   - Launch `RoonBridge` directly via `Bridge/.roonhost/RoonBridge` with `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` (with `libicu` moved aside) and `DOTNET_EnableDiagnostics=0`; confirm clean Core discovery, playback, and zero `/tmp/dotnet-diagnostic-*` sockets.
6. **Inspect `/var/roon` state files:**
   - Capture `/var/roon/.rmembid`, `/var/roon/RoonBridge/Settings/unique_id`, and `/var/roon/RAATServer/Settings/` (`unique_id`, `device_*.json` for the Yggdrasil); verify that wiping `/var/roon` and pre-seeding only those files causes Roon Core to reconnect seamlessly to the exact same zone name, Fixed Volume, Resync Delay, and DSP settings.

---

### Phase 2: Build the Components (Cross-Compiled on x86_64)

1. **Build `Dockerfile.builder`** with `gcc-aarch64-linux-gnu`, `bc`, `bison`, `flex`, `libssl-dev`, `zstd`, `cpio`, `mtools`, `dosfstools`, `mmdebstrap`, and Rust + `aarch64-unknown-linux-musl` target.
2. **Compile stripped `rpi-6.12.y` kernel for chosen board (`BOARD=rpi4` or `BOARD=rpi5`):**
   - **RPi4:** Merge `bcm2711_defconfig` + `common_roon_usbdac.fragment` + `bcm2711_rpi4.fragment` -> verify `CONFIG_ARM64_4K_PAGES=y`, `CONFIG_PREEMPT_RT=y`, `CONFIG_MODULES=n`, `CONFIG_PCIE_BRCMSTB=y`, `CONFIG_RESET_RASPBERRYPI=y`, `CONFIG_USB_XHCI_PCI=y`, `CONFIG_BCMGENET=y`, `CONFIG_MDIO_BCM_UNIMAC=y`, `CONFIG_MMC_SDHCI_IPROC=y`, `CONFIG_SND_USB_AUDIO=y`, `CONFIG_SND_DRIVERS=n`, `CONFIG_HID=n`.
   - **RPi5:** Merge `bcm2712_defconfig` + `common_roon_usbdac.fragment` + `bcm2712_rpi5.fragment` -> verify `CONFIG_ARM64_4K_PAGES=y`, `CONFIG_PREEMPT_RT=y`, `CONFIG_MODULES=n`, `CONFIG_BCM2712_MIP=y`, `CONFIG_MFD_RP1=y`, `CONFIG_COMMON_CLK_RP1=y`, `CONFIG_USB_DWC3=y`, `CONFIG_MACB=y`, `CONFIG_BROADCOM_PHY=y`, `CONFIG_MMC_SDHCI_BRCMSTB=y`, `CONFIG_SND_USB_AUDIO=y`, `CONFIG_SND_DRIVERS=n`, `CONFIG_HID=n`.
   - Produce `Image.gz` (`kernel8.img`), matching `.dtb` (`bcm2711-rpi-4-b.dtb` or `bcm2712-rpi-5-b.dtb`), and required overlays (`overlays/{disable-wifi,disable-bt}.dtbo` on RPi4; `overlays/{disable-wifi-pi5,disable-bt-pi5}.dtbo` on RPi5).
3. **Cross-compile minimal audio & USB libraries (`libs/`):**
   - `build-libusb-netlink.sh`: Cross-compile `libusb-1.0.so.0` with `--disable-udev` and create the unversioned symlink `libusb-1.0.so -> libusb-1.0.so.0`; confirm `aarch64-linux-gnu-readelf -d` lists **zero** `libudev.so.1` dependency.
   - `build-alsa-hwonly.sh` *(Tier 1 baseline)*: Cross-compile `libasound.so.2` with `--with-pcm-plugins=hw --with-ctl-plugins=hw --with-max-cards=1 --enable-mixer`; verify all 89 `snd_*` symbols imported by `libraatmanager.so` (`@ALSA_0.9` + `@ALSA_0.9.0rc4`) are exported.
4. **Implement unified static Rust `/init` & standalone `roon-pack` CLI:**
   - Verify `file init` reports `ELF 64-bit LSB executable, ARM aarch64, statically linked`.
   - Unit-test DHCPv4 encode/decode, `cmdline.txt` parser, board-agnostic `/proc/interrupts` parser (covering both `bcmgenet`/`xhci_hcd` and `macb`/`xhci-hcd:usb*`), deterministic UUIDv5 derivation (`.rmembid` + `unique_id`), and `payload.rs` tar path sanitization / SHA-256 verification on host x86_64.
   - Build `tools/roon-pack` and verify `roon-pack` emits a valid single-frame zstd CPIO (`TRAILER!!!`, `zstd -T1`) and NUL-pads `base-initramfs8` to a 4-byte boundary before concatenation.
5. **Assemble 100% open-source `base-initramfs8`:**
   - Validate all base shared libraries (including `libzstd.so.1` and `libusb-1.0.so -> libusb-1.0.so.0`) and `/init` inside the staged rootfs (confirm **zero** Roon Labs binaries present) and emit the `LICENSES/` + pinned source-URL manifest.
   - Pack deterministically as a single zstd frame (`cpio -H newc --reproducible | zstd -19 -T1`) so Mode B concatenation works reliably in Linux's `unpack_to_rootfs()`.
   - Run an optional local ELF `NEEDED` closure check against a user-provided local `RoonBridge_linuxarmv8.tar.bz2` during testing to ensure zero missing `.so` libraries.

---

### Phase 3: Staged Bring-Up (QEMU -> Board UART -> Yggdrasil Unison 384)

1. **QEMU Fast-Loop Smoke Test (`qemu-system-aarch64`):**
   - Boot against a QEMU `virt` ARM64 kernel with `virtio-net` to test:
     - `base-initramfs8` alone (no payload) -> verifies clean diagnostic message & idle without crash loop.
     - **Mode B** (`roon-pack` 4-byte-aligned concatenated `initramfs8`) -> verifies Linux single-frame zstd concatenation unpacks `/opt/RoonBridge` cleanly into rootfs.
     - **Mode A / Mode C** -> verifies `/init` mounts, RTNetlink, DHCPv4, `224.0.0.0/4` multicast route, `payload.rs` extraction, `RLIMIT_NOFILE`, `.NET 10` dynamic linker resolution, and `RoonBridge` + `RAATServer` process startup in seconds.
2. **Hardware Bring-Up over UART (`115200 8N1`):**
   - **RPi4:** USB-TTL on GPIO 14/15 (`console=ttyAMA0,115200 earlycon=pl011,0xfe201000`, `enable_uart=1` with `dtoverlay=disable-bt`).
   - **RPi5:** USB-TTL on dedicated 3-pin JST-SH Debug UART (`console=ttyAMA10,115200`).
   - Connect a USB-A port directly to the Yggdrasil Unison 384 USB-C input and verify on serial log:
     - **RPi4:** PCIe link up + VL805 firmware load + `xhci_hcd` probe + `bcmgenet` 1000 Mbps Full Duplex link up.
     - **RPi5:** 4 KiB page size active + RP1 PCIe probe + `dwc3`/`xhci-hcd` probe + `macb` 1000 Mbps Full Duplex link up + thermal zone OK.
     - **Both:** Schiit Yggdrasil Unison 384 detected by `snd-usb-audio` as **card 0** (`/dev/snd/pcmC0D0p`, `/proc/asound/card0/usbid` showing `30be:xxxx`); DHCP lease + multicast route installed; IRQ affinity pinned (Ethernet -> Core 0, xHCI -> Core 1); `RoonBridge` -> `RoonBridgeHelper` -> `RAATServer` resident with zero crash loops.

---

### Phase 4: Audio, Network & Resilience Verification Matrix

| Test Case | Verification Method | Pass Criteria |
| :--- | :--- | :--- |
| **User-Supplied Payload Provisioning (Modes A/B/C)** | Boot with (1) no payload, (2) Mode A FAT32 `RoonBridge_linuxarmv8.tar.bz2`, (3) Mode B `roon-pack` concatenated `initramfs8`, and (4) Mode C `roon.url=` with valid & tampered `roon.sha256=` | Missing payload idles cleanly with UART notice; Mode A extracts read-only and unmounts FAT32; Mode B unpacks both single-frame zstd CPIOs with zero `unpack_to_rootfs` errors; Mode C rejects SHA-256 mismatch. |
| **Bit-Perfect Signal Path** | Play 44.1/16, 48/24, 88.2/24, 96/24, 176.4/24, 192/24, 352.8/24, and 384/32 PCM in Roon | Roon Signal Path shows lossless purple star, `RAAT` -> direct ALSA `hw:0,0`, zero resampling; Yggdrasil sample-rate LEDs / Forkbeard display match each rate exactly. |
| **Clock-Family & Relay Switching** | Alternate tracks across `44.1 kHz <-> 48 kHz` and jump `44.1 kHz -> 384 kHz` | Clean single relay mute/unmute transition; zero clipped track starts (tune Roon Resync Delay 250–500 ms if needed); zero smeared/distorted audio or spurious clicks while idle. |
| **DSD Source Handling** | Play a DSD64/128 track with Roon Core set to `Convert to PCM` | Roon Core converts DSD to 176.4/352.8 kHz PCM cleanly; Yggdrasil locks and plays without static or errors. |
| **Multi-Room Clock Sync** | Group Pi + Yggdrasil zone with a second Roon zone | Synchronized playback with zero skips (confirms dynamic UDP `30000–65535` clock sync is healthy). |
| **Unison 384 Hot-Plug / Power-Cycle (No `udev`)** | Unplug USB cable (or toggle Yggdrasil rear power / input), wait 10 s, reconnect | Netlink `libusb` + kernel `devtmpfs` re-expose `card0`; zone automatically reappears in Roon Core without rebooting Pi. |
| **LAN Cable Bounce, EEE & DHCP Renewal** | Unplug Ethernet 15 s and reconnect; force short DHCP lease (120 s); monitor for link flaps | `/init` rebinds IPv4 and re-adds multicast route cleanly; Roon Core re-discovers endpoint; zero EEE link flaps and zero audio dropouts on lease renewal. |
| **Hard Power-Loss Immunity** | Pull Pi USB-C power abruptly 5× mid-playback | Reboots cleanly (~3–5 s RPi4 / ~2–3 s RPi5 in Mode B); Roon Core retains exact Yggdrasil zone name, Fixed Volume, Resync Delay, and DSP profile without re-enabling. |
| **IRQ, RT & Thermal Audit** | Temporary debug dump of `/proc/interrupts`, `chrt`/`taskset`, and `/sys/class/thermal/thermal_zone0/temp` during 384 kHz playback | Ethernet IRQ increments only on CPU0; USB xHCI IRQ increments only on CPU1; `RAATServer` runs on CPU2–3 with zero underruns; SoC temp stays well below throttle (<75 °C). |
| **24-Hour Continuous Soak** | Stream continuous mixed-rate playlist for 24 h | Zero XRUNs/dropouts; `/var/roon` `tmpfs` usage stays flat under the 4 MiB log cap. |

---

### Phase 5: Production Lock-Down & Optional Diskless Switch

1. Remove debug serial flags (`enable_uart=1` on RPi4; `console=...` / `earlycon=...` on both) and restore `quiet loglevel=3` in `cmdline.txt` (optionally also set `CONFIG_SERIAL_AMBA_PL011=n`, though keeping PL011 costs ~30 KB and helps field debugging).
2. Strip debug info from `/init`, confirm production image sizes (`kernel8.img` ~3.5–4.5 MB, open-source `base-initramfs8` ~5–6 MB, Mode B user-concatenated `initramfs8` ~15–16 MB on RoonBridge 2.71).
3. *(Optional)* For a 100% diskless build (Mode B overlay or Mode C `roon.url=`, with Mode 1 deterministic UUIDs), disable `CONFIG_MMC=n`, `CONFIG_VFAT_FS=n`, `CONFIG_COMMON_CLK_RP1_SDIO=n`, and `CONFIG_BLOCK=n`, pack into `boot.img` via `just bootimg rpi4` or `just bootimg rpi5`, configure SPI EEPROM for HTTP/TFTP boot (`BOOT_ORDER=0xf71` or `0xf21`), and remove the microSD card.
4. *(Maintenance workflow)* When Roon Labs releases a new `RoonBridge` build, users download the fresh `RoonBridge_linuxarmv8.tar.bz2` directly from Roon Labs and either drop it onto FAT32 (**Mode A**), re-run `roon-pack` in ~1 s (**Mode B**), or update their LAN HTTP mirror + `roon.sha256=` (**Mode C**)—zero kernel or base firmware rebuild required.
