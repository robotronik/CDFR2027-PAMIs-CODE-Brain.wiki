# Hardware

The pin map lives in [`main/board.hpp`](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/blob/master/main/board.hpp), the single source of truth for pins. Values come from
`PCB_BrainBoard.PcbDoc` in [CDFR2027-PAMIs-ELEC](https://github.com/robotronik/CDFR2027-PAMIs-ELEC/tree/master/BrainBoard) (Altium).

| Function | Signal | GPIO | Module pin |
|----------|--------|------|------------|
| ControlBoard SPI | SPI_CB_CLK | 12 | 20 |
| | SPI_CB_MOSI | 13 | 21 |
| | SPI_CB_MISO | 11 | 19 |
| | SPI_CB_CS | 10 | 18 |
| | SPI_CB_Handshake | 9 | 17 |
| LIDAR UART | TX_LIDAR | 18 | 11 |
| | RX_LIDAR | 17 | 10 |

- **ControlBoard link**: SPI2, mode 0, 1 MHz (a conservative speed for the first wiring tests). The Brain is the
  master. The handshake pin is an input with a **pull-down**, so an unplugged ControlBoard reads as "not ready".
  The full cable (both boards' GPIOs, connector pins, the battery line on pin 6) is on the ControlBoard's
  [Hardware page](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/Hardware#board-to-board-link-spi1).
- **LIDAR**: RPLIDAR C1 on UART2, 460800 baud, see [[Lidar]]. `TX_LIDAR` is taken as the ESP's TX: if the lidar
  never answers, swap the two GPIOs in `LIDAR_PINS`.
- **Start signal**: not wired yet (see [[Status and Roadmap|Status-and-Roadmap]]).
