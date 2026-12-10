# Roadmap

Document ID: TRT-ROD-001
Version: 1.0
Date: 2026-11-26
Status: Baseline (Version 1.0.0 milestone)
Owner: TBD

> Classification: ACTIVE (canonical formal document; baseline of 2026-11-26). Spanish onboarding summary: [Roadmap](../01_Proyecto/Roadmap.md). Status labels are the 2026-11-26 baseline. Labels made stale by later work (bounded HWID boot read and runtime HWID monitor, I2C chaining on STM32, Arduino Base Mode) are updated inline as "(updated 2026-12: ...)"; other later work is not reflected. Current implementation status: TRT-core `docs/platform-status.md`, `chaining.md`, `addressing.md`, `modes.md`.

## Purpose

This document gives the plan: where the project is, the phases, the milestones, the near-term plan and the stopping points. It is a reusable template for project planning, filled in for TRT.

## Scope

All work needed to reach a working modular TRT hardware platform: STM32 carrier, USB master, chained slave mode, magnetic board-to-board connectors, I2C between boards, and daughter modules identified by HWID.

## Definitions

Milestone: a point with an objective pass condition.
Gate: a check that must pass before the next phase starts.
Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

REQUIREMENTS.md, ARCHITECTURE.md, TEST_PLAN.md, RISK_REGISTER.md, TRT_CHAINING_SPEC_v0.1.md.

## Revision History

Revision 0.1, 2026-10-30, TRT project: baseline.
Revision 1.0, 2026-11-26, TRT project: M1 done; Version 1.0.0 milestone recorded; next development phase added.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### Current state

As of 2026-11-26 the project is at the Version 1.0.0 milestone: the first validated TRT platform milestone. It does not claim that every feature is complete.
Protocol version 0.1, discovery, query commands (including ACTIVE_MODE, formerly ACTIVE_PROGRAM, and HWID 0x000B) and heartbeat: Implemented; Validated on the host and on STM32 hardware (NUCLEO-L073RZ, board address 201, COM9).
STM32 Mode workspace (eight Modes, mode_<ID>_<name>, aligned to D-09), HWID read, build, flash and `trt board update`: Implemented; Validated on 2026-11-26.
TRT-CLI 1.0.0 with MATCH or MISMATCH status display and the redesigned help: Implemented; 130 of 135 tests pass (5 need a real Arduino).
Arduino and ESP32 runtimes: Implemented; Not Validated since the shared refactor; no Mode layout and no HWID. (updated 2026-12: the Arduino runtime now has the Base Mode and HWID in source, Implemented; not re-validated on hardware. ESP32 unchanged. NUCLEO-L476RG is also supported through `--board` profiles)
Carrier board: schematics done, PCB in placement.
Daughter board: KiCad skeleton with two variants, layout not started.
Chaining: specification drafted, nothing implemented (updated 2026-12: roles, I2C segments, address assignment and a one-hop command, BEAT and link-diagnostics subset are Implemented on STM32 (NUCLEO-L073RZ and L476RG); Arduino Uno slave side in source only; multi-hop, CRC16 and update over the chain remain Planned).
Documentation baseline: created.

### Phase history

Core and simulator: parser, encoder, dispatcher and services. Implemented.
Arduino: the Uno answered through the CLI on 2026-09-08. Validated before the refactor.
Cross-platform alignment and query commands: TRT-core commits 8865ee1 and b0891c4, TRT-cli commits 501494f and f7182f7. Implemented.
Daughter-board KiCad skeleton: in TRT_HW, uncommitted when this document was written. Implemented.
Chaining specification and documentation baseline: Implemented.
Modes, HWID and board update (November 2026): programs renamed to Modes aligned to D-09, HWID query 0x000B, ACTIVE_MODE, `trt board update`, frozen terminology (board address, Board ID, HWID, Mode), help redesign. Validated on STM32 on 2026-11-26.
STM32 hardware validation (2026-11-26): toolchain available through STM32CubeIDE 2.2.0; legacy image replaced by the CubeIDE firmware; three defects fixed (USART2 overrun lock-up, CMake linker script path, BUILD_ID iostream flash overflow). Validated.
Version 1.0.0 milestone (2026-11-26): baseline of TRT-Core, TRT-CLI and TRT-DOCS; tags v1.0.0-milestone proposed.

### Milestones

M0, documentation and chaining approval. Done when the approval sections are signed and open decisions O-01 to O-04 and O-12 are settled. Planned.
M1, firmware proven on the Nucleo. Done when a Mode is built and flashed, and discovery, queries and heartbeat are seen on the board. (Originally defined with program_blink on COM20; program_blink is now mode_0012_blink.) Done on 2026-11-26 on COM9: mode_0002_analog installed by `trt board update` and mode_0012_blink verified, with discovery, queries, HWID and heartbeat seen. Validated.
M1.5, Version 1.0.0 milestone. Done when the STM32 board shows HWID MATCH after `trt board update` and the documentation baseline is updated. Done on 2026-11-26. Validated. Reservations: see "Reservations at the Version 1.0.0 milestone".
M2, platforms re-checked. Done when Uno and ESP32 are rebuilt with the Mode architecture and HWID, Uno memory is measured and the C++ simulator tests pass. Planned (updated 2026-12: Uno Base Mode and HWID exist in source; no rebuild, memory measurement or hardware re-validation is recorded; ESP32 not started).
M3, carrier PCB ready. Done when the connector change is decided, layout is complete, design rules pass and the order is placed. Planned.
M4, two-board I2C. Done when a master and a slave carrier exchange PING and INFO over I2C and the CLI queries the slave. Planned (updated 2026-12: Implemented on STM32 NUCLEO boards per TRT-core chaining.md; the gate is not recorded as closed in this roadmap and no test record is in these deliverables).
M5, first module. Done when a module is detected by HWID, its descriptor is read and its events reach the CLI. Planned.
M6, magnetic connector validated. Done when contact bounce and hot-plug are tested on the real connector. Planned.
M7, module set. Done when an encoder, slider or LED ring works on the same contract. Planned.

### Reservations at the Version 1.0.0 milestone

Base Mode fallback on mismatch: not implemented.
hwid_read() is unbounded: a bouncing ID line could hang the boot (updated 2026-12: now bounded at 50 samples on STM32 and five reads on Arduino, plus a runtime HWID monitor; not hardware-validated).
Status LED standard: defined, not implemented; mode_0012_blink drives LD2.
Arduino and ESP32: not compiled or validated with the current TRT-Core; no Mode layout and no HWID (updated 2026-12: Arduino Base Mode and HWID are Implemented in source, not re-validated; ESP32 unchanged).
CRC16: not computed or validated.
Firmware version and BUILD_ID: not stamped per build.
Update: STM32 over SWD only; no bootloader; one ST-LINK at a time.
Board ID (carrier): not implemented.
TRT-Core simulator tests: not run (no host C++ compiler).
5 CLI tests need real hardware (Arduino at address 101).

### Next development phase

1. Base Mode fallback on mismatch and a bounded HWID read. Planned (updated 2026-12: the bounded read is Implemented on STM32 and Arduino; the Base Mode fallback is still Planned).
2. Status LED service. Planned.
3. Shared Mode-ID header in TRT-Core. Planned.
4. Arduino Mode architecture (Mode layout, HWID read, ACTIVE_MODE). Planned. Gate M2 (updated 2026-12: Base Mode and HWID read Implemented in source; not re-validated on hardware, so the gate stays open).
5. ESP32 Mode architecture. Planned. Gate M2.
6. Carrier board hardware: PCB layout and bring-up. Planned. Gate M3.
7. Daughter board ecosystem: descriptor and families per D-09. Planned. Gate M5.
8. CRC16 and per-build versioning, required before a formal release. Planned.

### Thirty-day plan

Week 1 (done on 2026-11-26): toolchain available, firmware compiled, defects fixed, Mode flashed and the board validation procedure run on COM9. Gate M1 passed.
Week 2: re-run the simulator tests, rebuild Uno and ESP32, settle the open decisions and approve the chaining specification. Gates M0 and M2.
Week 3: update the carrier connector and schematic if needed and start carrier layout. Gate: carrier decision recorded.
Week 4: build the I2C link layer on two Nucleo boards with jumper wires, without a new PCB. Gate: the link works at 100 kHz.

### Ninety-day plan

Days 31 to 45: frame forwarding, path ID routing, CRC16 in parser and encoder, and a CLI topology view. Gate M4.
Days 46 to 60: descriptor, port state machine, and the carrier PCB ordered. (HWID read on STM32 is already Validated.)
Days 61 to 75: first module (keypad or potentiometers): layout, order and bring-up. Gate M5.
Days 76 to 90: magnetic connector tests, hot-plug validation and the start of the next module. Gate M6.

### Stopping points

After week 1: if the firmware does not run on the Nucleo, fix that before any new feature. Passed on 2026-11-26.
Before a formal release (beyond the Version 1.0.0 milestone): CRC16 and per-build versioning are implemented, and the Base Mode fallback is in place.
Before layout: the chaining decisions are signed.
After M4: modules do not start until chained queries are stable, including forced disconnects.
After M6: if bounce or hot-plug breaks the bus, fix the hardware before more firmware.
After M5: the first module should need no change outside its driver; if it does, fix the contract first.

### Dependencies

Toolchain and instrument availability, connector part selection, fabrication lead time (TBD), and the owner decisions listed in the chaining specification.

### Not planned for now

More query commands, RP2040 support, merging the two STM32 runtimes, and removing the frame parser duplication (only if framing changes).

## Future Placeholders

Team, dates, effort and budget: TBD.
Release plan and versioning: Version 1.0.0 milestone reached on 2026-11-26 (tags v1.0.0-milestone proposed); formal release plan TBD.
Manufacturing ramp: TBD.
Certification plan: TBD.

## Appendices

Appendix A: detailed schedule. Placeholder.
Appendix B: dependency map. Placeholder.
Appendix C: resource plan. Placeholder.
