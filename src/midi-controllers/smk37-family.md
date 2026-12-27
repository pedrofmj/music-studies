# M-VAVE SMK-37 Family — Hardware, MIDI, Memory and Recovery

Reviewed: 2026-12-27. Owner-reported inventory and source-backed catalog study; no device tests.

## Identity and scope

The official catalog and OPEN workbench identify **SMK-37 Pro** and **SMK-37 Elite**. No separate bare "SMK-37" SKU was established. Use that term as a family label. On 2026-12-27 the owner confirmed that the unit referred to as SMK-37 is the red SMK-37 Pro. The catalog also documents the Elite separately for comparison; ownership of an Elite is not established. Color alone is not a firmware-selection rule: verify the physical model label and firmware identity before selecting a package.

Sinco's signed January 26, 2026 declaration, FCC exhibit 9032531 (FCC ID 2ARCP-SMK37ELITE), identifies Pro, Elite and related branded variants as functionally and electrically equivalent, with name/color differences. The scope is the named regulatory models and sample; it does not establish every production lot's silicon or flash vendor. More recent official OPEN documents require model-specific packages even when application code is shared. Do not cross-flash. [S1, S2, S3]

## Comparison (stock unless stated)

| Field | SMK-37 Pro | SMK-37 Elite | Evidence |
| --- | --- | --- | --- |
| Physical keyboard | 37 velocity-sensitive keys | Same | Documented, S4–S7 |
| Pads / controls | 16 RGB velocity/aftertouch pads; 8 encoders; 4 faders; pitch/mod wheels | Same | Documented, S4–S7 |
| Logical control banks | Up to 32 pads, 16 encoders, 8 faders | Same | Manual, S4–S5 |
| Display / form | 1.54 in; 458 × 181 × 50 mm; 1.1 kg | Same | Manual / vendor, S4–S7 |
| Power | 2000 mAh, 3.7 V nominal; claimed 10 h; USB bus power | Same | Manual / vendor, S4–S7 |
| Sound | Internal DX7-style FM, 32 algorithms, mono/poly, filter and FX | Same | Manual, S4–S5 |
| MIDI | USB-C bidirectional, BLE MIDI, 3.5 mm MIDI OUT | Same; no hardware MIDI IN | Manual / OPEN, S3–S5 |
| Analog audio | 3.5 mm output | Same | Manual, S4–S5 |
| USB audio | Playback/recording documented; verify installed firmware and Linux endpoints | Same | Manual, S4–S5 |
| BT audio | Host playback, separate from BLE MIDI | Same | Manual / OPEN, S3–S5 |
| Pedal | 6.35 mm sustain/expression selectable; wiring unknown | Same | Manual, S4–S5 |
| Stock memory of settings | 8 controller presets, 8 patterns, sequences up to 64 steps; FM patches separate | Same | Manual, S4–S5 |
| SoC | JieLi AC791N/WL82 reported by developers | Same family reported; exact chip suffix unverified | Community, S8–S10 |
| NOR flash | 1 MiB (1,048,576 B) reported on SMK platform | Expected same; verify each unit | Community, S8 |
| App slot | 619,520 B (605 KiB) in reported port | Expected same, not guaranteed | Community, S8–S10 |
| Physical SRAM | Not confirmed; ~512 KiB hypothesis from FM-1 reports | Not confirmed | Inference, S11; not a measured SMK value |
| Stock firmware | V016, dated 2026-08-12 | V016, same date; separate package | Official download index, S12 |
| Official alternate | SMK37 OPEN V01, Pro package | OPEN V01, Elite package | Official, S2–S3 |
| Community alternatives | Available, including Pro-specific experimental RAM loader | Some model-specific builds available; do not assume Pro-only tools work | Community, S8–S10, S13–S15 |

The Pro's brief current marketing page does not enumerate its FM engine and display, but its own user manual explicitly documents both. Do not interpret omission as absence. Polyphony and total physical RAM are not assigned from third-party marketing; the source limits are preserved in each capability record.

## Memory: what the numbers actually mean

1 MiB is nonvolatile NOR, not RAM. The reported application region is 0x4000 to 0x9CFFF inclusive (0x97400 = 619,520 bytes); remaining flash includes boot, firmware data, calibration, resources and other regions. A community Skiff build reports a 98,304-byte static .data/.bss limit and 356,352-byte pool limit. Those are linker budgets for that build, not the sum of all physical SRAM. An FM-1 development report estimates ~512 KiB SRAM; the common SoC makes that a hypothesis for this family, not a confirmed spec. Exact chip markings, JEDEC ID, total usable RAM and any external-memory population must be established per unit. [S8–S11]

OPEN V01 describes 16 project slots, an independent 128-voice DX7 library, and eight sample slots sharing ~19.55 seconds of new sample storage. These are logical firmware limits, not separate hardware RAM or a removable-storage specification. Projects do not include sample audio; export voice banks and samples separately. [S2–S3]

## MIDI and integration in Airstar / Powerstar

- Start with USB to the Linux host, record ALSA endpoints using `aconnect -l`, `amidi -l`; record audio devices via `aplay -l`, `arecord -l`, and `wpctl status`. Verify the actual firmware, channels, note on/off, aftertouch, pedals, pitch and CC. No port names are invented.
- SMK USB MIDI → Linux ALSA/PipeWire routing → Carla/REAPER or Roland XPS-30 USB MIDI. The host is required; use one route at a time to avoid MIDI loops and doubled notes.
- SMK 3.5 mm MIDI OUT → verified MIDI adapter → XPS-30 MIDI IN. Confirm the pinout (Type A/B not established) and channel. XPS-30 audio continues separately to TEYUN A8 / audio interface.
- SMK analog audio out → compatible mixer/interface input at low source volume; verify stereo wiring and headroom. USB audio is an alternative only after confirming actual capture/playback and monitoring behavior. BLE MIDI is not Bluetooth audio; prefer wired MIDI for stage use until measured.
- No reliable vendor evidence of USB host, pendrive firmware loading, native multiboot, SD-card support, or hot swapping. A powered USB hub can attach peripherals to a computer host, but does not make a keyboard into a USB host.

## Firmware inventory

| Firmware | Identity / scope | Features and boundaries |
| --- | --- | --- |
| Stock V016 | Official download dated 2026-08-12 for each model | Factory FM and controller workflow; V016 USB REC/Local Control changes reported in community-reproduced notes, awaiting primary release-note verification (S16). MidiSuite configures assignments; M-UPGRADE handles stock updates. |
| SMK37 OPEN V01 | Official alternative, separate Pro and Elite packages | Eight tracks, six engines (DX7 FM, 303, 808, PSG, plucked string, sampler), 16–64 step sequences, projects and sound/sample management. USB/BLE MIDI input and physical/USB/BLE output; not stock behavior. Official October 24 release. |
| FM-1 ports / Skiff | Community ports with model-aware builds | Shared chip does not imply direct FM-1 image compatibility: panel and flash layout differ. Check project release, license, model, recovery and known issues. |
| Jellybean-37 | Experimental community Pro target | Reports transient execution in SRAM via download mode, distinct from persistent NOR flash. Not proof that arbitrary firmware can be loaded from pendrive or switched live. |
| m-bootloader | Independent optional bootloader replacement | Provides recovery menu and download/USB MIDI access on reported hardware. Changes boot region; high-risk, not included in routine workflow. |

The official OPEN development kit includes application source with GPLv3/SDK linking exception and separately licensed binary SDK/recovery data. The documented build uses Windows x64, PowerShell and target-specific package selection; this is not a requirement for all community ports. Verify actual license and version at distribution time. [S2]

## Safe recovery plan — approval and tests required before flashing

### Gate 0: identify and preserve

- Photograph exact physical model, serial/PCB revision if available without opening, label and ports; record firmware identity / version, host and USB IDs.
- Obtain the matching factory V016 package using the manufacturer index, archive the original and calculate SHA-256 locally. Confirm updater availability; do not rely on matching filenames alone. Export stock presets/settings and sequence data where supported.
- For experimental firmware, obtain two independently read full flash dumps of the same device, compare length and SHA-256 and preserve separately with dates. The community kit reports 1,048,576-byte dumps and a calibration marker at 0xC1224. The full backup itself may contain private identifiers; do not commit it. Confirm the specific tool supports the physical revision. Stop if dumps differ, are truncated or cannot be verified.
- Record rollback prerequisites. Avoid firmware changes immediately before a performance; use a spare device for experimentation.

### Gate 1: official path, responsive device

Use the correct model's M-UPGRADE for vendor packages and data cable, or the matching official OPEN workbench in desktop Chrome/Edge with USB MIDI/SysEx access. Save OPEN projects, voice banks and samples separately. Follow the workbench's update and resource-verification flow, maintain power/USB, and only power-cycle as instructed. Restore factory V16 using its matching unmodified package; factory reset only resets settings and is not a firmware restoration. Do not use a generic or FM-1 package.

### Gate 2: boot failure or unidentified loader

If the normal updater can still detect the unit, attempt only documented recovery for the exact model. Loader names may carry wrong model information, so verify the physical label. If the device will not enumerate, stop routine updates; check cables, power and host first. Community MaskROM/download recovery exists, but stock soft-entry behavior is disputed. Use a reviewed tool and the unit's verified dump; consult the recovery references/Sinco support before physical access or writes. Do not short pins or erase sectors as a generic solution.

### Critical community flash map (not an instruction to write)

| Range inclusive | Reported content | Constraint |
| --- | --- | --- |
| 0x00000–0x03FFF | Boot/header/config | Protect; never replace routinely |
| 0x04000–0x9CFFF | Application | Reported app slot; package-managed update only |
| 0xC0000–0xC0FFF | Bluetooth data | Preserve |
| 0xC1000–0xC1FFF | Unit calibration | Preserve |
| 0xC2000–0xEAFFF | Stock USRFLASH (settings/presets) | Preserve; do not erase blindly |
| 0xF4000–0xFDFFF | Stock resources | Preserve |
| 0xFF000–0xFFFFF | Unit key/MAC data | Preserve, keep private |

The port kit and recovery wiki describe these ranges; the wiki warns that blank USRFLASH has reportedly caused stock firmware to overwrite calibration/Bluetooth data. This supersedes any generic erase-and-restore recommendation for this study. Reported maps are not authorization to write or assurance of recoverability; unknown ranges remain untouched. [S8, S14, S15]

### Gate 3: validate recovery before live use

Confirm cold boot twice, model/version display, every key/pad and velocity, wheel calibration and expression/sustain, analog/USB audio, USB/BLE MIDI, direct MIDI OUT, presets and sequences. Test backup restoration separately; preserve a dated log. Stop on any failure. Do not try live firmware switching or assume logical backups recover unit-specific flash.

## Evidence and sources

Evidence classes: manufacturer/manual/regulatory = documented; community source/test = provisional for these units; extrapolation = hypothesis; local measurements = pending. No local PDF archival, extracted text, checksum, actual device test, firmware package inspection or restore was performed. References are online and mutable; retain authorized originals and fixed revisions before promotion to active study.

- **S1** — [fcc-models](https://fccid.io/2ARCP-SMK37ELITE/Letter/Model-Difference-Declaration-9032531); manufacturer_declaration_in_regulatory_filing. Declaration dated 2026-01-26 covers named models and filing sample; does not prove all later PCB/flash lots identical or packages interchangeable.
- **S2** — [open-readme](https://github.com/m-vave/smk37_open/blob/main/README.md); manufacturer_development_repository. OPEN V01, not stock V016; moving main branch; no local build or flash test.
- **S3** — [open-forum](https://forum.m-vave.com/topic/34); manufacturer_release_announcement. OPEN V01 behavior only; announcement dated 2026-10-24.
- **S4** — [pro-manual](https://mvave.com.br/downloads/manuais-mvave/pdf/midi/004-smk-37-pro.pdf); manufacturer_manual_mirrored_by_distributor. Web PDF consulted; revision shown 2026-04-30; local original/checksum/extraction not yet retained.
- **S5** — [elite-manual](https://www.danguitar.se/pub/assets/MVA-SMK37E.pdf); branded_manual_mirrored_by_importer. Multilingual importer edition; English sections consulted online; local original/checksum/extraction not yet retained.
- **S6** — [pro-product](https://www.m-vave.com/product?id=smk-37-pro); manufacturer_product_page. Marketing summary omits FM details; model manual and official OPEN documentation take precedence.
- **S7** — [elite-product](https://www.m-vave.com/product?id=smk-37-elite); manufacturer_product_page. Marketing summary is not an exhaustive port or silicon specification.
- **S8** — [port-kit](https://github.com/genkigenki/fm1-to-smk37/blob/main/README.md); community_reverse_engineering_and_hardware_report. Reverse-engineered map and backup on reported unit; not factory specification or universal recovery guarantee.
- **S9** — [port-build](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/03-porting-steps.md); community_source_and_build_report. Application-slot and RAM partition limits specific to the reported port/linker, not total physical SRAM.
- **S10** — [skiff](https://github.com/illuminus5/skiff/blob/main/SMK37.md); community_source_and_build_report. Example Pro development build; RAM partitions and app size are not stock specifications.
- **S11** — [fm1-ram](https://github.com/cmlarsen/fm1-rocket-os/blob/main/docs/fm1-firmware-playbook.md); community_firmware_development_report. Approximate SRAM in FM-1, not measured on SMK; inference only.
- **S12** — [downloads](https://www.m-vave.com/download); manufacturer_download_index. Dynamic index; V016 for Pro and Elite was listed on review date. Package bytes and release-note file not independently retained.
- **S13** — [jellybean](https://github.com/edco/jellybean-37); community_firmware_source. Experimental Pro target; RAM loader requires compatible unit and mode, not a stock feature.
- **S14** — [recovery-wiki](https://github.com/fm1-dev/wiki/blob/master/docs/Recovery.md); community_documented_reverse_engineering. Conflicting reports for stock entry to MaskROM; includes observed destructive behavior and third-party recovery; no local test.
- **S15** — [mboot-test](https://github.com/jvitkauskas/m-bootloader/blob/main/rust/PORT.md); community_test_report. Reported tests on specific hardware, not universal; stock SMK update not tested in report.
- **S16** — [v016-report](https://www.elektronauts.com/t/m-vave-smk-37-pro-affordable-dx7-emulator/234750?page=3); community_user_report. User reproduces release-note details; primary release note not downloaded. Treat USB REC and Local Control change details as corroboration pending primary file.
- **S17** — [workbench](https://open.m-vave.com/smk37-workbench); manufacturer_update_portal. Separate Pro/Elite workbenches; no update performed.
- **S18** — [mboot](https://github.com/jvitkauskas/m-bootloader); community_bootloader_source. Replaces factory bootloader, increases risk; not required or approved here.
