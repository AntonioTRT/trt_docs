# Requirements Specification

Document ID: TRT-REQ-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone)
Owner: TBD

> Classification: ACTIVE (canonical formal document; baseline of 2026-11-26). Spanish onboarding summary: [Requisitos del sistema](../02_Sistema/Requisitos_Sistema.md). Status labels are the 2026-11-26 baseline. Labels made stale by later work (bounded HWID boot read and runtime HWID monitor, I2C chaining on STM32, Arduino Base Mode) are updated inline as "(updated 2026-12: ...)"; other later work is not reflected. Current implementation status: TRT-core `docs/platform-status.md`, `chaining.md`, `addressing.md`, `modes.md`.

## Purpose

This document states what the system must do and the constraints it works under. It is the reference for design, test and acceptance. It is written as a reusable template: the structure applies to any engineering project, and the content below is filled in for TRT.

## Scope

In scope for TRT: the host command-line tool, the firmware runtime and its protocol, the carrier board, the daughter-board platform, and chaining of carriers.

Out of scope: enclosure design, marketing, cloud services (TBD).

## Definitions

TRT: Tool Runtime Terminal, a framework that controls embedded hardware from a PC.
TRT-Core: the portable C++ runtime that runs inside boards.
TRT-CLI: the Python command-line tool that runs on the PC.
Carrier board: the STM32G474 board that runs TRT-Core.
Daughter board or module: a function board attached to a carrier port.
Board address: the TRT communication address carried in the frame header field BOARD_ID and given in every CLI command, for example 101 (Arduino Uno), 201 (STM32 CubeIDE firmware), 301 (ESP32) or 2 (legacy PlatformIO STM32). It is not a hardware identifier. The protocol field keeps the name BOARD_ID; user-facing text says "board address", for example `trt board info 201`.
Board ID: the future carrier board identifier that selects a carrier board profile. Not implemented; expected as ADC-based resistor-divider identification. Board ID is not HWID.
HWID: the 4-bit daughter-board family code read from four ID lines at boot (carrier: 10 kOhm pull-downs; an absent module reads 0000). Codes follow TRT_CHAINING_SPEC_v0.1 decision D-09. The CLI shows it as the pin pattern bit3..bit0, for example 0010 = 2. HWID determines which Mode must be installed.
Mode: firmware behaviour for one daughter-board family, named mode_<ID 4 decimal digits>_<name>; the Mode ID equals the HWID code. Common to STM32, Arduino and ESP32. Replaces the earlier terms "program" and "application". Each firmware image is TRT-Core plus the Base Mode plus one Mode.
Base Mode (0000): the TRT recovery and maintenance runtime present in every image: TRT-Core, discovery, board information, version reporting, HWID reading, status reporting, heartbeat, firmware update path and diagnostics.
MATCH and MISMATCH: the result of the CLI comparison between the HWID read from hardware and the Mode ID of the installed Mode, shown as read / expected, for example "HWID 0010 / 0010 MATCH" or "0010 / 0000 MISMATCH". Other states: NO HWID (the firmware cannot report HWID) and NO MODE (the firmware reports no mode_<ID>_* name).
Master, slave: roles of carriers in a chain (see the chaining specification).
Version 1.0.0 milestone: the first validated TRT platform milestone (2026-11-26). It does not claim that every feature is complete.

Status markings used in every document:
Implemented: the work exists in a repository.
Validated: implemented and verified by a recorded test.
Not Validated: implemented but not verified, or verified only in part.
Planned: not started.
TBD: information or decision not yet available.

## References

TRT-core documentation: protocol-v0.1-wire-format, command-identifiers, commands-v0.1, error-model, event-system, platform-status.
TRT_HW: carrier-board README and KiCad projects, daughter-board KiCad project.
TRT_CHAINING_SPEC_v0.1.md in this folder.
ARCHITECTURE.md, HWDD.md, SWDD.md, TEST_PLAN.md in this folder.

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline created from the repository state.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone. Frozen terminology, ACTIVE_MODE and HWID queries, Mode naming, board update and status display requirements added; validated items updated with the 2026-11-26 hardware evidence.

## Approval

Author: name, signature and date TBD.
Reviewer: name, signature and date TBD.
Approver: name, signature and date TBD.

## Main Content

### How requirements are written

Each requirement has an ID in the form REQ-AREA-NNN, a priority (Must, Should, Could), a status marking, and a verification method (Test, Inspection, Analysis, Demonstration). Areas: PRO protocol, FW firmware, CLI host, HW hardware, CHN chaining, NFR non-functional.

### Protocol requirements

REQ-PRO-001 (Must): Frames use SYNC 0xAA55, VERSION, FLAGS, BOARD_ID, SEQ_ID, COMMAND, LENGTH, PAYLOAD and CRC16, big-endian. Status: Validated (simulator tests and the Arduino Uno milestone of 2026-09-08, before the shared refactor). Verification: Test.

REQ-PRO-002 (Must): Boards implement PING, FW_VERSION, BOARD_VERSION, INFO, STATUS, CAPABILITIES and BUILD_ID. Status: Validated on STM32 (board address 201, NUCLEO-L073RZ on COM9, 2026-11-26, through discover, board info and the board queries). Arduino and ESP32: Not Validated with the current TRT-Core.

REQ-PRO-003 (Must): Unsupported commands return NACK with ERROR_UNSUPPORTED_COMMAND. Status: Not Validated.

REQ-PRO-004 (Should): Boards provide UPTIME, RUNTIME and ACTIVE_MODE (0x000A, formerly ACTIVE_PROGRAM, same ID and payload: the ASCII Mode name). Status: Validated on STM32 on 2026-11-26 (uptime, runtime and mode answer). Arduino and ESP32: Not Validated.

REQ-PRO-005 (Should): A board emits HEARTBEAT (command 0x9001, FLAGS 0x02) about once per second, board to host only. Status: Validated on STM32 on 2026-11-26. Arduino and ESP32: Not Validated. Note: the heartbeat proves that the firmware, the TRT-Core loop and the board-to-PC link are alive; it does not prove that the board receives commands (see REQ-PRO-009).

REQ-PRO-006 (Must): CRC16 is computed and verified. Status: Planned. Version 0.1 sends 0x0000 and the value is not validated. The chaining specification proposes CRC-16/CCITT-FALSE. Required before a formal release.

REQ-PRO-007 (Must): The runtime never blocks its main loop and keeps working with no host. Status: Not Validated. Known gap: hwid_read() at boot was unbounded, so a bouncing ID line could hang the boot (updated 2026-12: now bounded at 50 samples on STM32 and five reads on Arduino; no hardware test of the bounded path is recorded).

REQ-PRO-008 (Must): Boards that read a HWID answer the query HWID (0x000B) with DATA of 2 bytes, big-endian; a runtime that reads no HWID answers NACK unsupported. The handler is opt-in, so the Arduino Uno 12-entry handler table uses 11 entries. Status: Validated on STM32 on 2026-11-26 (value 0010 read and checked against the raw GPIOB registers over SWD). Arduino and ESP32: Planned (no HWID read) (updated 2026-12: Arduino now reads and answers HWID in source: Implemented; not re-validated on hardware; ESP32 still Planned).

REQ-PRO-009 (Must): The serial receive path recovers from UART errors (overrun, noise, framing, parity) and keeps answering commands. Status: Validated on STM32 on 2026-11-26 after the fix that clears ORE, NE, FE and PE; verified with a 2000-byte junk burst.

### Firmware requirements

REQ-FW-001 (Must): One TRT-Core source tree for all platforms, varied only by feature flags. Status: Implemented.
REQ-FW-002 (Must): Support Arduino Uno, ESP32, STM32 and the simulator. Status: Not Validated overall. STM32 Validated on 2026-11-26; Arduino and ESP32 not compiled with the current TRT-Core; simulator tests not run (no host C++ compiler).
REQ-FW-003 (Should): Modes are selected at build time and share one TRT-Core and one Base Mode; each image is TRT-Core plus Base Mode plus one Mode. Status: Validated on STM32 on 2026-11-26 (all eight Modes build with STM32CubeIDE 2.2.0 GCC 14.3.1, no warnings, about 62.7 KB of 192 KB flash). Arduino and ESP32: Planned (updated 2026-12: Arduino Base Mode is Implemented in source, not re-validated on hardware; ESP32 still Planned).
REQ-FW-004 (Should): Each Mode declares its name, reported by ACTIVE_MODE. Status: Validated on STM32 on 2026-11-26 (mode_0002_analog and mode_0012_blink reported). Arduino and ESP32 report sketch names (CLI shows NO MODE) (updated 2026-12: Arduino now reports mode_0000_base in source, not re-validated on hardware; ESP32 still reports a sketch name).
REQ-FW-005 (Must): Module drivers for each daughter-board family. Status: Planned. The module folders exist and are empty. On STM32 keypad, encoder, display_i2c, display_spi and led are placeholder Modes that run the Base Mode only.
REQ-FW-006 (Must): Module discovery by HWID and descriptor. Status: HWID read Validated on STM32 on 2026-11-26; descriptor Planned.
REQ-FW-007 (Must): Firmware identifies itself: board address, name, revision, build ID and family. Status: Validated on STM32 on 2026-11-26 (address 201, name am-modulation, firmware 0.1.0, BUILD_ID 000001). Note: BUILD_ID and firmware version are fixed in every image and not stamped per build (Planned).
REQ-FW-008 (Must): Modes are named mode_<ID 4 decimal digits>_<name>, with the Mode ID equal to the HWID code, following the frozen Mode table aligned to TRT_CHAINING_SPEC_v0.1 decision D-09 (0000 base, 0002 analog, 0003 keypad, 0004 encoder, 0005 display_i2c, 0006 display_spi, 0007 led, 0012 blink; 0001 means a self-describing module with no Mode). Status: Implemented on STM32; Validated on 2026-11-26. Arduino and ESP32: Planned (updated 2026-12: Arduino Base Mode is Implemented in source, not re-validated on hardware; ESP32 still Planned).
REQ-FW-009 (Must): The firmware reads the HWID at boot from four ID lines with three identical samples. Status: Validated on STM32 on 2026-11-26 (NUCLEO pins D3 PB3 bit 0, D4 PB5 bit 1, D5 PB4 bit 2, D6 PB10 bit 3, internal pull-downs). Gap: the read is unbounded (see RISK_REGISTER.md) (updated 2026-12: the boot read is now bounded, 50 samples on STM32 and five reads on Arduino, and a runtime HWID monitor re-reads it; no hardware test of the bounded path is recorded).
REQ-FW-010 (Should): On MISMATCH between HWID and the installed Mode the firmware runs the Base Mode instead of the wrong Mode. Status: Planned (designed, not implemented). Today a mismatched board still runs its wrong Mode.
REQ-FW-011 (Should): A status LED service shows the board state. Status: Planned (standard defined, not implemented; mode_0012_blink currently drives LD2).
REQ-FW-012 (Should): Firmware version and BUILD_ID are stamped per build. Status: Planned. The BUILD_ID formatting no longer uses iostream (flash overflow fixed on 2026-11-26).

### Host requirements

REQ-CLI-001 (Must): Discover boards on serial ports. Status: Validated against the board on COM20 (legacy image) and on COM9 with the CubeIDE firmware on 2026-11-26.
REQ-CLI-002 (Must): Read-only board queries: version, build-id, revision, name, type, id, runtime, mode (formerly active-program, kept as a hidden alias), hwid, uptime, capabilities, transport. Status: Validated on STM32 on 2026-11-26 (uptime, runtime, mode and hwid answer).
REQ-CLI-003 (Should): Listen for events. Status: Validated on STM32 on 2026-11-26 (heartbeat received).
REQ-CLI-004 (Should): Build and flash STM32 Modes separately (`trt build stm32 <mode>`, `trt flash stm32 [mode]`), and list Modes (`trt list-modes stm32`, formerly list-programs, kept as a hidden alias). The tools are found inside an STM32CubeIDE install under C:\ST when not on PATH. Status: Validated on 2026-11-26 with STM32CubeIDE 2.2.0.
REQ-CLI-005 (Should): Layered code: commands, services, protocol, transport. Status: Implemented.
REQ-CLI-006 (Should): Run on Windows, Linux and macOS with Python 3.13 or later. Status: Not Validated; only Windows used.
REQ-CLI-007 (Should): Show chain topology and modules. Status: Planned (updated 2026-12: chained boards are discovered and listed by `trt boards` with transport I2C and parent, and `trt listen-verbose` shows link frames: partly Implemented; modules and a full topology view remain Planned).
REQ-CLI-008 (Must): `trt board update <address>` reads the HWID and the installed Mode, selects mode_<HWID>_* from the STM32 project and, on mismatch, builds, flashes over SWD (verify and reset), waits for the reboot and verifies MATCH. `--check` only reports: exit 0 on MATCH, 1 otherwise, 2 if the firmware has no HWID. Status: Validated on 2026-11-26 (check reported MISMATCH with exit 1 with the Base Mode installed; update installed mode_0002_analog and verified MATCH in about 16 s, exit 0; a pre-rename image showing NO MODE was also replaced). Limits: STM32 over SWD only, no bootloader, one ST-LINK at a time.
REQ-CLI-009 (Must): `trt boards`, `trt discover` and `trt board info` show the same status: board address, name, firmware build, Mode, HWID read / expected and status (MATCH, MISMATCH, NO HWID, NO MODE). Status: Validated on 2026-11-26 (all three show 0010 / 0010 MATCH).
REQ-CLI-010 (Should): Help is layered: `trt` shows a Quick Start, `trt --help` the grouped commands and `trt help` the full reference. Simulated (mock) commands are hidden from help but stay callable. Status: Implemented (TRT-CLI 1.0.0).
REQ-CLI-011 (Must): User-facing text uses the frozen terminology: board address, Board ID, HWID and Mode. Status: Implemented.

### Hardware requirements

REQ-HW-001 (Must): Carrier with STM32G474RET6, USB-C 5 V input, 3.3 V regulator, SWD and a 16-pin board-to-board connector. Status: Implemented as schematics; the PCB is in placement; not fabricated.
REQ-HW-002 (Must): Carrier exposes I2C, SPI, three GPIO and a 4-bit HWID. Status: Implemented. The HWID read principle is Validated on the NUCLEO-L073RZ development carrier (D3 to D6) on 2026-11-26.
REQ-HW-008 (Could): The carrier carries a Board ID (ADC-based resistor divider) that selects a carrier board profile. Status: Planned.
REQ-HW-003 (Must): One daughter-board outline, connector position and hole pattern for every module. Status: Not Validated; mating geometry is TBD.
REQ-HW-004 (Should): Daughter variants for potentiometers (4 to 8) and a mechanical keypad (4 by 4). Status: Implemented as schematics; electrically unreviewed.
REQ-HW-005 (Could): Encoders, sliders, OLED, TFT and LED rings. Status: Planned.
REQ-HW-006 (Should): Fabrication and assembly at JLCPCB with standard SMD parts. Status: Planned.
REQ-HW-007 (Must): Power budget per carrier, port and module. Status: Planned. The chaining specification assumes 500 mA.

### Chaining requirements

REQ-CHN-001 (Must): The USB-attached carrier is master; chained carriers are slaves. Status: Planned (updated 2026-12: Implemented on STM32 (roles STANDALONE, MASTER, SLAVE); Arduino Uno slave side in source only; no validation record in these deliverables).
REQ-CHN-002 (Must): I2C segments, one master per segment, depth up to 3. Status: Planned (updated 2026-12: one hop is Implemented on STM32; depth up to 3 remains Planned).
REQ-CHN-003 (Must): HWID identifies the module family and a descriptor gives details. Status: Planned.
REQ-CHN-004 (Must): Frames are routed by BOARD_ID across the chain. Status: Planned (updated 2026-12: one-hop forwarding by board address (x02-x09) is Implemented on STM32; path IDs are superseded; multi-hop remains Planned).
REQ-CHN-005 (Must): CRC16 on every chain link. Status: Planned.
REQ-CHN-006 (Must): Hot-plug of modules and slave carriers. Status: Planned.
REQ-CHN-007 (Should): Power budget enforced by the master. Status: Planned.

### Non-functional requirements

REQ-NFR-001: Response time to a command. Status: TBD.
REQ-NFR-002: Heartbeat period of about one second. Status: Validated on STM32 on 2026-11-26.
REQ-NFR-003: Arduino Uno memory budget with the 12-entry handler table (11 used). Status: TBD; not measured since the handler table grew.
REQ-NFR-007: STM32 image size fits the NUCLEO-L073RZ flash. Status: Validated on 2026-11-26 (about 62.7 KB of 192 KB for every Mode).
REQ-NFR-004: USB bandwidth and power per module. Status: TBD.
REQ-NFR-005: ESD and EMC targets. Status: TBD.
REQ-NFR-006: Operating temperature and environment. Status: TBD.

### Constraints

Toolchains: PlatformIO for Arduino and ESP32, STM32CubeIDE 2.2.0 (bundled CMake, ninja, GCC 14.3.1 and STM32_Programmer_CLI) for STM32, CMake for the simulator, Python 3.13 or later for the CLI. The corporate network blocks PlatformIO downloads unless truststore is used.
Standards and regulations: TBD.

### Acceptance criteria

A new board is accepted when it starts, answers the mandatory commands, returns ERROR_UNSUPPORTED_COMMAND for the rest, and keeps running with no host. Further criteria: TBD.
Version 1.0.0 milestone acceptance (2026-11-26): met for STM32 at board address 201 (discovery, queries, HWID, ACTIVE_MODE, heartbeat, board update to MATCH, overrun recovery). Reservations kept open: REQ-PRO-006 (CRC16), REQ-FW-010 (Base Mode fallback), REQ-FW-011 (status LED), REQ-FW-012 (per-build versioning), bounded HWID read, Arduino and ESP32 Mode layout and HWID, Board ID, simulator tests, and 5 CLI tests that need a real Arduino.

### Traceability

Each requirement is to be traced to a design section in ARCHITECTURE.md, HWDD.md or SWDD.md and to a test case in TEST_PLAN.md. Trace links: TBD.

## Future Placeholders

Stakeholder list: TBD.
Performance targets: TBD.
Module catalogue requirements: TBD.
Environmental and regulatory requirements: TBD.
Manufacturing volume and cost targets: TBD.

## Appendices

Appendix A: requirement ID scheme. Placeholder.
Appendix B: traceability matrix. Placeholder.
Appendix C: glossary extensions. Placeholder.
