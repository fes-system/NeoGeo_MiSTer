# FES port

This fork builds NEOGEO for the FES DE25 against the FES MiSTer shell
(fes-system/fes ADR 0011). Upstream: https://github.com/MiSTer-devel/NeoGeo_MiSTer. The `master` branch mirrors
upstream; port work is on `fes`. Port files live under `fes/`; every edit to
an upstream file is marked `FES:` with its reason.

## Changes from upstream

- Video: the core feeds the shell its native pixels (CE_PIXEL, RGB, sync,
  DE) and aspect ratio. MiSTer's scaler, scandoubler and video effects are
  not built, and the menu options that only drove them are gone.
- Memory: SDRAM on both of the board's 64 MiB chips (fes.mister-shell 1.7);
  DDRAM (V ROMs, M1, memory-card and save areas) through the shell's DDRAM
  window (fes.mister-shell 1.4). Games whose program and sprites
  need more than the two chips' 128 MiB are refused.
- SDRAM read: the words come through the shell's `fes_sdram_capture`, in the DQ
  pins' own registers, on a third PLL output 7.6 ns after `CLK_96M`
  (`fes/sdram.toml`). A register in the fabric took them 2.4 ns earlier, with
  0.52 ns of setup in an analysis that knows no board delay. `sdram_mux` still
  takes each word on the same edge, so the core sees no change. The start-up
  also loads the extended mode register of the DE25's chips (full drive
  strength), as their data sheet's start-up sequence does.
- SDRAM rows and refresh: each chip gets the 80 ns it needs after a refresh, a
  single write closes its row with a PRECHARGE of its own, and every `PCK1` in
  the vertical blank makes a refresh, 3,552 a frame. Upstream took every second
  one, too few for the 8192 that the chips want in 64 ms. `sdram_mux` times
  them so that the 68000 never waits for one.
- ADPCM sound: the V ROM is in the HPS's DDR, which answers later here than on
  a DE10-Nano. `neogeo.sv` holds the YM2610 for a late ADPCM-A byte from 8
  clocks earlier; upstream's hold came after the clock that takes the byte, so
  the voice played the byte before and was distorted to the end of its sample.
  `ddram.sv` reads ahead for each of the six ADPCM-A voices, not for all six
  in one place, so that a late byte is rare.
- Quartus Pro and Agilex 5: initial values at module scope, declarations
  before use, split mixed declarations, nets for ports driven by instances,
  VHDL package order, six .v files compiled as SystemVerilog, and dpram on
  one clock with new-data reads. Each edit is marked `FES:`.
- Loading: the FES runtime sends the cartridge, the system ROM, LO and SFIX
  through the same ioctl indices as Main_MiSTer's .neo loader. The BIOS
  comes from the user's own files and is never part of this repository or
  any FES package.
- Not ported yet: Neo Geo CD, memory cards and saves.
