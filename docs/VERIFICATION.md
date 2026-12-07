# Verification & Parity Report

`symphony_ep_rom.h` was validated end-to-end in Emusyne (`Quantum Redshift`, 48 kHz) against a retail `dolby_ep.bin` reference using **Symphony-DAQ** (`source.wav` + `device.wav` + `events.csv`).

## 1. 6-Channel & 2-Channel Parity (`Quantum Redshift`)

| Run | Mode / Setup | Duration | L (RMS / Peak) | C (RMS) | R (RMS / Peak) | Ls / Rs (RMS) | LFE (RMS / Peak / avg\|diff\|) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| `p1_51_dolby_lle` | 5.1, DSP On, `dolby_ep.bin` | 55.8s | -19.3 dB / 0.715 | -27.2 dB | -20.0 dB / 0.659 | -22.4 / -23.1 dB | -44.6 dB / 0.1098 / 0.00000 |
| `p1_51_builtin_lle` | 5.1, DSP On, `symphony_ep_rom.h` | 57.0s | -19.5 dB / 0.622 | -29.5 dB | -20.1 dB / 0.660 | -23.0 / -23.4 dB | -48.9 dB / 0.1098 / 0.00000 |
| `p1_2ch_dolby_lle` | 2ch, DSP On, `dolby_ep.bin` | 52.4s | -16.7 dB / 0.943 | — | -17.2 dB / 0.936 | — | — |
| `p1_2ch_builtin_lle` | 2ch, DSP On, `symphony_ep_rom.h` | 52.8s | -16.8 dB / 0.907 | — | -17.3 dB / 0.922 | — | — |

## 2. Runtime Health Checks

- **Zero EP Faults:** `0` `EP stopped`, `0` illegal instruction exceptions, and `0` `EP was still at work` warnings across full gameplay captures.
- **LFE Filter Trigger Confirmed:** `Cmd 0x0A` populated `ep.x[0x0BC0] == 0x18`, engaging the 120 Hz Butterworth LFE filter (`peak = 0.1098`, `avg|diff| = 0.00000`, matching `dolby_ep.bin`).
- **Channel Placement:** Independently verified across all 6 channels and stereo fold-downs using the *Halo 2* Multiplayer Map Pack Live Audio Test.