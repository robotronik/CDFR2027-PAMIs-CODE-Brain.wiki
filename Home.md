# PAMI brain firmware

Firmware for the BrainBoard of Robotronik's PAMI robots (Coupe de France de Robotique 2027).
The board is an ESP32-S3 running C++ on ESP-IDF v6.0.

The Brain decides what the PAMI does: it follows the match clock, runs the robot's role (attacker or defender),
plans a path and avoids opponents. It commands the **ControlBoard** over SPI (go to a pose, stop, set a servo) and
reads the robot's position back in every reply. The ControlBoard firmware and its own wiki live in
[CDFR2027-PAMIs-CODE-Control](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki).

```
 vision mast ──Wi-Fi──►  ESP32-S3 BrainBoard  ──SPI──► ControlBoard ──► motors, servos
 OTA server  ◄─Wi-Fi──►  (this firmware)      ◄──────  (pose, flags)
                               ▲
                 LIDAR ────────┘  (UART)
```

## Pages

| Page | What's in it |
|------|--------------|
| [[Getting Started\|Getting-Started]] | Toolchain, build, flash, menuconfig |
| [[Architecture]] | Cores, tasks, shared state, boot sequence, source layout |
| [[Hardware]] | Pin map |
| [[ControlLink]] | The SPI master side of the link to the ControlBoard |
| [[OTA]] | Updating both boards over Wi-Fi at boot |
| [[Logic]] | Match phases, roles, identity, avoidance, table frame |
| [[Lidar]] | The RPLIDAR C1: start sequence, reading points, what it publishes |
| [[Testing]] | Host test suites |
| [[Contributing]] | Code conventions, commits, adding a role or a module |
| [[Status and Roadmap\|Status-and-Roadmap]] | What works, what's a skeleton, open questions |

The wire format between the two boards is specified once, on the ControlBoard side:
[BrainBoard SPI Protocol](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/BrainBoard-SPI-Protocol).
