# Logic

`components/logic`: the only task that commands the ControlBoard. It runs every 20 ms on core 1, at the highest
priority of that core.

## One cycle

1. **Match phase** from the time since the start signal (`match.cpp`).
2. **Restarted ControlBoard**: if the flags say so, forget what was sent so it is sent again.
3. **Role**: build a `RobotState` (pose, or empty if stale; last servo angles sent) and ask the role for a `Goal`
   (a pose, servo angles).
4. **Move**: `driveTo` publishes the goal for the pathfinding and returns the next trajectory point. No trajectory
   for this goal yet: stop.
5. **Avoidance**, which overrides the role: stop if the pose is stale or if an opponent (LIDAR or mast) is closer
   than `STOP_DISTANCE_MM` and ahead of the move (`mustStop`).
6. **Send** only a move or a servo angle that changed. A command the queue dropped is not recorded, so it goes again
   next cycle.

## Match phases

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
report) and looks it up in `CONFIGS` (`identity.cpp`): id 1 to 4, role, start pose. The MACs are placeholders for
now. An unknown MAC starts no logic task, so nothing commands the ControlBoard and the PAMI stays still.

## Servos

The servos are plain RC servos: the ControlBoard has no way to know where they really are, and its replies don't
report them. A role that waits for a servo to deploy waits a fixed time after sending the angle
(`RobotState` doesn't carry the match time yet).
