# Project Overwatch

A portable Raspberry Pi 3B+ cyberdeck for Linux experimentation, network diagnostics, offline knowledge access, and ESP32-based hardware telemetry.

## Hardware

| Component | Specification |
|---|---|
| Main board | Raspberry Pi 3B+ |
| RAM | 1 GB |
| Storage | 64 GB microSD card |
| Main display | 5-inch display |
| Secondary displays | 2 × 0.96-inch OLED |
| Auxiliary board | ESP32-S3-WROOM-1-N16R8 |
| Power source | 10,000 mAh power bank |

## Software

- Linux with XFCE
- Python
- Scapy for network analysis
- Kiwix for offline knowledge access
- ESP32 firmware for planned telemetry functions

## What's working

- [x] Raspberry Pi base system set up
- [x] XFCE desktop running
- [x] Main display working

## What's next

- [ ] Set up Kiwix and offline knowledge resources
- [ ] Configure network diagnostic tools
- [ ] Establish USB communication between the Pi and ESP32-S3
- [ ] Send telemetry to the OLED displays
- [ ] Develop a system monitoring dashboard
- [ ] Document hardware connections and wiring
- [ ] Test and document performance under load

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

This repository contains the source code, configuration, hardware documentation, and notes developed throughout the project. Features will be marked as complete once they have been tested on the actual hardware.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
