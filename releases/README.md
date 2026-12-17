# Prebuilt MiSTer Binaries (`bender65816/NeXT_MiSTer`)

Ready-to-run FPGA core bitstream (`b1ccb11`, `NeXT_MiSTer` PR #18 + merged PRs #11–#17) and paired `Main_MiSTer` ARM binary (`7df8048`, `Main_MiSTer` PRs #1461–#1463, #1468, and #1470 [all merged upstream]), verified on DE10-Nano hardware running NeXTSTEP 3.3.

## Installation on MiSTer SD Card

1. **Core bitstream**: Copy `NeXT-bender-beta_20261217.rbf` to `/media/fat/_Computer/` (or `/media/fat/_Test/`). Remove any older `NeXT-bender-beta_*.rbf` file. It appears in the MiSTer menu as **`NeXT-bender-beta`** alongside any existing `NeXT` core and shares `/media/fat/games/NeXT/`.
2. **Paired `MiSTer` binary** *(built from upstream `Main_MiSTer` `7df8048`, including #1461–#1463, #1468, and #1470)*: Back up `/media/fat/MiSTer`, copy `releases/MiSTer` to `/media/fat/MiSTer`, and reboot MiSTer.
3. **Boot ROM**: Place `Rev_2.5_v66.BIN` at `/media/fat/games/NeXT/boot1.rom`.

## Included Improvements

### New in `20261217` (`NeXT_MiSTer` #18 + `Main_MiSTer` #1468, #1470 [merged])
- **56 MHz (2x) Pipelined `AP68040`, DDR3 Boot ROM & `64 / 32 / 16 MB` RAM Selector**: Full 56 MHz pipelined 68040 (`FPU_REVISION = 0x40`, 4 KB copy-back D-cache in byte-enabled `64x32` M10Ks, 4-entry store buffer, `SNOOP = 2` DMA dirty-line writeback, `NEXT_MWF` coherency for `0x0C..0x1F`), 128 KB Boot ROM in HPS DDR3 (`0x3400_0000`, freeing 96 on-chip M10Ks), and runtime OSD `Memory: 64MB / 32MB / 16MB`.
- **Runtime `24 / 96 KB` DSP56001 SRAM & Full SSI Digital Audio**: Expands external DSP56001 SRAM to `32K x 24` (96 KB) with runtime OSD `DSP memory: 24KB / 96KB` toggle, full SSI Normal/Network framing + `$00E`/`$012` `ROE`/`TUE` vectors + wideband 64 kHz ADC RX, `MOVE L: A/B/AB/BA`, 2-word fast IRQs, SCI timer, and `$03E` illegal opcode traps.
- **Virtual Canon SX Laser Printer & MT32-pi USER-Port Synth**: Complete virtual NeXT 400/300 DPI Laser Printer engine (OSD `Printer: Letter / A4 / Off`, `INT_PRINTER`, `$E7` `"COPY. NeXT 1987"` boot handshake, `$C4` GPO odd-parity status protocol, paced raster DMA) + `sys/mt32pi` integration with dynamic `h1` OSD auto-hide and a 44.1->48 kHz linear interpolator & stereo mixer.
- **NVRAM Ownership, `video_freak` V-Integer, MegaPixel LFSR Brightness & 64B M10K SCC FIFOs**: Selective OSD field patching on valid `.nvr` images (`NI_RESET == 9` + checksum guard), `rom_mac` NVRAM seeding, MC68HC68T1 hex-decade year (`0xC6` = 2026), OSD `Self test` / `Load NVRAM` / `Power` / `NMI` + `F11` NMI, `video_freak` 1:1 `1120x832` V-Integer default scaling, `0x02010000` 62-state XNOR LFSR brightness PWM + blanking, inline LTC2308 SPI + 4-step ADC gain (`0 / +6 / +12 / -6 dB`), KMS `$C7` non-DMA `ASNDOUT` & `$C5 $0F` flush, and 64-byte M10K Z8530 RX FIFOs with `/RTS` watermarks + 10 MHz `RTxC`.
- **Real-Time 28 MHz Clocking, NBIC/BERR Map, `SC2` Disk & Live NeXTSTEP 3.3 Ethernet**: 1:1 real-time 28 MHz `us_tick`, NBIC registers & strict Bus-Error map, 3rd SCSI HDD (`SC2`), 53C90A `conf2` & exact 44.1 kHz CD-DA, 82077AA multi-track & software eject, and NeXTSTEP 3.3 `CHANNEL_EN_RX` IPL-6 late-chain promotion + 3-mbuf TX underflow deferral + `eth1` guest-MAC/promiscuous/macvlan support (`Main_MiSTer` #1468, #1470).
- **4-Corner Cyclone V Fit & TimeQuest Closure (`quartus_sh --flow compile NeXT`, Seed 5)**: **`39,985 / 41,910` ALMs (`95.4%`)**, `534 / 553` M10Ks (`96.6%`), `58 / 112` DSP blocks (`51.8%`), `4 / 6` PLLs; `0.000` TNS across all 4 timing corners (`+0.211 ns` `pll_hdmi`, `+0.647 ns` 56 MHz `clk_cpu`, `+1.252 ns` `clk_vid`, `+2.869 ns` `h2f_user0_clk`, `+6.603 ns` `clk_sys` at `Slow 1100mV 100C`; `+0.054 ns` worst 4-corner hold).

### Previously Merged Upstream (`NeXT_MiSTer` #11–#17 & `Main_MiSTer` #1461–#1463)
- **Motorola DSP56001, Full Z8530H SCC, ISP M2M DMA, Default-On Sound-In ADC & 16-Entry KMS Queue / Persistent `SC6` NVRAM (`NeXT_MiSTer` #17 [merged])**
- **Boot Display (`Graphical`/`Verbose`), Command/Alt Swap & `Command` + `` ` `` NMI (`NeXT_MiSTer` #11, #16 [merged])**
- **`MWF0–MWF3` 2-Bit Porter-Duff Compositing (`NeXT_MiSTer` #15 [merged])**
- **Shared Floppy/SCSI DMA, 53C90 ESP, HDD Formatting, 8 x 64 KiB Write Cache & Raw 256 MiB `.od` MO (`NeXT_MiSTer` #12–#14 [merged], `Main_MiSTer` #1461–#1463 [merged])**

## Checksums

| File | Size | MD5 | SHA-256 |
| --- | --- | --- | --- |
| `NeXT-bender-beta_20261217.rbf` (`b1ccb11`) | 4,594,148 B | `45e81e19fc8290afc3fd8aea95e43e65` | `78c2e3f3f0d103769de5604c5ac63a785e909c315aca45abfe3a46ea366ef3d1` |
| `MiSTer` (`Main_MiSTer` `7df8048`) | 1,489,832 B | `7b80caf0e2fecf6e65b35047138cc37c` | `40ec673ab2680049f47ba55fd1ec6a1c357bc5ae7f90e3bd4296a06d6b27ce5a` |
