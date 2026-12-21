# ControlLink

`components/controlLink`: the SPI master side of the link to the ControlBoard. The wire format (frames, opcodes,
status codes, flags, OTA) is specified once, on the ControlBoard wiki:
**[BrainBoard SPI Protocol](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/BrainBoard-SPI-Protocol)**. This page covers how the Brain uses it.

## Files

- `protocol.cpp`: encodes commands and decodes replies. No IDF includes, so `tests/` builds it on the host. It
  mirrors the ControlBoard's `src/brain_comm/protocol.rs`: change both together.
- `otaPush.cpp`: the state machine that pushes a ControlBoard image, behind an `OtaPort` interface so the host
  tests can run it against a simulated ControlBoard.
- `ControlLink.cpp`: the SPI bus, the handshake interrupt, the task and the command queue.

## Commands

Only the logic task calls `stop()`, `setTargetPose(x, y, theta)`, `setPose(x, y, theta)` and `setServo(id, angleDeg)`. They put the command in a
queue (depth 8) and return `false` if it is full. The task sends one queued command per exchange.
`setPose` overwrites the ControlBoard's pose; the logic sends the start pose with it (see [[Logic]]).

## The exchange loop

1. Wait for a queued command, at most 10 ms (the ControlBoard's OTOS period, so the pose is at most ~20 ms old).
   Nothing came: send a `Nop`. The ControlBoard stops the motors after 500 ms without a valid frame, so the link
   never goes quiet.
2. Wait for the handshake pin (ControlBoard armed with a fresh reply). It logs `ControlBoard not ready` every 100 ms
   while the pin stays low.
3. Clock 16 bytes each way. Handshake edges seen during the transfer are dropped: they are SPI crosstalk.
4. Decode the reply, write its pose to `pami.pose` (unless `FLAG_ODOMETRY_NOT_READY` is set), and set `pami.controlRestarted` if the ControlBoard rebooted.

**Replies run one exchange behind**: a reply carries the status of the command sent the exchange before. The task
checks that the reply's seq is the previous one and logs any status other than `Ack`. A rejected command is only
logged, not retried.

![SPI exchange: the reply runs one exchange behind](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Control/images/spi-exchange.svg)

## Flags

The task logs the flags each time they change. `FLAG_RESTARTED` means the ControlBoard rebooted and lost its target and
servo angles: it sets `pami.controlRestarted`, and the logic then resends the current move and servo angles.
`FLAG_ODOMETRY_NOT_READY` means the pose is 0, 0, 0: it is not published, so after 500 ms the logic sees no pose.
`FLAG_BATTERY_LOW` is only logged.

## Bus lock and OTA push

`pushImage` holds the bus for the whole push, so queued commands and Nops wait until it ends. That's why the match
can't start before `otaFinished()` (see [[OTA]]). It gives up after 2 s if it can't get the bus, for example when
the ControlBoard is unplugged.
