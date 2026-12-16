# Prebuilt MiSTer Binaries (`bender65816/NeXT_MiSTer`)

Ready-to-run FPGA core bitstream and paired `Main_MiSTer` ARM binary built from `integration` (`60d8ee0` + `Main_MiSTer` `83a2eae`), combining all 12 active feature/fix branches (`NeXT_MiSTer` #11–#16, DSP56001, Z8530H SCC, M2M DMA, Sound-In ADC, KMS/NVRAM/RTC, and `Main_MiSTer` #1461–#1463) and verified on DE10-Nano hardware running NeXTSTEP 3.3.

## Installation on MiSTer SD Card

1. **Core bitstream**: Copy `NeXT-bender-beta_20261215.rbf` to `/media/fat/_Computer/` (or `/media/fat/_Test/`). Remove any older `NeXT-bender-beta_*.rbf` file. It appears in the MiSTer menu as **`NeXT-bender-beta`** alongside any existing `NeXT` core and shares `/media/fat/games/NeXT/`.
2. **Paired `MiSTer` binary** *(includes `Main_MiSTer` #1461–#1463 [all merged upstream in `4e03abc`]; stock upstream `Main_MiSTer` updated after 2026-12-16 also works directly)*: Back up `/media/fat/MiSTer`, copy `releases/MiSTer` to `/media/fat/MiSTer`, and reboot MiSTer.
3. **Boot ROM**: Place `Rev_2.5_v66.BIN` at `/media/fat/games/NeXT/boot1.rom`.

## Included Improvements

- **Motorola DSP56001 24-Bit DSP & `CHANNEL_DSP` DMA (`pr/dsp56001`)**: Full in-FPGA DSP56001 core with 32 KB (8K x 24) external SRAM, internal Sine / Mu-Law / A-Law / Bootstrap ROMs, `0x02008000` host interface, `CHANNEL_DSP` (`0x02000080`) burst DMA, and direct `snd_link` DSP-to-Sound-Out streaming (verified on NeXTSTEP 3.3 `dsp0` with SoundKit lossless & ATC MDCT/FFT compression and MusicKit `Orchestra` FM / Karplus-Strong synthesis).
- **Full Z8530H Dual-Channel SCC & `CHANNEL_SCC` DMA (`pr/z8530-scc`)**: Hardware Z8530H Channel A (RS-422/UART with OSD `Serial UART: Off / Console (Ch A)`) and Channel B (31,250-baud MIDI / MiSTer `midilink`), PCLK/RTxC baud-rate generators, 8-byte RX FIFOs, status-modified interrupt vectors, and `CHANNEL_SCC` (`0x020000C0`) TX DMA.
- **ISP Memory-to-Memory (`M2M`) DMA (`pr/m2m-dma`)**: Hardware `CHANNEL_R2M` (`0x020001D0`) and `CHANNEL_M2R` (`0x020001C0`) 16-byte burst DMA engine with `INT_R2M` / `INT_M2R` interrupts and canonical D-cache snooping.
- **Default-On Sound-In CODEC & DE10-Nano LTC2308 ADC (`pr/snd-in`)**: 8,012.8 Hz mu-law audio recording via `CHANNEL_SOUNDIN` (`0x02000050`) with runtime OSD `Audio input: Silence / ADC (LTC2308)` selection.
- **16-Entry KMS Keyboard Queue, Persistent `SC6` NVRAM & Calendar RTC (`pr/kms-nvram-rtc`)**: Queues rapid keystrokes cleanly while `KM_RECEIVED` is held without dropping keys; full BCD midnight/month/weekday/leap-year RTC rollover; persistent 32-byte `.nvr` NVRAM file support on OSD `NVRAM` (`SC6`) with ~1 s debounced auto-save and manual `Save NVRAM`.
- **68040 MMU/Cache/Core/FPU Fixes (`NeXT_MiSTer` #12 [merged])**: Fixes nonresident ATC fast-hit heap corruption during multithreaded Stage 2 `BuildDisk.app`, M10K mixed-port snoop/store-hit hazards, memory-destination page-fault CCR preservation, and FP register file MLAB read-during-write bypass.
- **Shared Floppy/SCSI DMA, 53C90 ESP & HDD Formatting (`NeXT_MiSTer` #13 [merged], #14 [merged] + `Main_MiSTer` #1461 [merged])**: Fixes `flp_active` overrun handover, `MODE_DMA=0` multi-sector `TRANSFER PAD`, missing ESP commands (`0x45`, `0x1A`, `0x27`, `0xC1..0xC3`, immediate `MESSAGE REJECT`, `MSG_ABORT`), fixed-VHD `conectix` footer stripping, `<32,768`-cylinder 4.3BSD CHS geometry scaling, and HDD formatting/verification CDBs (`FORMAT UNIT`, `MODE SELECT/SENSE 10`, `READ DEFECT DATA 10`, `VERIFY`, `WRITE AND VERIFY`, `SYNCHRONIZE CACHE`).
- **8 x 64 KiB HDD Write-Coalescing Cache (`Main_MiSTer` #1462 [merged])**: Coalesces 512-byte SCSI writes during `newfs` and OS package extraction with explicit `SYNCHRONIZE CACHE` (`0x35`), OSD close, reset, and mount flushes.
- **Raw 256 MiB `.od` Magneto-Optical Support (`Main_MiSTer` #1463 [merged])**: Transparent `1024B <-> 1296B` Reed-Solomon sector translation.
- **`MWF0–MWF3` 2-Bit Porter-Duff Compositing (`NeXT_MiSTer` #15 [merged])**: Hardware monochrome raster ops across VRAM (`0x0C..0x0F`) and main RAM (`0x10..0x1F`) with canonical D-cache snooping.
- **Boot Display, Command/Alt Swap & `Command` + `` ` `` NMI (`NeXT_MiSTer` #16 [merged], `NeXT_MiSTer` #11 [merged])**: Power-on OSD defaults are now **`Graphical`** boot display and **`Win (PC)`** Command key out of the box, with OSD toggles for `Verbose` boot and `Alt (NeXT)` Command mapping plus `Command` + `` ` `` ROM monitor `INT_NMI`.
- **Cyclone V Fit & Full TimeQuest Timing Closure (`pr/alm-peripherals`, `NEXT_FIT_QUADRA=1 NEXT_SEED=9`)**: `40,604 / 41,910` ALMs (`96.9%`), `507 / 553` M10Ks (`91.7%`), `50 / 112` DSP blocks (`44.6%`); `0.000` TNS across all domains (`+0.229 ns` `pll_hdmi`, `+0.953 ns` `clk_vid`, `+2.485 ns` `h2f_user0_clk`, `+3.972 ns` `clk_sys`, `+0.144 ns` worst hold).

## Checksums

| File | Size | MD5 | SHA-256 |
| --- | --- | --- | --- |
| `NeXT-bender-beta_20261215.rbf` (`60d8ee0`) | 4,566,884 B | `36e4fb3713f4d4f18ed42dbabafbb09c` | `84e46eead3f2f9b5926860a2569e02cedcfd810249950df0e42348ad74bcc67d` |
| `MiSTer` (`Main_MiSTer` `83a2eae`) | 1,481,528 B | `119468f883755c3d3a9982922c5e3e12` | `d290d66977699b466602caee30bfdbb513e158686be1e6365f1424aca7507274` |
