# MIDI Controllers

This collection contains controller-specific knowledge bases and a shared
workflow for Arturia and M-VAVE devices used with the Roland XPS-30, Linux,
mobile music software, and DAWs. The keyboard and pad controllers send MIDI or
DAW-control data; the FM-1 and SMK-37 Pro/Elite also have internal FM synthesis and audio
output.

## Current Studies

| Device | Primary Role | Start Here |
| --- | --- | --- |
| [Arturia KeyLab Essential 61 mk3](arturia-keylab-essential-61-mk3/README.md) | 61-key MIDI keyboard and DAW controller | [Learning](arturia-keylab-essential-61-mk3/learning/README.md) |
| [M-VAVE SMK25](mvave-smk25/README.md) | 25-key performance keyboard and MIDI controller | [Learning](mvave-smk25/learning/README.md) |
| [M-VAVE SMC-Mixer](mvave-smc-mixer/README.md) | Eight-channel DAW control surface | [Learning](mvave-smc-mixer/learning/README.md) |
| [M-VAVE SMC-PAD Pocket](mvave-smc-pad-pocket/README.md) | Ultra-portable pad controller | [Learning](mvave-smc-pad-pocket/learning/README.md) |
| [M-VAVE SMC-PAD](mvave-smc-pad/README.md) | Full pad, encoder, and transport controller | [Learning](mvave-smc-pad/learning/README.md) |
| [M-VAVE FM-1](mvave-fm-1/README.md) | Six-operator FM synthesizer and MIDI controller | [Learning](mvave-fm-1/learning/README.md) |
| [M-VAVE SMK-37 Pro](mvave-smk37-pro/README.md) | 37-key MIDI controller and FM synthesizer | [Reference](mvave-smk37-pro/reference/capabilities.json) |
| [M-VAVE SMK-37 Elite](mvave-smk37-elite/README.md) | 37-key MIDI controller and FM synthesizer | [Reference](mvave-smk37-elite/reference/capabilities.json) |

[SMK-37 family comparison](smk37-family.md) — identity, memory, firmware and recovery.
The unsuffixed SMK-37 is not an established separate SKU; the owner identifies the unit as the red Pro (2026-12-27). Elite is cataloged for comparison.

## Shared Guidance

- [M-VAVE Shared Workflows](mvave-workflows.md) - USB, BLE MIDI, Linux,
  multi-device routing, and safe configuration habits.
- Active device studies keep learning and reference material, a retained official
  manual, mapping records, and a backup log. The SMK-37 entries are initial
  web-source records pending manual retention and local baseline.

## Study Rule

Establish and document a reliable USB connection before configuring BLE MIDI,
DAW presets, custom mappings, SysEx imports, or firmware. Record the actual
Linux port name, MIDI channel, preset, and destination in the relevant
mappings directory.
