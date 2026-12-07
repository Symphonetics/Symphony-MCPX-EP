# Symphony-MCPX-EP

Clean-room, MIT-licensed Motorola DSP56362 **Encode Processor (EP)** micro-kernel for Original Xbox (MCPX APU) emulators.

## Purpose

Original Xbox titles only initialize full 6-channel 5.1 surround sound in DirectSound when the console's EEPROM advertises Dolby Digital (`0x00010002`) and the MCPX Encode Processor completes its cold-boot handshake, config-struct DMA (`Cmd 0x0A`), and per-frame heartbeat/watchdog protocol. Historically, emulators either ran stereo-only or required users to supply a proprietary `dolby_ep.bin` dump.

**Symphony-MCPX-EP** provides a drop-in, clean-room 584-word DSP56362 micro-kernel (`include/symphony_ep_rom.h`) that satisfies the guest DirectSound <-> EP contract without containing any proprietary Dolby AC-3 encoder overlays, letting emulators tap raw uncompressed 6-channel PCM directly from the Global Processor (GP) mixbins (`X:0x1400..0x14BF`).

## Clean-Room Policy

This repository contains **zero** proprietary Dolby microcode, extracted AC-3 overlays, or copyrighted SDK disassembly. All code and documentation are original implementations derived from clean-room protocol observation and hardware/emulator verification.

## Repository Layout

- `include/symphony_ep_rom.h` — Drop-in EP P-RAM image (`SYMPHONY_EP_SEG1` + `SYMPHONY_EP_SEG2`).
- `docs/PROTOCOL.md` — EP P-RAM memory map, executive status mailbox, and Service Kernel command contract.
- `docs/INTEGRATION.md` — Emulator integration guide (Emusyne strict DSP56300 vs. Xemu / Hatari-derived cores, GP tap, LFE filtering, and EEPROM setup).
- `docs/VERIFICATION.md` — Parity methodology and 6-channel/2-channel verification results measured with [Symphony-DAQ](https://github.com/Symphonetics/Symphony-DAQ).

## Related Symphonetics Projects

- **[Symphony-DAQ](https://github.com/Symphonetics/Symphony-DAQ)** — Audio acquisition analyzer (levels, glitch/ring forensics, clock telemetry, pure-Python QCOW2/FATX extractor, and AES17:2020 FFT scoring).
- **[libapucap](https://github.com/Symphonetics/libapucap)** — Single-header C++20 lock-free SPSC audio capture ring for emulator host callbacks.
- **[symphony-xbox-probe](https://github.com/Symphonetics/symphony-xbox-probe)** — `nxdk` MCPX APU GP DMA capture probe for retail hardware and emulator benchmarking.

## License

MIT License — see `LICENSE`.