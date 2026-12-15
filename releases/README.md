# Prebuilt MiSTer Binaries (`bender65816/NeXT_MiSTer`)

Ready-to-run FPGA core bitstream and paired `Main_MiSTer` ARM binary combining our open upstream pull requests (`NeXT_MiSTer` #11–#16 and `Main_MiSTer` #1461–#1463), verified end-to-end through a fresh Stage 1 + Stage 2 NeXTSTEP 3.3 installation on DE10-Nano hardware.

## Installation on MiSTer SD Card

1. **Core bitstream**: Copy `NeXT-bender-beta_20261213.rbf` to `/media/fat/_Computer/` (or `/media/fat/_Test/`). It appears in the MiSTer menu as **`NeXT-bender-beta`** alongside any existing `NeXT` core and shares `/media/fat/games/NeXT/`.
2. **Paired `MiSTer` binary** *(required until `Main_MiSTer` PRs #1461–#1463 merge upstream)*: Back up `/media/fat/MiSTer`, copy `releases/MiSTer` to `/media/fat/MiSTer`, and reboot MiSTer.
3. **Boot ROM**: Place `Rev_2.5_v66.BIN` at `/media/fat/games/NeXT/boot1.rom`.

## Included Improvements

- **68040 MMU/Cache/Core/FPU fixes (`NeXT_MiSTer` #12)**: Fixes nonresident ATC fast-hit heap corruption during multithreaded Stage 2 `BuildDisk.app`, M10K mixed-port snoop/store-hit hazards, memory-destination page-fault CCR preservation, and FP register file MLAB read-during-write bypass.
- **Shared Floppy/SCSI DMA, 53C90 ESP & HDD Formatting (`NeXT_MiSTer` #13, #14 + `Main_MiSTer` #1461)**: Fixes `flp_active` overrun handover, `MODE_DMA=0` multi-sector `TRANSFER PAD`, missing ESP commands (`0x45`, `0x1A`, `0x27`, `0xC1..0xC3`, immediate `MESSAGE REJECT`, `MSG_ABORT`), fixed-VHD `conectix` footer stripping, `<32,768`-cylinder 4.3BSD CHS geometry scaling, and HDD formatting/verification CDBs (`FORMAT UNIT`, `MODE SELECT/SENSE 10`, `READ DEFECT DATA 10`, `VERIFY`, `WRITE AND VERIFY`, `SYNCHRONIZE CACHE`).
- **8 x 64 KiB HDD Write-Coalescing Cache (`Main_MiSTer` #1462)**: Eliminates 512-byte synchronous write amplification during `newfs` and OS package extraction.
- **Raw 256 MiB `.od` Magneto-Optical Support (`Main_MiSTer` #1463)**: Transparent `1024B <-> 1296B` Reed-Solomon sector translation.
- **`MWF0–MWF3` 2-Bit Porter-Duff Compositing (`NeXT_MiSTer` #15)**: Hardware monochrome raster ops across VRAM (`0x0C..0x0F`) and main RAM (`0x10..0x1F`) with canonical D-cache snooping.
- **Boot Display, Command/Alt Swap & `Command` + `` ` `` NMI (`NeXT_MiSTer` #16)**: OSD toggles for `Verbose`/`Graphical` boot and `Alt`/`Win` Command mapping, plus `Command` + `` ` `` ROM monitor `INT_NMI`. *(Note: in this `20261213` bitstream, initial power-on OSD defaults are `Verbose` boot and `Alt` = Command; toggle in the OSD and save settings if you prefer `Graphical` or `Win` = Command.)*

## Checksums

| File | Size | MD5 | SHA-256 |
| --- | --- | --- | --- |
| `NeXT-bender-beta_20261213.rbf` | 4,466,320 B | `90bd9828829a0087bacf694cf0b7f9e4` | `744d305560b5956be5b01feacfaede649e3b817f7b0019654daf719ac57252d1` |
| `MiSTer` (`Main_MiSTer` `5b8544c`) | 1,477,432 B | `ea408aa5fe41a91e0c94b6d253cd3ac6` | `102e28a35b707417110b66de388db8ce0b6b1cc5be540fac469a020c882ba969` |
