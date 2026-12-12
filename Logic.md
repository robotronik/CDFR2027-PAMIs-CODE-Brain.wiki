# Logic

`LogicTask` (`components/logic`): the only task that commands the ControlBoard. It runs every 20 ms on core 1, at the highest
priority of that core.

## One cycle

`LogicTask::cycle()` is a list of calls:

1. **Start** (`updateStart`, `sendStartPose`): the match starts on the start signal, once the OTA is done. The logic then
   sends `setPose(start pose)` once, and the cycle ends here until that command is queued (see
   [Table frame](#table-frame)).
2. **Match phase** (`updatePhase`) from the time since the start signal (`match.cpp`). Each change is logged.
3. **Restarted ControlBoard** (`handleRestart`): if `pami.controlRestarted` is set, clear it and forget what was sent, so
   it is sent again.
4. **Role** (`readState`, `Role::run`): build a `RobotState` (pose, or empty if stale; last servo angles sent) and ask
   the role for a `Goal` (a pose, servo angles).
5. **Move** (`driveTo`): publish the goal for the pathfinding and take the next trajectory point. No trajectory for this
   goal yet: stop.
6. **Avoidance** (`applyEmergencyStop`), which overrides the role: stop if the pose is stale or if an opponent seen by the
   LIDAR is closer than `STOP_DISTANCE_MM` and ahead of the move (`mustStop`). The mast's opponents aren't used yet.
7. **Send** (`send`, `sendServos`) only a move or a servo angle that changed. A command the queue dropped is not recorded,
   so it goes again next cycle.

## Match phases

![Match phases and what each one allows](https://raw.githubusercontent.com/wiki/robotronik/CDFR2027-PAMIs-CODE-Brain/images/match-phases.svg)

| Phase | From | What is allowed |
|-------|------|-----------------|
| `Waiting` | boot | no move (servos allowed) |
| `Stable` | start signal | everything |
| `Attack` | 85 s | everything |
| `Finished` | 99 s | nothing: stop, then no other command |

The 100 s hard stop is a hardware timer; 99 s is its software backup. The start signal isn't wired yet
(`startSignal()` returns false), and the match also waits for `otaFinished()`.

## Roles

`Role` has one method per phase (`waiting`, `stable`, `attack`, `finished`) and keeps its `Goal` across cycles.
`Role::run` applies the rules above, so a role can't move before the start or command anything once finished.
`Attacker` and `Defender` override the phases they need. Their bodies are still TODO.

## Identity

The same `brain.bin` runs on the 4 PAMIs. At boot, `app_main` reads the Wi-Fi station MAC (the `id` of the OTA
report) and looks it up in `PAMI_CONFIGS` (`identity.cpp`): id 1 to 4, role, start pose (table frame). The MACs are placeholders for
now. An unknown MAC starts no logic task, so nothing commands the ControlBoard and the PAMI stays still.

## Table frame

Before the start, the ControlBoard's pose is in the OTOS frame (origin where it powered on). At the start signal the
PAMI is at its start pose, so the logic sends it with `setPose` (opcode `0x08`, see the
[SPI protocol](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/BrainBoard-SPI-Protocol)). From then on
every pose and target is in the **table frame**, the same as the main robot and the vision mast: mm from the table
center, x across the 2000 mm width, y along the 3000 mm length, rad counter-clockwise. The mast gives angles in
degrees: convert them where they come in. Replies run one exchange behind, so `pami.pose` switches about 2 exchanges
after the start.

## Servos

The servos are plain RC servos: the ControlBoard has no way to know where they really are, and its replies don't
report them. A role that waits for a servo to deploy waits a fixed time after sending the angle
(`RobotState` doesn't carry the match time yet).
