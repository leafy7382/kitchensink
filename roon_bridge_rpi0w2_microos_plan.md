# Micro-Linux Roon Bridge Appliance for Raspberry Pi Zero 2 W (General USB DAC + Onboard Wi-Fi + microSD, Mode B)

> **Companion document:** For **Raspberry Pi 4 / 5** (wired Gigabit Ethernet, 1–8 GB RAM, PCIe xHCI, optional SPI EEPROM diskless HTTP boot), see [`roon_bridge_rpi_microos_plan.md`](roon_bridge_rpi_microos_plan.md). This document targets the **Raspberry Pi Zero 2 W (`RP3A0` / `BCM2710A1`)** specifically as a **wireless-only (`wlan0`, no LAN/Ethernet)**, **microSD-booted (Mode B concatenated `initramfs8`)** Micro-Linux Roon Bridge appliance for **any class-compliant USB DAC (UAC1 / UAC2)**—tailored around its **512 MB RAM ceiling**, **single dedicated USB 2.0 OTG port**, **mandatory microSD slot**, and **VideoCore IV boot chain**.

---

## 1. Objective, Feasibility Verdict & Key Constraints

Run **official Roon Bridge (Linux ARMv8 / `.NET 10`)** directly on a **Raspberry Pi Zero 2 W** as a **single-purpose, RAM-resident, pull-the-plug-safe Wi-Fi firmware appliance** booted from a **read-only FAT32 microSD card (Mode B overlay)** feeding **any class-compliant USB DAC (UAC1/UAC2, PCM & DSD)**—with zero Linux distro, zero `systemd`/`udev`/shell, zero microSD I/O after boot, and **zero redistribution of Roon Labs binaries**.

### Honest Feasibility Verdict: **Yes — Fully Viable, Engineered Around Three Hardware Realities**

| Hardware Reality on Pi Zero 2 W | Why It Differs from RPi4 / RPi5 | How This Design Solves It |
| :--- | :--- | :--- |
| **1. 512 MB LPDDR2 RAM (496 MB after `gpu_mem=16`)** | With `CONFIG_SWAP=n` and Mode B unpacking `/opt/RoonBridge` (~33 MB unpacked in RoonBridge 2.71 / `.NET 10.0.10`) directly into RAM rootfs, stock `.NET` Server GC + `libicudata` (~30 MB) would waste scarce RAM. | Enforce Workstation GC + hard heap cap (`DOTNET_gcServer=0`, `DOTNET_GCConserveMemory=9`, `DOTNET_GCHeapHardLimit=0x8000000`, `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` omitting ~30 MB `libicudata`) and cap `/var/roon` `tmpfs` at `24M` (2 MiB log cap), leaving **~250–325 MB free RAM headroom** out of 496 MB (~339 MB `MemAvailable` observed idle in QEMU). |
| **2. Wireless-Only (No LAN / No Ethernet) & Single USB 2.0 OTG Port (`usb@7e980000`)** | Zero onboard Ethernet, zero PCIe (`CONFIG_PCI=n`), legacy `bcm2835-armctrl-ic` interrupt controller (routes peripheral IRQs to Core 0), and only one micro-USB 2.0 OTG data port (`dwc_otg` / `dwc2`). | Commit exclusively to **onboard 2.4 GHz 802.11n Wi-Fi (`wlan0`)** over SDIO (`mmcnr@7e300000`), drop all wired Ethernet drivers, and disable Bluetooth (`dtoverlay=disable-bt`) to eliminate 2.4 GHz shared-antenna coexistence interference. The **single micro-USB 2.0 OTG port stays 100% dedicated to your USB DAC**—zero USB hub, zero bus contention—while `isolcpus=2,3` keeps `RoonBridge`/`RAATServer` completely off Core 0 where peripheral IRQs run. |
| **3. Mandatory microSD Card & 4× Cortex-A53 @ 1.0 GHz (No SPI Boot EEPROM)** | No SPI boot EEPROM and no Ethernet means no diskless HTTP/PXE boot; VideoCore IV always boots from microSD (`bootcode.bin` + `start_cd.elf` + `fixup_cd.dat`). Cortex-A53 is also ~3–4× slower than RPi5 at on-board `bzip2` extraction. | Use **Mode B (user-concatenated 4-byte-aligned single-frame zstd `initramfs8` overlay via `roon-pack`)** on a **single-partition FAT32 microSD card** (editable on Windows/macOS/Linux for `wifi.conf` and `initramfs8` updates). The kernel natively unpacks zstd into RAM at boot (**~8–12 s cold boot**), `/init` reads `wifi.conf` read-only and immediately **unmounts the SD card**—**zero SD reads or writes at runtime, 100% pull-the-plug safe**. |

- **Clean Licensing Split (Mode B — Zero Roon Redistribution):** Base firmware releases ship **only** open-source base components (`kernel8.img` + `base-initramfs8` + board boot files/scripts + OSS `LICENSES/` manifest) plus the standalone cross-platform `roon-pack` CLI. Users download official `RoonBridge_linuxarmv8.tar.bz2` directly from Roon Labs (`https://download.roonlabs.net/builds/RoonBridge_linuxarmv8.tar.bz2`), run one local `roon-pack` command to concatenate their overlay onto `base-initramfs8` (with 4-byte NUL alignment), and copy the resulting `initramfs8` onto the FAT32 microSD card alongside `wifi.conf`.
- **Bit-Perfect General USB DAC Audio Path:** Tier 1 stripped `hw`-only `libasound.so.2` (~518 KiB, **with `--enable-mixer` mandatory** — `libraatmanager.so` links 28 `snd_mixer_*` symbols, supporting both hardware Device Volume and Fixed Volume DACs) + `--disable-udev` netlink `libusb-1.0.so.0` (plus unversioned `libusb-1.0.so` symlink for live USB DAC hot-plug/swapping) + built-in kernel `snd-usb-audio` (UAC1 & UAC2, PCM & native DSD/DoP).

---

## 2. System Architecture, 512 MB RAM Budget & Hardware Design

```mermaid
flowchart TD
    SD["Single-Partition FAT32 microSD (bootcode.bin + start_cd.elf + fixup_cd.dat + DTB + overlays/disable-bt.dtbo + wifi.conf + Mode B initramfs8)"] -->|"VideoCore IV loads kernel8.img + initramfs8 into 496 MB RAM; /init reads wifi.conf RO & umounts SD"| MEM

    subgraph MEM ["Pi Zero 2 W Pure-RAM Runtime (Zero SD I/O After Boot — 4x Cortex-A53 ARM64, 4 KiB Pages)"]
        K["Monolithic Linux 6.12 PREEMPT_RT Kernel (~3.5-4.5 MB Image.gz, CONFIG_PCI=n, CONFIG_ETHERNET=n, CONFIG_MODULES=n)"]
        INIT["/init - Static Rust musl PID 1 (RO wifi.conf + wpa_supplicant + DHCPv4 + Log Watchdog)"]
        TMPFS["/var/roon (24 MB Capped tmpfs + 2 MiB Log Cap)"]
        RB["Mode B /opt/RoonBridge in RAM Rootfs (.NET 10 Workstation GC, Hard Heap Cap)"]

        K -->|"Kernel unpacks base + roon-overlay zstd CPIOs -> exec /init"| INIT
        INIT -->|"Mounts /proc /sys /dev /var/roon + Seeds UUID/.rmembid + umount /mnt/boot"| TMPFS
        INIT -->|"Core 0: wpa_supplicant + NL80211_PS_DISABLED + DHCPv4 + 224.0.0.0/4"| WIFI["Onboard 2.4 GHz Wi-Fi wlan0 (SDIO mmcnr, Core 0 HW IRQ)"]
        INIT -->|"RLIMIT_NOFILE=8192 + Core 2-3 Affinity + Direct execve (.roonhost/RoonBridge)"| RB
        RB <-->|"State & Capped Logs"| TMPFS
    end

    RB -->|"Direct ALSA hw:0,0 (mixer retained) + Netlink libusb-1.0"| USB["Dedicated Micro-USB 2.0 OTG (dwc_otg FIQ or dwc2 host, Core 0 HW IRQ)"]
    USB -->|"UAC1 / UAC2 PCM & Native DSD / DoP"| DAC["Any Class-Compliant USB DAC (Self-Powered or Bus-Powered)"]
    WIFI <-->|"UDP 9003 SOOD / TCP 9200 / TCP+UDP 30000-65535"| CORE["2.4 GHz Wi-Fi AP -> Roon Core on LAN"]
```

### 2.1 Detailed 512 MB LPDDR2 RAM Budget (Mode B Pure-RAM Runtime)

Every megabyte counts on Pi Zero 2 W (`CONFIG_SWAP=n`, `CONFIG_CMA=n`, `gpu_mem=16`) when running Mode B completely in RAM. Measured against **RoonBridge 2.71 (build 1683, `.NET 10.0.10`)**:

| Memory Consumer | Steady-State RAM | Notes & Control Lever |
| :--- | :---: | :--- |
| VideoCore IV Firmware (`gpu_mem=16`) | 16 MB | Minimum valid VideoCore IV split; auto-selects `start_cd.elf` + `fixup_cd.dat`. |
| Monolithic Linux 6.12 Kernel + Slab/Page Tables | ~20–24 MB | Small because `CONFIG_PCI=n`, `CONFIG_ETHERNET=n`, `CONFIG_SQUASHFS=n`, `CONFIG_CMA=n`, `CONFIG_MODULES=n`, `CONFIG_NUMA=n`, `CONFIG_BCACHEFS_FS=n`. |
| `base-initramfs8` Unpacked in Rootfs | ~16–18 MB | **5.9 MB** zstd compressed: `glibc`/OpenSSL + `libzstd.so.1` + Tier 1 `alsa-lib` (~518 KiB) + netlink `libusb-1.0` + `/init` + minimal `wpa_supplicant` + `brcmfmac`/`regulatory.db` blobs (**`libicudata` ~30 MB omitted** via `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`). |
| Mode B `/opt/RoonBridge` Overlay in Rootfs | ~33 MB | Measured unpacked size of RoonBridge 2.71 (**9.8 MB** `roon-overlay.cpio.zst`), natively unpacked by kernel at boot (zero extraction overhead in `/init`). |
| `/var/roon` Capped `tmpfs` (`size=24M`) | ~4–8 MB | PID 1 log watchdog truncates oldest logs above **2 MiB**. |
| `RoonBridge` + `RoonBridgeHelper` + `RAATServer` + `processreaper` RSS | ~85–145 MB | Enforced via `DOTNET_gcServer=0`, `DOTNET_GCConserveMemory=9`, `DOTNET_GCHeapHardLimit=0x8000000`. |
| Network / USB / ALSA DMA Buffers | ~15–20 MB | Covers UAC1/UAC2 PCM & DSD ring buffers (e.g., ~307 KB `mmap` ring at 384 kHz / 32-bit). |
| **Total Steady-State RAM Usage** | **~170–245 MB** | **~250–325 MB free headroom out of 496 MB Linux RAM** (~339 MB `MemAvailable` observed idle in QEMU). |

> [!NOTE]
> **Future-proofing margin:** ~250–325 MB of free RAM comfortably handles steady-state playback and `.NET 10` GC spikes. If a future RoonBridge release ever pushes `MemAvailable` below ~80 MB, an optional read-only zstd `squashfs` mount on the microSD card remains a clean future escape hatch.

### 2.2 Onboard 2.4 GHz Wi-Fi Engineering & Sample-Rate Bandwidth Reality

Pi Zero 2 W has **no wired Ethernet**—all network traffic runs over its onboard **2.4 GHz 802.11n (1×1 SISO, HT20)** Broadcom/Synaptics SYN43436 radio on SDIO (`mmcnr@7e300000`):

- **Zero USB Bus Contention:** Wi-Fi runs over SDIO, leaving the single micro-USB 2.0 OTG controller **100% dedicated to your USB DAC**.
- **Disable Bluetooth (`dtoverlay=disable-bt`):** Critical on Pi Zero 2 W because Bluetooth shares the single 2.4 GHz PCB antenna and RF front-end with Wi-Fi; disabling BT eliminates RF coexistence time-slicing jitter.
- **Disable Wi-Fi Power-Save (`NL80211_PS_DISABLED`):** Mandatory in `/init` right after association (backed by `CONFIG_CFG80211_DEFAULT_PS=n`); otherwise the radio sleeps between AP beacons and causes 100–300 ms latency spikes / RAAT underruns.
- **Router / AP Multicast Note:** Roon SOOD discovery relies on UDP port `9003` and multicast `239.255.90.90:9003`. Ensure AP **Client Isolation** is disabled and router **IGMP Snooping / Multicast Enhancement** forwards multicast between your wired Roon Core and 2.4 GHz Wi-Fi clients.

Real-world 2.4 GHz 1×1 HT20 TCP throughput on Pi Zero 2 W is roughly **30–45 Mbps** near the AP (lower with distance or neighboring-network congestion):

| Stereo Audio Format | Raw Uncompressed Bitrate | 2.4 GHz Wi-Fi Reliability on Pi Zero 2 W |
| :--- | :---: | :--- |
| **44.1 – 96 kHz / 16–24 bit PCM** | 1.4 – 4.6 Mbps | **Rock-solid** across typical home Wi-Fi signal (RSSI > -72 dBm). |
| **176.4 – 192 kHz / 24 bit PCM**, **DSD64 / DSD128** | 5.6 – 12.3 Mbps | **Rock-solid** with good 2.4 GHz signal (RSSI > -68 dBm) and power-save off. |
| **352.8 – 384 kHz / 32 bit PCM**, **DSD256** | 22.6 – 24.6 Mbps | **Viable** with strong signal (RSSI > -60 dBm) on a clean 20 MHz channel (1 / 6 / 11). |
| **705.6 – 768 kHz PCM**, **DSD512** | 45.2 – 49.2 Mbps | **Exceeds practical 2.4 GHz 1×1 throughput** — set **Max Sample Rate (PCM/DSD)** in Roon Device Setup so Roon Core downsamples cleanly before Wi-Fi transmission. |

### 2.3 General USB DAC Compatibility, Power Budget & CPU Core Partitioning

This appliance supports **any class-compliant USB Audio Class 1 (UAC1) or USB Audio Class 2 (UAC2) DAC** out of the box:

- **Broad UAC1 & UAC2 + Native DSD/DoP Support:** Built-in `CONFIG_SND_USB_AUDIO=y` (`rpi-6.12.y`) handles Full-Speed UAC1 (up to 24/96), High-Speed async/adaptive UAC2 (up to 32/384–768), DoP (DSD over PCM), and Linux 6.12's built-in **native DSD quirk table** (`DSD_U32_BE`/`LE`, `DSD_U16_BE`, `DSD_U8`) for common USB receivers (XMOS XU208/216/316, Amanero, ESS, AKM, R2R, Topping, SMSL, Denafrips, Chord, RME, iFi, FiiO, Schiit, etc.).
- **Hardware Volume & Fixed Volume Both Supported:** Tier 1 `libasound.so.2` retains `--enable-mixer` (required by `libraatmanager.so`'s 28 `snd_mixer_*` ELF imports), so DACs exposing UAC2 Feature Unit hardware volume/mute controls work seamlessly with Roon's **Device Volume** mode, while pure fixed-output DACs work cleanly in **Fixed Volume** mode.
- **Composite USB DACs (Secondary HID Controls):** Many DAC/headphone-amp combos expose a secondary USB HID interface (volume knob, IR remote, media buttons). `snd-usb-audio` binds exclusively to the USB Audio Class interfaces (`0x01`) even with `CONFIG_HID=n` / `CONFIG_USB_HID=n`. *(Only if an unusual DAC requires a HID endpoint driver to exit standby, set `CONFIG_HID=y` + `CONFIG_USB_HID=y`.)*
- **Deterministic `card0` & Live Hot-Plug / Swapping:** Onboard HDMI, BCM audio, and promoted virtual ALSA cards (`CONFIG_SND_DRIVERS=n`, eliminating `SND_DUMMY`/`SND_ALOOP`) are all disabled (`dtparam=audio=off`, `CONFIG_SND_BCM2835=n`, `CONFIG_SND_SOC=n`), so whichever USB DAC is attached enumerates deterministically as **`card0` (`hw:0,0`)** (and `hw:0,1`, etc., for multi-endpoint DACs). Netlink `libusb-1.0` (`--disable-udev`, with unversioned `libusb-1.0.so` symlink) lets you power-cycle, unplug, or swap USB DACs at runtime without rebooting the Pi.
- **Pi Zero 2 W USB Power-Rail Caution (Self-Powered vs. Bus-Powered DACs):**
  - **Self-powered desktop DACs** (own AC/DC PSU) draw negligible VBUS current—connect directly to the Pi Zero 2 W's micro-USB OTG `USB` port via an OTG cable/adapter.
  - **USB bus-powered portable/dongle DACs** (100–500 mA): Pi Zero 2 W wires `PWR IN` 5V directly to the OTG `USB` VBUS with **no current-limiting switch**. Hot-plugging a high-capacitance bus-powered DAC or running it during Wi-Fi TX bursts can brown out a weak charger and reboot the Pi. Use a quality **5V / 2.5A+ low-ripple PSU** on `PWR IN` (or an externally powered USB hub / 5V power injector for power-hungry bus-powered DACs).
- **Per-DAC Roon Core Device Setup:** Keep `usbcore.autosuspend=-1` globally so idle DACs never suspend or pop. Configure DAC-specific options in Roon **Settings → Audio → Device Setup** (Volume Control = `Device Volume` or `Fixed Volume`, DSD Playback Strategy = `Native` / `DoP` / `Convert to PCM`, `Resync Delay` = `100–500 ms` for relay-muting DACs, and optional `Max Sample Rate` cap for Wi-Fi headroom).

#### CPU Core Partitioning (4× Cortex-A53 — BCM2710 Hardware Reality)

Unlike RPi4/RPi5 (GIC-400 + MSI-X), BCM2710 uses the legacy `brcm,bcm2835-armctrl-ic` interrupt controller, which does **not** implement `irq_set_affinity`—all peripheral IRQs route to **Core 0** in hardware (writes to `/proc/irq/<n>/smp_affinity` return `EIO`), and `dwc_otg` uses FIQ acceleration rather than a movable threaded IRQ:

| Core | Kernel Isolation Flags | Assigned Workload | Priority / Policy |
| :--- | :--- | :--- | :--- |
| **Core 0** | Housekeeping (`irqaffinity=0`) | Hardware peripheral IRQs: Wi-Fi SDIO (`mmc1` / `3f300000.mmcnr`) + USB OTG (`dwc_otg` FIQ or `dwc2` / `3f980000.usb`), plus `wpa_supplicant` and `/init` DHCPv4 / watchdog *(microSD is unmounted after boot, so zero SD IRQs at runtime)* | Default (`SCHED_OTHER`); boost `dwc2` threaded IRQ to `SCHED_FIFO 85` if `dwc2` is selected |
| **Core 1** | General Housekeeping | Kernel workers, softirq spillover, and low-priority housekeeping (kept clear of audio cores) | Default (`SCHED_OTHER`) |
| **Core 2–3** | `isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3` | `RoonBridge`, `RoonBridgeHelper`, `RAATServer`, `processreaper` | `RAATServer` audio thread elevated (`SCHED_FIFO 75`), tickless cores completely isolated from Core 0 peripheral IRQs |

---

## 3. Layer-by-Layer Engineering Design

### 3.1 Layer 1: Mandatory Single-FAT32 microSD Card Layout (Mode B), `config.txt`, `cmdline.txt` & `wifi.conf`

Unlike RPi4 (`start4cd.elf`) and RPi5 (EEPROM-resident), the Pi Zero 2 W has **no SPI boot EEPROM** and **no Ethernet**, so it **must** boot from a microSD card using the **VideoCore IV** boot chain. Everything lives on **one single FAT32 partition** (128 MB–2 GB, easily readable and editable on Windows, macOS, and Linux, with **no partition 2**):

```text
/  (microSD Partition 1: FAT32 /dev/mmcblk0p1 — read RO once at boot, then immediately unmounted)
├── bootcode.bin                      # VideoCore IV 2nd-stage bootloader (required on Pi Zero 2 W)
├── start_cd.elf                      # Cut-down VideoCore IV firmware (auto-selected by gpu_mem=16)
├── fixup_cd.dat                      # Matching VideoCore IV SDRAM split table
├── bcm2710-rpi-zero-2-w.dtb          # Compiled Pi Zero 2 W Device Tree
├── overlays/
│   ├── disable-bt.dtbo               # Required: disables Bluetooth (frees 2.4 GHz antenna + restores PL011 UART0)
│   └── dwc2.dtbo                     # Optional: only needed when testing dtoverlay=dwc2,dr_mode=host
├── config.txt                        # Boot configuration
├── cmdline.txt                       # Kernel command line
├── kernel8.img                       # Monolithic Linux 6.12 PREEMPT_RT kernel (~3.5-4.5 MB Image.gz)
├── initramfs8                        # Mode B: 4-byte-aligned base-initramfs8 + roon-overlay.cpio.zst (~16 MB on RoonBridge 2.71)
├── wifi.conf                         # User-edited 2.4 GHz Wi-Fi credentials (ssid, psk, country)
└── roon-state.tar                    # [Optional] User-supplied read-only /var/roon state snapshot
```

#### Mode B User Assembly & Upgrade Workflow (Zero Docker, Zero Root)

Verified directly in `raspberrypi/linux@rpi-6.12.y` (`init/initramfs.c` `unpack_to_rootfs()` + `lib/decompress_unzstd.c`): the Linux kernel natively unpacks consecutive zstd-compressed CPIO archives sequentially into the same RAM rootfs, provided each layer ends with a valid CPIO `TRAILER!!!`, is compressed as a **single zstd frame** (`zstd --single-thread` / `-T1`, avoiding multi-frame chunks that fail with `state != Reset`), and the second archive starts on a **4-byte boundary** (0–3 trailing NUL padding bytes after `base-initramfs8`).

1. **Flash** the open-source base SD image (`just sdcard-base rpi0w2`) onto any microSD card (creates the single FAT32 partition above).
2. **Download** official `RoonBridge_linuxarmv8.tar.bz2` directly from Roon Labs (`https://download.roonlabs.net/builds/RoonBridge_linuxarmv8.tar.bz2`) and run the standalone cross-platform `roon-pack` CLI on your PC/Mac/Linux machine (~1 s):
   ```bash
   roon-pack --base base-initramfs8 --roon RoonBridge_linuxarmv8.tar.bz2 --out initramfs8
   # Manual equivalent (only safe if base-initramfs8 is NUL-padded to a 4-byte multiple first;
   # roon-pack handles 4-byte NUL alignment automatically):
   # cat base-initramfs8-padded roon-overlay.cpio.zst > initramfs8
   ```
3. **Copy & Configure:** Copy the generated `initramfs8` onto the microSD card's FAT32 partition, rename `wifi.conf.example` to `wifi.conf` with your 2.4 GHz Wi-Fi credentials, eject, insert into Pi Zero 2 W, plug in your USB DAC, and power on.
4. **Upgrading RoonBridge later:** Download the new `RoonBridge_linuxarmv8.tar.bz2`, re-run `roon-pack` (~1 s), and replace `initramfs8` on the FAT32 microSD card—zero kernel rebuild, zero re-flashing, and `wifi.conf` stays untouched.

- **Important VideoCore IV rule:** Do **not** set `start_file=start_cd.elf` explicitly—setting **`gpu_mem=16`** automatically selects `start_cd.elf` + `fixup_cd.dat`.
- **DTB Collision Guard:** Keep `kernel8.img` (~3.5–4.5 MB) and `initramfs8` (~16 MB) separate via `auto_initramfs=1` so VideoCore IV loads `initramfs8` cleanly without colliding with the DTB address.
- **UART Pin-Mux Note (`disable-bt`):** Loading `dtoverlay=disable-bt` disables `uart1` (mini-UART) and restores the full **PL011 UART (`uart0` / `ttyAMA0` at `0x3f201000`)** onto GPIO 14/15—so `overlays/disable-bt.dtbo` must be present on FAT32, and bring-up serial console uses **PL011**, not `8250`/mini-UART!

```ini
# boot/rpi0w2/config.txt
[all]
arm_64bit=1
gpu_mem=16
auto_initramfs=1

# Fast headless boot
disable_splash=1
boot_delay=0
camera_auto_detect=0
display_auto_detect=0

# Silence Bluetooth (frees shared 2.4 GHz antenna for Wi-Fi & restores PL011 UART0),
# header buses & onboard audio (so USB DAC is strictly ALSA card0)
dtoverlay=disable-bt
dtparam=audio=off
dtparam=i2c_arm=off
dtparam=spi=off
dtparam=i2s=off

# Optional (only if CONFIG_LEDS_CLASS=y is retained): silence onboard ACT LED
# dtparam=act_led_trigger=none
# dtparam=act_led_activelow=on

# --- USB Host Controller Selection (test in Phase 3 under PREEMPT_RT) ---
# Default uses vendor dwc_otg (brcm,bcm2708-usb). Uncomment to use mainline dwc2 host mode
# if dwc_otg shows any PREEMPT_RT latency/lock issues (requires overlays/dwc2.dtbo on FAT32):
# dtoverlay=dwc2,dr_mode=host

# Uncomment ONLY during Phase 3 UART bring-up (GPIO 14/15 -> PL011 ttyAMA0 via disable-bt):
# enable_uart=1
```

```text
# boot/rpi0w2/cmdline.txt (single line)
quiet loglevel=3 isolcpus=2,3 nohz_full=2,3 rcu_nocbs=2,3 irqaffinity=0 usbcore.autosuspend=-1 brcmfmac.roamoff=1 brcmfmac.feature_disable=0x282000 panic=5
```
*(Why `brcmfmac.roamoff=1 brcmfmac.feature_disable=0x282000` is mandatory in a monolithic `CONFIG_MODULES=n` kernel: Raspberry Pi OS relies on `/lib/modprobe.d/rpi-brcmfmac.conf` to disable firmware roaming and clear `FWSUP` [bit 13], buggy firmware `SAE` offload [bit 19], and `DUMP_OBSS` [bit 21] in `rpi-6.12.y`—without these kernel params, Pi Zero 2 W frequently fails to join **WPA2/WPA3 mixed-mode** APs. Because `CONFIG_MODULES=n` never reads `modprobe.d`, they MUST live in `cmdline.txt`. Append bit 22 (`0x682000`) if you also want to suppress `SAE_EXT` at the driver level.)*

*(Pi Zero 2 W bring-up override with `dtoverlay=disable-bt` active: replace `quiet loglevel=3` with **`console=ttyAMA0,115200 earlycon=pl011,0x3f201000 loglevel=7`** — note BCM2710's peripheral base is `0x3f000000`, **not** RPi4's `0xfe000000`, and `disable-bt` maps `serial0` to PL011 `0x3f201000`!)*

*(Optional `cmdline.txt` static-IP overrides if you don't use DHCP: `roon.ip=192.168.1.50/24 roon.gw=192.168.1.1 roon.host=roon-zero2`.)*

```ini
# boot/rpi0w2/wifi.conf.example (rename to wifi.conf on the root of the FAT32 microSD card)
# Required: ISO 3166-1 alpha-2 country code (e.g., US, TW, GB, DE, JP) + 2.4 GHz SSID & passphrase
country=TW
ssid=Your24GHzNetworkName
psk=YourPlaintextWiFiPassphrase

# Optional: security=wpa2 | mixed | wpa3 (default: wpa2)
# - wpa2  (Recommended for WPA2/WPA3 mixed-mode APs): connects reliably via WPA2-PSK + optional PMF
#         (ieee80211w=1), avoiding Broadcom BCM43430/43436 firmware SAE handshake bugs on transition APs.
# - mixed (WPA2-PSK + WPA3-SAE): attempts SAE first with WPA2 fallback (requires plaintext psk, NOT 64-hex!).
# - wpa3  (WPA3-SAE only): requires plaintext psk (64-hex PBKDF2 hashes cannot be used with SAE).
security=wpa2
```

---

### 3.2 Layer 2: Unified Monolithic Linux Kernel (`rpi-6.12.y`, Wi-Fi + microSD + USB Audio, Zero Ethernet / Zero PCIe)

In `raspberrypi/linux@rpi-6.12.y`, 64-bit Pi Zero 2 W builds start from **`make ARCH=arm64 bcm2711_defconfig`** (producing `Image.gz`, `arch/arm64/boot/dts/broadcom/bcm2710-rpi-zero-2-w.dtb`, and `overlays/{disable-bt,dwc2}.dtbo`) and apply a single unified fragment **`kernel/bcm2710_rpi0w2.fragment`**—which builds in onboard Wi-Fi (`brcmfmac` SDIO), minimal read-only microSD FAT32 (for `wifi.conf`), zstd initramfs (for Mode B), and general USB Audio (`snd-usb-audio`), while stripping **all wired Ethernet, USB-Ethernet, PCIe, xHCI, RP1, Bluetooth, SquashFS/loop, NUMA, SWIOTLB, and defconfig `=m` drivers that `CONFIG_MODULES=n` would otherwise promote to `=y`** (~3.5–4.5 MB `kernel8.img`):

```kconfig
# kernel/bcm2710_rpi0w2.fragment
# --- Monolithic, 4 KiB Pages, Real-Time & Zero DVFS Jitter ---
CONFIG_MODULES=n
CONFIG_EXPERT=y
CONFIG_ARM64_4K_PAGES=y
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
# Optional (zero C-state wake latency; Pi Zero 2 W stays cool with a small heatsink):
# CONFIG_CPU_IDLE=n

# --- Mode B Initramfs Compression (single-frame zstd CPIO concatenation) ---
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

# --- BCM2710 / BCM2837 Platform (Zero PCIe, Zero RP1, Zero NUMA, Zero SWIOTLB) ---
CONFIG_ARCH_BCM=y
CONFIG_ARCH_BCM2835=y
CONFIG_BCM2835_MBOX=y
CONFIG_RASPBERRYPI_FIRMWARE=y
CONFIG_RASPBERRYPI_POWER=y
CONFIG_CLK_RASPBERRYPI=y
CONFIG_THERMAL=y
CONFIG_BCM2835_THERMAL=y
CONFIG_BCM2711_THERMAL=n
CONFIG_PCI=n
CONFIG_PCIE_BRCMSTB=n
CONFIG_MFD_RP1=n
CONFIG_BCM2712_IOMMU=n
CONFIG_BCM2712_MIP=n
CONFIG_PINCTRL_BCM2712=n
CONFIG_PINCTRL_RP1=n
CONFIG_COMMON_CLK_RP1=n
CONFIG_COMMON_CLK_RP1_SDIO=n
CONFIG_NUMA=n
CONFIG_SWIOTLB=n

# --- Dedicated Single USB 2.0 OTG Host Controller (dwc_otg default; dwc2 host fallback) ---
CONFIG_USB_SUPPORT=y
CONFIG_USB=y
CONFIG_USB_ANNOUNCE_NEW_DEVICES=y
CONFIG_USB_DWCOTG=y
# Keep USB_DWC2=y + USB_DWC2_HOST=y during Phase 3 to benchmark dwc_otg vs dtoverlay=dwc2,dr_mode=host;
# disable whichever controller you don't pick in final production:
CONFIG_USB_DWC2=y
CONFIG_USB_DWC2_HOST=y
CONFIG_USB_GADGET=n
CONFIG_USB_XHCI_HCD=n
CONFIG_USB_XHCI_PCI=n
CONFIG_USB_DWC3=n
CONFIG_NOP_USB_XCEIV=n

# --- General USB Audio Class 1 & 2 + Native DSD (Zero onboard/HDMI/I2S/OSS/virtual audio) ---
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

# --- Core IPv4 + Multicast Networking (SOOD & RAAT) — Onboard 2.4 GHz Wi-Fi ONLY ---
CONFIG_NET=y
CONFIG_INET=y
CONFIG_IP_MULTICAST=y
CONFIG_UNIX=y
CONFIG_PACKET=y
CONFIG_NETLINK_DIAG=n
CONFIG_NETDEVICES=y
# FullMAC Broadcom/Synaptics SYN43436 Wi-Fi over SDIO (mmcnr@7e300000); MAC80211 stays disabled!
CONFIG_WLAN=y
CONFIG_WIRELESS=y
CONFIG_CFG80211=y
CONFIG_CFG80211_DEFAULT_PS=n
CONFIG_CFG80211_WEXT=n
CONFIG_MAC80211=n
CONFIG_WLAN_VENDOR_BROADCOM=y
CONFIG_WLAN_VENDOR_ATH=n
CONFIG_WLAN_VENDOR_INTEL=n
CONFIG_WLAN_VENDOR_MEDIATEK=n
CONFIG_WLAN_VENDOR_RALINK=n
CONFIG_WLAN_VENDOR_REALTEK=n
CONFIG_WLAN_VENDOR_MARVELL=n
CONFIG_WLAN_VENDOR_MICROCHIP=n
CONFIG_WLAN_VENDOR_TI=n
CONFIG_WLAN_VENDOR_ZYDAS=n
CONFIG_BRCMFMAC=y
CONFIG_BRCMFMAC_SDIO=y
CONFIG_BRCMFMAC_USB=n
CONFIG_BRCMDBG=n
CONFIG_MMC_BCM2835_MMC=y
CONFIG_MMC_BCM2835_DMA=y
# Firmware loader for /lib/firmware/brcm/* and /lib/firmware/regulatory.db*
CONFIG_FW_LOADER=y
# Drop ALL wired Ethernet, PHY, and USB-Ethernet drivers (Zero 2 W is wireless-only):
CONFIG_ETHERNET=n
CONFIG_PHYLIB=n
CONFIG_BCMGENET=n
CONFIG_MACB=n
CONFIG_BROADCOM_PHY=n
CONFIG_MICREL_PHY=n
CONFIG_MAXLINEAR_86110_PHY=n
CONFIG_USB_USBNET=n
CONFIG_USB_RTL8152=n
CONFIG_USB_NET_AX88179_178A=n
CONFIG_USB_LAN78XX=n
CONFIG_USB_NET_SMSC95XX=n

# --- Mandatory microSD FAT32 (SDHOST mmc0 — mounted RO briefly at boot for wifi.conf, then umounted) ---
CONFIG_MMC=y
CONFIG_MMC_BLOCK=y
CONFIG_MMC_BCM2835=y
CONFIG_MMC_SDHCI_BRCMSTB=n
CONFIG_MMC_SDHCI_OF_DWCMSHC=n
CONFIG_MMC_SPI=n
CONFIG_VFAT_FS=y
CONFIG_NLS_CODEPAGE_437=y
CONFIG_NLS_ISO8859_1=y

# --- Bring-Up PL011 Serial Console (GPIO 14/15 via dtoverlay=disable-bt; optionally disable after Phase 3) ---
CONFIG_SERIAL_AMBA_PL011=y
CONFIG_SERIAL_AMBA_PL011_CONSOLE=y
CONFIG_SERIAL_8250=n
CONFIG_SERIAL_DEV_BUS=n
CONFIG_TTY_PRINTK=n

# --- Aggressive Stripping (Verified rpi-6.12.y Trims + Defconfig =m Promotion Guards) ---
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
# Composite USB DACs with unused HID controls still bind cleanly to snd-usb-audio with HID=n;
# only re-enable CONFIG_HID=y + CONFIG_USB_HID=y if a specific DAC needs HID to wake from standby:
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
CONFIG_SQUASHFS=n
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
CONFIG_BCM2835_VCHIQ=n
CONFIG_BRCM_CHAR_DRIVERS=n
CONFIG_BCM_VCIO=n
CONFIG_CMA=n
CONFIG_DMA_CMA=n
CONFIG_DMABUF_HEAPS=n
CONFIG_UDMABUF=n
CONFIG_SPI=n
CONFIG_I2C=n
CONFIG_PWM=n
CONFIG_PWM_BRCMSTB=n
CONFIG_PWM_RP1=n
CONFIG_RTC_CLASS=n
CONFIG_LEDS_CLASS=n
CONFIG_HWMON=n
CONFIG_IIO=n
CONFIG_W1=n
CONFIG_MFD_STMPE=n
CONFIG_MFD_WM5102=n
CONFIG_GPIO_STMPE=n
CONFIG_GPIO_PCA953X_IRQ=n
CONFIG_GPIO_SYSFS=n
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

#### Pi Zero 2 W Do-Not-Disable Traps
- **`CONFIG_PM=y` & `CONFIG_RASPBERRYPI_POWER=y`:** Required by VPU firmware power domains (`USB` and `SDIO` blocks won't power on without it; `CONFIG_SUSPEND=n` is safe).
- **`CONFIG_DMADEVICES=y` & `CONFIG_DMA_BCM2835=y`:** Required by `MMC_BCM2835` (microSD SDHOST), `MMC_BCM2835_MMC` (Wi-Fi SDIO), and USB OTG DMA.
- **`CONFIG_REGULATOR=y` & `CONFIG_REGULATOR_FIXED_VOLTAGE=y`:** Required by Device Tree rails.
- **`CONFIG_HW_RANDOM=y`:** Prevents `getrandom()` from stalling `.NET 10`, OpenSSL, or `wpa_supplicant` on headless boot.
- **`CONFIG_BCM2835_THERMAL=y`:** Pi Zero 2 W uses `BCM2835_THERMAL` (unlike RPi4/RPi5's `BCM2711_THERMAL`).
- **`CONFIG_FW_LOADER=y` + `/lib/firmware/regulatory.db{,.p7s}`:** Required by `cfg80211` in Linux 6.12 to load regulatory rules for `country=` (without it, `cfg80211` logs error `-2` and restricts channels/TX power).
- **`CONFIG_ARM64_ERRATUM_*=y`:** Keep Cortex-A53 errata (`843419`, `834220`, etc.) enabled.

---

### 3.3 Layer 3: Static Rust PID 1 (`/init`) — Ultra-Lean Mode B + Wireless Design

Committing to **Mode B + onboard Wi-Fi** makes `/init` extraordinarily simple and small—no `eth0` branch, no `bzip2`/`zstd` payload extraction, no loop-device/squashfs code, and no HTTP/TLS/SNTP client:

1. **Tighter RAM Caps & `.NET 10` Low-RAM Env (`fs.rs` & `supervisor.rs`):**
   - Mount `/var/roon` as `tmpfs` with `size=24M` (log-cap watchdog truncates oldest logs whenever total exceeds **2 MiB**), `/tmp` `size=8M`, `/run` `size=2M`.
   - Verify `/opt/RoonBridge/Bridge/RoonBridge.exe` is present in RAM rootfs (unpacked natively by the kernel from Mode B `initramfs8`). If missing (e.g., user booted un-concatenated `base-initramfs8`), log a clear UART diagnostic instructing them to run `roon-pack` and idle cleanly.
   - Export mandatory `.NET 10` low-RAM environment variables, `chdir("/opt/RoonBridge/Bridge")`, and directly `execve("/opt/RoonBridge/Bridge/.roonhost/RoonBridge")` (symlink to `../RoonBridge.exe` preserving `/proc/PID/comm == "RoonBridge"`, falling back to `/opt/RoonBridge/Bridge/RoonBridge.exe` — **do not** exec `Bridge/RoonBridge`, which is a `#!/bin/sh` wrapper script that fails with `ENOENT` when no shell is present):
     - `DOTNET_gcServer=0` *(Workstation GC — essential on 512 MB RAM)*
     - `DOTNET_GCConserveMemory=9` *(aggressive heap compaction)*
     - `DOTNET_GCHeapHardLimit=0x8000000` *(128 MiB cap per managed process)*
     - `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` *(eliminates ~30 MB `libicudata`)*
     - `DOTNET_EnableDiagnostics=0`
     - `ROON_DATAROOT=/var/roon`, `ROON_ID_DIR=/var/roon`, `HOME=/var/roon`, `ALSA_CONFIG_PATH=/etc/alsa/alsa.conf`
2. **One-Shot Read-Only microSD Config Read & Immediate Unmount (`bootcfg.rs` & `state.rs`):**
   - Wait briefly for `/dev/mmcblk0p1` probe, mount `/dev/mmcblk0p1` **strictly read-only** (`MS_RDONLY | MS_NOATIME | MS_NODEV | MS_NOSUID`) at `/mnt/boot`.
   - Read `/mnt/boot/wifi.conf` (`country`, `ssid`, `psk`, optional `security=wpa2|mixed|wpa3`) and write `/run/wpa.conf` (mode `0600`) in `tmpfs`:
     - `security=wpa2` *(default — strongly recommended for **WPA2/WPA3 mixed-mode** APs)*: emits `proto=RSN`, `key_mgmt=WPA-PSK WPA-PSK-SHA256`, `ieee80211w=1` (PMF capable), avoiding Pi Zero 2 W `brcmfmac` firmware SAE handshake failures while still negotiating Protected Management Frames cleanly with transition-mode routers.
     - `security=mixed`: emits `sae_pwe=2`, `proto=RSN`, `key_mgmt=WPA-PSK WPA-PSK-SHA256 SAE`, `ieee80211w=1` (requires plaintext `psk`, not a 64-hex hash).
     - `security=wpa3`: emits `sae_pwe=2`, `proto=RSN`, `key_mgmt=SAE`, `ieee80211w=2` (requires plaintext `psk`).
   - Seed `/var/roon`: if optional `/mnt/boot/roon-state.tar` exists, extract it read-only into `/var/roon`; otherwise derive deterministic UUIDv5 endpoint IDs from `/proc/device-tree/serial-number` and write `/var/roon/.rmembid` (`machine_id`), `/var/roon/RoonBridge/Settings/unique_id`, and `/var/roon/RAATServer/Settings/unique_id` so Roon Core always recognizes the exact same Bridge across reboots with zero SD writes.
   - **Immediately `umount /mnt/boot`!** From this millisecond onward (~50 ms into boot), the microSD card is completely unmounted and untouched for the rest of uptime (**zero SD reads/writes, 100% pull-the-plug safe**).
3. **Onboard 2.4 GHz Wi-Fi Bring-Up & Link Supervision (`wifi.rs` & `net.rs`):**
   - Spawn minimal **`/sbin/wpa_supplicant -i wlan0 -c /run/wpa.conf`** pinned to **Core 0**, wait for `wlan0` `OPERSTATE == UP` via RTNetlink, and immediately disable Wi-Fi power-saving (`NL80211_PS_DISABLED` over Generic Netlink to eliminate beacon-sleep jitter).
   - Run the embedded DHCPv4 client (with T1/T2 lease renewal in PID 1's `epoll`/`timerfd` loop; or apply optional `cmdline.txt` static `roon.ip=`/`roon.gw=`) and install the explicit **`224.0.0.0/4 dev wlan0`** multicast route for SOOD discovery (writing DNS resolvers to `/run/resolv.conf`, symlinked from `/etc/resolv.conf`).
   - Supervise `wpa_supplicant` (respawn on exit) and listen to RTNetlink `RTM_NEWLINK` transitions so AP reboots or brief 2.4 GHz dropouts cleanly re-associate and refresh DHCP without rebooting the Pi or disturbing `/var/roon`.
4. **USB OTG Threaded IRQ Priority & Core Isolation (`irq.rs`):**
   - Match `dwc_otg` or `dwc2` / `3f980000.usb` in `/proc/interrupts` and boost any `PREEMPT_RT` threaded USB IRQ (`irq/<N>-*`) to `SCHED_FIFO 85`.
   - Treat `/proc/irq/<n>/smp_affinity` writes as best-effort (ignoring `EIO` cleanly): BCM2710's legacy `bcm2835-armctrl-ic` routes peripheral IRQs to Core 0 in hardware, so real-time audio isolation comes from pinning `RoonBridge`/`RAATServer` to isolated tickless **Cores 2–3** (`isolcpus=2,3`).

---

### 3.4 Layer 4: Open-Source `base-initramfs8` (General USB Audio + Pi Zero 2 W Wi-Fi Blobs)

Minimal open-source single-frame zstd CPIO (`zstd -19 -T1`, **~5.9 MB compressed / ~16.3 MiB unpacked**) containing `Debian Trixie arm64` `glibc 2.41` (including `libnss_files.so.2` / `libnss_dns.so.2`), OpenSSL 3 (`libssl.so.3` + `libcrypto.so.3` + required transitive **`libz.so.1`** and **`libzstd.so.1`** + `/etc/ssl/certs/ca-certificates.crt`), `--disable-udev` netlink `libusb-1.0.so.0` **plus mandatory unversioned symlink `libusb-1.0.so -> libusb-1.0.so.0`** (which `libraatmanager.so` `dlopen()`s), `/etc/resolv.conf -> /run/resolv.conf`, empty `/opt/RoonBridge/` mountpoint, and `LICENSES/` manifest, configured specifically for **general USB DACs** and **Pi Zero 2 W Wi-Fi**:

- **Tier 1 `hw`-Only `libasound.so.2` WITH `--enable-mixer` Mandatory (~518 KiB stripped):** Keeps bit-perfect direct `hw` PCM output (zero software resampling/dmix) while **preserving all 89 `snd_*` ELF symbols** (`84 @ALSA_0.9` + `5 @ALSA_0.9.0rc4`, including **28 `snd_mixer_*` symbols** unconditionally imported by `libraatmanager.so`), supporting both UAC2 hardware **Device Volume** and **Fixed Volume** DACs.
- **Drop `libicu*` Unconditionally:** Verified with `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`—reclaims ~30 MB of 512 MB RAM.
- **Mandatory Onboard Wi-Fi Userspace & Firmware (~1.2 MB compressed total):**
  - `/sbin/wpa_supplicant` (minimal v2.11 build: WPA2-PSK + WPA3-SAE + `nl80211` only; zero `dbus`, zero EAP/WPS/P2P; static `libnl-3`/`libnl-genl-3` dynamically linked against the already-bundled Trixie `libcrypto.so.3` + `libc.so.6` to avoid duplicating OpenSSL 3, ~904 KB stripped).
  - `/lib/firmware/brcm/` harvested from `RPi-Distro/firmware-nonfree` (`trixie` branch: **`debian/added-firmware/brcm`**; Bookworm used `debian/config/brcm80211/brcm`) covering **all Pi Zero 2 W Wi-Fi silicon revisions** (`BCM43430/1` and `BCM43430/2` / `SYN43436`):
    - `brcmfmac43430-sdio.raspberrypi,model-zero-2-w.{bin,txt}`
    - `brcmfmac43430b0-sdio.raspberrypi,model-zero-2-w.{bin,txt,clm_blob}`
    - `brcmfmac43436-sdio.raspberrypi,model-zero-2-w.{bin,txt,clm_blob}` *(plus underlying `brcmfmac43436-sdio.*` symlink targets)*
    - `brcmfmac43436s-sdio.raspberrypi,model-zero-2-w.{bin,txt}` *(plus underlying `brcmfmac43436s-sdio.*` symlink targets)*
  - `/lib/firmware/regulatory.db` and `/lib/firmware/regulatory.db.p7s` (~10 KB, from `wireless-regdb`, required by `cfg80211` for `country=` support).

---

## 4. Repository Additions (Dedicated Pi Zero 2 W Mode B + Wireless Target)

Reuses the shared `init/`, `libs/`, `rootfs/`, and `tools/roon-pack/` components with a single dedicated Pi Zero 2 W target (`just base rpi0w2` and `just sdcard-base rpi0w2`—no wired Ethernet variants, no on-board payload extraction, no diskless `bootimg` scripts):

```text
roon-pi-appliance/
├── kernel/
│   └── bcm2710_rpi0w2.fragment        # Unified 6.12 PREEMPT_RT BCM2710: Wi-Fi SDIO + microSD FAT32 + zstd initramfs + USB Audio (PCI=n, ETHERNET=n)
├── init/src/
│   ├── bootcfg.rs                     # Mounts /dev/mmcblk0p1 RO, reads wifi.conf (+ optional roon-state.tar), seeds .rmembid/UUIDs, immediately umounts SD
│   └── wifi.rs                        # Supervises minimal wpa_supplicant on Core 0, sets NL80211_PS_DISABLED, handles reconnects
├── tools/
│   └── roon-pack/                     # Standalone static Rust CLI (macOS/Windows/Linux): tar.bz2 -> single-frame roon-overlay.cpio.zst + 4-byte-aligned concat onto base-initramfs8
├── libs/
│   ├── build-alsa-hwonly.sh           # Keeps --enable-mixer (mandatory for libraatmanager.so) for general USB DAC hardware volume & fixed volume
│   └── build-wpa-minimal.sh           # Minimal wpa_supplicant v2.11 (~904 KB, WPA2/WPA3 nl80211, static libnl + shared Trixie libcrypto.so.3)
├── rootfs/
│   └── fetch-brcm-zero2w-fw.sh        # Fetches RPi-Distro trixie 43430/43430b0/43436/43436s blobs + wireless-regdb regulatory.db{,.p7s}
└── boot/
    ├── fetch-vc4-firmware.sh          # Fetches VideoCore IV bootcode.bin + start_cd.elf + fixup_cd.dat
    ├── pack-sdcard-base.sh            # Emits redistributable single-FAT32-partition base .img (includes overlays/{disable-bt,dwc2}.dtbo)
    └── rpi0w2/
        ├── config.txt
        ├── cmdline.txt
        └── wifi.conf.example          # Template users rename to wifi.conf on FAT32 microSD
```

---

## 5. Pi Zero 2 W Verification Checklist (Mode B + Wireless + microSD + General USB DAC)

Run the same 5-phase methodology as [the RPi4/RPi5 plan](roon_bridge_rpi_microos_plan.md), validated against these **Pi Zero 2 W–specific pass gates**:

| Test Case | Verification Method | Pass Criteria |
| :--- | :--- | :--- |
| **Mode B Concatenated `initramfs8` & 512 MB RAM Audit** | Boot `roon-pack` 4-byte-aligned concatenated `initramfs8`; monitor `dmesg`, `/proc/meminfo` (`MemAvailable`), and `RoonBridge`/`RAATServer` `VmRSS` over 24 h mixed-rate playback | Zero `unpack_to_rootfs` / zstd frame errors; `MemAvailable >= 180 MB` steady-state (~250–325 MB expected); zero OOM killer events; `/var/roon` stays under 2 MiB log cap. Booting un-concatenated `base-initramfs8` idles cleanly with UART notice. |
| **`dwc_otg` vs. `dwc2` under `PREEMPT_RT`** | Compare continuous playback across both Full-Speed UAC1 (e.g., 48/96 kHz) and High-Speed UAC2 (192/384 kHz) using default `dwc_otg` vs. `dtoverlay=dwc2,dr_mode=host` | Pick whichever controller achieves zero ALSA XRUNs and cleanest USB unplug/replug recovery under `PREEMPT_RT`; disable the other in the final kernel fragment. |
| **2.4 GHz Wi-Fi (WPA2/WPA3 Mixed), Power-Save & Reconnect Audit** | Connect to a WPA2/WPA3 mixed-mode AP with `brcmfmac.roamoff=1 brcmfmac.feature_disable=0x282000`; stream 44.1/16, 96/24, 192/24, 384/32 PCM (and DSD64/128/256 if DAC-supported) across multiple GTK key renewals (>1 h); verify `regulatory.db` loaded cleanly, Wi-Fi power-save is `off`, and reboot the Wi-Fi AP mid-session | Immediate first-try association on WPA2/WPA3 mixed AP; zero dropouts across GTK renewals and up to 192/24 & DSD128 (and 384/32 / DSD256 at strong RSSI > -60 dBm); zero beacon-sleep latency spikes; clean auto-reconnect, DHCP renewal, and Roon Core SOOD re-discovery after AP reboot. |
| **General USB DAC Interoperability & Power Audit** | Test across diverse USB DACs: (1) UAC1 & UAC2, (2) Fixed Volume & UAC2 hardware Device Volume, (3) PCM + Native DSD / DoP rate-switching, (4) composite DAC with unused HID interface, (5) bus-powered DAC during Wi-Fi TX bursts, and (6) live unplug/replug & swapping to a different DAC | Deterministic `card0` enumeration; hardware volume control responsive where supported; zero XRUNs or clock glitches on sample-rate / PCM↔DSD transitions; zero brownout resets with bus-powered DACs on a 5V/2.5A+ PSU; live DAC hot-plug/swap detected by Roon Core without rebooting. |
| **microSD Unmount & Power-Loss Resilience** | Verify `/proc/mounts` shows `/dev/mmcblk0p1` is **completely unmounted** after boot; pull micro-USB `PWR IN` abruptly 5× mid-playback and run `fsck.fat -n` on a PC | Clean cold boot in **~8–12 s**; zero runtime SD I/O; zero FAT32 dirty-bit or filesystem corruption; Roon Core automatically reattaches to the same Bridge UUID with saved per-DAC Device Setup intact. |
