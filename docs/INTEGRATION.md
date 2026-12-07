# Emulator Integration Guide

This guide documents how to load `symphony_ep_rom.h` into an Original Xbox emulator and highlights the DSP56300 architectural differences encountered when porting from Xemu Symphony (Hatari-derived DSP56001 core) to Emusyne (strict Motorola DSP56300 interpreter + JIT).

## 1. Loading the Micro-Kernel

1. **External Dump Priority:** If the user supplies a retail `dolby_ep.bin`, load it normally. Otherwise, install `SYMPHONY_EP_SEG1` at `P:0x0000..0x00C7` and `SYMPHONY_EP_SEG2` at `P:0x0180..0x02FF`.
2. **Preserve `P:0x00C8..0x017F`:** Never zero or overwrite `P:0x00C8..0x017F` when installing or resetting the built-in EP ROM; guest DirectSound writes its command descriptor table at `P:0x0100+` during bootstrap.
3. **Reset Lifecycle:** Re-install `SEG1` and `SEG2` on hard console reset when no external EP ROM is active.

## 2. Strict DSP56300 Core Compatibility Notes

Three single-word adjustments in `SYMPHONY_EP_SEG1` ensure clean execution on strict Motorola DSP56300 implementations without modifying emulator CPU cores:

- **`P:0x0016` (`nop`, keeping `SR.SC = 0`):** Native 24-bit addressing mode is preserved rather than enabling 16-bit compatibility mode (`ori #$20, mr`). On strict DSP56300 cores where `SR.SC = 1` masks absolute operands with `0xFFFF` without one-extending `$FF80..$FFFF`, `MOVEP` peripheral writes (`X:$FFFFC5`) would otherwise truncate to `0x00FFC5` and raise `fault::data_address`.
- **`P:0x0017` (`nop`, keeping `OMR.SEN = 0`):** Maximum call depth in the micro-kernel is ~5, well inside the 15-level on-chip hardware stack. Leaving Stack Extension disabled avoids `exc_stack` faults on cores that strictly check `cpu.sp == cpu.sz` when `SZ` has not been initialized.
- **`P:0x0030` (`nop` after `P:0x002E: movep #$000001, x:$ffffc4`):**
  - On **Emusyne** and strict DSP56300 cores, writing `1` to `X:$FFFFC4` (`HPCR`) yields the current audio frame (`frame_wait = true`), whereas executing `WAIT` (`0x000086`) permanently sets `cpu.halted = true`. Replacing `P:0x0030` with `nop` allows `P:0x002E` to yield cleanly and resume at `P:0x0031` on every subframe.
  - On **polling / Hatari-derived cores** that do not automatically suspend on `X:$FFFFC4 = 1`, either suspend the EP thread on `X:$FFFFC4 = 1` or poll `jclr #1, x:$ffffc5` before `P:0x0031`.

## 3. Host 5.1 Audio Tap & LFE Filtering

Because `symphony_ep_rom.h` stubs the AC-3 encoder overlays, the host emulator should tap uncompressed 6-channel PCM directly from the **Global Processor (GP)** mixbins:

1. **GP Mixbin Order:** Read mixbins `0..5` (`X:0x1400..0x14BF`, 32 samples per bin per 0.667 ms frame) in AC-3 channel order: `[FL, FC, FR, BL, BR, LFE]`.
2. **120 Hz LFE Low-Pass Filter:** Real Dolby EP low-pass filters the `.1` LFE channel inside the AC-3 encoder, whereas raw GP mixbin 5 is unfiltered. When `ep.x[0x0BC0] == 0x18` (populated by `Cmd 0x0A`), apply a 120 Hz Butterworth low-pass filter (e.g., 4-section `double`-precision biquad cascade) to mixbin 5 before outputting to the host audio ring.
3. **EEPROM & AV Pack:** Set the EEPROM audio flags (`eeprom[0x98..0x9B]`) to `0x00010002` (AC-3 + Dolby Surround) with an HDTV AV Pack so games initialize their 6-channel DirectSound graph.