# VRTX • OrcaFilamentLibrary proposal
Review only. These are candidate system files for OrcaSlicer maintainers. Do not replace your library with the fragment. The original user files are in [source](../source/02_Профили_печати/Creality_Print_OrcaSlicer). Check GF materials carefully as some original user files use CF type labels. Never exceed the hardware limits. Confirm filament diameter, nozzle material, temperature and extrusion limits before a test print.

Based on OrcaSlicer e88d6d0a1bf6d8346d39c5bc96305aac1f80dc45. Merge the fragment into the library list, copy the VRTX folder under filament, increment the library version, regenerate IDs and snapshot with the upstream tool, then run the full profile validator. Pending full upstream validation and print trials. No printer-specific compatibility is asserted.

| Grade | Type | Parent | Product ID | Nozzle °C | Flow limit mm³/s |
|---|---|---|---|---:|---:|
| ABS PRO | ABS | fdm_filament_abs | OFKmMGN4 | 255 | 18 |
| ASA-CF | ASA-CF | fdm_filament_asa | OFtxuMqu | 270 | 12 |
| ASA-GF | ASA-GF | fdm_filament_asa | OFtniKZs | 270 | 12 |
| PA-CF | PA-CF | fdm_filament_pa | OFdtGl7l | 280 | 10 |
| PA-HT CF | PA-CF | fdm_filament_paht | OFamwyXE | 285 | 10 |
| PA-HT GF | PA-GF | fdm_filament_paht | OFywmjYj | 285 | 10 |
| PC-CF | PC | fdm_filament_pc | OFLQQFrw | 285 | 10 |
| PC-GF | PC | fdm_filament_pc | OFTbpJOY | 285 | 10 |
| PC-PBT | PC | fdm_filament_pc | OFeKs4E6 | 270 | 14 |
| PET-CF | PET-CF | fdm_filament_pet | OFVmoJG7 | 280 | 10 |
| PET-GF | PET-GF | fdm_filament_pet | OFI3nJf3 | 280 | 10 |
| PETG-CF | PETG-CF | fdm_filament_pet | OFLMucrU | 255 | 12 |
| PETG-GF | PETG-GF | fdm_filament_pet | OFMYt2qY | 255 | 12 |
| PETG ESD | PETG | fdm_filament_pet | OFhEpNM3 | 235 | 10 |
| PETG PRO | PETG | fdm_filament_pet | OF2GSvMC | 245 | 16 |
| PLA CFRP CF Core | PLA-CF | fdm_filament_pla | OFgtHIlg | 230 | 14 |
| PLA HT GF | PLA-GF | fdm_filament_pla | OFKNvnqR | 230 | 14 |
| PLA HT | PLA | fdm_filament_pla | OFWujZxv | 220 | 18 |
| PLA PRO | PLA | fdm_filament_pla | OFsEjdrV | 210 | 21 |
| PP-CF | PP | fdm_filament_pp | OFuCKUqu | 240 | 10 |
| PPA-CF | PPA-CF | fdm_filament_ppa | OFLmg8cc | 295 | 8 |
| PPA-GF | PPA-GF | fdm_filament_ppa | OFMvGSbr | 290 | 8 |
| TPU-CF 70D | TPU | fdm_filament_tpu | OFWhQiPR | 230 | 7 |
| TPU 95A | TPU | fdm_filament_tpu | OFt1mqIZ | 225 | 4.5 |
