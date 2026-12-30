# Project OverWatch

**Project OverWatch** is a portable Raspberry Pi 3B+ cyberdeck focused on a lightweight Linux workstation, offline knowledge access, network diagnostics, and an ESP32-S3 edge-telemetry platform.

The build is being developed in stages: establish a reliable base system, add the offline knowledge layer, build the OverWatch interface, and then integrate the displays and external hardware.

> **Build principle:** preserve the known-good system. Avoid unnecessary changes to boot, display, storage, networking, swap, and ZRAM configuration. New components are marked complete only after they have been tested on the actual hardware.

---

## Current build status

| Area | Current state |
|---|---|
| Raspberry Pi OS | Raspberry Pi OS Trixie, 64-bit (AArch64) |
| Desktop | Wayland + labwc, with wf-panel-pi |
| Main display | 5-inch HDMI display working |
| Storage | 64 GB SanDisk High Endurance microSDXC |
| ZRAM / swap | Existing configuration active; intentionally left unchanged |
| Kiwix | Kiwix Tools 3.7.0 installed; ZIM library not yet populated |
| ESP32-S3 | Planned integration |
| Dual OLEDs | Planned integration |
| OverWatch dashboard | Planned development |
| TFT touch driver | goodtft/LCD-show repository; touchscreen confirmed working |

## Hardware

| Component | Specification | Status / notes |
|---|---|---|
| Main board | Raspberry Pi 3 Model B+ | In use |
| Memory | 1 GB RAM | Board specification |
| Primary storage | 64 GB SanDisk High Endurance microSDXC | Current system card |
| Main display | ELECROW 5-inch HDMI LCD, 800×480, XPT2046 touch controller (PCB Rev 3.3) | HDMI output and touchscreen working with installed TFT drivers |
| Secondary displays | 2 × Robocraze 0.96-inch 128×64 OLED modules (model TIFDP0001) | Two units specified by the project; exact interface/controller variant to be confirmed on arrival/inspection |
| Edge controller | ESP32-S3-N16R8 development board | In hand; planned USB-connected telemetry/sensing node |
| Power bank | Portronics POR-2814, 10,000 mAh | Identified from the device label; project power source, full-load runtime not yet measured |
| Connectivity | On-board Wi-Fi and Ethernet; USB peripherals | Used as required |

### microSD card

**Current card:** [SanDisk High Endurance microSDXC 64 GB (Amazon India listing)](https://www.amazon.in/dp/B07P3D6Y5B)

The project uses the SanDisk High Endurance range rather than a generic low-endurance card. This range is designed for sustained recording workloads and is available in 64 GB capacity. SanDisk lists up to 100 MB/s read and up to 40 MB/s write performance for this product family; actual performance depends on the host and conditions.

**Recommended replacement / spare-card criteria:**
- Prefer a genuine **High Endurance** or **Max Endurance** microSD card for a system that performs regular writes.
- Choose a reputable UHS-I card with an appropriate speed rating (at least U1/Class 10; U3/V30 is a useful higher-rated option).
- SanDisk High Endurance and Samsung PRO Endurance are suitable product families to compare.
- Buy from an authorised/reputable seller and verify the card's capacity and authenticity after purchase.
- Keep a tested full-card image backup before major OS, boot, or storage changes.

The card currently in use is the SanDisk model linked above. A Samsung card is an alternative recommendation, not the card currently installed.

### Main display: ELECROW 5-inch HDMI LCD

The rear PCB marking in the supplied photograph identifies this display as:

- Manufacturer/brand marking: **ELECROW**
- Board label: `5inch LCD Display`
- Resolution: **800 × 480 pixels**
- Touch controller marking: **XPT2046**
- PCB revision: **Rev 3.3**
- Video input: HDMI connector
- Auxiliary power: micro-USB connector
- Touch interface: XPT2046 resistive-touch controller, using the display board's GPIO/SPI touch connection when connected to a compatible Raspberry Pi header.
- Backlight switch: ON/OFF switch visible on the PCB.

| Item | Details |
|---|---|
| Display | ELECROW 5-inch LCD |
| Resolution | 800 × 480 |
| Video | HDMI |
| Touch controller | XPT2046 |
| PCB revision | Rev 3.3 |
| Power connector | micro-USB (as visible on the board) |
| GPIO connection | 40-pin Raspberry Pi header / touch interface |
| Current status | HDMI display output and touch input working on OverWatch with installed TFT drivers |

The display uses HDMI for video and the XPT2046 controller for touch input. Both display output and touchscreen input have been confirmed working on the current OverWatch installation with the installed TFT drivers.

**Driver used:** [goodtft/LCD-show](https://github.com/goodtft/LCD-show). The user confirms that the touchscreen works with this repository's TFT drivers. The display itself is identified by its PCB marking as ELECROW; this does not mean the display was manufactured or branded by GoodTFT.

**Known working installation sequence reported for OverWatch:**

```bash
sudo rm -rf LCD-show
git clone https://github.com/goodtft/LCD-show.git
chmod -R 755 LCD-show
cd LCD-show/
sudo ./LCD5-show
```

The `LCD5-show` script is the specific script the user reports running successfully for this display. The exact repository commit used during installation has not been recorded.

**Caution when reproducing:** `sudo rm -rf LCD-show` permanently removes a directory named `LCD-show` from the current working directory. Only run it when that is the intended old driver checkout. For a fresh installation, cloning into a new directory avoids deleting an existing folder. The driver script can modify display-related system configuration, so preserve a known-good backup and do not rerun it unnecessarily on the working installation.

Reference: [ELECROW 5-inch resistive touchscreen manual](https://manuals.plus/asin/B013JECYF2.pdf).

### Secondary OLED displays

**Selected module:** [Robocraze 0.96-inch OLED display, 128×64 (Amazon India, ASIN B07Q7VZ716)](https://www.amazon.in/dp/B07Q7VZ716). Two units are planned for the build.

The product listing identifies the module as a 0.96-inch, 128×64-pixel OLED display (model `TIFDP0001`) and advertises I²C/IIC and SPI compatibility. The exact controller IC, fitted interface mode, pinout and I²C address must be confirmed from the physical modules or seller documentation before wiring.

| Item | Details |
|---|---|
| Brand / listing | Robocraze |
| Model | TIFDP0001 |
| Quantity | 2 |
| Display technology | OLED |
| Diagonal size | 0.96 inch |
| Resolution | 128 × 64 pixels |
| Advertised interfaces | I²C / IIC / SPI |
| Intended host | Raspberry Pi 3B+ |
| Intended role 1 | AI companion / system status |
| Intended role 2 | Network connection and telemetry |
| Integration status | Selected; wiring and software integration pending |

**Integration note:** do not assume the modules are configured for I²C just because that is the intended Raspberry Pi connection. Check the actual module pin labels and interface-selection pads/jumpers first. If both are I²C, check whether their addresses can be configured independently; two devices with the same fixed address may require an I²C multiplexer or a different bus arrangement. Confirm the controller (for example, SSD1306 or SH1106) before selecting a software library.

### ESP32-S3 edge controller

**Board/module identification from the supplied photographs:**

- Module marking: `ESP32-S3-N16R8`.
- Module variant: ESP32-S3 with 16 MB flash and 8 MB octal PSRAM, according to the N16R8 designation.
- Development-board features visible: two USB Type-C connectors, BOOT and RST buttons, onboard RGB LED, and two rows of GPIO header pins.
- The board exposes labelled GPIO pins along both sides. Exact board manufacturer and retail model are not confirmed from the photographs.

| Item | Details |
|---|---|
| Main module | ESP32-S3-N16R8 |
| Flash | 16 MB (module designation) |
| PSRAM | 8 MB octal (module designation) |
| USB connectors | 2 × USB Type-C |
| Buttons | BOOT and RST |
| Indicator | Onboard RGB LED |
| GPIO | Dual side header rows |
| Project role | USB-connected edge sensing and telemetry node |
| Integration status | Board identified; firmware and Pi communication not yet integrated |

The two USB-C connectors appear to be separate board interfaces (commonly USB/OTG and USB-to-UART/COM on this class of development board). Confirm their exact routing from the board schematic or by checking the manufacturer's documentation before assigning programming, serial-console or power functions. Do not assume both connectors have identical capabilities.

**Planned OverWatch responsibilities:** collect/process selected wireless-environment observations at the edge and send structured telemetry to the Raspberry Pi over USB. Firmware, supported sensing features, data format and GPIO assignments remain to be designed and tested.

### Power bank

**Current unit:** Portronics POR-2814, 10,000 mAh. Model and electrical ratings transcribed from the label on the user's power bank.

| Label item | Printed specification |
|---|---|
| Brand | Portronics |
| Model | POR-2814 |
| Rated capacity | 10,000 mAh |
| USB-C input | 5 V ⎓ 3 A; 9 V ⎓ 2 A; 12 V ⎓ 1.5 A |
| USB-C output | 5 V ⎓ 3 A; 9 V ⎓ 2.22 A; 12 V ⎓ 1.67 A |
| USB-A output | 5 V ⎓ 3 A; 9 V ⎓ 2 A; 12 V ⎓ 1.5 A |
| Maximum combined USB-C + USB-A output | 5 V ⎓ 3 A |
| Marked maximum output | 22.5 W max |
| Manufacture date | 07/2025 (label: Month & Year of MFG 0725) |
| Country of manufacture | India |

The label's maximum-output figures are port capability ratings, not a guarantee that every output mode is available simultaneously. The printed combined-output limit is 5 V / 3 A when both USB-C and USB-A are used.

**OverWatch power note:** the Raspberry Pi 3B+ power input is nominally 5 V and the recommended supply capability is 2.5 A. The power bank's USB-C label includes a 5 V / 3 A mode, but actual suitability depends on the cable, negotiated output mode, voltage drop, and the combined load from the display and peripherals. The complete cyberdeck runtime and stability under load have not yet been measured, so this is documented as the current power bank rather than a fully validated power solution.

### USB boot / test drive

**Build type:** partially self-assembled USB flash drive. The user started with a populated USB flash-drive PCB and components, then performed basic soldering/assembly. This is not documented as a fully custom-designed PCB or a bare-NAND/controller design.

| Item | Details |
|---|---|
| Device | Hand-assembled USB-A flash drive |
| Assembly work | Basic soldering and physical assembly |
| Reported usable capacity | Approximately 15 GB |
| Project use | Raspberry Pi OS USB-boot and installation/testing media |
| Linux block-device model | `Flash Disk` |
| Reported block-device size | 15 GB |
| USB identification | Alcor Micro Corp. Flash Drive, USB VID:PID `058f:6387` |
| Filesystem / mount | exFAT, mounted at `/media/overwatch/320C-561A` in the captured system output |
| PCB marking | `AU069XX-550P24` |
| Retail brand | Not established by the available USB/PCB identification |

The PCB already carried its main components; the project work documented here is the user's basic soldering and assembly rather than fabrication of the controller or NAND circuitry from individual bare components. The USB identifiers describe the detected controller/device vendor, not necessarily the retail brand or the person who assembled the drive.

This USB drive is separate from the 64 GB SanDisk microSD system card. It has been used for USB-boot testing. Do not treat it as the primary system storage or as a backup target without checking its actual capacity, filesystem and contents first.

---

## Operating system and desktop

- **Distribution:** Raspberry Pi OS based on Debian GNU/Linux 13 (Trixie).
- **Architecture:** 64-bit ARM (AArch64).
- **Desktop session:** Wayland.
- **Compositor/window manager:** labwc.
- **Panel:** wf-panel-pi.
- **Design goal:** a minimal, responsive desktop suitable for the Pi 3B+'s 1 GB RAM.

The current installation has been updated and has passed repeated boot/use checks. The existing ZRAM and swap arrangement is working and is deliberately being preserved. No ZRAM redesign is planned while the system remains stable.

## Software and services

| Software / component | Purpose | Status |
|---|---|---|
| Kiwix Tools 3.7.0 | Serve offline ZIM archives locally | Installed |
| Kiwix library directory | Store offline ZIM archives | Created at `/srv/kiwix/library`; awaiting content |
| Kiwix systemd unit | Manage Kiwix service | Created; final service test pending ZIM content |
| Python | Automation and application development | Part of software foundation |
| Scapy | Packet inspection and authorised network diagnostics | Intended project tool |
| Network utilities | Network inspection and troubleshooting | Included in system/tooling plan |
| ESP32-S3 firmware | Edge sensing and telemetry | Planned |
| OverWatch dashboard | System, network and device status UI | Planned |
| Kiwix ZIM library | Offline reference material | Planned downloads |

### Kiwix offline knowledge base

Kiwix Tools 3.7.0 is installed. The library directory is:

```text
/srv/kiwix/library
```

The intended local-only address is:

```text
http://127.0.0.1:8080
```

Planned content collections:

- Wikipedia
- Wiktionary
- iFixit repair guides
- Selected Stack Exchange communities (for example, programming, Linux, electronics and system administration)
- Medical reference material

**Current limitation:** the ZIM archives have not yet been downloaded. The Kiwix server should be considered not yet operational as an offline library until valid ZIM files are present and the service has been tested with them. Archive editions will be selected according to their actual sizes and the available space on the 64 GB card.

### Kiwix configuration paths

| Item | Path |
|---|---|
| ZIM library directory | `/srv/kiwix/library` |
| Launcher | `/usr/local/bin/overwatch-kiwix-start` |
| systemd unit | `/etc/systemd/system/overwatch-kiwix.service` |
| Local endpoint | `http://127.0.0.1:8080` |

The launcher is intended to pass individual `.zim` files to `kiwix-serve`, rather than passing the library directory as if it were a ZIM file. The service configuration has been adjusted to avoid repeatedly restarting when the library is empty. Final validation remains pending.

---

## Display drivers and hardware references

### GoodTFT / LCD-show

- **Driver repository:** [goodtft/LCD-show on GitHub](https://github.com/goodtft/LCD-show)
- **Installation guide:** [LCD-show Wiki](https://github.com/goodtft/LCD-show/wiki)

The LCD-show repository contains different scripts for different display families and models, including selected 5-inch HDMI and GPIO-connected displays. The correct script depends on the exact display model, controller, interface and resolution.

**Important:** do not run a driver script just because the display is 5 inches. Some scripts alter display, boot or rotation configuration and may conflict with the current working HDMI/Wayland setup. Confirm the display model and the matching GoodTFT instructions first. Driver installation is deferred until the hardware-integration stage.

### Planned display roles

| Display | Intended role | Status |
|---|---|---|
| ELECROW 5-inch HDMI LCD, 800×480 | Main OverWatch dashboard; resistive touch via XPT2046 | Display and touch working with installed TFT drivers |
| OLED 1 (Robocraze 0.96-inch 128×64 OLED) | AI companion / system status | Planned; interface to be verified |
| OLED 2 (Robocraze 0.96-inch 128×64 OLED) | Network connection and telemetry | Planned; interface to be verified |

---

## Project milestones

### Completed foundation
- [x] Raspberry Pi OS Trixie 64-bit installed.
- [x] Lightweight Wayland + labwc desktop configured.
- [x] wf-panel-pi desktop panel configured.
- [x] 5-inch main HDMI display working.
- [x] System updated and baseline tested through repeated boots.
- [x] Existing ZRAM and swap configuration retained without changes.
- [x] Kiwix Tools 3.7.0 installed.
- [x] Kiwix library directory created.
- [x] Kiwix launcher and systemd unit created.
- [x] Launcher corrected to load individual ZIM archives rather than treating the library directory as an archive.

### In progress
- [ ] Select ZIM editions that fit the available storage.
- [ ] Download and verify the planned offline knowledge archives.
- [ ] Start and test Kiwix with real ZIM files.
- [ ] Confirm Kiwix service behaviour after reboot.

### Planned
- [ ] Build the OverWatch system-monitoring dashboard.
- [ ] Create the custom OverWatch desktop visual identity.
- [ ] Establish USB communication between the Pi and ESP32-S3.
- [ ] Develop ESP32 telemetry and sensing firmware.
- [ ] Integrate the dual I²C OLED displays.
- [x] Confirm ELECROW 5-inch display touch input; working with installed TFT drivers.
- [x] Record goodtft/LCD-show as the driver repository used for the working touchscreen.
- [x] Install the GoodTFT LCD-show driver using `LCD5-show`; confirm HDMI display and XPT2046 touch operation.
- [ ] Document wiring, pin assignments and power requirements.
- [ ] Test and document performance, thermals and power runtime.

---

## Backup and recovery

A known-good full-card image has been created on a separate computer using Win32 Disk Imager. The compressed archive passed the 7-Zip integrity test and a SHA-256 checksum was generated.

- Keep the compressed image and checksum together.
- Keep another copy on a separate physical storage device when possible.
- A successful archive test verifies the compressed archive, but a restore test on a spare microSD card is the stronger recovery check.
- Before major system or driver changes, create a fresh backup.

The exact backup filenames and backup date should be updated when a new baseline image is created.

---

## Repository structure

```text
Project-Overwatch/
├── README.md
├── docs/       # Build notes, setup guides and decisions
├── hardware/   # Bill of materials, wiring and pinouts
├── scripts/    # Installer, setup and maintenance scripts
├── src/        # OverWatch dashboard and application source
├── esp32/      # ESP32-S3 firmware and communication code
└── assets/     # Images, icons, themes and project artwork
```

Directories will be populated as the corresponding parts of the project are developed. Hardware-specific commands and configuration changes should be documented alongside the relevant guide or script.

## Project constraints and design principles

- Target hardware is a Raspberry Pi 3B+ with 1 GB RAM.
- Keep background services and the desktop lightweight.
- Preserve the stable OS and storage configuration unless a diagnosed issue requires a change.
- Keep hardware integration model-specific; verify display controllers, GPIO pinouts and power requirements before connecting or installing drivers.
- Use network diagnostic tools only on systems and networks where testing is authorised.
- Mark a feature complete only after it has been tested on the actual hardware.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
