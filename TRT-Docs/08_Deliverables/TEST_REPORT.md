# Test Report

Document ID: TRT-TRP-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone). Covers the STM32 hardware validation of 2026-11-26; the 2026-10-30 partial report is kept below as history.
Owner: TBD

> Classification: ACTIVE for the 2026-11-26 STM32 report; the 2026-10-30 partial report below is LEGACY history kept for traceability.

## Purpose

This document is the formal summary of a test campaign: what was tested, in which environment, the results, the problems found and the conclusions. It is a reusable template for any project, filled in for TRT. Detailed entries are in TEST_RESULTS.md.

## Scope

Protocol, host and platform tests that have been run, including the STM32 hardware validation on the NUCLEO-L073RZ development carrier on 2026-11-26. Electrical tests of the TRT carrier and daughter boards and chaining tests are out of scope for this report because they could not be run yet.

## Definitions

Result values: PASS, FAIL, PARTIAL, BLOCKED, NOT RUN.
Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

TEST_PLAN.md, TEST_RESULTS.md, REQUIREMENTS.md, RISK_REGISTER.md.

## Revision History

Revision 0.1, 2026-10-30, TRT project: first report, with the results known to date.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone report for the STM32 hardware validation; the 2026-10-30 report is kept as history.

## Approval

Test lead, reviewer, approver: names, signatures and dates TBD.

## Main Content

### Campaign 2026-11-26: executive summary (Version 1.0.0 milestone)

The STM32 CubeIDE firmware (TRT-Core with the Mode architecture) was built, flashed and validated on a NUCLEO-L073RZ on COM9 (ST-LINK V2J48M35) acting as the development carrier, with daughter wiring D4 = VCC and D3, D5, D6 = GND (HWID 0010). The STM32 toolchain became available through STM32CubeIDE 2.2.0 (RSK-002 resolved). The legacy PlatformIO image (address 2, build 000000) was replaced by the CubeIDE firmware (address 201) through a one-time bootstrap. HWID, ACTIVE_MODE, heartbeat, the query commands and the `trt board update` workflow were verified on hardware. Three defects were found and fixed during the campaign.

Conclusion: the STM32 platform at board address 201 and TRT-CLI 1.0.0 are Validated for the Version 1.0.0 milestone, the first validated TRT platform milestone. This does not claim that every feature is complete; the reservations are listed below. Arduino, ESP32, the simulator and the TRT carrier and daughter hardware are Not Validated.

### Campaign 2026-11-26: items under test

TRT-CLI version 1.0.0.
TRT-Core with the STM32 CubeIDE project TRT-stm32/am modulation: address 201, name am-modulation, firmware 0.1.0, BUILD_ID 000001 (fixed in every image). Eight Modes: mode_0000_base, mode_0002_analog, mode_0003_keypad, mode_0004_encoder, mode_0005_display_i2c, mode_0006_display_spi, mode_0007_led and mode_0012_blink.
Board: NUCLEO-L073RZ on COM9 as development carrier, HWID 0010 wired.

### Campaign 2026-11-26: test environment

PC with Windows 11, Python 3.13 and pytest: available.
STM32CubeIDE 2.2.0 with GCC 14.3.1, cmake, ninja and STM32_Programmer_CLI found under C:\ST: available.
Host C++ compiler for the simulator: not available.
Register sampling over SWD with STM32_Programmer_CLI: used as the measurement instrument.

### Campaign 2026-11-26: results

TC-CLI-001, pytest suite: PARTIAL. 135 tests, 130 pass; 5 in tests/test_cli.py fail because they need a real Arduino at address 101 (known limitation, DEF-001 cause understood).
TC-FW-001, build of all eight Modes: PASS. No warnings, about 62.7 KB of 192 KB flash, after fixes DEF-006 and DEF-007.
Bootstrap (trt build stm32 mode_0000_base, trt flash stm32, trt discover): PASS. Legacy image replaced; board found at address 201.
TC-PRO-009, HWID query: PASS. 0010 read, verified against the raw GPIOB registers over SWD.
TC-CLI-006, `trt board update 201 --check` with the Base Mode installed: PASS. MISMATCH reported, exit code 1.
TC-CLI-007, `trt board update 201`: PASS. Built, flashed, rebooted and verified mode_0002_analog in about 16 s, exit code 0. Variant with the pre-rename image app_0002_analog_family: NO MODE shown, update replaced it: PASS.
TC-CLI-008, status display: PASS. boards, discover and board info all show 0010 / 0010 MATCH.
TC-FW-002, ACTIVE_MODE reports the Mode name: PASS.
TC-FW-004, Mode behaviour: PASS. mode_0012_blink toggles LD2 (PA5 sampled over SWD); mode_0002_analog: DAC1 data register alternates 0xFFF and 0x000.
TC-PRO-002 and TC-PRO-004, TC-CLI-002 and TC-CLI-003, discovery and queries (uptime, runtime, mode, hwid): PASS.
TC-PRO-005 and TC-CLI-004, heartbeat: PASS.
TC-PRO-010, overrun recovery with a 2000-byte junk burst: PASS after fix DEF-005.
TC-CLI-005, build, flash and list-modes with the real toolchain: PASS.
TC-FW-005 (Base Mode fallback) and TC-FW-006 (bounded HWID read): NOT RUN, not implemented.
Level 1 C++ simulator tests: NOT RUN, no host compiler.
Arduino and ESP32: NOT RUN, not compiled with the current TRT-Core.

### Campaign 2026-11-26: nonconformities

DEF-005: STM32 USART2 overrun lock-up. receive() never cleared ORE, so after one overrun the board kept sending heartbeats but answered nothing. Fixed: ORE, NE, FE and PE are cleared. Verified with a 2000-byte junk burst. Closed.
DEF-006: the CMake linker script path resolved only from Debug/. Fixed: the path is relative to the build directory. Closed.
DEF-007: BUILD_ID formatting with std::ostringstream pulled about 140 KB of iostream and locale code and overflowed flash by 39.5 KB. Fixed: manual formatting. Closed.
OBS-002: a board with a mismatched Mode still runs that Mode; the Base Mode fallback is designed but not implemented (RSK-023).
OBS-003: hwid_read() is unbounded (RSK-022).

### Campaign 2026-11-26: requirements coverage

Validated on STM32: REQ-PRO-002, REQ-PRO-004, REQ-PRO-005, REQ-PRO-008, REQ-PRO-009, REQ-FW-003, REQ-FW-004, REQ-FW-007, REQ-FW-008, REQ-FW-009, REQ-CLI-001 to REQ-CLI-004, REQ-CLI-008, REQ-CLI-009, REQ-NFR-002, REQ-NFR-007.
Not Validated: REQ-PRO-003, REQ-PRO-007, REQ-FW-002 (Arduino, ESP32, simulator).
Planned: REQ-PRO-006 (CRC16), REQ-FW-010 (Base Mode fallback), REQ-FW-011 (status LED), REQ-FW-012 (per-build versioning), REQ-HW-008 (Board ID), all REQ-CHN.

### Campaign 2026-11-26: conclusions and reservations

The Version 1.0.0 milestone is reached for STM32 and TRT-CLI. Reservations: Base Mode fallback on mismatch not implemented; hwid_read() unbounded; status LED standard defined but not implemented (mode_0012_blink drives LD2); Arduino and ESP32 not compiled or validated with the current TRT-Core and without Mode layout or HWID; CRC16 not computed or validated; firmware version and BUILD_ID not stamped per build; update only for STM32 over SWD (no bootloader, one ST-LINK at a time); Board ID not implemented; TRT-Core simulator tests not run; 5 CLI tests need real hardware.
Exit criteria check: all Must-priority cases executed on STM32 at the milestone passed. The full exit criterion of TEST_PLAN.md (all Must-priority cases on all platforms) is not yet met because of the reservations above; this is accepted for a milestone and is not a formal release.

### Campaign 2026-11-26: recommendations

Implement the Base Mode fallback and a bounded HWID read, then add TC-FW-005 and TC-FW-006 results.
Rebuild Arduino and ESP32 with the Mode architecture and HWID (milestone M2) and run the 5 hardware CLI tests with a real Arduino at address 101.
Implement CRC16 and per-build versioning before a formal release.

### Campaign 2026-10-30 (history): executive summary

The host-side tests of TRT-CLI were run, and one discovery and query session was run against a NUCLEO-L073RZ board on COM20 that runs an older firmware image. The modified firmware could not be compiled or tested, because the C++ and STM32 toolchains are not installed on the development machine. The carrier and daughter boards are not fabricated.

Conclusion: the host side is Validated, except five older test failures. The modified firmware is Not Validated. The hardware is Not Validated.

### Campaign 2026-10-30 (history): items under test

TRT-cli at commit f7182f7.
TRT-core at commit b0891c4. The firmware with these changes has not been compiled.
Board tested: NUCLEO-L073RZ on COM20, board ID 2, build 000000, an older image.
TRT_HW: carrier and daughter schematics only; no boards built.

### Campaign 2026-10-30 (history): test environment

PC with Windows 11, Python 3.13, Typer, pyserial and pytest: available.
C++ compiler and CMake: not available.
STM32 toolchain (cmake, ninja, arm-none-eabi-gcc, STM32CubeProgrammer): not available.
PlatformIO: the ststm32 platform download fails on the corporate network.
Instruments: TBD.

### Campaign 2026-10-30 (history): results

TC-CLI-001, full pytest suite: PARTIAL. 105 passed and 5 failed. The five failures are in tests/test_cli.py and also occur without the recent changes.
TC-CLI-002, discovery of a real board: PASS. The COM20 board was found with an older image.
TC-CLI-003, queries on a real board: PARTIAL. The queries id, name, revision, version, build-id and transport work. The queries type, runtime, uptime and active-program report unsupported with exit code 2, because the firmware is older.
TC-PRO-002, the six version 0.1 commands at level 3: PASS, with the older image.
TC-PRO-005, heartbeat: BLOCKED. The flashed image sends no heartbeat; new firmware must be built and flashed.
TC-FW-001 and TC-CLI-005, build and flash of STM32 applications: BLOCKED. The toolchain is missing.
TC-PRO-001 to TC-PRO-004, TC-PRO-006 and TC-PRO-008, protocol tests in C++: NOT RUN. There is no compiler.
TC-HW-001 to TC-HW-008, hardware tests: NOT RUN. The boards are not fabricated.
TC-CHN-001 to TC-CHN-008, chaining tests: NOT RUN. Chaining is not implemented.

### Campaign 2026-10-30 (history): nonconformities and observations

DEF-001: five tests in tests/test_cli.py fail and the cause is not investigated. Severity TBD. Open.
DEF-002: the carrier README says AMS1117-3.3, but the power sheet shows AP2112K-3.3. Severity TBD. Open.
DEF-003: older notes mention a 20-pin connector, but the README says 16. Severity TBD. Open.
OBS-001: the COM20 image sends no heartbeat and does not answer the newer queries. A new build resolves this.

### Campaign 2026-10-30 (history): requirements coverage

REQ-PRO-001: Validated, historically, with the simulator and the Arduino Uno on 2026-09-08.
REQ-PRO-002 to REQ-PRO-005 and REQ-PRO-007: Not Validated.
REQ-PRO-006, CRC16: Planned.
REQ-CLI-001 and REQ-CLI-002: Validated.
REQ-CLI-003 and REQ-CLI-004: Not Validated.
REQ-HW-001 to REQ-HW-007: Not Validated or Planned.
REQ-CHN-001 to REQ-CHN-007: Planned.

### Campaign 2026-10-30 (history): exit criteria check

The exit criterion in TEST_PLAN.md is that all Must-priority cases pass. This criterion is not met.

### Campaign 2026-10-30 (history): conclusions

The host side works and was tested against a real board.
Firmware changes made after the shared refactor are not compiled or tested.
There is no hardware data, so nothing can be claimed about the carrier, the daughter board or chaining.

### Campaign 2026-10-30 (history): recommendations

Install the toolchains and compile every platform (milestones M1 and M2 in ROADMAP.md). STM32 done on 2026-11-26 (M1); Arduino and ESP32 open (M2).
Flash program_blink (now mode_0012_blink; superseded by the `trt board update` workflow) on the COM20 board and repeat the validation procedure. Done on 2026-11-26 on COM9.
Investigate the five failing tests in tests/test_cli.py. Done: they need a real Arduino at address 101.
Resolve DEF-002 and DEF-003 against the schematics.
Repeat this report with the new results.

## Future Placeholders

Results for rebuilt STM32 firmware: recorded in the 2026-11-26 campaign above.
Results for Arduino and ESP32 rebuilds: TBD.
Hardware bring-up results: TBD.
Chaining results: TBD.
Sign-off for release: TBD.

## Appendices

Appendix A: terminal logs from the COM20 session. To be attached.
Appendix B: pytest output. To be attached.
Appendix C: instrument captures. Placeholder.
