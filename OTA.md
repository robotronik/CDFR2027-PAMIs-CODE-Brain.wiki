# OTA

At every boot the Brain can update **both boards** over Wi-Fi: its own image, and the ControlBoard's, which it
pushes over SPI. The first OTA-capable images (Brain and Control) must be flashed over USB.

## Serving the images

On the laptop, from the Brain repo, with the IDF (`. /opt/esp-idf/export.sh`) and espup environments sourced:

```sh
tools/ota-serve.sh
```

It builds both firmwares (the Control repo must sit next to the Brain repo) and serves on port 8000:

| File | Content |
|------|---------|
| `brain.bin` | the Brain image |
| `control.bin` | the Control image (`espflash save-image`) |
| `control.crc` | `<crc32> <size>` of `control.bin` |

The laptop must accept incoming TCP 8000 from the robot's network (e.g. a LAN-only firewall rule), or every download
times out. Set the URL in menuconfig, `OTA` → `OTA_SERVER_URL`, and the Wi-Fi in `Wi-Fi`.

## What the boot task does

`components/ota`, a one-shot task on core 0:

1. **Validate a trial image.** If this boot runs a freshly installed Brain image, mark it valid before anything else,
   so an unreachable server never causes a rollback. A Brain image that crashes before this point is rolled back by
   the bootloader on the next boot.
2. **No SSID set**: stop here. **No server** after about 10 tries: stop here.
3. **Brain**: download `brain.bin`. Same image as running, or the one the bootloader rolled back from: skip.
   Otherwise install it and restart.
4. **Control**: read `control.crc`. Same CRC and size as the last image pushed (kept in NVS): skip. Otherwise
   download `control.bin` into the `control` partition, check its size and CRC, then push it over SPI and wait for
   the ControlBoard to boot it and confirm. The push protocol and the ControlBoard's trial boot are on the
   [SPI protocol page](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/BrainBoard-SPI-Protocol#firmware-update-ota).
5. **Report** to `<server>/report?id=<MAC>&brain=<result>&control=<result>`. The result is `same`, `updated`,
   `rolled-back` or `failed`.

`otaFinished()` turns true when the task ends, whatever the outcome. The logic doesn't start the match before that,
because a Control push holds the SPI bus.

The SPI push of step 4, as the ControlBoard sees it:

![OTA push sequence with trial boot and confirmation](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/ota-push.svg)
