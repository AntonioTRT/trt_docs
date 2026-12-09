# Test Plan

Document ID: TRT-TPL-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone)
Owner: TBD

> Classification: ACTIVE (baseline test plan). See also [TRT-CLI_TEST_PLAN](TRT-CLI_TEST_PLAN.md). Cases for the NUCLEO-L476RG and the Arduino Base Mode are not covered here yet (PLANNED); chaining case statuses are updated inline (2026-12).

## Purpose

This document defines how the system is verified: levels, environments, cases, criteria and procedures. It is a reusable template for any project, filled in for TRT. Results are recorded in TEST_RESULTS.md and summarised in TEST_REPORT.md.

## Scope

Protocol and firmware, the host tool, the carrier and daughter hardware, and chaining.

## Definitions

Level 1: unit and simulator tests. Level 2: host tests. Level 3: platform tests on a real board. Level 4: hardware tests with instruments. Level 5: system tests, host plus boards plus modules.
Status markings: Implemented, Validated, Not Validated, Planned, TBD. For a test case, Implemented means the case exists, Validated means it ran and passed, Not Validated means it has not run or failed, and a case that cannot run says why.

## References

REQUIREMENTS.md, ARCHITECTURE.md, HWDD.md, SWDD.md, TRT_CHAINING_SPEC_v0.1.md, TRT-core stm32-com20-validation.

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone. Environment updated (toolchain available, COM9); test cases added for HWID, board update, MATCH and MISMATCH display, overrun recovery and Modes; case statuses updated with the 2026-11-26 results; board validation procedure rewritten for Modes.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### Strategy

Validate in order: simulator, Arduino Uno, STM32 and ESP32, hardware boards, then chaining. Automated tests first, manual hardware tests next. A requirement is Validated only after a recorded passing result.

Level 1 tools: the CMake test target trt_tests (C++).
Level 2 tools: pytest in TRT-cli.
Level 3 tools: the CLI against a real serial port.
Level 4 tools: multimeter, oscilloscope, logic analyzer (TBD).
Level 5 tools: the CLI and a bench with several boards.

### Environments

Host: Windows 11, Python 3.13, Typer, pyserial, pytest. Available.
Host C++ toolchain (CMake and a host compiler for the simulator): missing on the current machine.
STM32 toolchain: available since 2026-11-26 through STM32CubeIDE 2.2.0 (bundled cmake, ninja, arm-none-eabi-gcc 14.3.1 and STM32_Programmer_CLI under C:\ST).
PlatformIO: needs truststore on the corporate network; partly working.
Boards: NUCLEO-L073RZ on COM9 (ST-LINK V2J48M35) running the CubeIDE firmware at board address 201, acting as the development carrier with daughter wiring D4 = VCC and D3, D5, D6 = GND (HWID 0010). The same board appeared on COM20 with the legacy image (address 2) in October 2026. Arduino Uno (address 101) and ESP32 (address 301): TBD.
Instruments: SWD register sampling through STM32_Programmer_CLI (GPIOB input register, PA5 for LD2, DAC1 data register). Other instruments: TBD.

### Entry and exit criteria

Entry: the build passes, the environment is available and the procedure is approved.
Exit: all Must-priority cases pass, failures have a recorded decision and results are filed.

### Test cases: protocol and firmware

TC-PRO-001: PING returns ACK. Requirement REQ-PRO-002. Levels 1 and 3. Level 3 Validated on STM32 on 2026-11-26 (discovery); level 1 blocked by the missing host compiler.
TC-PRO-002: FW_VERSION, BOARD_VERSION, INFO, STATUS, CAPABILITIES and BUILD_ID return DATA with correct sizes. Requirement REQ-PRO-002. Levels 1 and 3. Level 3 Validated on STM32 on 2026-11-26 (address 201, firmware 0.1.0, BUILD_ID 000001); level 1 blocked.
TC-PRO-003: unknown and unsupported commands return NACK with the correct error. Requirement REQ-PRO-003. Not Validated.
TC-PRO-004: UPTIME, RUNTIME and ACTIVE_MODE (formerly ACTIVE_PROGRAM) return DATA, or NACK when unsupported. Requirement REQ-PRO-004. Level 3 Validated on STM32 on 2026-11-26.
TC-PRO-005: HEARTBEAT arrives about every second with FLAGS 0x02. Requirement REQ-PRO-005. Level 3. Validated on STM32 on 2026-11-26.
TC-PRO-006: a corrupt SYNC, LENGTH or VERSION is rejected. Requirement REQ-PRO-001. Level 1. Not Validated.
TC-PRO-007: CRC16 vector: the ASCII text 123456789 gives 0x29B1, and the PING frame for board 0x00C9 and sequence 1 gives 0x4EC4. Requirement REQ-PRO-006. Level 1. Planned.
TC-PRO-008: the 12-entry handler table (11 used) fits Uno RAM and flash. Requirement REQ-NFR-003. Level 3. Not Validated.
TC-PRO-009: HWID (0x000B) returns DATA of 2 bytes, big-endian, equal to the wired ID lines; a runtime without HWID returns NACK unsupported. Requirements REQ-PRO-008, REQ-FW-009. Level 3. Validated on STM32 on 2026-11-26 (0010, cross-checked against the raw GPIOB registers over SWD). NACK case on Arduino or ESP32: Not Validated.
TC-PRO-010: UART overrun recovery. Send a burst of 2000 junk bytes to the board, then send PING and a query; the board must answer, and heartbeat must continue. Requirement REQ-PRO-009. Level 3. Validated on STM32 on 2026-11-26 after the ORE, NE, FE and PE clearing fix (before the fix the board kept sending heartbeats but answered nothing).
TC-FW-001: each STM32 Mode builds without warnings and fits flash. Requirements REQ-FW-003, REQ-NFR-007. Validated on 2026-11-26 (all eight Modes, about 62.7 KB of 192 KB).
TC-FW-002: each Mode reports its name mode_<ID>_<name> through ACTIVE_MODE. Requirements REQ-FW-004, REQ-FW-008. Validated on 2026-11-26 for mode_0000_base, mode_0002_analog and mode_0012_blink.
TC-FW-003: the board runs with no host connected. Requirement REQ-PRO-007. Not Validated.
TC-FW-004: Mode behaviour. mode_0012_blink toggles LD2 (PA5, sampled over SWD); mode_0002_analog produces the 500 Hz pulse train on DAC1/PA4 (DAC1 data register alternates 0xFFF and 0x000). Requirement REQ-FW-003. Level 3. Validated on 2026-11-26.
TC-FW-005: Base Mode fallback: with a MISMATCH the board runs the Base Mode, not the installed Mode. Requirement REQ-FW-010. Planned (not implemented).
TC-FW-006: bounded HWID read: with a toggling ID line the board still boots within a stated time. Requirement REQ-FW-009. Planned (updated 2026-12: the bounded read is now implemented in code, 50 samples on STM32; this test case has not been run).

### Test cases: host

TC-CLI-001: the full pytest suite. Level 2. Executed 2026-11-26 with TRT-CLI 1.0.0: 135 tests, 130 pass and 5 fail; the five in tests/test_cli.py need a real Arduino at address 101 (known limitation).
TC-CLI-002: discovery finds a real board. Requirement REQ-CLI-001. Executed on COM20 with an older image; Validated on COM9 with the CubeIDE firmware on 2026-11-26.
TC-CLI-003: query commands on a real board. Requirement REQ-CLI-002. Executed on COM20 with the legacy image (partial). Validated on COM9 on 2026-11-26: uptime, runtime, mode and hwid answer.
TC-CLI-004: trt listen shows the heartbeat. Requirement REQ-CLI-003. Validated on 2026-11-26.
TC-CLI-005: trt build stm32 <mode>, trt flash stm32 [mode] and trt list-modes stm32 (formerly list-programs) with the real toolchain. Requirement REQ-CLI-004. Validated on 2026-11-26.
TC-CLI-006: board update check. With the Base Mode installed and HWID 0010 wired, `trt board update 201 --check` reports MISMATCH and exits with 1; with a matching Mode it reports MATCH and exits with 0; with firmware that has no HWID it exits with 2. Requirement REQ-CLI-008. Level 3. Validated on 2026-11-26 for the MISMATCH case (exit 1) and the MATCH case after update; the exit 2 case is Not Validated on hardware.
TC-CLI-007: board update. `trt board update 201` selects mode_0002_analog for HWID 0010, builds, flashes over SWD with verify and reset, waits for the reboot and verifies MATCH, exit 0. Requirement REQ-CLI-008. Level 3. Validated on 2026-11-26 (about 16 s). Variant: a pre-rename image (app_0002_analog_family) shows NO MODE and update replaces it. Validated on 2026-11-26.
TC-CLI-008: MATCH and MISMATCH display. `trt boards`, `trt discover` and `trt board info 201` show the same board address, name, firmware build, Mode, HWID read / expected and status. Expected after update: 0010 / 0010 MATCH. Requirement REQ-CLI-009. Level 3. Validated on 2026-11-26. States NO HWID and NO MODE: NO MODE Validated with the pre-rename image; NO HWID Not Validated on hardware.
TC-CLI-009: help layout. `trt` shows the Quick Start, `trt --help` the grouped commands, `trt help` the full reference; simulated commands are hidden but callable; hidden aliases list-programs and board active-program still work. Requirement REQ-CLI-010. Level 2. Implemented.

### Test cases: hardware

TC-HW-001: carrier power-up, rails and current. Planned; the board is not fabricated.
TC-HW-002: carrier USB enumeration and SWD connection. Planned.
TC-HW-003: HWID read for all 16 codes with straps. Planned on the carrier. On the NUCLEO-L073RZ development carrier code 0010 is Validated (2026-11-26); the other codes are Not Validated.
TC-HW-004: I2C pull-ups switch with PC15. Planned.
TC-HW-005: daughter board power, HWID and descriptor. Planned.
TC-HW-006: potentiometer module, converter readings across the full travel. Planned.
TC-HW-007: keypad module, every key and no ghosting. Planned.
TC-HW-008: magnetic connector, contact resistance and bounce. Planned.

### Test cases: chaining

TC-CHN-001: role detection for master, slave, standalone and dual master. Planned (updated 2026-12: roles STANDALONE, MASTER and SLAVE are implemented on STM32 and a host test exists in trt-core/tests/chain_tests.cpp; no result is recorded in this plan (Not Validated); dual-master detection is not implemented).
TC-CHN-002: a frame is forwarded through one slave at 100 kHz. Planned (updated 2026-12: one-hop forwarding is implemented on STM32; no result is recorded in this plan (Not Validated); TRT-core chaining.md reports a NUCLEO-L073RZ measurement of 1000/1000 replies).
TC-CHN-003: descriptor and HWID agree; a mismatch gives a fault. Planned.
TC-CHN-004: path ID routing at depth 1, 2 and 3. Planned (updated 2026-12: path IDs are superseded by the board-address model; multi-hop is not implemented).
TC-CHN-005: a bad CRC is dropped and retried. Planned.
TC-CHN-006: hot-plug with 100 insertions and removals. Planned.
TC-CHN-007: power budget refusal. Planned.
TC-CHN-008: stuck-bus recovery. Planned.

### Procedure: STM32 board validation (NUCLEO-L073RZ, COM9)

Prerequisites: STM32CubeIDE 2.2.0 installed under C:\ST (or the tools on PATH); the NUCLEO wired as the development carrier with HWID 0010 (D4 = VCC; D3, D5, D6 = GND).
Step 0 (only if the board runs the legacy PlatformIO image at address 2 or any image without HWID): one-time bootstrap with trt build stm32 mode_0000_base, then trt flash stm32, then trt discover; expect board address 201.
Step 1: run trt board update 201 --check; with the Base Mode installed expect "0010 / 0000 MISMATCH" and exit code 1.
Step 2: run trt board update 201; expect build, flash, reboot and MATCH with mode_0002_analog, exit code 0.
Step 3: run trt discover, trt boards and trt board info 201; expect address 201, name am-modulation, firmware build, mode_0002_analog and "HWID 0010 / 0010 MATCH" in all three.
Step 4: run trt board version, build-id, uptime, runtime, type, mode and hwid for address 201; expect values (hwid 0010, mode mode_0002_analog).
Step 5: run trt stm32 test.
Step 6: run trt listen for 10 seconds and expect about 10 heartbeats.
Step 7: send a 2000-byte junk burst to the port, then repeat step 4; the board must still answer (TC-PRO-010).
Step 8 (optional): build and flash mode_0012_blink (trt build stm32 mode_0012_blink, trt flash stm32) and confirm LD2 toggles; the CLI then shows MISMATCH, and trt board update 201 restores mode_0002_analog.
Step 9: record every output in TEST_RESULTS.md.

### Defect handling

Record the defect ID, the test case, the severity and the build. Fix, retest and record the change in CHANGE_DESIGN_REVISION.md. Severity scale: TBD.

### Roles

Test lead, hardware tester and firmware tester: TBD.

## Future Placeholders

Automated hardware-in-the-loop tests: TBD.
Regression suite and continuous integration: TBD.
EMC and ESD tests: TBD.
Performance and endurance tests: TBD.

## Appendices

Appendix A: test case templates. Placeholder.
Appendix B: instrument list and calibration. Placeholder.
Appendix C: bench setup photographs. Placeholder.
