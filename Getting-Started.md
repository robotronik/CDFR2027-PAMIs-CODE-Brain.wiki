# Getting started

## Toolchain

ESP-IDF v6.0, installed in `/opt/esp-idf`. Source it in every new shell:

```sh
. /opt/esp-idf/export.sh
```

## Build and flash

```sh
idf.py build
idf.py -p /dev/ttyACM0 flash monitor
```

The flash layout is `partitions.csv`: two 4 MB app slots for OTA, plus a 1 MB `control` partition that holds the
ControlBoard image before it is pushed over SPI (see [[OTA]]).

## Configuration

`idf.py menuconfig`:

- **Wi-Fi**: `WIFI_SSID` (empty = Wi-Fi off, and so no OTA), `WIFI_PASSWORD`.
- **OTA**: `OTA_SERVER_URL`, the laptop running `tools/ota-serve.sh`.

`sdkconfig` then holds the Wi-Fi credentials: **never commit it**. Shared defaults go in `sdkconfig.defaults`.

## First boot

The Brain reads its MAC address and looks it up in `PAMI_CONFIGS` (`components/logic/src/identity.cpp`). An unknown MAC
logs `unknown MAC ...: add it to PAMI_CONFIGS` and starts no logic task: the PAMI stays still. Copy the MAC from that log
line into `PAMI_CONFIGS`.

Without a ControlBoard plugged in, the log repeats `ControlBoard not ready`. That's expected on a bare board.

## Editor (clangd)

After a build: `ln -s build/compile_commands.json .`
