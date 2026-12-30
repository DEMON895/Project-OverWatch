# Project OverWatch

A portable Raspberry Pi 3B+ cyberdeck for Linux experimentation, network diagnostics, offline knowledge access, and ESP32-based hardware telemetry.

Project OverWatch is being built incrementally. The priority is a lightweight, stable base system first, followed by the custom interface, offline resources, and hardware integrations.

## Hardware

| Component | Specification | Status |
|---|---|---|
| Main board | Raspberry Pi 3B+ | In use |
| RAM | 1 GB | In use |
| Storage | 64 GB microSD card | In use |
| Main display | 5-inch HDMI display | Working |
| Secondary displays | 2 × 0.96-inch I²C OLED displays | Planned |
| Auxiliary board | ESP32-S3-WROOM-1-N16R8 | Planned |
| Power source | 10,000 mAh power bank | Planned |

## Operating System and Desktop

- **Operating system:** Raspberry Pi OS (Debian 13 Trixie), 64-bit ARM.
- **Architecture:** AArch64.
- **Desktop:** Wayland with labwc and wf-panel-pi.
- The desktop is intentionally kept lightweight for the Raspberry Pi 3B+'s 1 GB of RAM.

The current installation is the stable baseline. Changes to boot, display, storage, networking, swap, and ZRAM configuration should be made only when required and tested carefully.

## Software

| Component | Purpose | Status |
|---|---|---|
| Kiwix Tools 3.7.0 | Local offline ZIM content server | Installed; library population pending |
| Python | Scripting and application development | Part of software foundation |
| Scapy | Network packet analysis and diagnostics | Planned/for project use |
| ESP32 firmware | Edge telemetry and sensing | Planned |
| OverWatch dashboard | System and network status interface | Planned |

## What's working

- [x] Raspberry Pi OS Trixie 64-bit installed.
- [x] Lightweight labwc Wayland desktop configured.
- [x] 5-inch main display working.
- [x] System updates applied and baseline tested through repeated boots.
- [x] Existing ZRAM and swap configuration retained.
- [x] Kiwix Tools 3.7.0 installed.
- [x] Kiwix library directory created at `/srv/kiwix/library`.
- [x] OverWatch Kiwix launcher created at `/usr/local/bin/overwatch-kiwix-start`.
- [x] Kiwix systemd unit created at `/etc/systemd/system/overwatch-kiwix.service`.
- [x] Launcher adjusted to load individual `.zim` files from the library directory and handle an empty library without a restart loop.

## In progress

### Offline knowledge base

Kiwix is installed and its service configuration is prepared. The library directory is currently awaiting ZIM archives.

Planned content:

- Wikipedia
- Wiktionary
- iFixit repair guides
- Selected Stack Exchange communities
- Medical reference material

Library location:

```text
/srv/kiwix/library
```

The intended local-only endpoint is:

```text
http://127.0.0.1:8080
```

The endpoint will become useful once one or more valid ZIM files have been added and the Kiwix service is running. No offline content is included yet.

## What's next

- [ ] Select ZIM editions that fit the available storage.
- [ ] Download and verify the Wikipedia, Wiktionary, iFixit, Stack Exchange, and medical archives.
- [ ] Start and test the Kiwix service with the downloaded archives.
- [ ] Build the OverWatch system-monitoring dashboard.
- [ ] Establish USB communication between the Pi and ESP32-S3.
- [ ] Develop ESP32 telemetry and connect it to the dashboard.
- [ ] Integrate the two OLED displays.
- [ ] Add GoodTFT support during the hardware integration phase.
- [ ] Document hardware connections and wiring.
- [ ] Test and document performance under load.

## Hardware and Build Notes

Photos, wiring diagrams, and component details will be added here as the build progresses.

## Repository Structure

```text
Project-Overwatch/
├── README.md
├── docs/
├── hardware/
├── scripts/
├── src/
├── esp32/
└── assets/
```

Directories will be populated as the corresponding parts of the project are developed.

## Notes

The Raspberry Pi 3B+ has limited memory and processing power, so keeping the system lightweight is an important part of this build.

Features are marked complete only after they have been tested on the actual hardware. A package being installed does not mean its content library or hardware integration is complete.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
