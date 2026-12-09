# TRT-CLI Test Plan

Document ID: TRT-CLI-TPL-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone)
Owner: TBD

> Classification: ACTIVE (baseline CLI test plan). Cases for `trt --dev` commands, `--board nucleo-l476rg` and chained boards (`trt boards` with `I2C` transport, `trt listen-verbose`) are not covered by case IDs here yet (PLANNED); the features themselves exist in TRT-CLI, and some automated tests exist (tests/test_node_model.py, tests/test_listen_service.py, tests/test_stm32_cli.py), mapping to case IDs TBD.

## Purpose

This document defines how the TRT-CLI host tool (the `trt` command, Python, Typer and pyserial) is tested: what is tested, at which level, with which tools, and which test cases apply. It refines the host section of TEST_PLAN.md (TC-CLI-001 to TC-CLI-005) into a complete set of cases. Results are recorded in TEST_RESULTS.md and summarised in TEST_REPORT.md.

## Scope

In scope:
- Command parsing, help text, argument and option validation, exit codes and output of every `trt` command group.
- Board discovery, the board cache, the board query commands, listen and heartbeat handling.
- The transport layer (mock transport and serial transport), the frame reader and the protocol encoder and decoder as used by the CLI.
- The STM32 build, flash, list-modes and handshake-test commands, and the board update workflow (`trt board update`, `--check`).
- The HWID and Mode queries and the MATCH, MISMATCH, NO HWID and NO MODE status display.
- The simulated (mock) command groups (GPIO, PWM, ADC, DAC, I2C, SPI, LCD, LED, debug), which are hidden from help but still callable, as far as they are implemented.
- Packaging, installation and the update check.

Out of scope:
- Firmware behaviour on the board (see TEST_PLAN.md, TC-PRO and TC-FW cases). The CLI is only tested against a firmware through its observable replies.
- Hardware tests of the carrier and daughter boards.
- Chaining (CLI cases for it are listed as placeholders; updated 2026-12: chained-board discovery and `trt listen-verbose` are implemented in TRT-CLI, multi-hop is not).

## Definitions

Level A: unit tests of one function or class, with no I/O. Level B: command tests that run the CLI in-process with the Typer test runner and the mock transport. Level C: tests with a fake serial device or a protocol simulator. Level D: tests with a real board on a serial port. Level E: tests of build and flash with the real toolchain.
Exit code convention: 0 success, 1 failure (transaction, transport or tool error), 2 the board reported the query as unsupported, and the usual Typer code 2 for usage errors. The two meanings of 2 are a known ambiguity, see TC-CLI-WRN-001.
Board address, Board ID, HWID, Mode, MATCH and MISMATCH: as in REQUIREMENTS.md (frozen terminology). The CLI argument <address> or <id> of the board commands is the board address carried in the protocol field BOARD_ID.
Status markings: Implemented, Validated, Not Validated, Planned, TBD. For a case, Implemented means an automated test exists, Validated means it ran and passed with a recorded result, Not Validated means it has not run or has failed, Planned means no test exists yet.

## References

TEST_PLAN.md, TEST_RESULTS.md, TEST_REPORT.md, REQUIREMENTS.md (REQ-CLI-001 to REQ-CLI-011), SWDD.md, ARCHITECTURE.md, TRT-core docs/protocol-v0.1-wire-format.md and docs/error-model.md, TRT-cli README.md, QUICKSTART.md and docs/.

## Revision History

Revision 0.1, 2026-10-30, TRT project: first TRT-CLI test plan.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone (TRT-CLI 1.0.0). Baseline updated to 135 tests; programs renamed to Modes; cases added for HWID, board update, MATCH and MISMATCH display, help layout and overrun recovery; hardware results of 2026-11-26 recorded.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### Current baseline

History (2026-10-30): TRT-CLI was at commit f7182f7 with 110 tests; a run gave 105 passed and 5 failed in tests/test_cli.py (DEF-001).

Current baseline (2026-11-26, Version 1.0.0 milestone): TRT-CLI version string 1.0.0. The pytest suite has 135 tests; 130 pass and 5 in tests/test_cli.py fail because they need a real Arduino at address 101 (known limitation; DEF-001 investigated and accepted). The CLI was validated against the NUCLEO-L073RZ on COM9 running the STM32 CubeIDE firmware at board address 201 with HWID 0010 wired.

The commands in the current command tree:
- Top level: discover, boards, listen, list-modes stm32, build stm32 <mode>, flash stm32 [mode], stm32 test, help, version, update (updates the CLI itself).
- `trt board`: info, hwid, mode, update [--check], listen, and the query commands id, name, type, revision, version, build-id, runtime, uptime, transport, capabilities.
- Help: `trt` shows a Quick Start, `trt --help` the grouped commands and `trt help` the full reference.
- Hidden aliases: `trt list-programs` (for list-modes) and `trt board active-program` (for board mode).
- Hidden simulated (mock) commands, still callable: `trt lcd`, `trt led`, `trt protocol`, and `trt board` gpio, pwm, adc, dac, i2c, spi, debug, modules, reset, reboot and status.
- Build and flash find cmake, ninja, arm-none-eabi-gcc and STM32_Programmer_CLI inside an STM32CubeIDE install under C:\ST when not on PATH.

The simulated groups are confirmed as mock only; the GRP cases test them as such.

### Test strategy

Principle 1: most CLI behaviour is tested without hardware. The mock transport and a fake serial port make levels A to C fast and repeatable, and they run on every change.
Principle 2: the real board is used to confirm what the mocks assume. Level D results decide whether the mocks are still correct.
Principle 3: every command has at least one success case, one failure case and one help case.
Principle 4: output is checked on its content (values, units, exit code) and on machine-readable fields, not on exact formatting or colour.
Principle 5: the CLI must never hang. Every transaction has a timeout, and each timeout case is tested.
Principle 6: a defect found on hardware gets a level A to C regression test before it is closed.

### Test tools

pytest, with the Typer CliRunner for in-process command tests.
The mock transport in src/trt/transport/mock_transport.py for scripted replies.
A frame-level fake for the serial transport: a loopback or a virtual serial pair (TBD: com0com on Windows, pty on Linux and macOS).
unittest.mock or monkeypatch for subprocess calls (cmake, ninja, STM32_Programmer_CLI, PlatformIO) in build and flash tests.
Temporary directories for cache and project fixtures.
Coverage measurement with pytest-cov: planned.
Real board: NUCLEO-L073RZ on COM9 (address 201, development carrier, HWID 0010 wired; on COM20 with the legacy image in October 2026); Arduino Uno (address 101) and ESP32 (address 301) TBD.
Toolchain for level E: STM32CubeIDE 2.2.0 (GCC 14.3.1) with its bundled tools under C:\ST.

### Environments

Operating systems: Windows 11 (available). Linux and macOS: TBD, needed because the CLI claims cross-platform support and serial port naming differs.
Python: 3.13 on the development machine. The supported range is whatever pyproject.toml declares; the lowest and highest supported versions must each be tested (TBD).
Installation modes: editable install, wheel install and `python -m trt`.
Network: corporate network that blocks PlatformIO downloads; the update check must be tested both online and offline.

### Entry and exit criteria

Entry: the package installs, the pytest suite collects without errors, and the test plan is approved.
Exit for a release: all Must-priority cases pass, no open defect of high severity (the severity scale is TBD), the five known failures are resolved or have a recorded decision, and results are filed in TEST_RESULTS.md.

### Priorities

Must: protocol framing, discovery, query commands, HWID and MATCH or MISMATCH status, board update, exit codes, timeouts, build and flash safety.
Should: help text, output formats, the cache, listen.
Could: cosmetic output, shell completion, simulated command groups.

### Test cases: installation and basics

TC-CLI-INS-001 (Must, level B, Implemented): `trt --help` lists the grouped commands and exits with 0. Hidden simulated commands and hidden aliases are not listed.
TC-CLI-INS-008 (Should, level B): `trt` with no arguments shows the Quick Start and exits with 0; `trt help` shows the full reference.
TC-CLI-INS-009 (Should, level B): the hidden aliases `trt list-programs stm32` and `trt board active-program <address>` still work and give the same result as `trt list-modes stm32` and `trt board mode <address>`.
TC-CLI-INS-010 (Should, level B): `trt version` prints 1.0.0.
TC-CLI-INS-002 (Must, level B): every command and sub-command answers `--help` with usage text and exit code 0. Implement as a loop over the Typer command tree, so a new command without help text fails the test.
TC-CLI-INS-003 (Must, level B): `trt version` prints the version from src/trt/version.py and it agrees with pyproject.toml.
TC-CLI-INS-004 (Should, level E): a clean wheel install in a fresh virtual environment provides the `trt` entry point and `python -m trt` works.
TC-CLI-INS-005 (Should, level B): an unknown command gives a usage error, a non-zero exit code and no traceback.
TC-CLI-INS-006 (Should, level B): `trt update` (CLI self-update check) works offline: it reports that the check failed, does not crash and exits cleanly. Online behaviour is TBD.
TC-CLI-INS-007 (Could, level B): the full command reference (`trt help`) lists every registered command, so documentation cannot drift from the command tree.

### Test cases: protocol, encoder, decoder and frame reader

TC-CLI-PRO-001 (Must, level A): the encoder produces the exact bytes for a PING frame: SYNC 0xAA55, VERSION 0x01, FLAGS, BOARD_ID, SEQ_ID, COMMAND 0x0001, LENGTH 0, CRC 0x0000, big-endian, 14 bytes of overhead. Use fixed vectors.
TC-CLI-PRO-002 (Must, level A): the decoder round-trips every command and response ID: commands 0x0001 to 0x000B (0x000A ACTIVE_MODE, formerly ACTIVE_PROGRAM; 0x000B HWID), responses 0x8001 to 0x8003 and HEARTBEAT 0x9001 with FLAGS 0x02.
TC-CLI-PRO-003 (Must, level A): the decoder rejects a bad SYNC, a bad VERSION and a LENGTH larger than the maximum, each with a distinct error.
TC-CLI-PRO-004 (Must, level A): the frame reader reassembles a frame delivered one byte at a time, in two halves, and in a burst of several frames.
TC-CLI-PRO-005 (Must, level A): the frame reader resynchronises after garbage bytes before SYNC and after a truncated frame.
TC-CLI-PRO-006 (Should, level A): a payload of the maximum length and a payload of zero length both work.
TC-CLI-PRO-007 (Should, level A): sequence IDs increment and wrap at their maximum, and a response with a wrong SEQ_ID is ignored or reported.
TC-CLI-PRO-008 (Should, level A): a response whose BOARD_ID differs from the request is rejected.
TC-CLI-PRO-009 (Planned, level A): CRC16 CCITT-FALSE. The ASCII text 123456789 gives 0x29B1 and the PING frame for board 0x00C9 and sequence 1 is AA55010000C90001000100004EC4. Blocked on the CRC protocol patch (open decision O-10).
TC-CLI-PRO-010 (Planned, level A): a frame with a wrong CRC is rejected once CRC_VALID is defined.
TC-CLI-PRO-011 (Should, level A): an unknown error ID in a NACK is shown as a number, not as a crash. The known error IDs 0x0001 to 0x0006 each map to a readable message.
TC-CLI-PRO-012 (Must, level A): the HWID DATA payload (2 bytes, big-endian) decodes to the code and is shown as the pin pattern bit3..bit0, for example 0x0002 as 0010.

### Test cases: transport

TC-CLI-TRN-001 (Must, level B): with the mock transport, a request gets its scripted response.
TC-CLI-TRN-002 (Must, level C): the serial transport opens the configured port, sends the encoded bytes and closes the port, including after an error. The port is not left open.
TC-CLI-TRN-003 (Must, level C): a read timeout raises a clear timeout error within the configured time and the CLI exits with code 1.
TC-CLI-TRN-004 (Must, level C): opening a port that does not exist gives a clear error with the port name, not a traceback.
TC-CLI-TRN-005 (Should, level C): opening a port held by another program gives a clear "busy" error.
TC-CLI-TRN-006 (Should, level C): the port is closed and the CLI exits cleanly when the device is unplugged during a transaction.
TC-CLI-TRN-007 (Should, level C): the baud rate and other serial settings match the firmware defaults (value TBD, to be copied from the TRT-core transport configuration).
TC-CLI-TRN-008 (Could, level C): an explicit `--port` overrides auto-detection and the port name is accepted in the forms COM5, /dev/ttyACM0 and /dev/cu.usbmodem1.

### Test cases: discovery and the board cache

TC-CLI-DSC-001 (Must, level B): `trt discover` with one mock board lists it with the board address, name, port, firmware build, Mode, HWID read / expected and status.
TC-CLI-DSC-002 (Must, level B): with no serial ports, discover reports that nothing was found and exits cleanly.
TC-CLI-DSC-003 (Must, level B): with two boards on two ports, both are listed and neither hides the other.
TC-CLI-DSC-004 (Must, level B): a port that does not answer within the timeout is skipped without blocking the others, and the total scan time stays within a stated limit (limit TBD).
TC-CLI-DSC-005 (Should, level B): a port that answers with a non-TRT protocol is ignored and reported, not treated as a board.
TC-CLI-DSC-006 (Should, level B): two boards with the same BOARD_ID are reported as a conflict.
TC-CLI-DSC-007 (Should, level B): `trt boards` shows the cached boards and marks an entry as not seen if its port is gone.
TC-CLI-DSC-008 (Should, level B): the cache file is created on first use, and a corrupt or empty cache file is handled without a crash. The cache location on Windows, Linux and macOS is TBD in this plan.
TC-CLI-DSC-009 (Should, level B): the cache is updated when a board changes its port.
TC-CLI-DSC-010 (Could, level D): discovery finds the NUCLEO-L073RZ on COM20 with board address 2. This is the existing TC-CLI-002, which passed with an older image (history; the legacy image was replaced on 2026-11-26).
TC-CLI-DSC-011 (Must, level D): discovery finds the NUCLEO-L073RZ on COM9 at board address 201 with name am-modulation and shows "HWID 0010 / 0010 MATCH" after update. Validated on 2026-11-26.

### Test cases: board commands and queries

TC-CLI-BRD-001 (Must, level B): `trt board info <address>` shows identity and firmware information from a mocked INFO reply, including the family field 0x06, the Mode, HWID read / expected and the status.
TC-CLI-BRD-002 (Must, level B): each query command id, name, type, revision, version, build-id, runtime, mode, hwid, uptime, capabilities and transport returns the right field from the mocked reply and exits with 0.
TC-CLI-BRD-003 (Must, level B): when the board replies NACK with "unsupported" for a query, the command prints "unsupported" and exits with code 2. This is a tested behaviour for type, runtime, uptime and mode on older firmware, and for hwid on firmware without HWID (Arduino, ESP32) (updated 2026-12: Arduino now answers HWID in source when its pin sample is stable; ESP32 still does not).
TC-CLI-BRD-004 (Must, level B): a transport failure during a query exits with code 1 and prints the cause.
TC-CLI-BRD-005 (Must, level B): a board address in decimal (101) and in hexadecimal (0x65) are both accepted and mean the same board; a non-numeric ID gives a usage error. Note that the help text of the gpio, pwm and adc examples shows `board0`, which is not numeric and is a documentation defect to confirm (DEF-004 proposed).
TC-CLI-BRD-006 (Should, level B): `--port` is honoured, and without it the port is found through the cache or discovery. If neither works, the error says what to do.
TC-CLI-BRD-007 (Should, level B): the uptime value is shown in a readable unit and a value at the 32-bit boundary is handled.
TC-CLI-BRD-008 (Should, level B): `board capabilities` shows the data from the mocked reply, and an empty capability list is shown as empty, not as an error. `board status` is a hidden simulated command since TRT-CLI 1.0.0.
TC-CLI-BRD-009 (Should, level B): `board reset` and `board reboot` (hidden simulated commands) ask for no confirmation or ask for one (the intended behaviour is TBD); they never reset without a reply from a real board.
TC-CLI-BRD-010 (Should, level B): the "which command to use" table in the CLI reference (added in commit f7182f7) is consistent with the commands that exist.
TC-CLI-BRD-011 (Must, level D): the queries id, name, revision, version, build-id and transport on COM20 (existing TC-CLI-003, partial pass with the legacy image). Repeated on COM9 with the CubeIDE firmware on 2026-11-26: uptime, runtime, mode and hwid answer. Validated.
TC-CLI-BRD-012 (Could, level B): query output with `--json` or a similar machine-readable switch, if it exists (TBD whether the option exists).

### Test cases: HWID, MATCH and MISMATCH, board update

TC-CLI-HW-001 (Must, level B): status computation. HWID 0010 with ACTIVE_MODE mode_0002_analog gives "0010 / 0010 MATCH"; HWID 0010 with mode_0000_base gives "0010 / 0000 MISMATCH"; a NACK unsupported for HWID gives NO HWID; an ACTIVE_MODE value that is not a mode_<ID>_* name (for example a sketch name or app_0002_analog_family) gives NO MODE.
TC-CLI-HW-002 (Must, level B): `trt boards`, `trt discover` and `trt board info <address>` show the same address, name, firmware build, Mode, HWID read / expected and status for the same mocked board.
TC-CLI-HW-003 (Must, level B): `trt board update <address> --check` exits with 0 on MATCH, 1 on MISMATCH or NO MODE, and 2 when the firmware has no HWID; nothing is built or flashed.
TC-CLI-HW-004 (Must, level B): `trt board update <address>` with mocked tools selects mode_<HWID>_* from the STM32 project, builds, flashes with verify and reset, waits for the reboot and re-reads the status; it exits with 0 only when the final status is MATCH.
TC-CLI-HW-005 (Must, level B, Implemented): `trt board update` with an HWID that has no Mode in the project (for example 0001, the reserved codes 0008 to 0011, or 0015) prints `No mode for HWID <n>.` with the available modes, flashes nothing and exits with code 1. Covered by tests/test_board_update.py::test_update_rejects_hwid_without_application.
TC-CLI-HW-006 (Should, level B and D, Validated): `trt board update` on a board that already shows MATCH prints `MATCH - the installed mode matches the hardware. No update required.`, does not build or flash and exits with 0. Covered by tests/test_board_update.py::test_update_does_nothing_when_application_matches; observed on the NUCLEO-L073RZ on 2026-11-26.
TC-CLI-HW-007 (Must, level D): on the NUCLEO-L073RZ on COM9 with HWID 0010 wired and mode_0000_base installed, `trt board update 201 --check` reports MISMATCH with exit 1. Validated on 2026-11-26.
TC-CLI-HW-008 (Must, level D/E): `trt board update 201` installs mode_0002_analog and verifies MATCH, exit 0. Validated on 2026-11-26 (about 16 s). Variant: a pre-rename image (app_0002_analog_family) shows NO MODE and update replaces it. Validated on 2026-11-26.
TC-CLI-HW-009 (Must, level D): `trt board hwid 201` returns 0010, matching the raw GPIOB register read over SWD. Validated on 2026-11-26.
TC-CLI-HW-010 (Must, level D): overrun recovery. After a 2000-byte junk burst on the port, `trt board info 201` and the queries still answer. Validated on 2026-11-26 after the firmware fix that clears ORE, NE, FE and PE (before the fix only heartbeats arrived).

### Test cases: listen and heartbeat

TC-CLI-LST-001 (Must, level B): `trt listen` prints a heartbeat frame (command 0x9001, FLAGS 0x02) delivered by the mock.
TC-CLI-LST-002 (Must, level B): listen stops cleanly on Ctrl+C with exit code 0 and closes the port.
TC-CLI-LST-003 (Should, level B): heartbeat frames and event frames are shown differently, and an unknown asynchronous command ID is shown, not discarded.
TC-CLI-LST-004 (Should, level B): a heartbeat from a board other than the selected one is filtered out for `trt board listen <id>`.
TC-CLI-LST-005 (Should, level B): a missed heartbeat is reported after a timeout (limit TBD, expected around three missed intervals of one second).
TC-CLI-LST-006 (Should, level C): a request and a heartbeat arriving together do not corrupt each other; the request still gets its reply.
TC-CLI-LST-007 (Must, level D): on a rebuilt firmware, about 10 heartbeats arrive in 10 seconds. This is TC-CLI-004 and TC-PRO-005. Validated on STM32 on 2026-11-26. Note: heartbeat proves only the board-to-PC direction; command reception is checked by the query cases.

### Test cases: STM32 build, flash and Mode listing

TC-CLI-STM-001 (Must, level B, Implemented): `trt list-modes stm32` lists the files Sources/modes/mode_*.c of a fixture workspace, sorted, and says so if there are none.
TC-CLI-STM-002 (Must, level B, Implemented): `trt build stm32 <mode>` with an unknown Mode name gives a usage error that lists the available Modes.
TC-CLI-STM-003 (Must, level B): `trt build stm32 <mode>` with a mocked toolchain calls cmake and ninja with the expected arguments and the selected ACTIVE_MODE, and exits with 0.
TC-CLI-STM-004 (Must, level B): a failing cmake or ninja exit code is passed on as the exit code of the CLI, and the output of the tool is shown.
TC-CLI-STM-005 (Must, level B): a missing toolchain (cmake, ninja, arm-none-eabi-gcc) gives an error naming the missing tool and how to install it, not a traceback. When the tools are not on PATH but an STM32CubeIDE install exists under C:\ST, the tools are found there.
TC-CLI-STM-006 (Must, level B): `trt flash stm32` without a previous build stops with a message that says to build first.
TC-CLI-STM-007 (Must, level B): `trt flash stm32` calls STM32_Programmer_CLI with the artifact of the last build, and a failing programmer exit code is passed on.
TC-CLI-STM-008 (Should, level B): the `--platformio` flash mode uses `--port` and the PlatformIO environment, and refuses to run without the port.
TC-CLI-STM-009 (Should, level B): `--project-dir` selects the workspace; a directory that is not a TRT STM32 workspace gives a clear error.
TC-CLI-STM-010 (Should, level B): the Mode name is validated against path traversal and shell metacharacters; a name such as `../x` or `a;b` is rejected and nothing is executed. Commands are run without a shell.
TC-CLI-STM-011 (Should, level B): the build and flash steps never write outside the project directory and the build directory.
TC-CLI-STM-012 (Should, level E): the real build of every Mode in the workspace succeeds. Validated on 2026-11-26 (all eight Modes, no warnings, about 62.7 KB of 192 KB flash; TC-FW-001 and TC-CLI-005).
TC-CLI-STM-013 (Should, level E): the full sequence from TEST_PLAN.md: bootstrap if needed (build mode_0000_base, flash, discover), `trt board update 201 --check`, `trt board update 201`, discover, query mode (expect mode_0002_analog) and hwid (expect 0010), and run `trt stm32 test`. Update sequence Validated on 2026-11-26. Optional variant: build and flash mode_0012_blink and confirm LD2 toggles (Validated on 2026-11-26).
TC-CLI-STM-014 (Should, level B): `trt stm32 test` runs the six version 0.1 commands against a mocked board and reports a pass or a failure for each; one failing step gives exit code 1.
TC-CLI-STM-015 (Should, level B): `trt stm32 test` defaults to board address 0x0002 (the legacy image), and `--board-id` and `--port` override it. TBD: whether the default should become 201.

### Test cases: simulated and other command groups

These groups (gpio, pwm, adc, dac, i2c, spi, lcd, led, debug, modules, and board reset, reboot and status) are simulated (mock) and hidden from help since TRT-CLI 1.0.0, but still callable. They are only tested as far as they are implemented, and the tests record that they are simulated.

TC-CLI-GRP-001 (Should, level B): each command in these groups accepts valid arguments and exits with 0 with the mock transport.
TC-CLI-GRP-002 (Should, level B): out-of-range values are rejected before any frame is sent: led brightness outside 0 to 100, led colour channels outside 0 to 255, PWM duty outside 0 to 100, GPIO value other than 0 or 1, and DAC values beyond the resolution (limit TBD).
TC-CLI-GRP-003 (Should, level B): missing arguments give a usage error with the example text.
TC-CLI-GRP-004 (Should, level B): the I2C commands accept addresses in decimal and hexadecimal, reject addresses above 0x7F, and the scan result lists addresses in a stable format.
TC-CLI-GRP-005 (Could, level B): debug shell and monitor start and stop cleanly with the mock transport.
TC-CLI-GRP-006 (Could, level D): the same groups against a real board, once the firmware supports them (TBD).

### Test cases: robustness and non-functional

TC-CLI-NFR-001 (Must, level B): no command can hang: every command is run with a transport that never replies, and returns within a time limit with exit code 1.
TC-CLI-NFR-002 (Should, level B): no command prints a Python traceback for an expected error (bad input, missing port, timeout, unsupported). A traceback is a defect.
TC-CLI-NFR-003 (Should, level B): output remains readable when colour is disabled, when output is redirected to a file, and on a narrow terminal. The `NO_COLOR` convention is honoured (TBD whether supported).
TC-CLI-NFR-004 (Should, level B): non-ASCII characters in output do not crash on a Windows console with a legacy code page.
TC-CLI-NFR-005 (Should, level B): startup time of `trt --help` stays under a limit (limit TBD, for example one second) so that lazy imports are not accidentally lost.
TC-CLI-NFR-006 (Should, level A): static checks pass: type checks and lint (tool selection TBD).
TC-CLI-NFR-007 (Could, level B): concurrent use of two `trt` processes against one cache file does not corrupt the cache.
TC-CLI-NFR-008 (Could, level B): exit codes are documented and tested for each command class, which also resolves the ambiguity of code 2 (see TC-CLI-WRN-001).
TC-CLI-NFR-009 (Should, level B): the CLI does not write or send anything to the network except in the update check, which is tested with a mocked network.

### Test cases: portability

TC-CLI-POR-001 (Should, level B): path handling for the project directory and the cache works with spaces and non-ASCII characters on Windows.
TC-CLI-POR-002 (Should, level B): serial port names are validated per platform (COMn, /dev/ttyACM*, /dev/ttyUSB*, /dev/cu.*).
TC-CLI-POR-003 (Should): the entire automated suite is run on Windows, Linux and macOS. Linux and macOS: TBD.
TC-CLI-POR-004 (Could): the suite runs on the lowest and the highest supported Python versions.

### Test cases: chaining placeholders

These cases wait for the chaining implementation.

TC-CLI-CHN-001 (Planned): a topology view shows the master carrier, its slaves and their modules with path IDs (updated 2026-12: chained boards are listed with addresses x02-x09, transport I2C and parent instead of path IDs; the view with modules remains Planned).
TC-CLI-CHN-002 (Planned): a command to a board at path depth 1, 2 and 3 is routed and the reply returns (updated 2026-12: one hop through the master is implemented; multi-hop and path depth are not).
TC-CLI-CHN-003 (Planned): a hot-plugged slave appears and disappears in the topology view without a restart.
TC-CLI-CHN-004 (Planned): the new error IDs 0x0010 to 0x0016 are shown as readable messages.
TC-CLI-CHN-005 (Planned): the module descriptor (32 bytes) is read and shown, including the HWID and family.

### Known issues to test around

TC-CLI-WRN-001: exit code 2 means "unsupported" in the board query commands and "usage error" in Typer. A script cannot tell them apart. Decide on a distinct code, then test it. Proposed defect DEF-004.
TC-CLI-WRN-002: the five failing tests in tests/test_cli.py (DEF-001). First step: run them one by one, decide whether the test or the code is wrong, then fix and record the change in CHANGE_DESIGN_REVISION.md. Update 2026-11-26: investigated; they need a real Arduino at address 101 (known limitation). Proposed: mark them as hardware tests so they are skipped without a board.
TC-CLI-WRN-004: exit code 2 of `trt board update --check` means "the firmware has no HWID", which adds a third meaning of code 2 (see TC-CLI-WRN-001).
TC-CLI-WRN-003: help examples use `board0` where the argument is numeric (see TC-CLI-BRD-005).

### Procedure: running the automated suite

Step 1: create a clean virtual environment and install TRT-cli with its test dependencies (for example `pip install -e .` plus pytest).
Step 2: run `pytest -q` in the TRT-cli directory.
Step 3: record the number of tests passed, failed and skipped, the commit hash and the Python version in TEST_RESULTS.md.
Step 4: for each failure, open a defect with the test name and the first lines of the traceback.
Step 5: run the suite again after each fix; the pass count must not decrease.

### Procedure: running the level D checks on a real board

Step 1: connect the board and note the port (COM9 for the NUCLEO-L073RZ on the test PC; it was COM20 in October 2026).
Step 2: run `trt discover` and `trt boards`; expect the board with its address, Mode and HWID status.
Step 3: run `trt board update <address> --check`; expect MATCH (exit 0) or MISMATCH (exit 1). On MISMATCH run `trt board update <address>` and expect MATCH.
Step 4: run every query command of `trt board`, including mode and hwid; expect values and exit code 0, or "unsupported" and exit code 2 for old firmware.
Step 5: run `trt stm32 test`.
Step 6: run `trt listen` for 10 seconds.
Step 7: send a 2000-byte junk burst and repeat step 4 (TC-CLI-HW-010).
Step 8: unplug the board during `trt listen` and confirm the CLI exits cleanly.
Step 9: record every output in TEST_RESULTS.md.

### Coverage targets

Command coverage: every command is exercised by at least one test (target 100 percent, measured by walking the command tree).
Line coverage of src/trt: target TBD; suggested starting target 80 percent for protocol, transport, services and commands, measured with pytest-cov.
Requirement coverage: REQ-CLI-001 to REQ-CLI-004 and REQ-CLI-008 to REQ-CLI-010 each map to at least one case; the mapping is: REQ-CLI-001 to the DSC cases, REQ-CLI-002 to the BRD cases, REQ-CLI-003 to the LST cases, REQ-CLI-004 to the STM cases, REQ-CLI-008 and REQ-CLI-009 to the HW cases, REQ-CLI-010 to INS-001 and INS-008 to INS-009.

### Order of implementation

Priority 1: mark the five Arduino-dependent tests as hardware tests, then add INS-002, NFR-001, NFR-002 and the HW level B cases, which find the most defects for the least effort.
Priority 2: the PRO and TRN cases, which protect every other command.
Priority 3: the STM cases with mocked tools, to cover the build and flash safety.
Priority 4: the level D checks. Done for STM32 on 2026-11-26; Arduino and ESP32 after they are rebuilt with the Mode architecture.
Priority 5: portability on Linux and macOS and the chaining placeholders.

### Status summary

Implemented as automated tests, per the existing 135 tests (130 pass, 5 need a real Arduino): part of the BRD, STM, INS and HW cases (the exact mapping between the existing test names and the case IDs here is TBD and is the first documentation task).
Validated on hardware (2026-11-26, NUCLEO-L073RZ on COM9): DSC-011, BRD-011, LST-007, STM-012, STM-013 (update sequence), HW-007, HW-008, HW-009 and HW-010. History: DSC-010 and part of BRD-011 with the legacy image on COM20.
Not Validated: everything else.
Planned: PRO-009, PRO-010 and all CHN cases.

## Future Placeholders

Continuous integration for pytest on three operating systems: TBD.
Hardware-in-the-loop runs against a board attached to a test server: TBD.
Fuzz tests for the frame reader and the decoder: TBD.
Performance tests for discovery with many ports: TBD.
Usability review of messages and help text: TBD.
Test data: recorded frame captures from real boards for replay: TBD.

## Appendices

Appendix A: mapping from existing pytest test names to case IDs. Placeholder.
Appendix B: frame test vectors. Placeholder.
Appendix C: mock transport scripting guide. Placeholder.
Appendix D: exit code table, written as text lines. Placeholder.
