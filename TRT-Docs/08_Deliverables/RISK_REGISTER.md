# Risk Register

Document ID: TRT-RSK-001
Version: 1.0
Date: 2026-11-26
Status: Living document. Review at every milestone.
Owner: TBD

> Classification: ACTIVE (canonical living register). Spanish onboarding summary: [Riesgos](../07_Gestion/Riesgos.md). Status of RSK-022 and RSK-025 was updated in 2026-12 for later work (bounded HWID read, Arduino Base Mode in source); other statuses are the 2026-11-26 review and are due for the next milestone review.

## Purpose

This document lists project risks with their rating, mitigation and status. It is a reusable template for any project, filled in for TRT.

## Scope

Technical, environmental, documentation, compliance and project risks for TRT.

## Definitions

Likelihood and impact are each rated from 1 (low) to 5 (high). Score is likelihood times impact. A score of 15 or more is high and needs an owner and a dated action. A score from 8 to 14 is medium. Below 8 is low.
Risk status: Open, Mitigating, Accepted, Closed.
Status markings: Implemented, Validated, Not Validated, Planned, TBD.

## References

ROADMAP.md, TEST_PLAN.md, TRT_CHAINING_SPEC_v0.1.md, CHANGE_DESIGN_REVISION.md.

## Revision History

Revision 0.1, 2026-10-30, TRT project: initial register from the reviews to date.
Revision 1.0, 2026-11-26, TRT project: Version 1.0.0 milestone review. Status updates from the STM32 hardware validation; new risks RSK-022 to RSK-026.

## Approval

Author, reviewer, approver: names, signatures and dates TBD.

## Main Content

### How to add a risk

Give an ID in the form RSK-NNN, a description, the area, likelihood, impact, score, mitigation, owner and status. Record changes in the review log.

### Register

RSK-001. Firmware changes were never compiled or run, so build errors may be hidden. Area: firmware. Likelihood 4, impact 4, score 16. Mitigation: install toolchains, compile all platforms and run the simulator tests (milestones M1 and M2). Owner TBD. Mitigating (2026-11-26: STM32 compiled and validated, three defects found and fixed; Arduino, ESP32 and the simulator still not compiled).

RSK-002. No toolchain on the development machine blocks build, flash and validation. Area: environment. Likelihood 5, impact 4, score 20. Mitigation: install CMake, arm-none-eabi-gcc, ninja and STM32CubeProgrammer, or use another machine. Owner TBD. Closed (resolved 2026-11-26: STM32CubeIDE 2.2.0 bundled tools are used; TRT-CLI finds them under C:\ST when not on PATH).

RSK-003. Heartbeat has never been observed on hardware. Area: firmware. Likelihood 3, impact 3, score 9. Mitigation: rebuild, flash and run trt listen. Owner TBD. Closed (2026-11-26: heartbeat observed on STM32 at board address 201; Arduino and ESP32 remain under RSK-025).

RSK-004. Uno memory may be exceeded after the handler table grew to 12 entries. Area: firmware. Likelihood 3, impact 3, score 9. Mitigation: re-measure after the build. Owner TBD. Open.

RSK-005. CRC16 is not computed, so corrupted frames go undetected. Area: protocol. Likelihood 3, impact 4, score 12. Mitigation: implement CCITT-FALSE, mandatory on chain links. Owner TBD. Open.

RSK-006. The four copies of the frame state machine drift apart. Area: firmware. Likelihood 3, impact 3, score 9. Mitigation: fix in all copies or merge when framing changes. Owner TBD. Accepted.

RSK-007. Chaining changes the carrier connector after PCB progress. Area: hardware. Likelihood 4, impact 5, score 20. Mitigation: decide now, while the carrier is still in placement. Owner TBD. Open.

RSK-008. Magnetic contacts bounce or carry too little current. Area: hardware. Likelihood 3, impact 4, score 12. Mitigation: debounce, retries, and early tests with the real part (milestone M6). Owner TBD. Open.

RSK-009. Few ground pins cause ground bounce. Area: hardware. Likelihood 3, impact 3, score 9. Mitigation: two grounds on the 20-position port, with a 2 by 12 fallback. Owner TBD. Open.

RSK-010. USB power budget is exceeded by LED modules. Area: hardware. Likelihood 3, impact 3, score 9. Mitigation: descriptor current, budget check and a per-port limit. Owner TBD. Open.

RSK-011. The 50 by 50 mm outline does not fit the planned modules. Area: hardware. Likelihood 5, impact 3, score 15. Mitigation: adopt the 100 by 100 mm panel tile on a 50 mm grid. Owner TBD. Open.

RSK-012. Daughter holes do not match the carrier's real hole pattern. Area: hardware. Likelihood 4, impact 3, score 12. Mitigation: fix the mating geometry before layout. Owner TBD. Open.

RSK-013. Two sources of truth for the carrier: README and schematic disagree on the regulator part and the connector size. Area: documentation. Likelihood 4, impact 3, score 12. Mitigation: confirm against the schematic and correct the README. Owner TBD. Open.

RSK-014. PB8 shared with BOOT0 starts the board in the bootloader. Area: hardware and firmware. Likelihood 3, impact 3, score 9. Mitigation: set the option bytes at first boot. Owner TBD. Open.

RSK-015. Hot-plug glitches disturb a bus. Area: hardware and firmware. Likelihood 3, impact 4, score 12. Mitigation: segmented I2C, high-impedance modules and bus recovery. Owner TBD. Open.

RSK-016. Two masters are connected. Area: firmware. Likelihood 2, impact 3, score 6. Mitigation: role detection and ERROR_DUAL_MASTER. Owner TBD. Open.

RSK-017. The corporate network blocks PlatformIO downloads. Area: environment. Likelihood 4, impact 2, score 8. Mitigation: truststore in upload.py, and an offline mirror (TBD). Owner TBD. Mitigating.

RSK-018. Five failing tests in TRT-cli are not understood. Area: host. Likelihood 3, impact 2, score 6. Mitigation: investigate whether the tests or the code are wrong. Owner TBD. Accepted (2026-11-26: cause understood; the five tests in tests/test_cli.py need a real Arduino at address 101).

RSK-019. Older documents (future-protocol and a version 1 frame) conflict with version 0.1. Area: documentation. Likelihood 3, impact 2, score 6. Mitigation: mark them design-only and treat the wire-format document as current. Owner TBD. Open.

RSK-020. There is no regulatory or EMC plan. Area: compliance. Likelihood 3, impact 4, score 12. Mitigation: define the applicable standards (TBD). Owner TBD. Open.

RSK-021. Knowledge sits with few people and there is no continuous integration. Area: project. Likelihood 3, impact 3, score 9. Mitigation: add continuous integration for pytest and the C++ tests. Owner TBD. Open.

RSK-022. hwid_read() is unbounded: it waits for three identical samples with no limit, so a bouncing or floating ID line (for example during hot-plug or with a poor contact) could hang the boot before TRT-Core starts, leaving the board silent. Area: firmware. Likelihood 2, impact 4, score 8. Mitigation: bound the number of attempts and fall back to a defined value (fault code or Base Mode) after the limit; next development phase item 1. Owner TBD. Mitigating (updated 2026-12: the STM32 boot read is bounded at 50 samples and a runtime HWID monitor corrects a late value; the Arduino boot read is bounded to five reads; no hardware test of the bounded path is recorded; the Base Mode fallback is still absent, see RSK-023).

RSK-023. A wrong Mode runs on MISMATCH: today a board whose installed Mode does not match the HWID still runs that Mode and may drive outputs (for example the DAC pulse train or LD2) into a daughter board of another family. Area: firmware and hardware. Likelihood 3, impact 4, score 12. Mitigation: implement the designed Base Mode fallback (do not run the Mode on mismatch); meanwhile run `trt board update <address> --check` before attaching a daughter board. Owner TBD. Open.

RSK-024. CRC16 is absent at the Version 1.0.0 milestone: frames are sent with 0x0000 and not validated, while `trt board update` takes build and flash decisions from the HWID and ACTIVE_MODE replies. A corrupted reply could cause an unnecessary or wrong update. Related to RSK-005. Area: protocol and host. Likelihood 2, impact 4, score 8. Mitigation: implement CRC-16/CCITT-FALSE before a formal release; the post-flash MATCH verification limits the impact. Owner TBD. Open.

RSK-025. Arduino and ESP32 runtimes drift from TRT-Core: renamed in code but not compiled since the HWID, ACTIVE_MODE and BUILD_ID changes, with no Mode layout and no HWID. Area: firmware. Likelihood 4, impact 3, score 12. Mitigation: Arduino and ESP32 Mode architecture and rebuild (milestone M2). Owner TBD. Mitigating (updated 2026-12: Arduino Base Mode and HWID are implemented in source; no rebuild or hardware re-validation is recorded; ESP32 has no Mode layout, HWID or I2C chaining).

RSK-026. Firmware version and BUILD_ID are fixed (0.1.0 and 000001) in every image, so two different builds cannot be told apart on the board. Area: firmware and configuration management. Likelihood 4, impact 2, score 8. Mitigation: stamp version and BUILD_ID per build before a formal release. Owner TBD. Open.

### Review log

2026-10-30: initial register created by the TRT project.
2026-11-26: Version 1.0.0 milestone review after the STM32 hardware validation on the NUCLEO-L073RZ. RSK-002 resolved and Closed; RSK-003 Closed; RSK-001 Mitigating; RSK-018 Accepted. Added RSK-022 (unbounded HWID read), RSK-023 (wrong Mode on mismatch), RSK-024 (CRC absent at the milestone), RSK-025 (Arduino and ESP32 drift) and RSK-026 (no per-build versioning).
2026-12-09: status labels of RSK-022 and RSK-025 updated to Mitigating for the bounded HWID read and the Arduino Base Mode (source only); no other risk was re-rated. The USART2 overrun lock-up found during validation was fixed and verified, so it is recorded as a change (CHANGE_DESIGN_REVISION.md) and not as an open risk.

## Future Placeholders

Risk burn-down chart: TBD.
Contingency plans for high risks: TBD.
Supplier and supply-chain risks: TBD.
Safety risk analysis: TBD.

## Appendices

Appendix A: risk scoring examples. Placeholder.
Appendix B: closed risks. Placeholder.
Appendix C: lessons learned. Placeholder.
