# Contributing

## Code style

Follow [`docs/style.md`](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Brain/blob/master/docs/style.md): C first, C++ where it helps; PascalCase types, camelCase functions and
variables, UPPER_SNAKE constants; booleans that read as a question
(`isSameMove`); one job per function; no bare numbers; a class that holds a task ends in `Task`; `ESP_LOG*` with a `TAG` per file; comments say *why*. Format the files you touch
with `clang-format -i <file>`.

## Commits

Straight to `master`, message style `(type:) summary`, e.g. `(feat:)`, `(fix:)`, `(refactor:)`, `(cleanup:)`.
Never commit `sdkconfig` (Wi-Fi credentials), `.claude/`, or a `DEBUG_ENABLE_*` set to `false`.

## Adding a module

1. A component in `components/<name>/` with `include/<name>/` and `src/`, created once its code exists.
2. A task: `xTaskCreatePinnedToCore` on core 0 (communication) or core 1 (computation), a priority that fits the
   table in [[Architecture]], and a blocking wait every cycle.
3. Data it produces: a new `Shared<T>` field in `Pami`, with one writer.
4. Pure code (no IDF includes) gets a host test.

## Writing a role's behaviour

Override the phase methods of `Attacker` or `Defender` (`components/logic/src/`). Each one reads the
`RobotState` and updates `goal` (a pose, servo angles). Don't call ControlLink: the logic task sends the goal, and
`Role::run` enforces the match rules. See [[Logic]].

## Changing the SPI protocol

The protocol is shared with the ControlBoard. Change `controlLink/src/protocol.cpp` together with the ControlBoard's
`src/brain_comm/protocol.rs`, update the [protocol page](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/BrainBoard-SPI-Protocol), and remember that a Brain
and a ControlBoard with different frames can't OTA each other: both get flashed over USB once.
