# System Architecture

Document ID: TRT-ARC-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone)
Owner: TBD

> Classification: ACTIVE (canonical formal document; baseline of 2026-11-26). Spanish onboarding summary: [SysDD](../02_Sistema/SysDD.md) and [Arquitectura del sistema](../02_Sistema/Arquitectura_Sistema.md). Status labels are the 2026-11-26 baseline. Labels made stale by later work (bounded HWID boot read and runtime HWID monitor, I2C chaining on STM32, Arduino Base Mode) are updated inline as "(updated 2026-12: ...)"; other later work is not reflected. Current implementation status: TRT-core `docs/platform-status.md`, `chaining.md`, `addressing.md`, `modes.md`.

## Purpose

This document describes the structure of the system, the decisions behind it and the state of each part. Detailed hardware and software design are in HWDD.md and SWDD.md. Chaining decisions are in TRT_CHAINING_SPEC_v0.1.md. The structure is reusable for other projects.

## Scope

The whole TRT system: host tool, protocol, firmware runtime, carrier board, daughter-board platform and chaining.

## Definitions

TRT, TRT-Core, TRT-CLI, carrier, daughter board, HWID, board address, Board ID, Mode, Base Mode, MATCH and MISMATCH: as in REQUIREMENTS.md (terminology frozen on 2026-11-26).
Board address: the TRT communication address carried in the frame header field BOARD_ID and given in every CLI command, for example `trt board info 201`. It is not a hardware identifier.
Board ID: the future carrier board identifier that selects a carrier board profile. Not implemented. Board ID is not HWID.
HWID: the 4-bit daughter-board family code read at boot; it determines which Mode must be installed.
Mode: firmware behaviour for one daughter-board family, named mode_<ID>_<name>, where the Mode ID equals the HWID code.
Runtime: the board-specific layer that supplies transport, clock and profile to TRT-Core.
Segment: a point-to-point I2C link between a downstream port and the one thing connected to it.

Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

REQUIREMENTS.md, HWDD.md, SWDD.md, TEST_PLAN.md, RISK_REGISTER.md, TRT_CHAINING_SPEC_v0.1.md.
TRT-core documentation: protocol-v0.1-wire-format, command-identifiers, error-model, event-system, platform-status.

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline from the repository state.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone baseline. STM32 CubeIDE board at address 201 Validated on hardware; Mode architecture, HWID query, board update workflow and frozen terminology added.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### System context

The PC runs TRT-CLI. It talks over USB serial using the TRT protocol to a board runtime. The runtime hosts the shared TRT-Core. TRT-Core drives the hardware: a carrier board and daughter modules.

Repositories: TRT-core (firmware), TRT-cli (host), TRT_HW (hardware, KiCad), trt_docs (documentation).

### Architectural principles

One TRT-Core and one protocol for every platform; platforms differ only by compile-time flags and a thin runtime layer. Status: Implemented.
The board is autonomous: the main loop never blocks and the board runs with no host. Status: Implemented in design; Not Validated on hardware. Former known exception: hwid_read() at boot was unbounded and could hang on a bouncing ID line (updated 2026-12: the STM32 boot read is now bounded at 50 samples and a runtime HWID monitor corrects a late value; no hardware validation of the bounded path is recorded).
Each firmware image is TRT-Core plus the Base Mode plus exactly one Mode. The Mode installed must match the HWID of the attached daughter board. Status: Implemented on STM32; Validated on 2026-11-26.
Commands ask for intent and do not drive hardware directly; a state machine keeps behaviour deterministic. Status: Implemented.
Capabilities are declared by the board; the host does not filter by board. Status: Implemented.
Validation order: simulator, Arduino, then ESP32 and STM32. Status: In progress.
The host is layered: commands, services, protocol, transport. Status: Implemented.

### TRT-Core

Components: frame parser and encoder, dispatcher with command registry, BoardContext (board information, capabilities, uptime clock), SystemService (all system commands, registered once), HeartbeatService, capability registry, ModuleManager and hardware interfaces (gpio, adc, dac, pwm, i2c, spi, uart, lcd, neopixel, relay, storage).
Status: Implemented. The C++ was not compiled in the current environment, so it is Not Validated.
Memory model: STL and dynamic memory on ESP32, STM32 and the simulator; static memory on Arduino Uno with a 50-byte payload buffer and a 12-entry handler table (11 used, because the HWID handler is opt-in).
Status on STM32 (2026-11-26): compiled with STM32CubeIDE 2.2.0 GCC 14.3.1 without warnings and Validated on the NUCLEO-L073RZ. Simulator tests not run (no host C++ compiler), so the simulator build remains Not Validated.

### Modes and Base Mode

Base Mode (mode ID 0000): the TRT recovery and maintenance runtime present in every image: TRT-Core, discovery, board information, version reporting, HWID reading, status reporting, heartbeat, firmware update path and diagnostics.
A Mode is the firmware behaviour for one daughter-board family, named mode_<ID 4 decimal digits>_<name>. The Mode ID equals the HWID code. The Mode concept is common to STM32, Arduino and ESP32. It replaces the earlier terms "program" and "application" (program_blink, app_0002_analog_family and similar are historical names).
Mode table (frozen, aligned to TRT_CHAINING_SPEC_v0.1 decision D-09):
0000 mode_0000_base: Base Mode, no daughter board.
0001 no mode: self-describing module; the descriptor is read.
0002 mode_0002_analog.
0003 mode_0003_keypad.
0004 mode_0004_encoder.
0005 mode_0005_display_i2c (OLED).
0006 mode_0006_display_spi (TFT).
0007 mode_0007_led (addressable LED).
0008 mode_0008_analog_read: reads A0 (STM32; reserved family in D-09, updated 2026-12).
0009 to 0011: reserved families, used today by experimental NUCLEO-L476RG modes (mode_0009_neopixel, mode_0010_digitalread, mode_0011_pwmgen). The signal generator is mode_0016_siggen: an ID outside the HWID range, built and flashed by name only.
0012 mode_0012_blink: blink and test, experimental range, never in production.
0013 mode_0013_ledctl: experimental LED control (NUCLEO-L476RG).
0014: factory test fixture.
0015: fault or invalid.
On STM32 only base, analog (500 Hz pulse train on DAC1/PA4) and blink (toggles LD2) have behaviour. Keypad, encoder, display_i2c, display_spi and led are placeholders that run the Base Mode only. Status: Implemented on STM32; base, analog and blink Validated on 2026-11-26. Arduino and ESP32: Planned (they report sketch names and have no mode layout) (updated 2026-12: the Arduino runtime now has the Base Mode (mode_0000_base) in source: Implemented; not re-validated on hardware. ESP32: still Planned).

### HWID and MATCH or MISMATCH

The firmware reads the HWID from four ID lines at boot and reports it with the HWID query 0x000B. The installed Mode is reported by ACTIVE_MODE 0x000A. The CLI compares the HWID read from hardware with the Mode ID of the installed Mode and shows "HWID 0010 / 0010 MATCH" (read / expected) or "0010 / 0000 MISMATCH". Other states: NO HWID (the firmware cannot report HWID) and NO MODE (the firmware reports no mode_<ID>_* name). Status: Implemented; Validated on STM32 on 2026-11-26. (updated 2026-12: the boot read is bounded and the HWID is also re-read while the board runs by a monitor (STM32 and Arduino source; a change is accepted after 3 identical samples, about 300 ms); TRT-core hwid-and-firmware-update.md records the STM32 monitor as validated on the NUCLEO; the Arduino one is Implemented in source and not re-validated on hardware)
Today a mismatched board still runs its wrong Mode. The Base Mode fallback (do not run the Mode on mismatch) is designed; Planned.

### Protocol version 0.1

The wire format is frozen and unchanged. A frame has SYNC 0xAA55, VERSION 0x01, FLAGS, BOARD_ID, SEQ_ID, COMMAND, LENGTH, PAYLOAD and CRC16, with 14 bytes of overhead, big-endian. The field BOARD_ID keeps its name; it carries the board address (for example 101, 201, 301 or 2).
Commands: 0x0001 PING, 0x0002 FW_VERSION, 0x0003 BOARD_VERSION, 0x0004 INFO, 0x0005 STATUS, 0x0006 CAPABILITIES, 0x0007 BUILD_ID.
Extensions: 0x0008 UPTIME, 0x0009 RUNTIME, 0x000A ACTIVE_MODE (formerly ACTIVE_PROGRAM; same ID and payload, the ASCII Mode name), 0x000B HWID (DATA 2 bytes big-endian; NACK unsupported if the runtime reads no HWID; opt-in handler), and INFO field 0x06 (family). Status: Validated on STM32 on 2026-11-26.
Responses: 0x8001 ACK, 0x8002 NACK, 0x8003 DATA.
Events: 0x9001 HEARTBEAT with FLAGS 0x02, about once per second, board to host only. It proves that the firmware, the TRT-Core loop and the board-to-PC link are alive; it does not prove that the board receives commands. Status: Validated on STM32 on 2026-11-26.
Errors: 0x0001 to 0x0006.
CRC: the field is present and holds 0x0000; it is not computed or validated. The algorithm is Planned.

### Platforms

Arduino Uno, board address 101: Implemented. Validated at an earlier milestone (2026-09-08), before the shared refactor; now Not Validated. Renamed in code (active_program to active_mode) but not compiled since the HWID, ACTIVE_MODE and BUILD_ID changes; no HWID read and no Mode layout (reports a sketch name, so the CLI shows NO MODE). (updated 2026-12: the current Uno runtime (Base Mode, bounded HWID read and monitor, I2C chaining slave side) is Implemented in source; not re-validated on hardware, no re-validation is recorded. The "no HWID read / no Mode layout" text above describes the 2026-11-26 baseline)
ESP32, board address 301: Implemented. Not Validated; no hardware run recorded. Same rename and the same limits as the Arduino runtime. (updated 2026-12: still no Modes, no HWID and no I2C chaining; `trt build` / `trt flash` do not support ESP32)
STM32 with CubeIDE and Modes, board address 201 (name am-modulation, firmware 0.1.0, BUILD_ID 000001 fixed in every image): Implemented. Validated on 2026-11-26 on a NUCLEO-L073RZ on COM9: all eight Modes build, HWID is read, ACTIVE_MODE, HWID, UPTIME, RUNTIME and heartbeat answer, and the board update workflow reaches MATCH.
STM32 with PlatformIO (legacy), board address 2: Implemented. Historical; the legacy image (build 000000) on the NUCLEO was replaced by the CubeIDE firmware on 2026-11-26 through a one-time bootstrap.
STM32 NUCLEO-L476RG (updated 2026-12): supported with the same project and runtime through `--board nucleo-l476rg` profiles in `trt build stm32` / `trt flash stm32`; Implemented; it can act as chain master or slave (TRT-core chaining.md). No hardware validation record in these deliverables.
Simulator: Implemented. Not Validated in the current environment.
RP2040: Planned.

### Hardware architecture

Carrier board: STM32G474RET6, USB-C power, 3.3 V regulator, SWD, I2C1 with switchable pull-ups, SPI1, three GPIO, 4-bit HWID and a 16-pin connector. Status: Implemented as schematics; not fabricated.
Daughter-board platform: a common core (connector, power, HWID, bus) plus variant sheets. First variants: potentiometers and a mechanical keypad. Status: Implemented as a KiCad skeleton; Not Validated.
Development carrier: until the TRT carrier is built, the NUCLEO-L073RZ acts as the development carrier. HWID is read on D3 (PB3, bit 0), D4 (PB5, bit 1), D5 (PB4, bit 2) and D6 (PB10, bit 3) with internal pull-downs. On the future TRT carrier the HWID lines are PC0 to PC3 on the board-to-board connector with 10 kOhm pull-downs; an absent module reads 0000. Status: Validated on 2026-11-26 with HWID 0010 wired.
Board ID (carrier identifier, expected as ADC-based resistor-divider identification): Planned; not implemented.

### Chaining architecture (summary)

The USB-attached carrier is the master. Other carriers are slaves. Each link is a point-to-point I2C segment with one master. A slave looks like a self-describing module to its upstream. Frames are routed by BOARD_ID, with path IDs for slave nodes. Status: Planned (updated 2026-12: roles, I2C segments, address assignment (CHAIN_ASSIGN_ID 0x0020, CHAIN_TOPOLOGY 0x0021) and one-hop forwarding of host commands, BEAT and link diagnostics (event CHAIN_LINK 0x9004; 0x9002 and 0x9003 are reserved, not sent) are Implemented on STM32 (NUCLEO-L073RZ and L476RG; Arduino Uno slave side in source only). Path IDs are superseded by the address model x01 standalone / x02-x09 chained. Multi-hop, CRC16 and firmware update over the chain remain Planned). Full detail is in TRT_CHAINING_SPEC_v0.1.md.

### Host architecture

Layers: commands (Typer), services (discovery, board query, build, flash, modes, board update), protocol (v01) and transport (serial). Discovery uses two probes: PING plus INFO, then BOARD_VERSION, FW_VERSION, CAPABILITIES and BUILD_ID for older boards. Status: Implemented; Validated on the host and against the NUCLEO-L073RZ on COM9 (2026-11-26).
TRT-CLI version 1.0.0. `trt boards`, `trt discover` and `trt board info` show the same status: board address, name, firmware build, Mode, HWID read / expected and status (MATCH, MISMATCH, NO HWID, NO MODE).
Board update: `trt board update <address>` reads the HWID and the installed Mode, selects mode_<HWID>_* from the STM32 project and, on mismatch, builds, flashes over SWD (STM32_Programmer_CLI with verify and reset), waits for the reboot and verifies MATCH. `--check` only reports (exit 0 on MATCH, 1 otherwise, 2 if the firmware has no HWID). Status: Validated on 2026-11-26 (MISMATCH to MATCH in about 16 s). Limits: STM32 over SWD only, no bootloader, one ST-LINK at a time.
Help: `trt` shows a Quick Start, `trt --help` the grouped commands and `trt help` the full reference. The simulated command groups (lcd, led, protocol and the board gpio, pwm, adc, dac, i2c, spi, debug, modules, reset, reboot and status commands) are hidden from help but still callable.

### Build and deployment

Arduino and ESP32: tools/upload.py builds an isolated PlatformIO project and uploads it. Implemented; ESP32 Not Validated. (updated 2026-12: `trt build arduino` and `trt flash arduino uno` exist; ESP32 has no `trt build` / `trt flash` support)
STM32 Modes: trt build stm32 <mode> (CMake, ninja and arm-none-eabi-gcc), trt flash stm32 [mode] (STM32CubeProgrammer), trt list-modes stm32. The tools are found inside an STM32CubeIDE install under C:\ST when not on PATH. All eight Modes build at about 62.7 KB of 192 KB flash. Implemented; Validated on 2026-11-26.
Versioning: firmware version and BUILD_ID are fixed (0.1.0 and 000001) and not stamped per build. Planned.
Legacy STM32: pio run and trt flash stm32 --platformio. Implemented.
Simulator and tests: CMake. Implemented; not run in the current environment.

### Decision log

Decisions 1 to 11 are inherited from the earlier documentation: autonomous board, intent-based commands, frozen frame, no peripheral commands in version 0.1, board-declared capabilities, validation order, one TRT-Core with flags, CubeIDE builds with TRT-Core as a library, isolated upload projects, layered CLI, and option bytes for PB8 and BOOT0. Dates: TBD.
Decision 12: SystemService registers all system commands once (October 2026).
Decision 13: one STM32 project with selectable applications (October 2026).
Decision 14: daughter boards reuse the carrier 16-pin interface and 4-bit HWID (October 2026).
Decision 15: chaining by I2C segments with path IDs (October 2026, proposed). (updated 2026-12: I2C segments are implemented; path IDs are superseded by the address model, see TRT-core addressing.md)
Decision 16: Modes replace programs and applications. Each image is TRT-Core plus the Base Mode plus one Mode named mode_<ID>_<name>, with the Mode ID equal to the HWID code and the Mode table aligned 1:1 to the D-09 family codes. Common to STM32, Arduino and ESP32 (2026-11-26).
Decision 17: frozen terminology. Board address is the communication address (protocol field BOARD_ID); Board ID is the future carrier identifier; HWID is the daughter-board family code; Mode is the firmware behaviour for one family. Board ID is not HWID (2026-11-26).
Decision 18: HWID is exposed by the query 0x000B and ACTIVE_PROGRAM is renamed ACTIVE_MODE with the same ID and payload; the CLI compares them and shows MATCH or MISMATCH (2026-11-26).
Decision 19: `trt board update` is the supported way to install the Mode that matches the HWID; on STM32 it builds and flashes over SWD (2026-11-26).
Decision 20: the current state is the Version 1.0.0 milestone, the first validated TRT platform milestone (tags v1.0.0-milestone proposed for TRT-Core, TRT-CLI and TRT-DOCS). It does not claim that every feature is complete (2026-11-26).

### Quality attributes

Portability: Implemented. Determinism: Implemented. Testability: partly, see TEST_PLAN.md. Maintainability: known debt, the byte-to-frame state machine is copied in four runtimes. Safety and security: TBD.

### Known gaps

Closed on 2026-11-26: the STM32 C++ build compiles and heartbeat is observed on hardware.
Open reservations at the Version 1.0.0 milestone: Base Mode fallback on mismatch not implemented; hwid_read() is unbounded (updated 2026-12: bounded at 50 samples on STM32 and five reads on Arduino, plus a runtime monitor; not hardware-validated); status LED standard defined but not implemented (and mode_0012_blink drives LD2); Arduino and ESP32 not compiled or validated with the current TRT-Core and without Mode layout or HWID (updated 2026-12: Arduino Base Mode and HWID are now Implemented in source, not re-validated; ESP32 unchanged); CRC16 not computed or validated; firmware version and BUILD_ID not stamped per build; update only for STM32 over SWD; Board ID not implemented; TRT-Core simulator tests not run; 5 CLI tests need real hardware.
Other gaps: no module drivers, no chaining, mating geometry open (updated 2026-12: chaining is implemented on STM32 for one hop; multi-hop is not).

## Future Placeholders

Performance targets: TBD.
Security model: TBD.
Firmware update strategy: STM32 over SWD is Implemented (`trt board update`); bootloader-based and Arduino or ESP32 update: TBD.
Module catalogue: TBD.
Enclosure and mechanical interface: TBD.

## Appendices

Appendix A: block diagrams. Placeholder.
Appendix B: interface definitions. Placeholder.
Appendix C: decision records. Placeholder.
