# Status and roadmap

## Works on the host tests

- SPI frames, CRC, reply decoding; the OTA push state machine against a simulated ControlBoard.
- Match phases, avoidance check, identity lookup, role rules.

## Written, waiting for the bench

- ControlLink against a real ControlBoard: Nops, handshake, one-behind replies, flags.
- OTA of both boards over Wi-Fi, including a real SPI push.

## Skeletons

| Module | State | Open question |
|--------|-------|---------------|
| `lidar` | writes an empty opponent list | LIDAR model and bus |
| `mastLink` | writes empty lists | protocol with the vision mast |
| `pathfinding` | a straight line to the goal, obstacles ignored | which algorithm |
| `Attacker`, `Defender` | empty phase methods | the strategy (comments in the code say what each phase should do) |

## Open items

- **Start signal**: pull cord or mast? Until then `startSignal()` returns false and the match never starts.
- **`CONFIGS`**: real MACs and start poses (and which team colour a start pose is for).
- **Named servo actions** (servo id + angle) per PAMI, with the role FSMs.
- **`STOP_DISTANCE_MM`** (300 mm) is a placeholder: tune it on the table.
- **Opponents from LIDAR and mast** are simply merged; pick one or fuse them.
- **Rejected commands** are logged, not retried; add retries if commands get lost on the bench.
- **SPI clock** is 1 MHz for the first wiring tests.

`grep -rn "TODO\|shortcut:" components main` lists them in the code.
