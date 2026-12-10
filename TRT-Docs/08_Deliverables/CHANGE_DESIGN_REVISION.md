# Change and Design Revision Record

Document ID: TRT-CDR-001
Version: 1.0
Date: 2026-11-26
Status: Living log. Add an entry per change; never delete entries.
Owner: TBD

> Classification: ACTIVE (historical log kept for traceability; entries are never deleted). Changes after CDR-018 (L476RG, HWID monitor, chaining implementation) are not yet logged here.

## Purpose

This document records every design change to hardware, firmware, host, protocol and documentation: the reason, the impact and who approved it. It is a reusable change-control template for any project, filled in for TRT.

## Scope

All items under configuration control: TRT-core (firmware), TRT-cli (host), TRT_HW (hardware, KiCad) and trt_docs (documentation).

## Definitions

CDR: a change and design revision entry, identified as CDR-NNN.
Frozen item: an item that needs formal approval to change. For TRT these are the protocol version 0.1 wire format, the connector pinout and the HWID scheme.
Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

REQUIREMENTS.md, ARCHITECTURE.md, HWDD.md, SWDD.md, TEST_PLAN.md, TEST_RESULTS.md, RISK_REGISTER.md, TRT_CHAINING_SPEC_v0.1.md.

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline with the changes known to date.
Revision 1.0, 2026-11-26, TRT project: entries CDR-009 to CDR-018 added for the Version 1.0.0 milestone; verification status of CDR-001 to CDR-004 updated.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### Change procedure

Step 1: anyone opens a change request with an ID CDR-NNN, using the template below.
Step 2: the area owner evaluates the impact.
Step 3: the approver decides to approve, reject or defer.
Step 4: the change is implemented and the commit or revision is linked.
Step 5: the change is verified and the result is recorded in TEST_RESULTS.md.
Step 6: the request is closed.
Changes to frozen items always need formal approval.

### Change log

CDR-001, 2026-10, host and firmware. Build and flash for STM32 were separated into trt build stm32 and trt flash stm32, and trt list-programs stm32 was added. Reason: a clear workflow with several applications. Reference: TRT-cli commit 501494f. Verification: Validated on 2026-11-26 with the real toolchain (now as list-modes, see CDR-011). Approval: TBD.

CDR-002, 2026-10, firmware. The STM32 workspace became a multi-application project: main.c launcher, app_launcher.c, program files and selection by ACTIVE_PROGRAM. Reason: reuse one project and one TRT-Core. Reference: TRT-core commit 8865ee1. Verification: superseded by the Mode framework (CDR-011), which is Validated on 2026-11-26. Approval: TBD.

CDR-003, 2026-10, firmware. Cross-platform alignment: SystemService registers PING, INFO and STATUS for every platform, the Uno handler table grew from 4 to 12 entries, and the simulator error mapping was aligned. Reason: every platform answers the same. Reference: TRT-core commit 8865ee1. Verification: Validated on STM32 on 2026-11-26; Arduino, ESP32 and simulator Not Validated. Approval: TBD.

CDR-004, 2026-10, protocol, firmware and host. Query commands UPTIME (0x0008), RUNTIME (0x0009) and ACTIVE_PROGRAM (0x000A), the INFO field 0x06 (family), and the trt board query commands. Reason: read-only board information. Reference: TRT-core commit b0891c4 and TRT-cli commit f7182f7. Verification: host Validated; firmware Validated on STM32 on 2026-11-26 (ACTIVE_PROGRAM now named ACTIVE_MODE, see CDR-011). Approval: TBD.

CDR-005, 2026-10, documentation. A review of the query commands found no clear code duplication; a "which command to use" section was added to the CLI reference. Reference: TRT-cli commit f7182f7. Verification: Implemented. Approval: TBD.

CDR-006, 2026-10, hardware. The daughter-board KiCad project was created with a root sheet, four common sheets and two variant sheets (potentiometers and keypad), and a PCB outline skeleton. Reason: a reusable module platform. Reference: TRT_HW, uncommitted when this document was written. Verification: the schematic editor ERC reported zero violations; no electrical review, so Not Validated. Approval: TBD.

CDR-007, 2026-10-30, architecture. The chaining specification version 0.1: roles, I2C segments, the 20-position TRT Port pinout, family HWID, descriptor, routing by BOARD_ID and CRC16. Reason: freeze the decisions before layout. Reference: TRT_CHAINING_SPEC_v0.1.md. Verification: Planned; nothing is implemented. Approval: pending signature.

CDR-008, 2026-10-30, documentation. The documentation baseline in TRT_DOCS/08_DELIVERABLES. Reference: this folder. Verification: Implemented. Approval: TBD.

CDR-009, 2026-11, protocol, firmware and host. New query HWID (0x000B): DATA 2 bytes, big-endian; NACK unsupported if the runtime reads no HWID. The handler is opt-in, so the Arduino Uno 12-entry handler table uses 11 entries. The STM32 firmware reads HWID at boot in hwid.c (D3 = PB3 bit 0, D4 = PB5 bit 1, D5 = PB4 bit 2, D6 = PB10 bit 3, internal pull-downs, three identical samples). CLI query `trt board hwid <address>`. The frame layout is unchanged; this extends the command set, not the frozen wire format. Reason: the host must know which daughter-board family is attached. Reference: TRT-core and TRT-cli, Version 1.0.0 milestone. Verification: Validated on STM32 on 2026-11-26 (0010, checked against the raw GPIOB registers over SWD). Approval: TBD.

CDR-010, 2026-11, documentation, host and protocol naming. Terminology freeze. Board address: the communication address in the frame field BOARD_ID and in every CLI command (the protocol field keeps the name BOARD_ID; user-facing text says "board address"). Board ID: the future carrier board identifier (ADC-based resistor divider), not implemented. HWID: the 4-bit daughter-board family code that determines the Mode. Mode: firmware behaviour for one daughter-board family. Board ID is not HWID. Reason: the term "board ID" was used for two different things. Reference: all deliverables in this folder, TRT-CLI help text. Verification: Implemented (inspection). Approval: TBD.

CDR-011, 2026-11, firmware, host and protocol. Programs and applications renamed to Modes, aligned to TRT_CHAINING_SPEC_v0.1 decision D-09. Each image is TRT-Core plus the Base Mode plus one Mode named mode_<ID 4 decimal digits>_<name>, with the Mode ID equal to the HWID code. STM32 files: Sources/modes/mode_<ID>_<name>.c, mode.h (mode_name, mode_init, mode_loop), mode_selector.h (ACTIVE_MODE macro), mode_launcher.c. Modes: 0000 base, 0002 analog, 0003 keypad, 0004 encoder, 0005 display_i2c, 0006 display_spi, 0007 led, 0012 blink. Query ACTIVE_PROGRAM renamed ACTIVE_MODE (same ID 0x000A and payload). CLI: list-programs became list-modes and board active-program became board mode; the old names remain hidden aliases. Arduino and ESP32 renamed in code (active_program to active_mode) but not compiled. Historical names: program_blink, program_pulse_train, program_idle, app_0002_analog_family. Reason: one name per daughter-board family across all platforms. Verification: Validated on STM32 on 2026-11-26 (all eight Modes build; base, analog and blink verified on hardware). Arduino and ESP32 Not Validated. Approval: TBD.

CDR-012, 2026-11, host. `trt board update <address>` with `--check`, and a common status display in boards, discover and board info (board address, name, firmware build, Mode, HWID read / expected, status MATCH, MISMATCH, NO HWID or NO MODE). Build and flash find cmake, ninja, arm-none-eabi-gcc and STM32_Programmer_CLI inside an STM32CubeIDE install under C:\ST when not on PATH. Reason: install the Mode that matches the attached daughter board in one step. Verification: Validated on 2026-11-26 (MISMATCH exit 1, then update to MATCH in about 16 s, exit 0). Limits: STM32 over SWD only, one ST-LINK at a time. Approval: TBD.

CDR-013, 2026-11, host. Help redesign for TRT-CLI 1.0.0: `trt` shows a Quick Start, `trt --help` the grouped commands, `trt help` the full reference. The simulated (mock) commands lcd, led, protocol and board gpio, pwm, adc, dac, i2c, spi, debug, modules, reset, reboot and status are hidden from help but stay callable. Reason: show only the commands that talk to real firmware. Verification: Implemented. Approval: TBD.

CDR-014, 2026-11-26, firmware. STM32 USART2 overrun fix: receive() now clears ORE, NE, FE and PE. Before the fix a single overrun locked the receive path: the board kept sending heartbeats but answered no command. Reason: defect DEF-005 found during hardware validation. Verification: Validated with a 2000-byte junk burst. Approval: TBD.

CDR-015, 2026-11-26, firmware build. The CMake linker script path is resolved relative to the build directory; before, it resolved only from Debug/. Reason: defect DEF-006. Verification: Validated (all eight Modes build). Approval: TBD.

CDR-016, 2026-11-26, firmware. BUILD_ID formatting changed from std::ostringstream to manual formatting. The stream pulled about 140 KB of iostream and locale code and overflowed flash by 39.5 KB. Reason: defect DEF-007. Verification: Validated (about 62.7 KB of 192 KB flash). Approval: TBD.

CDR-017, 2026-11-26, firmware deployment. The legacy PlatformIO image on the NUCLEO-L073RZ (address 2, build 000000) was replaced by the STM32 CubeIDE firmware (address 201) through a one-time bootstrap: trt build stm32 mode_0000_base, trt flash stm32, trt discover. The NUCLEO acts as the development carrier with HWID on D3 to D6. Verification: Validated. Approval: TBD.

CDR-018, 2026-11-26, all repositories. Version 1.0.0 milestone baseline: the first validated TRT platform milestone. Tags v1.0.0-milestone proposed for TRT-Core, TRT-CLI and TRT-DOCS; the deliverables in this folder are set to Version 1.0. The milestone does not claim that every feature is complete. Reservations: Base Mode fallback on mismatch not implemented; hwid_read() unbounded; status LED not implemented; Arduino and ESP32 not compiled or validated with the current TRT-Core; CRC16 not computed or validated; version and BUILD_ID not stamped per build; update only for STM32 over SWD; Board ID not implemented; simulator tests not run; 5 CLI tests need real hardware. Verification: TEST_REPORT.md campaign 2026-11-26. Approval: TBD (tags pending approval).

### Change request template

Title: CDR-NNN, short title.
Date: TBD.
Requester: TBD.
Area: hardware, firmware, host, protocol or documentation.
Affected items: TBD.
Priority: high, medium or low.
Description of the change: TBD.
Reason: TBD.
Alternatives considered: TBD.

Impact analysis:
Hardware (schematic, PCB, bill of materials): TBD.
Firmware: TBD.
Host: TBD.
Protocol and compatibility: TBD.
Tests required: TBD.
Documentation: TBD.
Cost and schedule: TBD.
New risks, to be added to RISK_REGISTER.md: TBD.

Decision: approved, rejected or deferred. Date and signature: TBD.
Implementation reference, commit or revision: TBD.
Verification result: TBD.
Closure date: TBD.

### Open decisions that will generate changes

Mating geometry, hole pattern and module size (chaining specification O-01 and O-04).
Physical magnetic connector and pin count (O-02 and O-03).
Number of downstream ports per carrier (O-12).
Carrier 3.3 V regulator: the README says AMS1117-3.3, the power sheet shows AP2112K-3.3 (O-14).
Carrier connector size, 16 or 20 pins depending on the document (O-13).
CRC_VALID flag value and the protocol patch (O-10).
Base Mode fallback on MISMATCH and bounded HWID read (next development phase).
Status LED service and the use of LD2 by mode_0012_blink.
Shared Mode-ID header in TRT-Core.
Per-build firmware version and BUILD_ID stamping.

## Future Placeholders

Release notes and version tags: v1.0.0-milestone proposed (CDR-018); formal release notes TBD.
Configuration baseline definitions: TBD.
Change control board membership: TBD.
Links to a change tracking tool: TBD.

## Appendices

Appendix A: closed change requests. Placeholder.
Appendix B: impact analysis checklists. Placeholder.
Appendix C: baseline snapshots. Placeholder.
