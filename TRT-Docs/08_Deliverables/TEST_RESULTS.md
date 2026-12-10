# Test Results

Document ID: TRT-TRS-001
Version: 1.0
Date: 2026-11-26
Status: Living log. Add an entry per test run; never delete entries.
Owner: TBD

> Classification: ACTIVE (historical record kept for traceability; entries are never deleted).

## Purpose

This document records the results of executed tests, one entry per run, with the build, the board and the evidence. It is a reusable template. The formal summary for a release is TEST_REPORT.md.

## Scope

All tests defined in TEST_PLAN.md.

## Definitions

Result values: PASS, FAIL, PARTIAL, BLOCKED (could not run because of a missing tool or item), NOT RUN.
Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

TEST_PLAN.md, REQUIREMENTS.md, TEST_REPORT.md.

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline with the results known from the project record.
Revision 1.0, 2026-11-26, TRT project: entries 8 to 24 added for the STM32 hardware validation (Version 1.0.0 milestone); defects DEF-005 to DEF-007 added.

## Approval

Tester, reviewer, approver: names, signatures and dates TBD.

## Main Content

### How to add an entry

Each entry has the date, the test ID, the build or version, the board and port, the result, notes and a reference to the evidence. Attach logs and reference them. Dates known only to the month are written as month only until evidence is attached.

### Summary of results

Host tests: 110 run, 105 pass and 5 fail. The failures are older than the recent changes. Validated on the host.
C++ simulator and protocol tests: none run in the current environment, because there is no compiler. Not Validated.
Platform tests on the COM20 board: one session with an older image. Partly validated.
Hardware tests: none; the boards are not fabricated.
Chaining tests: none; chaining is not implemented.

Update 2026-11-26 (Version 1.0.0 milestone):
Host tests: 135 run with TRT-CLI 1.0.0, 130 pass and 5 fail; the five need a real Arduino at address 101. Validated on the host.
Platform tests on the NUCLEO-L073RZ on COM9 (CubeIDE firmware, address 201, HWID 0010 wired): build, flash, bootstrap, HWID, ACTIVE_MODE, queries, heartbeat, board update, MATCH or MISMATCH display, Mode behaviour and overrun recovery. Validated.
C++ simulator tests: still not run. Arduino and ESP32: not rebuilt. Hardware and chaining: unchanged.

### Result entries

Entry 1. Date 2026-09-08. Test: Arduino Uno milestone. Build: Uno firmware before the SystemService refactor. Board: Arduino Uno. Result: PASS, per the project record. The board answered through TRT-CLI. Retest is needed after the refactor. Evidence: project record.

Entry 2. Date 2026-10. Test TC-CLI-002. Board: NUCLEO-L073RZ on COM20. Result: PASS. The board was discovered, with board ID 2 and build 000000. Evidence: terminal session.

Entry 3. Date 2026-10. Test TC-CLI-003. Board: COM20. Result: PARTIAL. The queries id, name, revision, version, build-id and transport work. The queries type, runtime, uptime and active-program report unsupported with exit code 2, because the board runs an older image. Evidence: terminal session.

Entry 4. Date 2026-10. Test TC-PRO-002, level 3. Board: COM20, older image. Result: PASS. The six version 0.1 commands were answered. Evidence: terminal session.

Entry 5. Date 2026-10. Test TC-PRO-005. Board: COM20. Result: BLOCKED. The flashed image sends no heartbeat; a new build is needed.

Entry 6. Date 2026-10-30. Test TC-CLI-001. Build: TRT-cli at commit f7182f7. Host only. Result: PARTIAL. 105 passed and 5 failed. The failures are in tests/test_cli.py and also occur with the recent changes removed. Evidence: pytest output.

Entry 7. Date 2026-10. Tests TC-FW-001 and TC-CLI-005. Board: COM20. Result: BLOCKED. There is no cmake, arm-none-eabi-gcc, ninja or STM32_Programmer_CLI, and the PlatformIO platform download fails.

Entries 8 to 24 below share this setup unless stated: date 2026-11-26; board NUCLEO-L073RZ on COM9 (ST-LINK V2J48M35) acting as the development carrier; daughter wiring D4 = VCC, D3, D5, D6 = GND (HWID 0010); TRT-CLI 1.0.0; STM32CubeIDE 2.2.0 with GCC 14.3.1; firmware address 201, name am-modulation, firmware 0.1.0, BUILD_ID 000001. Evidence: terminal session and SWD register reads of 2026-11-26.

Entry 8. Test: toolchain check. Result: PASS. cmake, ninja, arm-none-eabi-gcc and STM32_Programmer_CLI found inside the STM32CubeIDE install under C:\ST. RSK-002 resolved.

Entry 9. Test TC-FW-001. Build: all eight Modes. Result: FAIL, then PASS after fixes. Two build defects were found: the CMake linker script path resolved only from Debug/ (DEF-006), and flash overflowed by 39.5 KB because BUILD_ID used std::ostringstream (DEF-007). After both fixes all eight Modes build with no warnings at about 62.7 KB of 192 KB flash.

Entry 10. Test: bootstrap from the legacy image. Before: legacy PlatformIO image, address 2, build 000000. Commands: trt build stm32 mode_0000_base; trt flash stm32; trt discover. Result: PASS. Board found at address 201 with mode_0000_base.

Entry 11. Test TC-PRO-009, HWID query. Result: PASS. trt board hwid 201 returns 0010; the value agrees with the raw GPIOB input register read over SWD (PB3, PB5, PB4, PB10).

Entry 12. Test TC-CLI-006, trt board update 201 --check with mode_0000_base installed. Result: PASS. Reported "0010 / 0000 MISMATCH", exit code 1.

Entry 13. Test TC-CLI-007, trt board update 201. Result: PASS. Selected mode_0002_analog, built, flashed over SWD (verify and reset), waited for the reboot and verified MATCH in about 16 s, exit code 0.

Entry 14. Test TC-CLI-008, status display. Result: PASS. trt boards, trt discover and trt board info 201 all show "HWID 0010 / 0010 MATCH" with mode_0002_analog.

Entry 15. Test TC-FW-002, ACTIVE_MODE. Result: PASS. trt board mode 201 reports the installed Mode name (mode_0000_base before update, mode_0002_analog after).

Entry 16. Test TC-FW-004, mode_0012_blink. Result: PASS. LD2 (PA5) sampled over SWD toggles.

Entry 17. Test TC-FW-004, mode_0002_analog. Result: PASS. The DAC1 data register alternates 0xFFF and 0x000 (500 Hz pulse train on PA4).

Entry 18. Test TC-CLI-007 variant, pre-rename image. Build: image with the historical name app_0002_analog_family. Result: PASS. The CLI showed NO MODE, and trt board update 201 replaced the image and reached MATCH.

Entry 19. Tests TC-PRO-005 and TC-CLI-004, heartbeat. Result: PASS. HEARTBEAT 0x9001 with FLAGS 0x02 received about once per second.

Entry 20. Tests TC-PRO-002, TC-PRO-004 and TC-CLI-003, queries. Result: PASS. uptime, runtime, mode and hwid answer; discovery and board info answer.

Entry 21. Test TC-PRO-010, overrun recovery. Result: FAIL, then PASS after the fix. Before the fix the board kept sending heartbeats but answered no command after a USART2 overrun, because receive() never cleared ORE (DEF-005). After the fix (ORE, NE, FE and PE cleared) the board answers after a 2000-byte junk burst.

Entry 22. Test TC-CLI-005, build, flash and list-modes with the real toolchain. Result: PASS.

Entry 23. Test TC-CLI-001. Build: TRT-CLI 1.0.0. Host only. Result: PARTIAL. 135 tests: 130 pass, 5 fail in tests/test_cli.py because they need a real Arduino at address 101 (known limitation). Evidence: pytest output.

Entry 24. Tests TC-FW-005 (Base Mode fallback) and TC-FW-006 (bounded HWID read). Result: NOT RUN. Not implemented.

### Outstanding results

Not run because there is no C++ compiler: TC-PRO-001 to TC-PRO-004, TC-PRO-006 and TC-PRO-008 at level 1.
Not run because the STM32 toolchain is missing: TC-PRO-005, TC-FW-001 to TC-FW-003, TC-CLI-004 and TC-CLI-005. Update 2026-11-26: toolchain available; all run and passed except TC-FW-003, which is still not run.
Not run because the features are not implemented (2026-11-26): TC-FW-005, TC-FW-006.
Not run because Arduino and ESP32 are not rebuilt (2026-11-26): HWID NACK case of TC-PRO-009, TC-PRO-008, and the 5 hardware CLI tests.
Not run because the boards are not fabricated: TC-HW-001 to TC-HW-008.
Not run because chaining is not implemented: TC-CHN-001 to TC-CHN-008.

### Defects

DEF-001, 2026-10, tests/test_cli.py: five failing tests, older than the recent work. Severity TBD. Accepted (2026-11-26: investigated; the tests need a real Arduino at address 101; known limitation).
DEF-002, 2026-10, documentation: the carrier README says AMS1117-3.3 while the power sheet shows AP2112K-3.3. Severity TBD. Open.
DEF-003, 2026-10, documentation: older notes mention a 20-pin connector while the README says 16. Severity TBD. Open.
DEF-005, 2026-11-26, firmware STM32 USART2: receive() never cleared ORE, so after one overrun the board kept sending heartbeats but answered nothing. Fixed: ORE, NE, FE and PE are cleared. Verified with a 2000-byte junk burst (entry 21). Closed.
DEF-006, 2026-11-26, firmware build: the CMake linker script path resolved only from Debug/. Fixed: relative to the build directory. Verified (entry 9). Closed.
DEF-007, 2026-11-26, firmware: BUILD_ID used std::ostringstream, which pulled about 140 KB of iostream and locale code and overflowed flash by 39.5 KB. Fixed: manual formatting. Verified (entry 9). Closed.

### Conclusion

Host side: Validated, except five older test failures. Firmware changes after the shared refactor: Not Validated. Hardware: Not Validated.
Update 2026-11-26 (Version 1.0.0 milestone): STM32 firmware at address 201 and TRT-CLI 1.0.0 Validated on the NUCLEO-L073RZ development carrier. Arduino, ESP32 and the simulator: Not Validated. TRT carrier and daughter hardware: Not Validated.

## Future Placeholders

Entries for the rebuilt STM32 firmware: recorded as entries 8 to 24 (2026-11-26).
Entries for Arduino and ESP32 with the Mode architecture: TBD.
Entries for hardware bring-up: TBD.
Entries for chaining: TBD.
Evidence folder convention: TBD.

## Appendices

Appendix A: raw terminal logs. Placeholder.
Appendix B: pytest output. Placeholder.
Appendix C: instrument captures. Placeholder.
