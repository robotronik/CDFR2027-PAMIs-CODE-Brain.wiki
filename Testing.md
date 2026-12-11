# Testing

Code with no IDF includes is tested on the host with GoogleTest: the installed one, otherwise
`tests/cmake/dependencies.cmake` downloads it.

```sh
cmake -S tests -B tests/build && cmake --build tests/build && ctest --test-dir tests/build
./tests/build/testOtaPush    # one binary, with GoogleTest's per-suite output
```

| Binary | Covers |
|--------|--------|
| `testProtocol` | frame encoding (SetPose included) and decoding, CRC (`controlLink/src/protocol.cpp`) |
| `testOtaPush` | the push state machine against a simulated ControlBoard: lost replies, reboots, rollback, timeouts (`otaPush.cpp`) |
| `testShared` | `Shared<T>`: latest value, max age |
| `testLogic` | match phases and their names, `mustStop`, `findConfig`, `Role::run` rules (`match.cpp`, `identity.cpp`, `Role.cpp`) |
| `testLidar` | node decoding, table conversion, glob finding (`lidar/src/scan.cpp`) |

To make new code testable, keep IDF includes out of it (as in `protocol.cpp`, `match.cpp`, `scan.cpp`) and add it to
`tests/CMakeLists.txt`.

On the board, check the serial log (`idf.py monitor`). The ControlBoard's own tests, including its side of the OTA, are
on its [Testing page](https://github.com/robotronik/CDFR2027-PAMIs-CODE-Control/wiki/Testing).
