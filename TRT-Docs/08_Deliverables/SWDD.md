# Software Design Description

Document ID: TRT-SWD-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone)
Owner: TBD

> Classification: ACTIVE (canonical formal document; baseline of 2026-11-26). Spanish onboarding summary: [SWDD](../04_Software/SWDD.md). Status labels are the 2026-11-26 baseline. Labels made stale by later work (bounded HWID boot read and runtime HWID monitor, I2C chaining on STM32, Arduino Base Mode) are updated inline as "(updated 2026-12: ...)"; other later work is not reflected. Current implementation status: TRT-core `docs/platform-status.md`, `chaining.md`, `addressing.md`, `modes.md`.

## Purpose

This document describes the software design: components, interfaces, build and verification. It is a reusable template for software projects, filled in for TRT.

## Scope

Firmware (TRT-Core and board runtimes) and the host tool (TRT-CLI). Hardware is in HWDD.md.

## Definitions

TRT-Core, runtime, TRT-CLI: as in ARCHITECTURE.md.
SystemService: the shared service that implements the system commands.
HeartbeatService: the service that emits periodic events.
Board address, Board ID, HWID, Mode, Base Mode, MATCH and MISMATCH: as in REQUIREMENTS.md (frozen terminology). The protocol field BOARD_ID carries the board address.
Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

ARCHITECTURE.md, REQUIREMENTS.md, TEST_PLAN.md, TRT_CHAINING_SPEC_v0.1.md.
TRT-core documentation and TRT-cli documentation (cli-reference).

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline from the repository state.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone. STM32 Mode framework, HWID query, board update, status display, help redesign and the three defect fixes; STM32 software Validated on hardware.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### Software status

Frame parser and encoder: Implemented; Validated on STM32 hardware on 2026-11-26. Simulator tests not run (no host C++ compiler).
Dispatcher and command registry (12-entry table on Uno, 11 used because the HWID handler is opt-in): Implemented; Validated on STM32 on 2026-11-26; Uno Not Validated.
SystemService with PING, FW_VERSION, BOARD_VERSION, INFO, STATUS, CAPABILITIES, BUILD_ID, UPTIME, RUNTIME, ACTIVE_MODE (formerly ACTIVE_PROGRAM) and HWID (opt-in): Implemented; Validated on STM32 on 2026-11-26.
HeartbeatService: Implemented; Validated on STM32 on 2026-11-26 (about once per second).
Arduino runtime: Implemented; validated at an earlier milestone (2026-09-08), before the refactor. Renamed in code (active_program to active_mode) but not compiled since the HWID, ACTIVE_MODE and BUILD_ID changes; no HWID read and no Mode layout. Not Validated. (updated 2026-12: the current Arduino runtime has the Base Mode, a bounded HWID read, a runtime HWID monitor and the I2C chaining slave side: Implemented in source; not re-validated on hardware)
ESP32 runtime: Implemented; same rename and limits as Arduino. Not Validated. (updated 2026-12: still no Modes, no HWID, no I2C chaining; no `trt build` / `trt flash` support for ESP32)
STM32 CubeIDE runtime and Mode launcher: Implemented; Validated on the NUCLEO-L073RZ on COM9 on 2026-11-26.
STM32 PlatformIO runtime (legacy, address 2): Implemented; historical. The legacy image on the NUCLEO was replaced by the CubeIDE firmware on 2026-11-26.
Simulator: Implemented; Not Validated in the current environment.
Module drivers: Planned; the folders are empty.
Chaining (link layer, routing, discovery): Planned at the baseline (updated 2026-12: link layer over I2C (link address 0x10), roles, address assignment and discovery (CHAIN_ASSIGN_ID 0x0020, CHAIN_TOPOLOGY 0x0021) and one-hop forwarding with BEAT and CHAIN_LINK diagnostics are Implemented on STM32 (NUCLEO-L073RZ and L476RG); Arduino Uno slave side in source only; multi-hop routing Planned).
TRT-CLI version 1.0.0: Implemented. 135 pytest tests: 130 pass; 5 in tests/test_cli.py fail because they need a real Arduino at address 101 (known limitation). Validated on the host and against STM32 hardware.

### TRT-Core design

Protocol (core/protocol): frame, parser, encoder and identifiers.
Dispatcher (core/dispatcher): command registry, a function-pointer table on Uno.
Board context (core/board): board information (name, revision, firmware version, build ID, family, active Mode, optional HWID), capabilities and an uptime clock. BUILD_ID is formatted manually; std::ostringstream was removed because it pulled about 140 KB of iostream and locale code.
Services (core/services): SystemService and HeartbeatService.
Capabilities (core/capabilities): capability identifiers and registry.
Modules (modules): module interface and ModuleManager. The family folders relay, lcd, neopixel, dac, analog_io and digital_io are empty.
Interfaces (interfaces): gpio, adc, dac, pwm, i2c (a write and read interface only), spi, uart, lcd, neopixel, relay and storage.
Simulator (simulator): a software board used by protocol tests.
Feature flags: TRT_HAS_STL, TRT_HAS_DYNAMIC_MEMORY, TRT_HAS_MODULES and TRT_MAX_FRAME_SIZE.

### Board runtimes

Each runtime supplies a UART transport, a millisecond clock, the board profile, capability registration, and the entry points trt_runtime_setup and trt_runtime_poll.
Arduino Uno, board address 101: static memory with a 50-byte payload buffer. Reports a sketch name, so the CLI shows NO MODE; no HWID read (updated 2026-12: now Base Mode and a bounded HWID read, Implemented in source; not re-validated on hardware).
ESP32, board address 301: reports the sketch name esp32_discovery, so the CLI shows NO MODE; no HWID read.
STM32 CubeIDE, board address 201 (name am-modulation, firmware 0.1.0, BUILD_ID 000001 fixed in every image): SysTick, HSI16 and USART2 on PA2 and PA3. The USART2 receive() clears ORE, NE, FE and PE, so an overrun no longer locks the receive path (before the fix the board kept sending heartbeats but answered nothing). Validated on 2026-11-26 with a 2000-byte junk burst.
STM32 PlatformIO, board address 2 (legacy): GPIO, DAC and LED capabilities; STATUS reports WARNING on overflow.
Known debt: the byte-to-frame state machine is copied in four runtimes, and boards/arduino/mega is an unused older copy.

### Commands

Identifiers and replies are in ARCHITECTURE.md. Unsupported commands return NACK with ERROR_UNSUPPORTED_COMMAND. UPTIME needs a clock, ACTIVE_MODE (0x000A, formerly ACTIVE_PROGRAM, same ID and payload) needs a declared Mode name, and HWID (0x000B, DATA 2 bytes big-endian) needs a runtime that reads HWID; otherwise they report unsupported. The HWID handler is opt-in. CRC16 is still sent as 0x0000 and not validated.

### STM32 Mode framework

One CubeIDE CMake project (TRT-stm32/am modulation) holds all Modes and one TRT-Core. Each image is TRT-Core plus the Base Mode plus one Mode.
Sources/modes/mode_<ID>_<name>.c: one file per Mode.
mode.h: the Mode contract: mode_name, mode_init and mode_loop.
mode_selector.h: the ACTIVE_MODE macro selects the Mode at build time.
mode_launcher.c: reads the HWID, starts TRT-Core (trt_runtime_setup), calls mode_init, and in the loop calls trt_runtime_poll and mode_loop.
hwid.c: reads D3 = PB3 (bit 0), D4 = PB5 (bit 1), D5 = PB4 (bit 2) and D6 = PB10 (bit 3) with internal pull-downs and accepts a value after three identical samples. On the future TRT carrier the HWID lines are PC0 to PC3 on the board-to-board connector. The read loop is bounded (updated 2026-12: at most 50 samples; if the line is still unstable the last sample is used and the runtime HWID monitor, sampling every 100 ms, corrects it; previously a bouncing ID line could hang the boot). The bounded path itself has no recorded hardware test.
Modes: mode_0000_base, mode_0002_analog (500 Hz pulse train on DAC1/PA4), mode_0003_keypad, mode_0004_encoder, mode_0005_display_i2c, mode_0006_display_spi, mode_0007_led and mode_0012_blink (toggles LD2). Keypad, encoder, display_i2c, display_spi and led are placeholders that run the Base Mode only. The Mode IDs follow TRT_CHAINING_SPEC_v0.1 decision D-09.
Historical names: program_blink, program_pulse_train, program_idle, app_launcher.c, app_selector.h and app_0002_analog_family were replaced by the Mode names above.
Base Mode fallback on MISMATCH (do not run the Mode when the HWID differs): designed, Planned. Today a mismatched board runs its wrong Mode.
Status LED service: standard defined, Planned; mode_0012_blink drives LD2.
Status: Implemented; Validated on 2026-11-26. All eight Modes build with STM32CubeIDE 2.2.0 GCC 14.3.1, no warnings, about 62.7 KB of 192 KB flash. Blink verified by sampling LD2 (PA5) over SWD; analog verified by the DAC1 data register alternating 0xFFF and 0x000; HWID verified against the raw GPIOB registers over SWD.

### Build and flash

Artifacts: artifacts/<mode>/<mode>.elf and artifacts/latest.json.
STM32 needs cmake, ninja, arm-none-eabi-gcc and STM32_Programmer_CLI. When they are not on PATH, TRT-CLI finds them inside an STM32CubeIDE install under C:\ST. The CMake linker script path is resolved relative to the build directory (it previously resolved only from Debug/). Arduino and ESP32 need PlatformIO and truststore on the corporate network.
Bootstrap of a board with a legacy image: trt build stm32 mode_0000_base, trt flash stm32, trt discover. After that, `trt board update` keeps the Mode aligned with the HWID.
Versioning: firmware version 0.1.0 and BUILD_ID 000001 are fixed in every image; per-build stamping is Planned.

### Host design

TRT-CLI version 1.0.0.
Commands: discover, boards, board (info, hwid, mode, update [--check], listen and the queries id, name, type, revision, version, build-id, runtime, uptime, transport, capabilities), listen, list-modes stm32, build stm32 <mode>, flash stm32 [mode], stm32 test, help, version and update (updates the CLI itself). Hidden aliases: list-programs and board active-program.
Hidden simulated (mock) commands, still callable: lcd, led, protocol, and board gpio, pwm, adc, dac, i2c, spi, debug, modules, reset, reboot and status.
Help: `trt` shows a Quick Start, `trt --help` the grouped commands and `trt help` the full reference.
Services: discovery, board service (resolve_serial_connection), BoardQueryService, build and flash helpers, Mode listing and board update.
Status display: `trt boards`, `trt discover` and `trt board info` show the same fields: board address, name, firmware build, Mode, HWID read / expected and status. The status is MATCH or MISMATCH from comparing the HWID with the Mode ID of the installed Mode, NO HWID when the firmware cannot report HWID, and NO MODE when the firmware reports no mode_<ID>_* name. HWID is shown as the pin pattern bit3..bit0, for example 0010.
Board update: `trt board update <address>` reads HWID and the installed Mode, selects mode_<HWID>_* from the STM32 project and, on mismatch, builds, flashes over SWD with verify and reset, waits for the reboot and verifies MATCH. `--check` only reports: exit 0 on MATCH, 1 otherwise, 2 if the firmware has no HWID. Limits: STM32 over SWD only, no bootloader, one ST-LINK at a time.
Protocol: protocol/v01.py, including INFO decoding, the family field, ACTIVE_MODE and HWID.
Transport: SerialTransport.
The transport query is answered by the host. Unsupported replies exit with code 2.

### Planned software

Chain link layer, TRT frames over I2C with registers at address 0x10. Planned (updated 2026-12: Implemented on STM32; Arduino Uno slave side in source only).
Routing by path ID and forwarding. Planned (updated 2026-12: path IDs are superseded by the board-address model x01 / x02-x09; one-hop forwarding is Implemented on STM32; multi-hop Planned).
Port state machine for hot-plug. Planned.
Descriptor reader. Planned. (HWID read is Implemented on STM32.)
Base Mode fallback on MISMATCH and bounded HWID read. Planned (updated 2026-12: the bounded HWID read and a runtime HWID monitor are Implemented on STM32 and in Arduino source; the Base Mode fallback on MISMATCH is still Planned).
Status LED service. Planned.
Shared Mode-ID header in TRT-Core. Planned.
Mode architecture and HWID read for Arduino and ESP32. Planned (updated 2026-12: Arduino Base Mode and HWID read are Implemented in source, not re-validated on hardware; ESP32 still Planned).
Per-build firmware version and BUILD_ID stamping. Planned.
Family drivers for analog, matrix, encoder, display and LED modules. Planned.
CRC16 CCITT-FALSE in parser and encoder, plus a CRC_VALID flag. Planned.
New commands 0x0020 to 0x0022, events 0x9002 and 0x9003, errors 0x0010 to 0x0016. Planned (updated 2026-12: commands 0x0020 CHAIN_ASSIGN_ID and 0x0021 CHAIN_TOPOLOGY and the diagnostics event 0x9004 CHAIN_LINK are Implemented; 0x9002 and 0x9003 are reserved and not sent; 0x0022 and the new error IDs are not implemented).
CLI topology view. Planned (updated 2026-12: chained boards are discovered through CHAIN_TOPOLOGY and listed by `trt boards` with transport I2C and parent, and `trt listen-verbose` shows link frames; a full topology view with modules remains Planned).
Removal of the runtime duplication. Planned, optional.

### Configuration management

Repositories on GitHub under AntonioTRT. build_registry.csv records builds. Baseline: Version 1.0.0 milestone (2026-11-26); tags v1.0.0-milestone proposed for TRT-Core, TRT-CLI and TRT-DOCS. Branching and release rules: TBD. Coding standard and static analysis: TBD.

## Future Placeholders

Continuous integration: TBD.
Logging and diagnostics: TBD.
Firmware update: STM32 over SWD Implemented (`trt board update`); bootloader and Arduino or ESP32 update TBD.
Security: TBD.
Memory budget on Arduino Uno: TBD.

## Appendices

Appendix A: class and module diagrams. Placeholder.
Appendix B: command reference. Placeholder.
Appendix C: build instructions. Placeholder.
