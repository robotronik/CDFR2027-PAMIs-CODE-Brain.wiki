# Architecture

## Tasks and cores

Communication runs on **core 0**, next to the IDF Wi-Fi stack (lwIP is pinned to core 0 in `sdkconfig.defaults`).
Logic and computation run on **core 1**. Each task is created with `xTaskCreatePinnedToCore` and blocks every
cycle, so core 1's idle task can feed the watchdog.

![BrainBoard tasks per core and the data they share](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Brain/images/brain-tasks.svg)

| Core | Task | Priority | Period | Role |
|------|------|----------|--------|------|
| 0 | `controlLink` | 5 | 10 ms or sooner | SPI exchanges with the ControlBoard, see [[ControlLink]] |
| 0 | `mastLink` | 4 | 100 ms | sends the pose to the vision mast, reads what it sees (skeleton) |
| 0 | `ota` | 1 | once at boot | updates both boards, see [[OTA]] |
| 1 | `logic` | 10 | 20 ms | match phase, role, the only task that commands the ControlBoard, see [[Logic]] |
| 1 | `lidar` | 8 | blocks on each point | the RPLIDAR C1's scan in table coordinates, see [[Lidar]] |
| 1 | `pathfinding` | 2 | 100 ms | trajectory from the pose to the logic's goal (straight line for now) |

## Shared state

The tasks share one `Pami` struct (`components/pami/include/pami/Pami.hpp`). Each field but one is a `Shared<T>`: a mutex,
the latest value and the time it was written. Every field has **one writer**. Readers get a copy and pass
`MAX_AGE` (500 ms) to `get`: older data counts as absent (ControlBoard unplugged, LIDAR silent, mast Wi-Fi down).

| Field | Writer | Readers |
|-------|--------|---------|
| `pose` | controlLink, from each reply | logic, pathfinding, lidar, mastLink |
| `table.allies`, `table.gameObjects` | mastLink | (none yet) |
| `table.opponents.fromLidar` | lidar | logic |
| `table.opponents.fromMast` | mastLink | (none yet) |
| `goal` | logic | pathfinding |
| `trajectory` | pathfinding | logic |

The exception is `controlRestarted`, a `std::atomic<bool>`: controlLink sets it when the ControlBoard has rebooted, the
logic clears it. The ControlBoard's flag lasts only one reply, so without this the logic could miss it.

`Shared<T>` and `Pami` use only standard C++, so the host tests build them.

## Boot sequence (`app_main`)

1. Start the ControlLink (SPI bus, handshake interrupt, task). It sends Nops right away, so the ControlBoard never
   hits its 500 ms silence stop.
2. `nvs_flash_init` (Wi-Fi calibration, CRC of the last Control image pushed).
3. Start Wi-Fi (skipped when `WIFI_SSID` is empty). It stays on: OTA uses it at boot, the mast during the match.
4. Start the OTA, mastLink, LIDAR and pathfinding tasks. The LIDAR is checked and its scan started first; no
   answer: no LIDAR task.
5. Look up the MAC in `PAMI_CONFIGS`. Known: pick the role and start the logic task. Unknown: stop there, the PAMI stays
   still.

## Debug flags

`DEBUG_ENABLE_*` at the top of `main.cpp` turn tasks off for bench tests: control link, mast link, LIDAR, pathfinding and
logic. `app_main` logs a warning when one is `false`. **Never commit one set to `false`.**

- Without the control link, turn the logic off too.
- Without the LIDAR there is no obstacle avoidance.
- To turn off Wi-Fi and OTA, empty `WIFI_SSID` in menuconfig.

The ControlBoard has its own flags, in [`src/debug.rs`](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/Architecture).

## Source layout

```
main/                 app_main, board.hpp (pin map)
components/
├── pami/             Pami, Shared<T> (header only)
├── controlLink/      ControlLink (SPI master), protocol.cpp (frames, pure), otaPush.cpp (push state machine, pure)
├── wifi/             station, reconnects forever
├── ota/              boot-time update of both boards
├── logic/            LogicTask, match.cpp, identity.cpp, Role, Attacker, Defender
├── lidar/            RPLIDAR C1 driver (lidar.cpp), scan.cpp (pure) + task
├── pathfinding/      task + path.cpp (pure)
└── mastLink/         skeleton task
tests/                host tests (GoogleTest)
tools/ota-serve.sh    builds both firmwares and serves them
docs/style.md         code style
```

One IDF component per module, with `include/<name>/` and `src/`. A component is created only once its code exists.
