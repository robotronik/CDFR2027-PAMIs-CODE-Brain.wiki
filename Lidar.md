# LIDAR

`components/lidar`: an RPLIDAR C1 on a UART. `lidar.cpp` speaks Slamtec's serial protocol, `scan.cpp` (no IDF includes, host-tested) decodes
nodes and finds objects, `lidarTask.cpp` turns the scan into table positions for `pami.table.opponents.fromLidar`.

## Link

UART2 at **460800 baud**, 8N1, no flow control (the C1 has no RTS/CTS). TX on GPIO 18, RX on GPIO 17
(see [[Hardware]]). The C1 sends about 5000 points per second (5 kHz at 10 Hz), 5 bytes each: about 25 kB/s, so the
2048-byte receive buffer holds about 80 ms.

## Start (`startLidar`, from `app_main`)

`initLidar` runs before the task is created. Any failure is logged, `startLidar` returns `false` and no task starts.

1. `STOP`, wait 10 ms, drop what came in: a scan left running by an ESP reset would bury the answers.
2. `GET_HEALTH` (`checkHealth`): status error (2) → no lidar. A warning (1) is only logged.
3. `GET_INFO` (`checkModel`): logs model, firmware and hardware. Model major id other than 4 (C1) → no lidar.
4. `SCAN`: the lidar starts its motor and streams 5-byte measurement nodes.

Each answer starts with a 7-byte descriptor (`A5 5A`, 30-bit size + 2-bit mode, type). `sendCommand()` checks the
start bytes, the type and that the size matches the struct it reads. Each read gives up after 2 s (the Slamtec
SDK's default), so a missing lidar delays `app_main` by about 2 s.

## Reading points (`readPoint`)

The task blocks on `readPoint`, so it wakes as soon as data arrives (the IDF UART driver already buffers it from its
interrupt). A node is valid when S ≠ !S and the check bit C is 1. A lost byte would shift every following node, so on
an invalid node `readPoint` drops one byte and reads one more until the nodes line up again.

`LidarPoint`: `angle` in degrees, clockwise seen from above; `distance` in mm, 0 = no measurement; `newScan` on the
first point of a rotation.

## What the task publishes

Each point is converted to table x/y as it arrives, with the newest pose (`toTable`). Points with no distance are
dropped. At each `newScan`, `findObjects` groups the previous rotation (about 500 points) into globs: consecutive
points on the table (150 mm margin from the borders), split on a range jump over 50 mm, at least 3 points. Each
glob's mean point is published, and logged at debug level.

A point read with a stale pose (older than `MAX_AGE`) drops its whole rotation: publishing the rest would claim
fresh empty space where that point was. The first, partial rotation is never published.

A glob can be a robot or a game object: the logic's `mustStop` treats every close one ahead as an obstacle.

## Open items

- `MOUNT_ANGLE`, `MOUNT_X`, `MOUNT_Y` (lidar 0° direction and position on the robot) and `MIN_DISTANCE_MM` (points
  closer are the PAMI itself) are 0: measure them on the robot. Until `MIN_DISTANCE_MM` is set, the PAMI's own body
  can make `mustStop` block every move.
- The pose is up to ~20 ms old (one 10 ms exchange, plus the ControlBoard's 10 ms OTOS period).
- Telling game objects from opponents, and tracking them between rotations, is not done.
