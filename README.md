# E-mu Proteus 2000 for MiSTer

An FPGA core of the E-mu Proteus 2000 sound module (1999). It runs the unit's own operating system
(OS 2.26) on a ColdFire CPU (TG68K with the MCF5206e changes and peripherals), with the sound
engine (128 G20 voices, the H filters, the G05 effects) in the FPGA and all memory in DDR3. The
board is written from MAME's `proteus2k` research driver and the sound engine matches an integer
model of MAME's sound device bit for bit. No ROMs, operating system or samples are included.

![Front panel on the MiSTer screen](docs/panel.png)

The MiSTer screen while MIDI plays: the front panel (owner's manual p. 21) with the LCD, the firmware's LEDs (control row A-D, MIDI) and the output level meter. Each button shows its keyboard key.

## Source

The source, the tests and the design notes are in [gmcnaught/synthcores](https://github.com/gmcnaught/synthcores) under
[`cores/p2k/`](https://github.com/gmcnaught/synthcores/tree/main/cores/p2k) (the MiSTer core) and
[`cores/proteus/p2k/`](https://github.com/gmcnaught/synthcores/tree/main/cores/proteus/p2k) (the CPU and the sound engine). Each release names the commit it was built from.

## Status

| Part | Check | Result |
|---|---|---|
| CPU | bus trace against MAME from reset | identical to the OS 2.26 main screen |
| Sound engine | `snd.raw` against `p2k_render` (the integer MAME model), 22 corpus cases × 3 modes, through a DDR3 model | bit-identical |
| Board | system bench: the user's flash and a stand-in SIMM | main screen at 12.25 s (MAME 11.5 s); all 214 note starts of the `poly` case equal MAME's; the bench's audio equals `p2k_render` replaying the bench's own write log |
| Sound bus, flash SIMMs | unit bench against MAME's handlers and its `p2k::intel_flash`, 3 seeds | identical |
| Loader, save files | unit benches: downloads by bytes and direct; the save file and flash SIMM files against an hps_io model | identical |
| User flash SIMM | RENAME FLASH SIMM 106 → 108 run by the OS, in the system bench and on the MiSTer | the written SIMM file equals MAME's byte for byte |
| Quartus (release build) | `build-rbf.yml`, Quartus Lite 17.0 | 28,117 ALMs (67 %), 300 RAM blocks, 93 DSP; timing met (setup slack: core clocks +0.757 ns and +1.445 ns, HDMI +0.381 ns) |
| MiSTer | `scripts/mister/smoke.sh`, `scripts/mister/flash_smoke.sh` on the release RBF | main screen 20 s after the MGL with a 34 MB SIMM; MIDI plays (level meter), the Master key works, no sample late; the flash save file written and restored; a flash SIMM file mounted, renamed 106 → 108 by the OS and written back byte-identical to MAME's (SHA-256 ee79865e…b0d7); loading the core over a running P2K boots every time (4 of 4) |

No Proteus 2000 was available: behaviour MAME could not settle is a recorded choice (see
[`docs/plan.md`](https://github.com/gmcnaught/synthcores/blob/main/cores/p2k/docs/plan.md) and
[`cores/proteus/docs/p2k-findings.md`](https://github.com/gmcnaught/synthcores/blob/main/cores/proteus/docs/p2k-findings.md)).

## Making the files

The tools need Python 3 and run from `tools/`.

1. **System pack** (`.p2k`): the 2 MB flash image and the HD44780 character ROM
   (`hd44780_a00.bin`, MAME's). From a v1.24 flash dump (`proteus-2k-v124-28f160.bin`, 2 MB) and the
   OS 2.26 update (`p2k226.dli`):
   `python3 tools/p2k_pack.py pack p2k.p2k --font hd44780_a00.bin --dump proteus-2k-v124-28f160.bin --dli p2k226.dli`.
   The user area is erased, so the OS writes its factory presets on the first start (about 45 s)
   and the save file keeps them. `--keep-user` keeps the dump's own user data.
2. **SIMM** (`.sim`, Baby 2 MB then Big up to 32 MB). No sound ROM image is public. A stand-in
   SIMM can be built from WAV samples with `tools/p2k_build_simm.py SPEC.json OUTDIR`
   (instruments, presets and a ROM ID in SPEC; `"flash"` names a flash image made by
   `tools/p2k_flash_image.py DUMP.bin --dli p2k226.dli OUT.bin`, whose first user preset is the
   template). Then `python3 tools/p2k_pack.py simm composer.sim --baby OUTDIR/baby.bin --big OUTDIR/big.bin`.
3. **Flash SIMM** (optional): `p2k_pack.py simm user.sim --baby ... --big ... --flash` makes a
   34 MB file the OS can write (it writes only SIMMs with a ROM ID of 106-119), or `--blank` an
   erased one.

## Using the core

1. **Install:** copy the newest core from [`releases/`](releases/) (`P2K_YYYYMMDD.rbf`) to `_Devices/`
   and the files to `games/P2K/`.
2. **Load** the system pack ("Load system pack"), then a SIMM ("SIMM slot 1/2"). An MGL does both:

   ```xml
   <mistergamedescription>
     <rbf>_Devices/P2K</rbf>
     <file delay="1" type="f" index="1" path="p2k.p2k"/>
     <file delay="2" type="f" index="2" path="composer.sim"/>
   </mistergamedescription>
   ```

   The CPU restarts after each load; the main screen comes about 20 s after the MGL with a 34 MB
   SIMM.
3. **Flash save:** `saves/P2K/<pack>.sav` holds the flash (user presets, multisetups, master
   settings). It is written when the OSD opens after the OS changed the flash, or with
   "Save flash".
4. **User flash SIMMs:** mount the file as "Flash SIMM slot 1/2" instead of loading it
   (`<file type="s" index="1" path="user.sim"/>` in an MGL). The OS's Save/Copy pages (COPY USER
   BANK TO FLASH, RENAME FLASH SIMM, DUPLICATE SLOT 0 FLASH) write it; the changed parts go back
   to the file with the flash save. Mounting reads the whole file; the main screen comes about
   24 s after the MGL with a 34 MB file.
5. **MIDI:** set the UART to MidiLink. UART RX is MIDI In A (31,250 or 9,600 baud), UART TX is
   MIDI Out (the OS answers a universal identity request with `F0 7E 00 06 02 18 04 04 03 00`
   "2.26" `F7`).
6. **Panel keys:**

   | Key | Panel | Key | Panel |
   |---|---|---|---|
   | Q | Master | E | Edit |
   | M | Multi | S | Save/Copy |
   | A | Control | Space | Audition |
   | Enter | Home/Enter | ← → | cursor |
   | − = or ↓ ↑ | data entry knob | | |

7. **OSD:** master volume, filter and effects on/off (for comparison), save flash, autosave,
   diagnostics (the CPU's PC and last bus address), reset.

The screen shows the front panel (owner's manual p. 21) with the 2 × 24 LCD, its 14 LEDs lit as the
firmware drives them and its buttons shown pressed while their keys are held, an output level meter,
and a status strip (green running; the underrun box turns dark red once a sample started late).

## Limits

- MIDI In B (channels 17-32), the sub outputs (mixed to the one stereo output) and the
  Proteus 1000 are not modelled.
- The CPU runs as fast as its cache allows, not cycle-matched to the MCF5206e.
- Flash SIMMs program and erase at once (the OS's polls see "ready" on the first read).

## Licence

GPL-3.0-or-later ([`LICENSE`](LICENSE)); TG68K is LGPL-3.0-or-later; the MiSTer framework is GPL-2.0-or-later
or GPL-3.0-or-later per file. [`NOTICE`](NOTICE) lists the parts. E-mu and Proteus are trademarks of
their respective owners; this project is not affiliated with them.
