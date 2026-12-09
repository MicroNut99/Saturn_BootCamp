# Evolution 1 - what the first full reading of Saturn BootCamp found

Written 9 Dec 2026 by an AI (Claude) reading this repository at commit `98f43c3`, for the next AI that works here.
It follows the practice of [CD32X BootCamp](https://github.com/MicroNut99/CD32X-BootCamp), whose `Evolution1-4.md`
record each full reading of that kit.

## What this document is

A record of what the documents in this repository say, read line by line, put in one place: the owner's set-up
and rules, how a Saturn disc boots, the memory map, the rules learned on the console, and every manual's facts that
a Saturn game here depends on - with the places where the documents disagree with each other.

It is **notes, not a replacement for the documents**. It says where each fact comes from so it can be checked, and
it lists what has not been read yet. A later full reading adds `Evolution2.md`; it does not rewrite this one.

## Why the next AI must read all of the documents, not only this one

The next AI's project here is a Saturn game that boots from a CD-R on the owner's console (the boot stack,
`hello/` and the build in the README's plan, or a port like R-Type Leo Saturn). Every part of the documents bears on
that, for these reasons:

1. **A disc that breaks the format does not boot.** The System ID fields, the security code, the area codes, the
   1st Read File, the track order and the ISO9660 layout (ST-040) are checked by the boot ROM. One wrong field and the
   console shows nothing - and an emulator may boot it anyway.
2. **The console breaks what emulators allow.** docs/01 is a list of faults that ran clean in Ymir and failed on the
   console: palette writes outside the blank, a VDP1 list rewritten while drawn, SMPC commands near V-BLANK-IN, A-bus
   registers written during an access, code in the RAM cart. Each one is in a manual too (SCU Precautions, SMPC,
   VDP1, VDP2, Hitachi's SH7604). The manuals are where the next fault is found before it is hit.
3. **The manuals are 1994 drafts and disagree.** "1.5 MB" vs 2 MB of work RAM, A-bus 14 vs 28 MHz, mesh on odd vs
   even pixels, slave entry vector 0x164 vs 0x94 in one document. Only reading all of them shows the disagreement,
   and the rule here is that the later document wins and the disagreement is written down (README).
4. **The hardware is shared and timed.** Two SH-2s on one bus, caches that do not snoop, VDP2 VRAM slots per bank,
   SCU DMA restrictions by bus, CD reads that must not overlap cart reads. A game that ignores one of these works
   until both CPUs are busy - which is when it matters. The figures are spread over every manual.
5. **The libraries and tools are the working examples.** The HTML set (Programmer's Guide, SGL tutorial and
   reference) and the Developer Tool Kit CD (SBL, SGL, samples, FAQ) show how Sega's own code drives the hardware -
   e.g. SBL's `manper.txt` is where R-Type Leo found that INTBACK belongs in V-BLANK-OUT.
6. **Some facts are in only one place.** Four examples:
   * the CD block's registers and command protocol exist only inside the closed CD library (Part 9);
   * the SCSP's CD-DA mixer settings and VDP2's techniques section exist only in the 1997 Japanese edition (Part 8);
   * SGL's memory layout is only in MEMORY.TXT (Part 7);
   * the SCSP timer arithmetic Sega actually used is only in its sound driver's source (Part 9).

   A reading that skips a source misses those facts, and the table of disagreements below shows that the documents
   that do overlap often disagree.
6. **Measured costs decide the design.** A cache miss costs ~10 cycles in RAM-H, ~60 in RAM-L, ~107 in the cart;
   a frame is ~447,000 cycles. Where code and data live is the first design decision, not an optimisation.

## Reading status (this pass)

Read in full, every line: README.md, docs/01, and the PDFs *Saturn Introduction Manual* (ST-155), *Introduction to
Saturn Game Development* (1994), *Saturn Overview Manual* (ST-103), *Developer Technical Support Saturn Training*
(1994), *Disc Format Standards Specification Sheet* (ST-040), *SCU User's Manual* (ST-097), *VDP1 User's Manual* (ST-013) and its supplement, *VDP2 User's Manual* (ST-058, all
15,388 lines), *SCSP User's Manual* (ST-077; its figure-only pages checked as images), *Dual CPU User's Guide* (ST-202), *SCU Final
Specifications: Precautions* (ST-210), *Developing PAL Compatible Software*.

*SMPC User's Manual* (ST-169) also read in full. That completes the 14 PDFs. They were read as extracted text; where
the text lost a figure or table, the page was rendered and read as an image (all such pages of the SCSP manual, Table
12.2 of the VDP2 manual). Other figure-only pages of the earlier manuals were not all re-checked as images - a later
reading should do it.

`hyousi_tutorial.zip` has been read in full (its section below says how): the hardware manual folders (checked
against the PDFs), the boot ROM and disc format pages, the whole Programmer's Guide (System Library, CD library,
graphics, sound/DMA/cache/interrupt/memory/timer/debug/compression/PCM libraries, the sound driver manual, the sample
game, sample data, CD simulator, virtual CD and CD-R tools, branch playback), the Software Creation Standard and its
three separate volumes, the Sound Tool Guide, the Authoring Tool Guide, the SGL Reference and the SGL Tutorial.
The HTML set's figures and tables are GIFs; where a page's facts live only in an image (SGL memory maps, the
ATTRIBUTE value tables, the SCSP formula) this reading did not see them - a later reading should.

The Developer Tool Kit CD has been read (its section at the end says how). That covers:
* its release notes, the online manual 2.50's change history (errata against the English set) and all 52 Developer's
  Information notes (STN-1..52);
* the whole FAQ (Ver. 1.03, all eleven sections), and Software Creation Standard 3.00 with its three volumes;
* the Tone Editor manual and the sound manuals (driver 2.20 guide, know-how, tool manuals);
* XBLD, ADDCDW, the MPEG library, the Cinepak manual and the Graphic Tools Guide;
* every TXT manual, readme and release note on the CD: SBL's per-library manuals, the sample manuals, the SGL DOC folder
  including MEMORY.TXT, and the tool notes.

Some of it was checked by script, and every difference or flag was read:
* the SGL text reference and the XBLD/ADDCDW text manuals, against the online pages;
* the online hardware, Programmer's Guide and SGL pages, against the English set. The new VDP2 section 15.4, the
  rewritten SCSP chapter 1 and the online-only CD Communication I/F MPEG part were read in full (Part 8);
* the 885 source and header files. The closed CD library was disassembled (Part 9).

The R-Type Leo Saturn notes docs/01 cites have been read too (their section follows the Tool Kit CD's).

**What this reading did not do**, so the next one can:
* read the SBL library and sample source line by line (Part 9 checked it by machine and read only what the checks
  flagged);
* look at the figure-only pages of the PDFs other than the SCSP and VDP2 ones as images;
* look at the GIF figures of the HTML sets (the online 2.50 set's too);
* open the Macintosh (HFS) half of the Tool Kit CD;
* find the bit layout of an SCSP DSP step, which none of the text, source or online manuals holds.

## Where the documents disagree (so far)

| Subject | One says | Other says | Use |
|---|---|---|---|
| Work RAM | 1.5 MB (Intro to Game Dev, Apr 1994; DTS slides) | 2 MB = 16 Mbit (Overview, DTS block diagram) | 2 MB (later; README agrees) |
| A-bus clock | 28 MHz (Intro to Game Dev) | 14 MHz (DTS Training) | open - the SCU manual gives no A-bus clock (SCU, DSP D0 bus 28 MHz, X/Y 14 MHz) |
| VDP1 mesh | pixels where x+y even are drawn (Overview) | x+y odd (DTS slide) | even: the VDP1 manual (XLSB XOR YLSB = 0) |
| Slave entry | SYS_SETSINT(0x164, ...) (ST-202 §4.3) | SETSINT(0x94, ...) in its own sample (§8.1) | **both, for different things** (corrected by the Tool Kit CD; an earlier version of this row said 0x164 only): **0x94 = the slave's start address** - SYS_SETSINT(0x94, entry) writes 0x06000250, which SBL's SPR_SLV.C calls "BOOT ROMs dispatch address" and sets before SSHON (STN-28 §4.3 says the same); **0x164 = the slave's FRT input-capture vector** (0x06000400 + 0x64*4), set from the master (STN-28 §5.1) |
| 1st Read Address minimum | "> 60020000H + IP SIZE" (ST-040, typo) | System ID at 0x06002000 (same doc) | > 0x06002000 + IP SIZE |
| SCU indirect DMA table | read, write, count; end flag bit 31 of the last count (SCU manual v3, Jul 1994) | count, write, read; bit 31 of the last read address; table aligned to its size (ST-210 No.25, Oct 1994) | ST-210 (later) |
| SCU DMA status register 0x25FE007C | described in full (SCU manual v3) | "deleted" (ST-210 No.13: 0x25FE0070-7C) | don't rely on it |
| SCU DMA channels | "2 ch" (Overview Table 2.1) | 3 levels CPU + 1 DSP (Overview Table 3.2, DTS) | 3 levels (2 at once keep priority, ST-210 No.20) |
| VDP1 manual's first edition | 20 Feb 1994 (ST-013-R3 revision history) | 20 Mar 1994 (ST-13-SP1) | either; it is the version-1 chip edition |
| CLUT entry MSB for RGB | "If RGB code, MSB = 0" (VDP1 manual 5.2) | RGB codes have MSB 1 (everywhere else in the same manual) | MSB 1 |
| VDP1 jump mode 100b | "Jump Next" (DTS slide) | the pattern gives "Skip Next" | Skip Next |
| VDP2 0x18000C (VRAMCE, VRAMSL) | VRAM change enable / select bits (VDP2 15.3 bit map) | "RESERVE", all bits unused (VDP2 16.1 register map) | treat as unused |
| VDP2 RAMCTL bit 15 | CRKTE (VDP2 ch 6, 16.3) | unused (16.1 register map) | CRKTE |
| VDP2 plane size 10b | 2 H x 2 V pages (15.3 bit map) | invalid, 11b = 2x2 (ch 4, 16.3) | 11b = 2x2 |
| VDP2 CRAM mode 2 | "RGB each 5 bits" (15.3 bit map) | RGB each 8 bits, 1024 colours (ch 3, 16.3) | 8 bits |
| VDP2 extended colour calc, line colour on, both enables 1 | 2:1:0 for CRAM mode 0 (Table 12.2, as printed) | 2:1:1 for CRAM modes 1/2; 2:1:0 sums to 3/4 | open - check on the console |
| SCSP timer period | (255 - TIMx) x count period (text) | 0x00 -> 256 periods, 0xFE -> 1 (Table 4.37) | open - one count apart; measure. The online SCSP manual (2.50) says the timers count up and interrupt at 0xFF, which gives 255 - TIM, but its own table still gives 256 periods at 0x00 (and prints the formula as "225 - TIM") . Sega's sound driver source settles the practice: it computes every interval as (0xFF - TIM) x prescale samples (timer A 0xFF-0xB1 = 177 samples = 4.0136 ms) - use 255 - TIM |
| SCSP DSP microcode | field names only (SCSP manual Fig 5.1) | programming model only: 128 steps x 64 bits, COEF 64 x 13-bit, ADRS 32 x 16-bit (dAsms, Sound Tool Guide) | the 64-bit bit layout is in neither, nor in the online 2.50 SCSP manual (MPRO[63:0], four words per step at 0x100800, layout only in a figure); still to find in the Tool Kit CD's sound tools or source |
| SMPC SR during INTBACK | b7 0, b6 1, b5 PDE, b4 RESB (SMPC manual ch 2) | b7 1, b6 PDL, b5 NPE, b4 RESB, b3-0 port modes (ch 3) | ch 3. Sega's own V_GUN sample header defines SR b6 PDL, b5 NPE and PDE (one bit, two names), b4 RESB, b3-2 P2MD, b1-0 P1MD |
| SMPC quiet time after V-BLANK-IN | "300 ms" (one sentence, 2.2) | 300 us (everywhere else) | 300 us |
| INTBACK issue point | VBI + 300 us .. V-BLANK-OUT (SMPC manual) | from the V-BLANK-OUT interrupt (docs/01, SBL manper.txt) | docs/01 - proven on the console |
| STACK-S default | 0x06000D00-0x06000FFF (ST-040, May 1995) | 0x06000E00-0x06000FFF (HTML Disc format standard, 1996 set; Tool Kit FAQ) | 0x06000E00 (two later sources agree, and MANSYS: slave stack 0x06000E00-0x06000FFF, master 0x06001000-0x06001FFF); still set STACK-S explicitly. SGL's MEMORY.TXT draws the slave stack at 0x06000800-0x06000FFF and SGL's default SlaveStack ends at 0x06001E00, inside the boot ROM's master stack - safe only because SGL moves the master stack to 0x060FFC00 |
| Low Work RAM-H system area | 0x06000000-0x06000DFF vectors and resident routines, unusable by games (MANSYS, FLD 1.22) | "Boot ROM BIOS functions" 0x06000000-0x060007FF (SGL MEMORY.TXT diagram) | 0x06000DFF (the system library's own manual) |
| STACK-M/S ranges, 1st Read Address range | not given / RAM-H only (ST-040) | STACK-M 0x0600B000-0x06100000, STACK-S 0x0600A200-0x06100000; 1st Read may also be RAM-L 0x00200000-0x00300000 (HTML) | HTML adds; ST-040 doesn't forbid. MANSYS and sample IP 1.31 agree: RAM-L 0x00200000-0x002FFFFC, RAM-H 0x06002000 + IP size .. 0x060FEFFC (0x060FF000 up is used while loading) |
| Area codes | eight types; order of symbols and codes need not match (ST-040) | four types (J, T, U, E); keep the same order (HTML c03); "as of 4 Apr 1995" B, K, A, L abolished (Software Creation Standard 2.00) | J/T/U/E only, in the same order |
| Korea's area codes | UT (Software Creation Standard 2.00) | JT (Standard 3.00, table of 20 Dec 1996) | JT (later) |
| Writing back the boot ROM's audio/language settings | never (Standard 2.00) | write back what the player deliberately changes in options; never an automatic change (Standard 3.00) | 3.00 (later) |
| GFS file attribute bits | FORM1 0x80 (Programmer's Guide c05, App. C) | DIR is also 0x80 in the same list | **settled by SBL 6.21 `SEGA_GFS.H`: DIR 0x80, CDDA 0x40, INTLV 0x20, FORM2 0x10, FORM1 0x08, END_TBL 0x01**; the GFS manual's own errata table (SEGALIB/MAN) also corrects FORM1 to 0x08 |
| SBL frame-change "no erase" bit | b14 (SPR_2FrameChgIntr) | b15 (SCL_SetFrameInterval) | **b15**: in SBL 6.21 source SPR_2FrameChgIntr passes its value straight to SCL_SetFrameInterval, which tests `count & 0x8000`; the source comment says b15 too |
| Sound driver ranges | song 0-255, priority 0-7 (SND library, c07) | song 0-127, priority 0-31 "undecided" (driver manual, c08) | the driver manual (it is what parses the command) |
| YAMAHA 3D sound height | 0 above, 32 front, 64 below, 96 behind (c08 4.2.1; driver 2.20 guide section 2; know-how CC83) | 0 below, 32 eye level, 64 above (c08 6.9.2; driver 2.20 guide command 11h) | open - every edition contradicts itself; measure with that DSP program |
| VCD sector rate / channel numbers | 75 or 150; channels 0-255 (VCD manual) | 1-65535; channels 0-250 (VCD supplement) | the supplement (later) |
| Sequences per bank | up to 512 (Sound Tool Guide, production precautions); up to 256 (FAQ, sound) | song 0-127 (driver manual c08; slSoundRequest table) | 0-127 - the command byte the driver parses |
| Rotation parameter area | ROTSCROLL table 0x60 bytes (SGL Reference, slRparaInitSet) | 0x100 (SGL Tutorial 8-6) | reserve 0x100: A and B tables together are 0xC0 |
| SGL sound pan | -127..127 (SGL Reference) | -128..+127 (SGL Tutorial 14-2) | -127..127; the low 3 bits are dropped anyway |
| SGL text plane | NBG0, 64x64 cells (Reference slLocate; Tutorial 8-5, 8-10) | "rotary scroll screen" (Tutorial 8-12, once) | NBG0 |
| CRAM mode 2 colours | 1024 of 16.7M (Tutorial 8-5 table text, VDP2 manual) | "2048 of 16.77 million" (Tutorial 8-5, one sentence) | 1024 |
| VDP1 polyline command | select bits 0100b (VDP1 manual 7.8 text) | 0101b (manual 2.50 errata; the command table's "5 polyline") | 0101b |
| SCSP common control | an IE bit beside OF/OE/IO/IF; MIEMP flag (SCSP manual) | IE and MIEMP deleted (manual 2.50 errata) | deleted |
| VDP2 normal mode + VDP1 hi-res | not ruled out (VDP2 manual 1994) | forbidden; VDP2 hi-res + VDP1 normal/rot16/rot8 allowed (STN-22) | STN-22 |
| SH-2 direct mode (SMPC) | a documented peripheral mode with MD access procedures (SMPC manual) | forbidden except for the Virtua Gun; procedures deleted (STN-42, errata) | forbidden |
| Sound driver system interface work addresses | table "480H-4FFH" printing 0x441-0x447, timing flag 0x4A0, control 0x4A1 (driver 2.20 guide); TrueMotion FAQ 0x25A004A1; know-how "0x25A00443 bit 7 = mono" | timing flag 0x4E0, enable 0x4E1 (same guide's text); SBL SND_MAIN.C 0xE0/0xE1 from 0x400; SGL Cinepak samples `0x25a004e1 = 0` | **the table is 0x40 low throughout: 0x480 interrupt control, 0x483 sound mode, 0x4E0 timing flag, 0x4E1 handshake enable** (library source) |
| Stereo/mono bit (0x25A00483 bit 7) | 1 = stereo (SGL FAQ) | 0 = stereo, 1 = mono (driver 2.20 guide; SEGA_SND.H SND_CTRL_OUTPUT_MONO = 1<<7) | 1 = mono (library source) |
| XA ADPCM levels | B = 18.9 kHz, C = 37.8 kHz (know-how) | B = 37.8 kHz, C = 18.9 kHz (FAQ; ADPCM Encoder manual; the XA standard) | B = 37.8, C = 18.9 |
| SMF tracks | 16 + tempo (FAQ, know-how) | 32 including tempo (sequence error list) | 32 is the converter's limit; the driver plays MIDI channels 1-16, so 16 is the usable limit |
| VDP2 2-word pattern name, flip bits | HF bit 15, VF bit 14 of the first word (Graphic Tools Guide, SEGA2D format) | VF bit 15, HF bit 14 (VDP2 manual) | VDP2 manual |
| SH-2 byte access to the sound block | forbidden (online 2.50 SCSP manual ch 1) | Sega's sample IP 1.31 writes the byte 2 to 0x25B00400 (MEM4MB) | word writes (0x0200, as the same manual says) |
| CD block register addresses | not in any manual (the CD Communication I/F library is closed source) | CDC 1.22 disassembled: HIRQREQ 0x25890008, HIRQMSK 0x2589000C, CR1-CR4 0x25890018-0x25890024, data 0x25898000 / 0x25818000, MPEGRGB 0x25810028 | the library's; see Part 9 for the protocol and command codes |
| SCSP master register for CD-DA / MPEG audio | `0x25B00400 = 0x000F` (MPEG library appendix) | MEM4MB must be 1 (STN-51); driver start-up writes byte 02h there (driver 2.20 guide) | keep MEM4MB = 1 (0x020F). Settled: the online 2.50 SCSP manual itself prints 0x25B00400 = 0x020F for CD-DA, and 0x0200 right after reset |
| CD-DA / MPEG audio EFSDL | 7 (MPEG library appendix example) | 110b = 6, i.e. 6 dB below maximum (STN-29, which the appendix cites) | 6 (Sega's own VCD sample 2.01 replaced its direct SCSP writes, including 0x25B00400 = 0x000F, with SND_SetCdDaLev(6, 6) - this also supports the MEM4MB row). The online 2.50 SCSP manual reconciles them: EFSDL 7 (0 dB) only while CD-DA is the only sound, lower when anything else plays - so 6 in a game |
| SH-2 clock | 28.6 / 26.8 MHz (README) | NTSC 28.64 / 26.84 MHz, PAL 28.44 / 26.66 MHz (SGL INIT.TXT) | the README's values are NTSC; a PAL console runs about 0.7 % slower |
| Backup library work area | 8192 bytes (BUP manual) | 8312 bytes = Uint32[2078] (BUP 1.25 notes), plus 16 KB where the boot-ROM routines are unpacked | 8312; keep both areas global for as long as backup is used |
| Sound map change, load flag | "the MSB of the 4th byte" of each map entry (SGL HOSOKU) | MSB of byte offset 4, the 5th byte (MAPCHG readme; slSndMapChange's struct {ID, ST_Addr[3], LdFlag, ...}) | offset 4 (the struct) |
| SGL PCM struct | {mode, channel, level, pan, pitch, eflevelR/efselectR, eflevelL/efselectL} (SGL SOUND.TXT) | 3.20 added totalLevel; old structs must append 0 (SGL 3.20 release notes) | append totalLevel with SGL 3.20 |
| SGL window Z limit (slWindow) | 0x7FFF (to 3.03) | 0x1FFF (3.04), 0x3FFF (3.20) | the linked version's; 0x3FFF for 3.20 |
| SGL default work-area layout | MAX_POLYGONS 1700, Zbuffer 0x060C4FF8, CLOfstBuf 0x060ECDC8 (MEMORY.TXT list); sizes 0x5400/0xFC00 that are 1786 polygons | MaxPolygons 1786, CLOfstBuf 0x060C5400, Zbuffer 0x060C5800, SpriteBuf 0x060C6000 (same file, customisation example); diagram CLOfstBuf 0x060ED408; workarea.c computes a fourth | take it from the workarea.c of the linked SGL; none of the printed tables |
| SGL Gouraud table in VDP1 VRAM | 0x25C7FF00 (MEMORY.TXT text) | 0x25C7FEF8 (same file's diagram) | 0x25C7FEF8 = 0x25C80000 - 0x108 |
| CPU-DMA channels under SGL | ch1 reserved by SGL for sound transfers; apps use ch0 or slDMACopy (SGL 2.0 notes) | ch0 = sound transfers + slDMACopy, ch1 = V-blank scroll transfer, reserved (SGL_FAQ); SBL PCM 1.26 also takes ch1 | treat both channels as SGL's while SGL runs; copy with slDMACopy |

## Notes, by source

### Owner's set-up and process rules (README, docs/01)
- Console: Saturn (NTSC/PAL) with Fenrir ODE (20-pin and 21-pin units), 4 MB RAM cart = Action Replay with Pseudo
  Saturn Kai; SAROO via other players.
- Toolchain: sh-elf GCC + libyaul or Jo Engine (both allowed, R-Type Leo rule 5). Host Linux/WSL, make, Python 3.
- Emulator: Ymir for every run (R-Type rule 7), built as a library with SH-2 cache emulation on, plus the console
  model: tools/ymir/ymir_fetch.patch (on Ymir 166a7fd: instruction fetch that misses/reads through cache costs region
  access time) + YMIR_T="6000000-7ffffff:9:1,200000-3fffff:59:1,2000000-4ffffff:106:1". tools/ymir/ymir_run,
  bench_run.sh (in R-Type Leo repo). Model within 5-14 % on timing discs; still optimistic for both CPUs on the bus
  (slave VDP upload 44-56k cycles console vs 22-24k model). MAME 0.264 = reference for what the game should show
  (rule 2). An emulator pass never counts as a console pass. "PC proves, emulator filters, console decides."
- Ymir never draws CRAM-outside-blank dots; a colour bar on the last boss never reproduced.
- Test slow paths: leave a menu after >3 s (watchdog clock not reset), start on two adjacent frames, attract mode
  minutes with no input.
- Keep build inputs off the container (R-Type lost its workspace; back up what git doesn't hold).
- Several manuals are 1994 drafts; where two disagree the later wins, and the disagreement gets a note in the README.

### Boot (README, from ST-040 §4)
Boot ROM reads IP from disc system area: System ID (0x100) + Security Code (0xD00, SYS_SEC.OBJ unchanged) + Area
Code Group (SYS_AREJ/U/E/T...) + AIP. Checks, shows SEGA SATURN logo; during logo (2-3.5 s) loads 1st Read File (file
identifier 2) to 1st Read Address (loaded not started); runs AIP on master.
System ID fields: IP SIZE 0xE0 (0x1000-0x8000, mult of 4); STACK-M 0xE8 (0 = 0x06001000-0x06001FFF); STACK-S 0xEC
(0 = 0x06000D00-0x06000FFF); 1st READ ADDRESS 0xF0 (0 = none); 1st READ SIZE 0xF4 (ignored for CD). Sega's sample IP
System ID at 0x06002000.

### Machine (README)
2x SH-2 28.6 MHz (26.8 other clock mode), one bus. SCU owns A/B/CPU buses, DMA, DSP. VDP1 sprites/polys into two
2 Mbit framebuffers. VDP2 up to 5 BG planes, scroll/rotation, colour RAM. SCSP + 68EC000 11.3 MHz. CD block: SH-1
20 MHz, 4 Mbit buffer. SMPC: resets, pads, RTC. RAM: 2 MB work (16 Mbit), 512 KB sound, 12 Mbit video. (1994 intro
says 1.5 MB work RAM - later 16 Mbit wins.)

### Console rules (docs/01, R-Type Leo V12-V39, 3-9 Dec 2026)
- Cache-line miss: RAM-H 0x06000000 ~10-13 cyc; RAM-L 0x00200000 ~60-63; 4 MB cart 0x02400000 ~107-110. Hits/writes
  ~9-11 everywhere. Sega FAQ: 7 / 56 clocks miss RAM-H/RAM-L; ~25 clocks per word from cart at 3-wait.
- 320-px frame = ~447,000 SH-2 cycles (26.85 MHz), FRT-measured. Run code from RAM-H (stock Ymir 2.5-3.4x too fast).
- No code in the cart: bit 4 of 16-bit words flipped in the same blocks, no writes (cause unknown, maybe refresh starved
  by both CPUs). Cart = checked store: sums, copy to work RAM before use, reread bad pieces from disc. 21 of its 4 KB
  graphics blocks changed in 35 min of play.
- Never read the cart while the CD is read (Sega FAQ); R-Type uses a lock (pgs.c).
- Two SH-2s: one writer per shared word, write through cache; other CPU reads via cache-through. Write past cache
  doesn't update writer's cached copy (SH7604 8.4.2/8.4.3/8.5.3, ST-202 §7). Purge whole cache with cache off (CE=0,
  then CP; SH7604 8.4.6/8.5.5). Before RTE after clearing the interrupt source: read the device once and run an
  instruction (SH7604 5.7) - SCU mask written as handler's last act broke this. Mutual watchdogs: reset both clocks
  during legit pauses.
- VDP2 VRAM 2 banks, CPU access in display: CPU slot in BOTH banks' cycle pattern regs; slot before first CPU slot
  "no access" in both. R-Type set A0/A1/B0/B1: 4567 FEEE / FFFF FEEE / 0123 FEEE / FFFF FEEE.
- CRAM only in vblank (dots on first two lines otherwise); write only changed colours, watch VCNT.
- Never rewrite the VDP1 list being drawn: two lists, switch with one word.
- Budget uploads for console (twice the model). RGB sprite pixel takes sprite priority register 0.
- No SMPC command within 300 us of V-BLANK-IN; INTBACK from V-BLANK-OUT (SBL manper.txt). Jo Engine did it at VBI.
- A-bus set regs written after an A-bus read ended (ST-210 No.11): read the cart once first.
- 4 MB cart init (Sega): write 1 to 0x257EFFFE, ASR0 0x25FE00B0 = 0x23301FF0, AREF 0x25FE00B8 = 0x13. Not on SAROO.
- Loading the cart: Jo Engine's reader DMAs CD block port straight into the cart (works on Fenrir+AR). V31-33 via work
  RAM + CPU copy + readback stopped at load on console ("NO COLD.BIN"), ran in Ymir; unknown why.
- Sound: CD audio passes through the SCSP (EXTS input, mixer); wrong SCSP sample clock = wrong CD audio. Once the SCSP
  clock ran ~1/7.8 speed, sinking; gone after power cycle; cause unknown. V19 measures it with SCSP timer A at load.
- Fenrir DirectBoot (launch choice A, skips BIOS): same disc boots on 20-pin, never on 21-pin ("...failed at retry");
  a 612-byte blue-screen first file never ran. Choices Z (full boot) and C (cart boot) work. Header oddities from
  Jo Engine (maker JO-ENGINE, blank product number, 1st read size 0) not shown to matter.
- Pseudo Saturn Kai on AR sits as the 4 MB cart; boots Fenrir menu or disc via BIOS.
- SAROO: one FPGA for CD block + RAM cart; own program at 0x02000000 (CS0) replaces BIOS backup library; sets ASR0 =
  0x38803880, Sega's 0x23301FF0 breaks it (56 of 64 KB blocks bad; save code address error at 0x0200xxxx). User fix:
  SAROO/saroocfg.txt M_605DB42=0009 (NOP over the ASR0 store). Detect: 0x06000358 = 0x02xxxxxx THEN 0x25807000 = 0x5253
  "SR" (pointer first so others never touch CS2). V39 main.c jo_main; not yet run on SAROO.
- Saving: BIOS backup library runs on master and uses SMPC - save where a pause isn't seen. On SAROO saves go to its SD.

### Sega Saturn Dual CPU User's Guide ST-202-R1 (12 Dec 1994, v1.2)
- Complete shared mode: slave shares all external devices; same program and reset vector; boot ROM tells them apart.
  Contention: one waits.
- FRT input capture: write 16-bit to 0x21000000 -> slave; 0x21800000 -> master (v1.2 fixed it from 28000000H).
- Clock change: SMPC puts slave in reset; restart with SSH_ON (0x02).
- Program sharing: either CPU runs from anywhere (except cache-as-RAM). Separate stacks (boot ROM). Globals need care.
- Slave start: boot ROM; master sets entry SYS_SETSINT(0x164, EntryFunc) then SSH_ON. Example uses SETSINT(0x94, ...)
  (sample code) - note discrepancy 0x164 vs 0x94 in the same doc. (Resolved later: 0x94 is the start address, 0x164
  the FRT input-capture vector - see the table.)
- Boot ROM init of slave: VBR = 0x06000400, SP = 0x06001000, only FRT input capture interrupt enabled (0x64, level 1 as
  printed here; level 15 in the System Program manual and in STN-28 v1.1).
  Master registers slave's vector 0x64 via 0x164.
- Polling: disable FRT IC interrupt (TIER = 0x01), poll FTCSR bit 0x80, clear FTCSR = 0.
- No snoop: reader does cache-through (+0x20000000) or invalidate (write 0 word at addr+0x40000000: invalidates the
  16-byte line).
- Sample InitSlaveCPU: wait SMPC SF, SF=1, COM=SSHOFF, wait, short delay, SF=1, COM=SSHON, wait. Slave loop polls
  FTCSR & 0x80, calls SlaveCommand read via +0x20000000. Master: SlaveCommand = fn; *(u16*)0x21000000 = 0xFFFF.
- Virtual CD tool (27 Sep 1994): EPROM 3.2, VCDEMU 1.70, VCDPRE/VCDBUILD 2.13 (~500 file limit), VCDMKTOC, SWAP.EXE
  (CD-DA endian swap).

### SCU Final Specifications: Precautions ST-210 (16 Oct 1994, v1)
01 no SCU-DMA writes to A-bus. 02 no SCU-DMA reads from VDP2. 03 VDP1 register writes word only (reads any size).
04 no SCU-DMA to WORK RAM-L (only RAM-H). 05 SCU registers via cache-through (cache line fill reads neighbours,
may hit read-prohibited regs). 06 no access to unused regs, esp. 0x25FE00AC. 07 never write IST 0x25FE00A4.
08 no CPU A/B-bus access during A<->B DMA (SDRAM not refreshed while waiting -> hang). 09 A-bus preread bits (ASR0/ASR1
bits 31,15) must be 0. 10 A-bus interrupt ack at 0x25FE00A8. 11 A-bus set regs (B0/B4) written only when A-bus not
being accessed: do a dummy A-bus read first. 12 CPU writes to A/B-bus outrank SCU-DMA start; during DMA CPU A/B access
waits. 13 DMA status regs 0x25FE0070-7C deleted. 14 DMA forced quit 0x25FE0060 deleted, don't write. 15 transfer byte
count regs (D0C 0x25FE0008, D1C 28, D2C 48) write-only. 16 read add value: A-bus I/O area 0 or 1; others 1 only
(D0RA 0C/2C/4C). 17 if read-address update bit (D0RUP 14/34/54) = 1, read add bit must be 1. 18 write add: RAM-H 010b;
ext areas 1-3 010b; ext 4 000b/010b; VDP1/VDP2/SCSP any. 19 if write-update bit = 1: A-bus 010b, B-bus 001b, RAM-H 010b.
20 two DMA channels concurrently keep priority; 3 ignores it (DSP DMA counts). 21 start factors with enable bit:
000 VBI, 001 VBO, 010 HBI, 011 timer0, 100 timer1, 101 SCSP req, 110 sprite draw end, 111 start bit. 22 a trigger
during DMA is held once; HBI DMA larger than a line = unstable. 23 don't rewrite mode/addr-update/factor (14/34/54) or
set reg (0C/2C/4C) of an active level (hang). 24 no illegal-DMA interrupt (IST bit 12) in indirect mode. 25 indirect
table: 3 longs per entry (count, write addr, read addr - reversed from earlier), table aligned to power-of-2 >= size
(24 B -> 32, 252 -> 256, 1020 -> 1024), bit 31 of last read address = 1. 26 clear DSP program-end flag (bit 18 E of
0x25FE0080) before starting DSP. 27 DSP DMA B-bus -> DSP data RAM: add value 010b. 28/29 ICE notes (BREQ = E).
30 timer 0 compare (0x25FE0090): NTSC 263 lines: 1 = HBI before 1st visible line ... 224 before last, 225 just after,
263 one line before start, 264-1023 never, 0 = with VBO. 31 timer 1 set data (0x25FE0094) loads when timer1 stopped and
HBlank; max per line 320 px 0x1AA, 352 0x1C6, 424 0xD3, 426 0xD4; 0 = 512. 32 A/B-bus reads (0x02000000-0x05FFFFFF)
are always long-word externally (byte reads of a range are slow); writes keep size. 33 ARFEN = 1 at power-on, don't
change. 34 RSEL (0x25FE00C4) boot ROM sets 4 Mbit x 2. 35 never start DMA level 2 while level 1 runs. 36 reading DSP
program control port clears V flag and may lose the end interrupt.

### Developing PAL Compatible Software (rev 02/08/96)
NTSC V-INT 1/60, PAL 1/50. V-blank for 224-line mode: NTSC 39 rasters, PAL 89. TVSTAT 0x25F80004 bit 0 = 1 PAL.
Fix 1: speeds x1.2 for PAL. Fix 2: run game logic once per V-INT, twice on every 5th (6 per 5 V-INTs); PAL->NTSC: 5
per 6. Avoid disabling V-INTs.

### Saturn Introduction Manual ST-155 (June 1994)
Describes Sega's binder: Programmer's Guide (Software System Guide: BOOT ROM User's Manual, DISC Format Specs;
Software Library Guide: System Library (System Program, SMPC I/F, CD Communication I/F - "must be used whenever the
corresponding hardware is used"), Program Library 1 CD (File System, Stream System, MPEG), 2 Graphics (VDP1, VDP2,
numeric, DSP I/F), 3 (Sound I/F, DMA, Cache, Interrupt, Memory, Timer, Debug, Compression, DLL), Sample programs/data;
CD Tool Guide: Simple CD Simulator (MFCAT SIMM / CDSIM SCSI), Virtual CD (VCDEMU, VCDBUILD), Write Once). Release 1 =
TARGET BIGBOX, 2 = TARGET MODEL M, 3 = final. Tools: Hitachi C compiler/asm/linker; DXFTO3DT, CMPRUN. Install into
\SATURN; read README.DOC and \MAN\ updates; don't change file time stamps (version identifiers).

### Introduction to Saturn Game Development (SOA, 13 Apr 1994; draft printed 20 Jul 1995)
- Block diagram: 2 SH-2 on 32-bit 28 MHz system bus with IPL ROM, SMPC, work RAM ("1.5 MB" - superseded by 2 MB),
  SCU. A bus 16-bit 28 MHz: cart port, CD-ROM subsystem (SH-1, 512 KB buffer, optional MPEG). B bus 16-bit multiplexed
  28 MHz: VDP1 (512 KB VRAM, two 256 KB framebuffers), VDP2 (512 KB VRAM), sound (SCSP + 68EC000, 512 KB RAM).
- SCU: Harvard DSP, bus controller, DMA. DSP has no built-in programs; Sega libraries for matrices. DMA between any
  memory without the SH-2 (e.g. work RAM -> VDP1 VRAM, cart ROM -> VDP2).
- SMPC: 4-bit Hitachi MCU; RTC; resets system or individual CPUs (SH-2, SH-1, 68EC000, SCSP); NMI; battery powered.
  Peripherals: direct mode (SH-2 reads port, own drivers) or indirect mode (SMPC polls and buffers: Saturn pad, 3-line
  handshake, serial, Genesis 6-button, mouse, team player).
- SH-2 cache: 4 KB 4-way write-through unified, or 2 KB 2-way + 2 KB RAM. "Saturn comes with" master 4 KB 4-way, slave
  2 KB 2-way + 2 KB RAM (as shipped default per this doc).
- Cart port: 32 MB in the map. CartDev (SCSI, dual-port RAM, 64 KB SRAM + up to 8 MB DRAM, RS-232/485, MIDI/sound
  adapter; downloads 10-20x faster than E7000 ICE).
- CD: 2x drive 300 KB/s, 512 KB cache; CD+G, Red Book, Yellow Book, CD-XA. SH-1 not directly accessible; requests
  through the driver. Queue data ahead into the buffer. MPEG card pipes video to VDP2, audio to SCSP.
- VDP1: parts = textured (sprite: normal [flip], scaled, distorted [4 corners]) and non-textured (polygon, polyline,
  line). Colours: RGB 15-bit (MSB 1), CLUT 16 entries, palette offsets 4-8 bit into VDP2 CRAM (MSB 0). Clipping,
  meshing, end codes, see-through per part. RGB parts: replace, shadow, half-luminance, half-transparency, Gouraud,
  and combos. Display list = 32-byte command tables starting at VRAM 0; jump modes (jump/skip/call/return). Commands:
  user clip, system clip, local coords, normal/scaled/distorted sprite, polygon, polyline, line, end. Shadow display
  list in work RAM, copy in VBL. All VRAM/FB access is burst. Priority between parts = drawing order. Paletted sprites
  carry their own priority bits; all RGB sprite pixels share one VDP2 register.
- Frame buffer change: auto 1-cycle (erase after display, swap each 1/60), manual Erase / Change / Erase&Change set
  in VBL for the next frame only (30 fps example table). TV modes can rotate the whole FB (not in double interlace,
  hi-res, HDTV).
- VDP2: 5 BGs: up to 4 normal scroll (NBG), or 2 NBG + 1 RBG, or 2 RBG; back screen (single colour or per-line RGB,
  no palette). VRAM-A/B 256 KB each, optionally split into A0/A1/B0/B1 128 KB with 8-slot cycle pattern registers
  each; normal mode 8-cycle display interval, hi-res 4. Slots: read a table, CPU R/W, or no access. Rotation plane
  needs 2 banks and 2 registers. Tables: pattern name, character pattern, line scroll, vertical cell scroll, rotation
  parameter, coefficient (k, 4 bytes each, per line or pixel), line colour screen, line window. Colours 16/256/1024/
  2048 palette or 32,768/16.7M RGB. Cells 8x8; character = 1 or 4 cells; page 32x32 or 64x64; plane up to 2x2 pages;
  map of planes; up to 8192x8192 px. CRAM 4 KB: 2048 x 15-bit or 1024 x 24-bit (long each). Normal plane line zoom
  256x to 0.25x. Rotation: x, x+z, y, y+z axes, not x and y together. Colour 0 = transparent. Colour calc up to 32
  ratios, colour offset, shadow via shadow sprite.
- Tools 1994: SCONVERT (PICT/PCX -> sprite C header), BRIP (PCX -> BG char/name/palette, dedups mirrored), SaturnSp_C,
  SaturnBRIP, 3DS2SAT (SAT3 format). GNU C (4 register params), Hitachi tools, COFF. E7000 / E7000PC / Eval board ICE.
  Sherry SH-2 pipeline simulator (no cache).
- Doc list: Boot ROM Spec ST-079B, Programming Tools ST-80-R1, File System Library ST-39-R2, Saturn Outline ST-30-R1,
  Stream System ST-098, Software Library ST-078, SCU ST-097, CD Communication I/F ST-38-R2, Saturn CD System ST-40-R1,
  Virtual CD ST-100-R1-A, VDP1 Constraint Items ST-089, VDP1 ST-13-R2, VDP2 ST-58, sound docs ST-065..101.

### Saturn Overview Manual ST-103-R1 (temp v1, 6 Jun 1994)
- Specs: SH-2 x2 28.6/26.8 MHz; RAM 2 MB; CPU block ROM 512 KB; SCU DMA "2 ch" (Table 2.1) vs "CPU 3 ch, DSP 1 ch,
  3 level" (Table 3.2); SCU DSP 14.3 MHz (half CPU clock), 32x32->48 bit, program RAM 256 x 32-bit, data RAM 4 x 64 x
  32-bit, DMA command. SMPC RTC. VDP1 max 400,000 px per 1/60 s; VRAM 4 Mbit (512 KB) + FB 2 Mbit x 2 ("VDP1: 1 MB").
  VDP2 512 KB VRAM. 320x224. SCSP 32 ch PCM up to 44.1 kHz, DSP 22.6 MHz (effects only); sound RAM 512 KB; 68EC000
  11.3 MHz. Subsystem: SH-1 20 MHz, CD RAM 512 KB, CD BIOS ROM 64 KB; MPEG (optional) 704x480, 30 fps, 512 KB RAM.
- Highlights page: "24 million pixels/s (VDP1)"; up to 16,777,216 colours.
- Block: slave/master SH-2 RAM 2 KB? (diagram RAM2KB), RAM1MB at SCU (=RAM-H on SCU side?), ROM 512 KB, SMPC,
  sound ROM 64KB? (diagram). Cartridge I/F: "maximum 57 MB area". 2 pad ports. ROM holds boot program, cartridge and
  CD IPL, CD library.
- SCU: interrupt controller for A-bus, B-bus, SMPC; 2 timers synced to screen (interrupt at any dot). A-bus: bus
  sizing, wait control, burst size, refresh. B-bus: VDP1/VDP2/SCSP only. CPU may use the CPU bus while A<->B DMA runs.
- VDP1: normal sprite H 8-504 dots (multiple of 8), V 1-255; scaled; distorted (4 vertices). Triangle = quad with two
  equal points. Colour modes: colour bank (16/64/128/256-colour palette code + bank bits; bank word carries priority and
  colour-calc bits for VDP2), RGB 5:5:5, CLUT (16 entries, each RGB or bank code). Simultaneous colours 16,64,128,256,
  32768 (hi-res: 16..256 only). Mesh = paint pixels where x+y even. System clip always on (0,0)-(lower right). User
  clip per part inside/outside. Only the draw FB is accessible from the SCU; display FB is not. FB read can be scaled/
  rotated via read start + per-dot displacement. Single interlace = same image both fields, double = different.
- VDP2: H res 320/352/640/704; V 224/240/256 non-interlace, 448/480/512 interlace (256/512 PAL only). Characters 1x1 or
  2x2 cells; colours 16/256/2048/32768/16.77M. NBG0/1: line scroll, vertical cell scroll, bitmap, up to 16.7M colours;
  NBG2/3: no line/vcell scroll, no bitmap, 16/256 colours only; zoom 1/4x-256x (reduction limits number of screens).
  RBG0/1: any factor, rotation; RBG0 bitmap yes, RBG1 no. Mosaic (RBG horizontal only). 2 RBGs = no NBGs. Rotation
  parameter switchable inside the screen; coefficient tables. Windows: 2 normal (rect or line window), 1 sprite window.
  Priority 3-bit; sprite up to 8 priority values selectable per character; per-character/per-dot special priority.
  Colour calc up to 4 screens (extended), 32 steps; colour offset (fades); shadow; line colour screen insert; blur
  (horizontal colour add). Bitmap sizes 512x256, 512x512, 1024x256, 1024x512. Cell map: page 1 page = 32x32 or 64x64,
  plane 1x1/2x1/2x2 pages, map 2x2 planes (normal) or 4x4 (rotation).
- SCSP: 44.1 kHz, PCM/FM, 32 slots, 8/16-bit 2's complement, envelope/loop/LFO, DSP reverb/chorus, DMAC 1 ch, 3 timers,
  MIDI in/out, external D/A input stereo (CD audio goes through it: effects can apply to CD audio, levels balanced).
- CD: G/A register 16-bit; seek 400 ms; 1x 75 sect/s 150 KB/s, 2x 150 sect/s 300 KB/s; top loading; RAM 512 KB buffer,
  ROM 64 KB BIOS, MPEG RAM 512 KB; transfer max 8 MB/s (4 MB/s with MPEG). Track/index, frame-address play, repeat,
  scan, subcode, multisession, emphasis, CD-ROM XA decode/ECC/retry. Stream select by data type with multiple
  selectors (filters), parallel processing. MPEG: video 352x240 interpolated to 704x480, window, mosaic, shading,
  fade, chroma key, screen retrieve (frames into main system as textures), high-detail still 704x480, pause/freeze/
  slow, branch play; audio 1/3.5-1/21, on-memory play 64 s in half of the 4 Mbit buffer. Standards: CD-DA, CD-G/CD-EG,
  CD-ROM, XA, EB, Photo-CD, Video CD.
- SMPC: reset on power/reset button; turns LSIs on/off; RTC; peripheral collection; clock change switches H res 320
  vs 352 (PLL). Sound reset; RES/NMI to both SH-2s; system reset to SCU, VDP1, VDP2, SCSP. Supports Mega Drive 3/6
  button, 4-player adapter, mouse. Saturn pad: U D L R A B C X Y Z L R START.

### DTS Saturn Training v1.1 (SOA, 19 May 1994, 268 slides)
- Block diagram: CD block: SH-1 20 MHz, ROM 64 KB, RAM 512 KB; A bus: cart expansion; CPU bus: 2 SH-2 28 MHz, boot ROM
  512 KB, SMPC, main RAM 2 MB (some slides 1.5 MB), battery RAM 32 KB; B bus: VDP1 (texture RAM 512 KB, 2 FB 256 KB),
  VDP2 RAM 512 KB, SCSP + 68000 11.3 MHz, sound RAM 512 KB; DAC 16-bit 44.1k. Boot ROM holds CD interface, startup
  screen, SCU interaction. Buses: "A 16-bit 14 MHz" (conflicts with Intro doc's 28 MHz), B 16-bit 28 MHz.
- SCU: 28 MHz; DSP 14 MHz, 2 KB RAM, 1 instr/cycle, 32x32 multiply; 3 DMA channels; 2 timers on H/V sync.
- VDP1: "32,000 colours, 2048 index colours", FB rotatable, 512 KB texture RAM on dedicated bus. Colour modes 4/8/15/24?
  TV modes: normal 352x224 15-bit; hi-res 640x224; rotation 16 352x224; rotation 8; HDTV.
- VDP1 address map (offsets from VDP1 base 0x05C00000 / 0x25C00000): VRAM 000000-07FFFF; FB 080000-0BFFFF (the
  draw buffer, 2 Mbit each); reserved 0C0000-0FFFFF; system registers 100000-17FFFF; 180000-1FFFFF prohibited.
- Command table, 32 bytes (16 words): CMDCTRL [END b15, JP b14-12, ZP b11-8, DIR b5-4, COMM b3-0]; CMDLINK (addr/8,
  low 2 bits 0); CMDPMOD [MON b15, Clip b10, Cmod b9, Mesh b8, ECD b7, SPD b6, Color Mode b5-3, Color Calc b2-0];
  CMDCOLR (colour bank / CLUT addr/8 / non-textured colour); CMDSRCA (char addr/8); CMDSIZE (X/8 in b13-8, Y b7-0);
  XA YA XB YB XC YC XD YD; CMDGRDA (Gouraud table/8); dummy word.
- Jump modes b14-12: 000 jump next, 001 jump assign, 010 jump call, 011 jump return, 100 skip next, 101 skip assign,
  110 skip call, 111 skip return (slide shows "100 Jump Next" - typo for Skip Next).
- Colour calc b2-0: 000 replace, 001 shadow, 010 half-luminance, 011 half-transparent ("Replace when background all
  0" on slide), 100 Gouraud, 101 prohibited, 110 half-lum+Gouraud, 111 half-trans+Gouraud.
- Mesh: slide says draws where x+y odd; Overview said even - DISCREPANCY, check VDP1 manual.
- Char size: 8x1 min, 504x255 max, X in units of 8. Pixel 4/8/16 bpp by colour mode. Gouraud table: 4 x 16-bit RGB
  offsets (per vertex), linear interpolation.
- Command flow: first command fetched from VRAM top at plot start; ends at END or abnormal termination.
- System registers (write-only unless noted): TVMR 100000 TV mode; FBCR 100002 FB toggle/double interlace; PTMR
  100004 plot trigger; EWDR 100006 erase/fill data (16 bpp, or 8 bpp: even-X byte high, odd-X low); EWLR 100008
  upper-left; EWRR 10000A lower-right; ENDR 10000C forced termination; EDSR 100010 (read) END status current/prev;
  LOPR 100012 (read) first command addr of previous frame; COPR 100014 (read) current command addr.
- FB change: auto erase & change every 1/60; manual erase (erases active FB as read next frame); manual change
  (changes next frame); manual erase&change (changes next frame, erases in vblank - "may not erase entire FB").
- PTMR: 00 idle, 01 start plotting when 01 written, 10 start automatically at frame change, 11 prohibited.
- VDP2 map: 25E00000-25EFFFFF VRAM; 25F00000-25F7FFFF CRAM; 25F80000-25FFFFFF registers.
- VDP2 set-up steps: TV mode -> screens (NBG0-3, RBG0-1, EXBG, LNCL, BACK) -> cell/bitmap -> CRAM mode (0: 15-bit
  1024 colours; 1: 15-bit 2048; 2: 24-bit 1024) -> VRAM mode, coefficient table storage -> windows -> VRAM size calc
  -> VRAM bank partition / access method -> char patterns and PNT (character number supplement mode, reverse bits) ->
  other tables -> sprite priority and colour calc -> special functions (special function code, special priority,
  extended colour calc, gradation, colour offset, shadow normal/MSB) -> reset/redefine per scene.
- VRAM map: 4 Mbit: A0 0-1FFFF, A1 20000-3FFFF, B0 40000-5FFFF, B1 60000-7FFFF. 8 Mbit: A0 0-3FFFF, A1 40000-7FFFF,
  B0 80000-BFFFF, B1 C0000-FFFFF. Cycle pattern: 4 bits per timing T0-T7 per bank; T0-T3 only in hi-res/exclusive
  monitor.
- Pattern name data: character number 15 bits, palette number 7 bits, special function 2 bits, reverse 2 bits (2-word
  form). Plane = 1x1, 2x1, 2x2 pages; map 2x2 planes (normal) / 4x4 (rotation).
- SCSP: Yamaha "FH1", 22.58 MHz, 44.1 kHz, built-in DMA; 32 slots FM/PCM, 16/8-bit linear, 32 LFOs, 32 4-segment EGs;
  2 CPU interfaces; MIDI 2x16 ch; 128-step DSP; ring buffer; 16-ch digital mixer; DMA between regs and sound memory.
  68EC000 11.3 MHz = half SCSP clock. DAC 18-bit (slide). Mixer: IMXL, ISEL, EXTS (digital audio input = CD), MIXS,
  EFREG, DISDL (direct level, 0 cuts direct), DIPAN, EFSDL, EFPAN, MVOL. IMXL levels 7=0 dB (1 sound) ... 1=-36 dB.
  DSP ring buffer 8/16/32/64 kwords. DSP data file: name 0x20, RBL, number of coef tables, program 0x500 bytes,
  tables 0xA00 each.
- Starting sound (Sega driver): init SCSP regs for memory access; 128-byte information table to fixed area; sound
  program to sound memory; sound area map; reset vector; release 68K reset. Then map change command, tone data,
  sequences, DSP program, start/stop.
- Sound memory: system interface area 4 KB (68K vectors, system interface table 64 B, system information table 64 B,
  host interface table 64 B, reserved), 68K program (driver 12 KB, sequence decompression), work area, area map 4 KB.
- Host interface work: +00 command, +02..+0E params 1-7, +10..+1E song 1-8 mode/status, +20-3F reserved (ST-81-R2).
- Sound commands: 01 seq start (P1 control 0-7, P2 bank 0-15, P3 song, P4 priority), 02 stop, 03 pause, 04 continue,
  05 fade in, 06 fade out, 07 tempo, 08 map change, 09 MIDI direct, 80 CD-DA level (L/R 8 steps, 0 off), 81 CD-DA pan,
  82 total volume (16 steps), 83 effect change. MIDI: 32 channels dynamic voice allocation; no SysEx/start/stop/SPP.
- Tools: MAP editor, tone/waveform/DSP/sequence editors, Sound Simulator, SCSP 68000 assembler, SSBug (Mac).
  InVision base library 190 programs. CartDev: SH-1 CPU, 128 KB RAM, 64 KB ROM, 8 KB dual-port RAM with 8 hardware
  semaphores, emulation RAM 64 KB SRAM + 0-8 MB DRAM, SCSI-2, write protect, reset/interrupt control. Hitachi tools
  (SYSROF), GNU (COFF), SNASM2/SNDebug (Cross Products, SH2 + 68000 + Z80 for 32X). CD SIM; hardware CD emulator.
- Genesis 32X slides: 2 SH-2, SDRAM 2 Mbit, FB RAM 1 Mbit x2, VDP: dual FB, 15-bit direct, 8-bit packed, 8-bit RLE,
  line table, 256 palette, fast fill; PWM stereo 8-bit 44 kHz.

### Disc Format Standards Specification Sheet ST-040-R4 v1.0 (17 May 1995)
- Physical: "Semi CD-ROM XA" (XA with a Mode 1 track). 12 cm only. LSN 0 at 00:02:00; last LSN <= 283499 (63:01:74,
  FAD 283647); end frame <= 63:03:74 (FAD 283799); lead-out <= 63:04:00. Max 63 min. No multisession. Linear speed
  1.25 m/s, track pitch 1.6 um (fixed for seek precision). Physical Red/Yellow Book + XA, logical ISO9660, MPEG ISO11172.
- Track order: track 01 = Mode 1 (CD-ROM, exactly 1 track; holds system area, volume descriptors, root directory, path
  table); then optional Mode 2 (XA, Form 1/2) tracks 02-98; then CD-DA (at least 1 track; from 02 if no XA). Never
  alternate or reverse data/audio. Consecutive numbers. Each track >= 4 s (excluding pause/pregap/postgap). 2 s pause
  before/after data tracks/XA area, before each CD-DA track and after the last. If no music needed, put a spoken
  "This CD is a Game-CD..." warning track. Mode 2 without form is not allowed.
- Usable data: start sector to 1 sector before post gap (~566 MB); each audio minute costs ~9 MB.
- LSN = FAD - 150; FAD is the CD block's access key. Use header ATIME, not subcode Q, to identify a sector.
- Semi XA: in TOC, PSEC = 0x00 when POINT = A0 (XA standard has 0x20).
- Sectors: Mode 1: 12 sync + 4 header + 2048 + 288 EDC/ECC. Mode 2 Form 1: 12 + 4 + 8 subheader + 2048 + 280.
  Form 2: 12 + 4 + 8 + 2324 + 4 EDC. Header: min, sec, frame, mode (bytes 12-15). Subheader 4 bytes twice: FN (file
  no.: 0 = contiguous files, directory, path table, volume descriptor - cannot interleave; 1-255 interleavable), CN
  (channel), SM (b7 EOF, b6 RT, b5 Form (0 = F1, 1 = F2), b4 Trigger, b3 Data (form must be 0), b2 Audio (form 1),
  b1 Video, b0 EOR; exactly one of V/A/D set except empty sectors), CI (coding info, undefined for Game-CD).
- Logical: LSN 0-15 system area (Mode 1). LSN 16 (00:02:16) volume descriptors: primary (type 01) and set terminator
  (FF) must each be one sector; supplementary (02) for Japanese names; boot record (00) and partition (03) - partition
  not used. Mode 1 holds system area, VDs, root dir, path table. Primary VD: system identifier "SEGA SEGASATURN" (the
  sample script), volume id, logical block size, path tables L/M, root directory record (157-190), publisher, data
  preparer, application id, copyright/abstract/bibliographic file ids, dates, application use 884-1395 (XA label at
  1025: "CD-XA001", flags, startup directory). File ids: 8.3;1 (version normally 1), dir names <= 8, root = 0x00 byte.
  Directory record: len, ext attr len, extent LSN (both-endian), data length, date (years since 1900, month, day, h,
  m, s, GMT offset in 15-min units), flags (b1 directory, b2 associated, b3 record, b4 protection, b7 multi-extent - 0),
  file unit size, interleave gap, volume seq, name length, name, pad, system use: XA extension (owner ID, attributes
  [b0 owner read ... b11 Form 1, b12 Form 2, b13 interleaved, b14 CD-DA file, b15 directory], "XA", file number).
  Path table: dir id len, ext len, extent LSN, parent dir number, name, pad if odd. Mode 2 sectors mixed Form 1/2,
  Form 2 data in 2324-byte units. Subdirectories supported. Multi-volume not supported.
- Boot: IP = boot code (System ID 0x100 + Security Code 0xD00 + Area Code Group 0x20-0x100) + AIP (0x20-0x71E0).
- System ID: 00 hardware id "SEGA SEGASATURN " (16, fixed); 10 maker "SEGA ENTERPRISES" or "SEGA TP T-999   ";
  20 product number (10, e.g. "GS-9099   ", "T-99901G  "); 2A version (6: "V1.000"; samples "V0.801"); 30 release
  date (8 digits YYYYMMDD); 38 device info (8: "CD-1/1  "); 40 compatible area symbols (10: J Japan, T Asia NTSC
  (Taiwan, Philippines, Korea), U North America (US, Canada, Central/South America NTSC incl. Brazil), E Europe PAL,
  East Asia PAL, Central/South America PAL); 50 compatible peripherals (16: J pad, A analog, M mouse, K keyboard,
  S steering, T multitap); 60 game title (112 chars, multiple "J:TITLE1  U:TITLE2"); D0 reserved (00); E0 IP SIZE
  (0x1000-0x8000, mult 4); E4 reserved; E8 STACK-M (0 = 0x06001000-0x06001FFF); EC STACK-S (0 = 0x06000D00-
  0x06000FFF); F0 1st READ ADDRESS (0 = none; range "> 60020000H+IP SIZE" [typo: 0x06002000+IP SIZE], < 0x06100000-4;
  samples 0x06010000); F4 1st READ SIZE (ignored for CD). Unused text = spaces 0x20; reserved = 00.
- Area match: console's area symbol must be in the System ID's symbols AND the matching area code in the group.
  Up to 8 area codes, same size each; order need not match symbols. Files SYS_AREJ/T/U/E.OBJ (4 types).
- Security code SYS_SEC.OBJ (\SATURN\SEGALIB\LIB\) used unmodified: data + SEGA licence display program.
- 1st Read File = file identifier [2] (the first file after "." and ".." in the root directory), loaded while the
  licence logo shows; logo stays until it has loaded: min 2 s, max 3.5 s. Loaded, not run. Recommended.
- Boot flow: power on -> System ID check -> security code check -> area code check -> IP load / AIP load -> security
  code executes (logo) while 1st Read File loads -> area code executes -> AIP runs.
- IP build: SYS_ID.SRC (sample \SATURN\SEGASMP\SYS\SYS_ID.SRC) + SYS_SEC.OBJ + SYS_ARE?.OBJ -> SYS_IP.BIN in the
  system area. Linker sample smpsys.lnk: sys_id, sys_sec, sys_arej, aret, areu, aree, sys_init.obj, smpsys.obj;
  START SYSID (06002000). IP from 1 to 16 sectors; if <= 8 sectors, record several copies, each on a sector boundary
  (reliability of first-sector read).
- VCDPRE/VCDBUILD >= 3.10 scripts: Session CDROM (Mode1 + CDDA) or SEMIXA; LeadIn MODE1; SystemArea sys_ip.bin;
  Track MODE1, Volume ISO9660 at 00:02:16, SystemIdentifier "SEGA SEGASATURN", copyright/abstract/bibliographic
  files required; PostGap 150 (Mode1 + CDDA) or 75 before MODE2 track (PreGap 150, Extent, FileInterleave 1 3 ...,
  PostGap 150); Track CDDA with Pause 150; LeadOut CDDA Empty 500.

### SCU User's Manual ST-097-R5, third version (15 Jul 1994)
(Versions: v1 7 Apr 1994, v2 31 May 1994, v3 15 Jul 1994. ST-210 Precautions, Oct 1994, is LATER and wins.)
- SCU = CPU I/F + A-bus I/F + B-bus I/F + DMA controller (levels 0-2 + DSP DMA = 4 channels) + interrupt controller +
  DSP. CPU may use the CPU bus (work area) while A/B DMA runs. DSP at half CPU clock, one step ~70 ns. CPU I/F to
  A-bus I/F: register bus + data bus (DMA uses the data bus).
- CPU bus: WORK RAM-H, WORK RAM-L, backup RAM, IPL ROM, SMPC. A-bus: CD, cartridge. B-bus: VDP1, VDP2, SCSP.
- MEMORY MAP (cache addresses; +0x20000000 = cache-through):
  0x00000000 IPL ROM 512 KB (to 0x0007FFFF; 0x00080000-0x000FFFFF not accessible)
  0x00100000 SMPC 128 bytes (to 0x0010007F)
  0x00180000 backup RAM 64 KB (to 0x0018FFFF)   0x00190000-0x001FFFFF external area 1
  0x00200000 WORK RAM-L 1 MB (to 0x002FFFFF)
  0x01000000 MINIT 4 bytes (write -> master FRT input capture)  0x01800000 SINIT 4 bytes (-> slave)
  [ST-202 uses 0x21000000 for the slave and 0x21800000 for the master - i.e. the names MINIT/SINIT are "master writes
  to signal the slave" etc; check: SCU map calls 0x01000000 MINIT, 0x01800000 SINIT.]
  0x02000000 A-bus CS0 32 MB (cartridge)   0x04000000 A-bus CS1 16 MB   0x05000000 A-bus dummy 8 MB
  0x05800000 A-bus CS2 1 MB (CD block)   0x05900000 1 MB (n/a)
  0x05A00000 sound region ~1 MB (to 0x05B00EE3: sound RAM 512 KB + SCSP regs)
  0x05C00000 VDP1 192 KB? (VRAM + FB: 0x05C00000-0x05CBFFFF)   0x05D00000 VDP1 registers 24 bytes (to 0x05D00017)
  0x05E00000 VDP2 VRAM 512 KB   0x05F00000 VDP2 CRAM 4 KB   0x05F80000 VDP2 registers 288 bytes (0x120)
  0x05FE0000 SCU registers 208 bytes (0xD0)   0x06000000 WORK RAM-H 1 MB (to 0x060FFFFF; shadows to 0x07FFFFFF)
- Cache hit hazard: registers, I/O, DMA-written memory read via cache can return stale data -> use cache-through.
- SCU registers (cache-through 0x25FE00xx): level 0/1/2 DMA set: +0 DxR read addr (b26-0), +4 DxW write addr,
  +8 DxC count (L0: 20 bits, up to 1 MB; L1/L2: 12 bits, max 4 KB), +0C DxAD add value (b8 read add: 0 none, 1 +4;
  b2-0 write add: 000 0, 001 +2, 010 +4, 011 +8, 100 +16, 101 +32, 110 +64, 111 +128; initial 0x101), +10 DxEN (b8
  enable, b0 GO, GO only when factor = 111), +14 DxMD (b24 mode 0 direct / 1 indirect, b16 read update, b8 write
  update, b2-0 factor; initial 7). Levels at 0x25FE0000 / 20 / 40. 0x25FE0060 DSTP force stop (debug only; DMA unusable
  after) - ST-210 deleted it. 0x25FE007C DSTA status (b22 DSP-bus access, b21 B-bus, b20 A-bus, b17 L1 interrupted,
  b16 L0 interrupted, b13 L2 wait, b12 L2 move, b9? L1 wait (text says b19), b8 L1 move, b5 L0 wait, b4 L0 move,
  b1 DSP DMA wait, b0 DSP DMA move) - ST-210 says DMA status regs 70-7C deleted ("returns address/status while
  stopped") - CONFLICT: ST-210 No.13 deletes 0x25FE0070-7C.
  0x25FE0080 PPAF DSP program control (b26 PR pause reset, b25 EP pause, b23 T0 D0-bus DMA, b22 S, b21 Z, b20 C, b19 V
  (cleared on read), b18 E end (cleared on read), b17 ES step, b16 EX execute (R/W), b15 LE load PC, b7-0 P program
  addr). 0x25FE0084 PPD program RAM data (W, auto inc, not while running). 0x25FE0088 PDA data RAM address (b7-6 RAM
  page 0-3, b5-0 addr). 0x25FE008C PDD data RAM data (R/W, auto inc). 0x25FE0090 T0C timer 0 compare (b9-0).
  0x25FE0094 T1S timer 1 set (b8-0). 0x25FE0098 T1MD (b8 T1MD: 0 every line, 1 only line given by timer 0; b0 TENB).
  0x25FE00A0 IMS mask (1 = masked; initial 0xBFFF; b15 A-bus, b13 sprite end, b12 DMA illegal, b11 L0 end, b10 L1,
  b9 L2, b8 PAD, b7 SMPC, b6 sound, b5 DSP end, b4 T1, b3 T0, b2 HBI, b1 VBO, b0 VBI). 0x25FE00A4 IST (read 1 =
  pending; write 0 clears, 1 keeps; b31-16 external 15-0) - ST-210 No.07: never write it. 0x25FE00A8 AIACK.
  0x25FE00B0 ASR0 (CS0 high half, CS1 low half), 0x25FE00B4 ASR1 (CS2 high, dummy low). 0x25FE00B8 AREF (b4 ARFEN,
  b3-0 refresh wait). 0x25FE00C4 RSEL (0 = 2 Mbit x2, 1 = 4 Mbit x2). 0x25FE00C8 VER (b3-0).
- DMA: long-word through buffer; unaligned ends done in bytes. From CPU: between A-bus, B-bus and WORK RAM-H. From the
  DSP: DSP area <-> A/B/RAM-H. Direct mode: one transfer per start. Read/write update bits: 0 = same address next
  start, 1 = continue after. Indirect mode: DxW points at a table in work RAM; this v3 manual shows entries as read
  addr, write addr, count with bit 31 end flag in the count word of the last entry (fig 2.8: 0x80000015). ST-210 No.25
  (later) CHANGED it: count, write, read; bit 31 of the LAST READ ADDRESS; table aligned to its size. Indirect save/
  update by write update bit: 0 restarts at the same table, 1 continues at the next table. Example step addresses
  "25EF0000H" = typo for 25FE0000H. Add value 0x105: write +32 each 4 bytes? (example: patch 8 bytes in each 32-byte
  VDP1 command over 32 commands) - B-bus write is 16-bit units, add value in 2-byte units on B-bus.
- Interrupts (bit, factor, source, vector, level): 0 VBI VDP2 0x40 F; 1 VBO 0x41 E; 2 HBI 0x42 D; 3 timer0 SCU 0x43 C;
  4 timer1 0x44 B; 5 DSP end 0x45 A; 6 sound request SCSP 0x46 9; 7 system manager SMPC 0x47 8; 8 PAD 0x48 8; 9 L2 DMA
  end 0x49 6; 10 L1 DMA end 0x4A 6; 11 L0 DMA end 0x4B 5; 12 DMA illegal 0x4C 3; 13 sprite draw end VDP1 0x4D 2;
  16-19 external 0-3 A-bus 0x50-0x53 level 7; 20-23 ext 4-7 0x54-57 level 4; 24-31 ext 8-15 0x58-5F level 1.
- VBO clears timer 0; HBI increments it; timer 0 interrupt at compare. Timer 1 reloads from T1S at HBI, counts down
  at ~7 MHz (1 dot), interrupt at 0; mode 0 every line, 1 only on the timer-0 line (one dot on screen).
- DSP control: stop (b16/b17 = 0), write start address to PPAF b7-0, write program longs to PPD (auto inc); data RAM
  same via PDA/PDD; start by writing 1 to b16 (after setting the start address, LE); stop by writing 0 to b16.
- A-bus: spaces CS0 (cart), CS1, CS2 (CD), dummy. Per space: PRD pre-read (b31 CS0; ST-210: must be 0), WPC precharge
  after write, RPC precharge after read (1 idle SCU clock; some devices need CS-high time), EWT external wait enable,
  BW burst wait 0-15, NW normal wait 0-15, burst length, bus size (0 16-bit, 1 8-bit). Set once for all devices,
  don't change excessively. ASR0 = CS0 in b31-16, CS1 in b15-0: b31 PRD, b30 WPC, b29 RPC, b28 EWT, b27-24 BW,
  b23-20 NW, b19-18 burst length, b17? bus size (fig numbering 15 = bit 16?). Decoding Sega's cart value 0x23301FF0:
  CS0 = 0x2330: RPC=1, BW=3, NW=3; CS1 = 0x1FF0: EWT=1, BW=15, NW=15. SAROO's 0x38803880: CS0 and CS1 both RPC=1,
  EWT=1, BW=8, NW=8 (external wait on for CS0 - an FPGA that needs to stretch cycles; Sega's value turns EWT off for
  CS0, which fits "cart kept bad data" on SAROO). [inference]
- (SCU, lines 2199-5304, now read in full.) ASR bit layout confirmed by the appendix: per 16-bit half: b15 PRD, b14 WPC,
  b13 RPC, b12 EWT, b11-8 BW, b7-4 NW, b3-2 LN (00 no burst, 01 4-address burst, 10 256-address burst, 11 no boundary),
  b1 -, b0 SZ (0 16-bit, 1 8-bit); CS0/CS2 in b31-16, CS1/dummy in b15-0. ASR1 CS2 half has no BW/NW. So Sega's
  0x23301FF0 = CS0 {RPC, BW 3, NW 3, no burst, 16-bit}, CS1 {EWT, BW 15, NW 15}; SAROO's 0x38803880 = CS0 and CS1 both
  {RPC, EWT, BW 8, NW 8}. AREF 0x13 = ARFEN + refresh wait 3. DSTA bits per appendix: b22 DACSD, b21 B, b20 A, b17 D1BK,
  b16 D0BK, b13 D2WT, b12 D2MV, b9 D1WT, b8 D1MV, b5 D0WT, b4 D0MV, b1 DDWT, b0 DDMV.
- SCU DSP: program RAM 256 x 32; data RAM 4 banks x 64 x 32 (MD0-3, pointers CT0-3 6 bits); RX, RY (multiplier
  inputs, 32x32 -> 48 low bits into PH:PL); ALU 32-bit normally, AD2 48-bit (ACH:ACL + PH:PL); TOP (8), LOP (12);
  RA0 / WA0 external DMA addresses in longwords (address >> 2); D0 bus 32-bit 28 MHz (external), X/Y buses 14 MHz.
  One instruction = ALU op + X-bus op + Y-bus op + D1-bus op in parallel (format 00 | ALU b29-26 | X b25-20 | Y b19-14
  | D1 b13-0). ALU: NOP 0000, AND 0001, OR 0010, XOR 0011, ADD 0100, SUB 0101, AD2 0110, SR 1000, RR 1001, SL 1010,
  RL 1011, RL8 1111. X: MOV [s],X; MOV MUL,P; MOV [s],P (sign-extends to PH). Y: MOV [s],Y; CLR A; MOV ALU,A;
  MOV [s],A. D1: MOV SImm(8-bit signed),[d]; MOV [s],[d] (s = M0-3, MC0-3 (post-inc), ALL, ALH). Destinations: MC0-3,
  RX, PL, RA0, WA0, LOP, TOP, CT0-3. MVI Imm(25-bit signed),[d] (10 | dest b29-26 | 0 | imm); conditional MVI (19-bit
  imm; conditions Z, NZ, S, NS, C, NC, T0, NT0, ZS, NZS); MVI to PC also saves PC in TOP (subroutine; the next
  instruction runs twice: before and after). DMA (1100): D0 -> RAM / RAM -> D0, count SImm or from data RAM, add
  0/1/2/4/8/16/32/64 (A-bus: only 0/1, 32-bit writes; B-bus: all, 16-bit writes), DMAH keeps RA0/WA0/TN0 (hold), dest
  PRG = program RAM (load programs by DMA). T0 flag set while DSP DMA runs. JMP (1101) with the same conditions; jumps
  execute the prefetched next instruction. BTM (1110 0): if LOP != 0 PC = TOP, LOP--. LPS (1110 1): repeat next
  instruction LOP+1 times. END (1111 0) clears EX; ENDI (1111 1) also sets E (DSP end interrupt). DMA continues past
  END until complete. Loading by DSP: MVI addr,RA0; DMA D0,PRG,n; MVI start,PC.

### VDP1 User's Manual ST-013-R3 (16 Jun 1994; rev 7.1 6 Dec 1993, 1st ed 20 Feb 1994 added EOS in FBCR, HSS and Pclp in PMOD)
- VDP1 base 0x05C00000 (+0x20000000 cache-through). VRAM 4 Mbit DRAM 0x000000-0x07FFFF; FB 2 x 2 Mbit at 0x080000-
  0x0BFFFF (only the draw buffer visible; display one = rear bank, not accessible); 0x0C0000-0x0FFFFF reserved;
  system regs 0x100000 (to 17FFFF); 0x180000-1FFFFF prohibited (manual says abs 0x5D80000).
- Access: writes outrank reads; CPU (system controller) outranks drawing for VRAM and FB, so CPU access during drawing
  stalls drawing and may wait >10 cycles. Access VRAM when not drawing (poll EDSR or sprite-end interrupt). Burst DMA ok
  for VRAM/FB, NEVER for registers; registers word only. FB: word access; byte access only in 8 bpp.
- After power on/reset: FB0 = draw, FB1 = display. Buffers swap just before the display period. Drawing 1 pixel per
  28 MHz clock.
- Tables: command 0x1E bytes on 0x20 boundary; CLUT 0x20/0x20; Gouraud 8/8; character pattern on 0x20 boundary, never
  at VRAM 0 (commands start there), never beyond 0x7FFFF. Fetch order per command: command, Gouraud, CLUT, pattern.
  Command fetch wraps from 0x7FFFF to 0.
- Parts: normal sprite (vertex A + read direction; no 90-degree rotation - use distorted), scaled sprite (A + C, or zoom
  point + display width; C left of/above A inverts; double inversion cancels), distorted sprite (4 vertices; holes
  filled ("anti-aliasing") so some pixels written twice -> half-transparency etc. not guaranteed; twisted parts may
  draw outside the outline), polygon (filled; same double-write caveat; concave allowed but fill may spill), polyline
  (vertices written twice), line.
- Colours: textured 16/64/128/256 (colour bank: bank bits + palette code -> VDP2 CRAM; bank's upper bits carry priority
  and colour-calc for VDP2) or 32,768 (RGB, MSB 1). CLUT: 4-bit pixels -> 16 x 16-bit entries written as-is (MSB 0 =
  bank code, 1 = RGB). Non-textured colour written as is. 8 bpp FB (hi-res, rotation 8): low 8 bits written. FB pixel
  0x0000 = transparent to VDP2. b15 must be 0 for bank codes when RGB and bank are mixed.
- Screen modes: non-/single interlace 320x224/240 or 352x224/240 (hi-res X doubled 640/704); double interlace Y to
  447/479; 31KC/HDTV 320/352 x 240 non-interlace (2x2 pixel blocks). Hi-res = 8 bpp, no rotation. No rotation with
  double interlace. Rotated FB read: params come from VDP2 (rotation 16 / rotation 8 only); outside FB = transparent;
  clip and erase areas rotate with it; use 8 bpp 512x512 to cover corners.
- FB plane coordinates -1024..1023 X and Y; nothing written outside.
- Draw flow: set regs; write patterns, CLUTs, Gouraud tables, commands; drawing starts at frame change; drawn FB shows
  at the next change. Command processing: END -> stop; skip modes -> not processed; clip/local -> set; draw -> fetch
  Gouraud/CLUT/pattern, draw.
- Registers: TVMR 0x100000 (b3 VBE, b2-0 TVM: b2 HDTV/31KC, b1 rotation, b0 8 bpp; 000 normal 512x256 FB 16 bpp,
  001 hi-res 1024x256 8 bpp, 010 rotation 16 512x256, 011 rotation 8 512x512, 100 HDTV; others prohibited). VDP clock
  26.8426 MHz (320) / 28.6364 (352) NTSC; PAL 26.6564 / 28.4375. TVM write window: from the 2nd HBI after VBI to the HBI
  right after VBO. VBE set right after VBI (access prohibited from the first HBI after VBI to the next HBI).
  Switch timing: PTM=01 and TVM immediate; FCM/FCT per field; PTM 00/10, EOS, DIE, DIL, EWDR, EWLR, EWRR at FB switch;
  VBE after the first line following VBI.
  FBCR 0x100002 (b4 EOS, b3 DIE, b2 DIL, b1 FCM, b0 FCT). VBE/FCM/FCT: 000 1-cycle (swap every 1/60); 010 manual
  erase (erase next field, no swap); 011 manual change (swap next field, no erase); 111 erase & change (erase in vblank
  and swap); others prohibited. Write FCM/FCT right after VBO (prohibited from first HBI after VBO to next HBI). In
  manual mode FCT valid for the next frame only. Erase&change sequence: VBE=0 FCM=FCT=1; when CPU done by the HBI
  before vblank (line 224/240), right after VBI write VBE=FCM=FCT=1; vblank erase runs, interrupted at vblank end and
  swap; fill any unerased area with polygons; after VBO set VBE=0 (else it erases again next vblank). Double interlace:
  DIE=1, DIL 0 even lines / 1 odd; 1-cycle mode; first screen after DIE change not guaranteed. EOS: with HSS, sample
  even (0) or odd (1) source pixels when shrinking.
  PTMR 0x100004 (00 idle at frame change, 01 start drawing when written (restarts from the top if written while
  drawing), 10 auto start at frame change, 11 prohibited; reset to 00). Same list redrawn = half-transparency applied
  again. To change start mode without drawing: 10 -> 00, next frame 00 -> 01.
  EWDR 0x100006 (fill; 8 bpp: even X byte high, odd X low). EWLR 0x100008 (b14-9 X1/8 [16 bpp] or /16 [8 bpp],
  b8-0 Y1). EWRR 0x10000A (b15-9 X3, b8-0 Y3); real X3 = setting x 8 - 1 (or x16 - 1). Y in lines (double interlace:
  half). Must be X1 < X3, Y1 <= Y3 (else a 1- or 8-dot erase). With VBE=0 erase happens during display behind the
  beam; HDTV, scaled or rotated FB: erase only in vblank -> not enough time, fill with polygons. V-blank erase capacity
  = (pixels per raster - 200) x (rasters per field - display rasters); pixels needed = (X3-X1+1) x (Y3-Y1+1) x 8
  (register units). NTSC 1708 px/raster 263 rasters; PAL 1820/313; 31KC 852/525; HDTV 848/562. Capacity NTSC 320x224
  58,812; 320x240 34,684; 352x224 63,180; 352x240 37,260; PAL 320x224 134,212 ... 352x256 92,340.
  ENDR 0x10000C (write 0 -> stops drawing within ~30 clocks; cannot resume). EDSR 0x100010 (b1 CEF end fetched this
  frame [also raises the sprite-draw-end interrupt], b0 BEF end fetched last frame - 0 = "transfer-over": the frame
  did not finish drawing). CEF may miss if the END fetch coincides with a swap. LOPR 0x100012 (last command address of
  previous frame / 8), COPR 0x100014 (current / 8). MODR 0x100016 (b15-12 VER = 1, b8 PTM1, b7 EOS, b6 DIE, b5 DIL,
  b4 FCM, b3 VBE, b2-0 TVM). Write-only registers undefined after reset except PTMR.
- Pseudo draw continuation: when a list doesn't fit one frame, force-terminate (ENDR), make the first command jump to
  the address in COPR, restart with PTM=01. Not inside a subroutine; half-transparent parts may be blended twice.
- Character pattern size: 4/8/16 bpp, width 8-504 (x8), height 1-255; max 257,040 bytes. Row-major.
- CLUT: 16 x 16-bit at 0x20 boundary (not at 0); CMDCOLR = address/8. Entries: RGB codes must have MSB 1 [manual text
  says "If RGB code, MSB = 0" - typo, RGB is MSB 1 elsewhere]; bank codes MSB 0 when mixed with RGB.
- Gouraud table: 4 x 16-bit (A, B, C, D = sprite UL, UR, LR, LL; lines use A, B), 8-byte boundary, not in 0-0x1F.
  Each 5-bit value v adds (v - 0x10) to each R, G, B (0x10 = no change, 0 = -16, 0x1F = +15), saturating. Same value
  for R, G, B keeps hue ("white" Gouraud). Only for RGB pixels (bank-code results not guaranteed).
- Command table layout (+00 CMDCTRL [b15 END, b14-12 JP, b11-8 ZP, b5-4 Dir (b4 H flip, b5 V flip), b3-0 Comm],
  +02 CMDLINK (addr/8), +04 CMDPMOD [b15 MON, b12 HSS, b11 Pclp, b10 Clip, b9 Cmod, b8 Mesh, b7 ECD, b6 SPD, b5-3 colour
  mode, b2-0 colour calc], +06 CMDCOLR, +08 CMDSRCA (addr/8), +0A CMDSIZE (b13-8 width/8, b7-0 height), +0C..+1A
  XA YA XB YB XC YC XD YD (signed, 2's complement; sign-extend into the top 6 bits = 11-bit coordinates), +1C CMDGRDA
  (addr/8), +1E dummy). Draw order = list order; later = in front.
- Comm: 0 normal sprite, 1 scaled, 2 distorted, 4 polygon, 5 polyline, 6 line, 8 user clip, 9 system clip, A local
  coords; END bit = draw end. (3 = distorted too in practice? manual: "all other codes prohibited".)
- JP: 000 jump next, 001 jump assign, 010 jump call, 011 jump return, 100 skip next, 101 skip assign, 110 skip call,
  111 skip return. One nesting level; no call inside a subroutine.
- ZP (scaled sprite only; else 0): 0 two vertices A, C; 5 UL, 6 UC, 7 UR, 9 CL, A CC, B CR, D LL, E LC, F LR; with ZP,
  XA/YA = zoom point coordinates, XB/YB = display width (no negatives). Area: left ZP: XA..XA+XB; centre: XA-XB/2 ..
  XA+(XB+1)/2; right: XA-XB..XA (same for Y).
- HSS: for shrinking scaled/distorted sprites sample only even/odd source pixels (FBCR EOS); ignores end codes.
  Pclp = 1 disables pre-clipping (saves up to 5 clocks per line for small parts; keep it on (0) for big parts that
  reach far out of the clip area).
- Clip/Cmod: 00 off, 10 draw inside user clip (rectangle lines excluded), 11 outside (lines included), 01 prohibited.
  System clipping always applies. Both clip rectangles are undefined after reset - set system clip first.
- Mesh: drawn pixels are those with X+Y EVEN (XLSB XOR YLSB = 0). This settles the DTS slide ("odd") - wrong.
  A 45-degree line starting on an odd coordinate draws nothing.
- ECD: 0 = end codes active: second end code read in a row ends that row; end code pixel transparent. End codes:
  4-bit 0xF, 8-bit 0xFF, RGB 0x7FFF. Use ECD = 1 with HSS-reduced sprites; never ECD = 0 with SPD = 1. Polygons/lines:
  set ECD = 1 and SPD = 1.
- SPD: 0 = transparent code (0, 00, 0000) not drawn. Colour modes: 0 16-colour bank (4 bpp, high nibble = left
  pixel), 1 CLUT (4 bpp), 2 64 (8 bpp, low 6 bits), 3 128, 4 256, 5 RGB (16 bpp); others prohibited. Bank: CMDCOLR
  supplies the upper 12 / 10 / 9 / 8 bits. 8 bpp FB: low 8 bits written; RGB / RGB CLUT prohibited at 8 bpp. RGB
  0x0001-0x7FFE prohibited in RGB mode (bank codes); 0x8000 black, 0xFFFF white.
- Colour calc (b2 Gouraud, b1 half original, b0 half background): 0 replace; 1 shadow (only where FB MSB = 1: halve
  RGB of what's there; repeat command for 1/4, 1/8; ~6x slower); 2 half-luminance; 3 half-transparent (FB MSB 0 ->
  replace, 1 -> average; ~6x slower); 4 Gouraud; 5 prohibited; 6 Gouraud + half-luminance; 7 Gouraud + half-transparent.
  Only for RGB pixels (mode 5 or RGB CLUT) except replace/shadow; not at 8 bpp. With SPD = 1 transparent 0000 counts as
  black; with ECD = 1, 7FFF counts as white.
- MON (b15): sets the FB pixel's MSB to 1 for VDP2 sprite shadow / sprite window (only meaningful with bank codes;
  the pixel's colour code is not written for non-textured parts? "non-textured colour not reflected"); with MON use
  replace (colour calc meaningless, slow); mesh applies. FB transparent 0000 -> 8000 where MON parts cover.
- CMDCOLR: bank (low 4 bits 0) / CLUT addr/8 / non-textured colour (8 bpp: low 8 bits, bank codes only; colour calc on
  non-textured needs RGB >= 0x8000); ignored in RGB mode.
- CMDSIZE X/8 1-63 (0 prohibited), Y 1-255 (0 prohibited). Coordinates -1024..1023, sign in bit 10 copied into b15-11.
- Commands: system clip (Comm 1001: XC, YC; UL fixed 0,0; XC, YC >= 0; lines inside), user clip (1000: A = UL, C = LR;
  XA <= XC, YA <= YC; must be inside system clip), local coords (1010: XA, YA added to all following draw coordinates
  and used in clip comparison; clip rectangles not offset; e.g. (160,112) centres). All three registers undefined after
  reset - set before drawing. Several clip/local commands per frame allowed. Scaled sprite: A = C draws 1 pixel; zoom
  width (0,0) = 1 pixel. Distorted/polygon/polyline: two equal vertices = triangle, four equal = 1 pixel. Polyline
  half-transparency gives 3/4 + 1/4 at corners; shadow there = 1/4. Draw end: CMDCTRL = 0x8000.
- Chapter 9 precautions: rotated FB read prohibited in normal, hi-res, HDTV, double interlace. CPU accesses only the
  draw FB. No DMA to system registers, word access only; set all system registers after power on; unused bits 0;
  DIE = 0 for rotation; first frame after DIE change undefined; mask the FB when changing TVM (one undefined frame);
  FCM = FCT = 0 in double interlace; erase area X1 < X3, Y1 <= Y3; local coordinates must be set after power on;
  clip range (0,0)-(1023,511); user clip inside system clip (same lines OK); no call inside subroutines, no return in
  the main routine; ZP only 0,5,6,7,9,A,B,D,E,F; HSS = 1 ignores end codes; CMDLINK / CLUT address low 2 bits 00; bank
  low 4 bits 0000; non-textured: ECD = SPD = 1, colour mode 0; RGB mode with 0x7FFF data: ECD = 0... [as printed: "Set
  ECD to 0 when ... 7FFFH data are used" - reads inverted vs ch.6; the intent: 7FFF in RGB data acts as end code
  unless ECD = 1]; 8 bpp: modes 0-4 only, replace only, upper 8 bits of non-textured colour ignored, MON must be 1;
  MON = 1 -> colour calc 0; command table at VRAM 0.

### VDP1 User's Manual Supplement ST-13-SP1 (31 Mar 1994)
- VDP1 version 0 (MODR b15-12 = 0) lacks EOS (FBCR b4), HSS (PMOD b12) and Pclp (PMOD b11): set them 0 on v0. Version 1
  (VER = 1) has them. On v0: speed up shrinking by storing pre-reduced sprites; avoid many small elements (pre-clip
  overhead up to 5 clocks per line). Read MODR to know which. (The first edition date: supplement says 20 Mar 1994,
  the manual says 20 Feb 1994.)

### VDP2 User's Manual ST-58-R2 v1.1 (1 Jun 1994)
- VDP2 base 0x05E00000: VRAM 0x000000-0x0FFFFF (4 or 8 Mbit), CRAM 0x100000-0x17FFFF (4 KB = 32 Kbit), registers
  0x180000-0x1BFFFF (abs 0x05F80000). VDP2 VRAM reads have priority over CPU/DMA (CPU waits). VRAM: byte/word/long
  access. CRAM and registers: word/long only, no bytes; access may disturb the picture. Most registers clear to 0 at
  reset and must be set.
- Screens: NBG0-3, RBG0-1, LNCL (line colour, only for colour calc), BACK, EXBG (external input, uses NBG1's settings;
  NBG1 unavailable then). With RBG1 on, normal screens can't show (RBG1 uses NBG0's registers). Windows W0, W1 (rect or
  line window), SW (sprite window); window uses: transparency, colour-calc area, rotation parameter switching.
- Table 1.4: NBG0/1: 16, 256, 2048, 32,768, 16.7M colours; NBG2/3: 16 or 256 only; RBG0: up to 16.7M; RBG1: up to
  32,768 (table). Char 1x1 or 2x2 cells; pattern name 1 or 2 words; plane 1x1/2x1/2x2 pages; planes per map 4
  (normal), 16 (rotation). Bitmap: NBG0/1 512x256 ... 1024x512; RBG0 512x256 or 512x512; NBG2/3, RBG1 none. Scale:
  NBG0/1 1/4 to 256x (NBG2/3 are fixed at 1x); RBG any. Line & vertical cell scroll NBG0/1 only. Mosaic all (RBG
  horizontal only). Priority 3-bit; sprites up to 8 priority values chosen per character; scroll screens per screen
  (special priority: per character / per dot). Colour calc 2 images (4 with extended), 32 ratios, sprites 8 ratios;
  gradation (horizontal blur of one screen). Colour offset: 2 sets of RGB offsets, per screen select. Shadow: normal
  (scroll only) and MSB shadow (scroll + sprites).
- TV modes (Table 2.1): normal A 320 / B 352; hi-res A 640 / B 704; heights 224, 240, 256 (PAL only), interlaced 448,
  480, 512 (PAL only); exclusive monitor 320/352/640/704 x 480 non-interlace (31 kHz or Hi-Vision). Special hi-res
  graphics (exclusive hi-res) joins NBG0+NBG1: same tables, both x2 coordinate increment (50% reduction), NBG1 H scroll
  = NBG0 + 1, same V scroll, CRAM mode 0, same priority, no line colour, special priority mode 0, no colour calc.
- TVMD 0x180000 (R/W): b15 DISP (0 = blank: VRAM freely accessible by CPU/DMA; change 0->1 in vblank), b8 BDCLMD
  (border: 0 black, 1 back screen; also the whole screen when DISP = 0; setting BDCLMD = 1 before DISP was ever 1 after
  reset shows the back screen wrong; with per-line back colour the border uses the last line's colour), b7-6 LSMD
  (00 non-interlace, 01 prohibited, 10 single, 11 double), b5-4 VRESO (00 224, 01 240, 10 256 PAL only, 11 prohibited;
  ignored in exclusive monitor = 480), b2-0 HRESO (000 320, 001 352, 010 640, 011 704, 100 excl 320 31kHz, 101 excl
  352 Hi-Vision, 110 excl 640, 111 excl 704). Changing from exclusive monitor back to normal requires a VDP2 reset.
  Exclusive monitor: non-interlace only.
- EXTEN 0x180002: b9 EXLTEN (HV counter latch on external signal e.g. light gun; else latched when EXTEN is read),
  b8 EXSYEN (external sync), b1 DASEL, b0 EXBGEN. EXBG uses NBG1's bits (list of NBG1 register bits).
- TVSTAT 0x180004 (read): b9 EXLTFG, b8 EXSYFG (cleared on read), b3 VBLANK, b2 HBLANK, b1 ODD (1 in non-interlace),
  b0 PAL. HCNT 0x180008: 10 bits, normal mode H8-H0 in b9-1 (b0 invalid, 2-dot units), hi-res H9-H0, exclusive ...
  VCNT 0x18000A: normal/hi-res V8-V0 in b9-1 (b0 invalid; double interlace b0 = field: 0 odd, 1 even), exclusive
  V9-V0.
- VRAM map: 4 Mbit: A0 0-1FFFF, A1 20000-3FFFF, B0 40000-5FFFF, B1 60000-7FFFF (128 KB banks). 8 Mbit: 256 KB banks
  to 0xFFFFF. Programs for 4 Mbit run on 8 Mbit, not vice versa. VRSIZE 0x180006: b15 VRAMSZ (0 4 Mbit, 1 8 Mbit) -
  set before writing VRAM; b3-0 VER (first = 0).
- RAMCTL 0x18000E: b15 CRKTE (coefficient table in CRAM: needs CRAM mode 1, upper half 0x100800-0x100FFF becomes
  coefficients), b13-12 CRMD (0: 15-bit 1024 colours, written mirrored to both halves; 1: 15-bit 2048; 2: 24-bit 1024
  (32-bit entries); 3 prohibited; set before writing CRAM), b9 VRBMD, b8 VRAMD (partition B / A into 2 banks), b7-0
  RDBS (rotation data bank select: per bank A0 b1-0, A1 b3-2, B0 b5-4, B1 b7-6). Don't use 4 VRAM banks for
  coefficients when CRKTE = 1. CRAM entry 15-bit: b15 CC (colour-calc enable in special colour calc mode 3), B G R
  5:5:5 (output with 000 appended); 24-bit: b31 CC, b23-16 B, b15-8 G, b7-0 R.
- VRAM access per display cycle: normal mode 8 slots T0-T7, hi-res/exclusive 4 (T0-T3). Access kinds: NBG pattern name
  read, NBG character/bitmap read, NBG0/1 vertical cell scroll read, CPU R/W, no access; RBG0 pattern name / character
  / coefficient reads and RBG1 reads occupy whole banks (chosen by RDBS; RBG1 fixed: B1 pattern names, B0 characters)
  and override that bank's cycle register. Unpartitioned: A0 register used for A, B0 for B. Set "no access" in all
  unused slots; an access to a table not in that bank gets nothing and the screen is wrong.
- Pattern name reads per cycle: 1 (x1), 2 (x1/2), 4 (x1/4 reduction); only one of A0/B0 and one of A1/B1 may hold
  them. Character reads per cycle: 16 colours 1/2/4 (x1, 1/2, 1/4); 256: 2/4; 2048: 4; 32,768: 4; 16.7M: 8.
  Character read slot limits relative to the pattern name slot (normal mode): PN at T0 -> CG at T0-T2, T4-T7;
  T1 -> T0-T3, T5-T7; T2 -> T0-T3, T6-T7; T3 -> T0-T3, T7; T4 -> T0-T3; T5 -> T1-T3; T6 -> T2, T3; T7 -> T3. Hi-res:
  T0 -> T0-T2; T1 -> T1-T3; T2 -> T0, T2, T3; T3 -> T0, T1, T3. (Only with NBG0/1 PN at T0 are there no limits.)
  Vertical cell scroll: NBG0 at T0/T1, NBG1 at T0-T2, same bank, NBG0 first.
- CPU access in display: needs CPU slots; granted only in them (reads wait; two-word writes don't wait). Selected per
  VRAM-A or VRAM-B, not per bank. With partitioned VRAM: CPU command in BOTH bank 0 and bank 1 registers at the same
  timings, and "no access" in both banks in the slot before (for consecutive CPU slots, only before the first). [This
  is R-Type Leo's rule.] A display access command for a screen whose ON bit is 0 becomes a CPU slot. All slots CPU/no
  access on an unpartitioned VRAM = CPU always allowed (use as work RAM / swap as framebuffer). Don't partition if the
  CPU must access during display (more limits); normally partitioning is more efficient.
- Example (normal, A and B partitioned; NBG0 256 col x1/2 no vcs; NBG1 256 x1 with vcs; NBG3 256 x1; CPU on A):
  A0: N1CE N0PN N1PN N0PN NA CPU CPU NA; A1: N3PN NA N1PN NA NA CPU CPU N3CG; B0: N0CG N0CG N1CG N1CG NA N0CG N0CG
  N3CG; B1: N0CG N0CG N1CG N1CG NA N0CG N0CG NA.
- Cycle registers (write-only): CYCA0L 0x180010 (T0 b15-12, T1 b11-8, T2 b7-4, T3 b3-0), CYCA0U 0x180012 (T4-T7),
  CYCA1L/U 0x180014/16, CYCB0L/U 0x180018/1A, CYCB1L/U 0x18001C/1E. Commands: 0-3 NBG0-3 pattern name; 4-7 NBG0-3
  character; 8-B prohibited; C NBG0 vertical cell scroll; D NBG1 vcs; E CPU R/W; F no access.
  [R-Type Leo set 4567 FEEE / FFFF FEEE / 0123 FEEE / FFFF FEEE = A0: N0-3 CG at T0-3, CPU T4, NA T5-7; A1: NA x4,
  CPU T4, NA; B0: N0-3 PN T0-3, CPU T4; B1: NA, CPU T4.]
- BGON 0x180020 (write-only): b12 R0TPON, b11 N3TPON, b10 N2TPON, b9 N1TPON (or EXBG), b8 N0TPON (or RBG1): 1 =
  transparent code displayed as colour; b5 R1ON, b4 R0ON, b3-0 N3ON-N0ON. R1ON needs R0ON; both on -> no NBGs, B0 =
  RBG1 characters, B1 = RBG1 pattern names; set N0-3ON = 0 then.
- Cell format: cell 8x8; character 1x1 or 2x2 cells; page 64x64 cells (64x64 1x1 characters or 32x32 2x2 characters); plane 1x1/2x1/2x2
  pages; map 2x2 planes (normal) / 4x4 (rotation); map register + offset give each plane's pattern name table address.
  Bitmap: 512x256, 512x512, 1024x256, 1024x512.
- Cell dot sizes: 16 colours 4 bits (32 B/cell), 256: 8 (64 B), 2048: 16 bits (low 11 used, 128 B), 32,768 RGB 16
  bits (128 B), 16.7M RGB 32 bits (MSB + low 24, 256 B). 2048 becomes 1024 in CRAM modes 0, 2. Cells on 0x20
  boundaries. 4-bit cell: each word = 4 dots, high nibble leftmost.
- (VDP2, lines 2199-3398.) 8-bit cell: 1 byte/dot row-major; 16-bit: 1 word/dot; 32-bit: 2 words/dot (MSW first).
  Transparent dot: palette format = all dot bits 0 (so palette entry 0 of each palette unusable unless xxTPON = 1); RGB
  = MSB 0. RGB 32,768: b15 transparent flag, B G R 5:5:5 = upper 5 of 8 bits; 16.7M: b31 flag, b23-16 B, G, R.
- Character pattern of 2x2 cells: cells stored consecutively (0 UL, 1 UR, 2 LL, 3 LR).
- CHCTLA 0x180028 (W): b13-12 N1CHCN (0 16, 1 256, 2 2048, 3 32,768 [EXBG: 16.7M]), b11-10 N1BMSZ, b9 N1BMEN, b8 N1CHSZ;
  b6-4 N0CHCN (0 16, 1 256, 2 2048, 3 32,768, 4 16.7M [normal mode only]; also RBG1), b3-2 N0BMSZ (0 512x256, 1 512x512,
  2 1024x256, 3 1024x512), b1 N0BMEN, b0 N0CHSZ (0 1x1, 1 2x2 cells). CHCTLB 0x18002A: b14-12 R0CHCN (16.7M normal only;
  RBG0 can't display in exclusive monitor), b10 R0BMSZ (0 512x256, 1 512x512), b9 R0BMEN, b8 R0CHSZ, b5 N3CHCN (0 16,
  1 256), b4 N3CHSZ, b1 N2CHCN, b0 N2CHSZ. Colour-count interactions: NBG0 2048/32,768 -> no NBG2; NBG0 16.7M -> no
  NBG1-3; NBG1 2048/32,768 -> no NBG3.
- Page = 64x64 cells. Pattern name table sizes / boundaries: 1 word 1x1: 8 KB (0x2000); 1 word 2x2: 2 KB (0x800);
  2 words 1x1: 16 KB (0x4000); 2 words 2x2: 4 KB (0x1000). Row-major.
- Pattern name data (26 bits): character number 15 (address / 0x20; bit 14 unused with 4 Mbit VRAM), palette number
  7 (added above the dot colour: 16-col: pal(7)<<4 | dot; 256: pal bits 6-4 << 8 | dot; 2048: dot 11 bits only), special
  function 2 (PR special priority, CC special colour calc), flip 2. 2-word form: b31 V flip, b30 H flip, b29 PR, b28 CC,
  b22-16 palette, b14-0 character. 1-word forms (Table 4.6): CNSM 0: 10-bit char number (bits 9-0; 2x2: bits 11-2 of the
  number, i.e. low 2 bits from... ) + flips; CNSM 1: 12-bit number, no flips. 16 colours: 4-bit palette in b15-12;
  other: 3-bit palette in b14-12 (b15 ignored). The rest from PNCN supplement.
- PNCN0-3 0x180030/32/34/36, PNCR 0x180038 (W): b15 PNB (0 = 2 words, 1 = 1 word), b14 CNSM, b9 SPR, b8 SCC, b7-5
  SPLT6-4 (supplementary palette high bits), b4-0 SCN4-0 (supplementary character number high bits).
- PLSZ 0x18003A (W): b1-0 N0, b3-2 N1, b5-4 N2, b7-6 N3, b9-8 RA, b13-12 RB plane size (00 1x1, 01 2x1, 10 prohibited,
  11 2x2); b11-10 RAOVR, b15-14 RBOVR screen-over (00 repeat display area; 01 repeat the over pattern name character
  (cell format only); 10 transparent outside; 11 force area 0-512 x 0-512 and transparent outside (a 256-tall bitmap then
  shows twice)). NBG0/1 with 1/4 reduction: plane size must not be 2x2.
- Map: normal 2x2 planes (A-D), rotation 4x4 (A-P). Plane address = (map offset 3 bits << 6 | map register 6 bits)
  scaled by Table 4.8: 1 page/plane: 1w 1x1 bits 6-0 x 0x2000; 1w 2x2 bits 8-0 x 0x800; 2w 1x1 bits 5-0 x 0x4000; 2w 2x2
  bits 7-0 x 0x1000. 2x1 pages: drop bit 0, double the unit; 2x2: drop bits 1-0, x4. (4 Mbit: top used bit unused.)
  With 1/4 reduction (NxZMQT) NBG0's map becomes 2x4 planes: its own A-D on top, NBG2's map registers A-D below
  (NBG1 likewise takes NBG3's) - fig 4.16; the text's "map size becomes normal" is a translation slip.
- MPOFN 0x18003C: N0MP8-6 b2-0, N1 b6-4, N2 b10-8, N3 b14-12; MPOFR 0x18003E: RA b2-0, RB b6-4. Bitmap: base =
  map offset x 0x20000.
- MPABN0 0x180040 (b13-8 plane B, b5-0 A), MPCDN0 0x180042 (D, C); N1 0x180044/46; N2 0x180048/4A; N3 0x18004C/4E.
- Rotation map registers: MPABRA..MPOPRA 0x180050-0x18005E (planes A-P for parameter A, two per
  word: low 6 bits first plane, b13-8 second), MPABRB..MPOPRB 0x180060-0x18006E (parameter B).
- Bitmaps: normal 512x256 / 512x512 / 1024x256 / 1024x512; rotation 512x256 / 512x512. A 512-wide bitmap repeats
  horizontally in >512-pixel modes; 256-tall repeats vertically in 480-line modes. Sizes: 512x256: 64 KB (4 bpp), 128
  KB (8), 256 KB (16), 512 KB (32); 512x512 and 1024x256 double; 1024x512 4 bpp 256 KB, 8 bpp 512 KB, 16 bpp 1 MB (32 bpp
  not listed). Bitmap base on 0x20000 boundary = map offset x 0x20000. Row-major, 4 bpp high nibble first. Can exceed
  VRAM (wraps vertically).
- BMPNA 0x18002C: N0BMPR b5, N0BMCC b4, N0BMP6-4 b2-0; N1BMPR b13, N1BMCC b12, N1BMP6-4 b10-8. BMPNB 0x18002E: R0BMPR
  b5, R0BMCC b4, R0BMP6-4 b2-0. 16-colour bitmap palette = BMP(3 bits) << 4 (low bits 0); 256: BMP(3) << 8; 2048: dot.
- Display area: normal cell 1x1 pages: 1024x1024 (no reduction or 1/2), 2x1: 2048x1024, 2x2: 2048x2048; with 1/4
  reduction 1x1: 1024x2048, 2x1: 2048x2048 (2x4 planes of 512x512
  or 1024x512 pixels; 2x2 not allowed); bitmap = bitmap size; normal screens wrap. Rotation cell: 1x1 pages 2048x2048, 2x1 4096x2048, 2x2 4096x4096; bitmap 512x256 / 512x512; over-process as PLSZ RxOVR.
- OVPNRA 0x1800B8 / OVPNRB 0x1800BA: screen-over pattern name (1-word format + PNCR supplement; not for bitmaps).
- MZCTL 0x180022: b15-12 MZSZV (1-16 dots; 2-32 in interlace), b11-8 MZSZH (1-16), b4 R0MZE, b3-0 N3-N0MZE (N0 = or
  RBG1). Mosaic in double interlace forces single-interlace display; mosaic on NBG0/1 disables vertical cell scroll;
  RBG horizontal only.
- Screen scroll: NBG0/1 scroll values 11.8 fixed point (integer b26-16, fraction b15-8 of a 32-bit pair); NBG2/3
  integer only (11 bits). Values past the area wrap.
- Scroll value regs (W): SCXIN0 0x180070 (b10-0), SCXDN0 0x180072 (fraction b15-8), SCYIN0 0x180074,
  SCYDN0 0x180076; NBG1 0x180080-86; NBG2 SCXN2 0x180090, SCYN2 0x180092; NBG3 0x180094/96. Positive values only; can
  be changed in H retrace for raster effects.
- Zoom (NBG0/1 only; NBG2/3 fixed 1): display X = incX x Hcnt + scrollX (fractions dropped). ZMXIN0 0x180078 (int b2-0),
  ZMXDN0 0x18007A (frac b15-8), ZMYIN0 0x18007C, ZMYDN0 0x18007E; NBG1 0x180088-8E. Increment < 1 enlarges, > 1 reduces.
  ZMCTL 0x180098: N0ZMHF b0, N0ZMQT b1, N1ZMHF b8, N1ZMQT b9: 00 no reduction (inc <= 1); HF up to 1/2 (inc <= 2;
  16/256 colours only); QT up to 1/4 (inc <= 4; 16 colours only). Costs: NBG0 16 col 1/4 or 256 col 1/2 -> no NBG2;
  NBG1 likewise -> no NBG3. (More pattern/character reads per cycle.)
- Line scroll (NBG0/1): table in VRAM, per line or every 2/4/8 lines (interlace doubles: single-density 2/4/8/16;
  double-density 1/2/4/8); entries in order: H scroll (int word, frac word), V scroll (int, frac), H increment (int,
  frac), only the enabled ones; values relative (added to the registers). For intervals >= 2, unspecified lines'
  vertical coordinates come from the vertical increment register. Vertical cell scroll (NBG0/1): one V scroll value
  (int word + frac word) per 8-pixel column, left to right; if both NBG0 and NBG1 use it, interleave NBG0/NBG1 per
  column; needs the VCS read slot in the cycle pattern; mosaic wins over it.
- SCRCTL 0x18009A: NBG0 b5-4 LSS (interval), b3 LZMX (per-line H zoom), b2 LSCY, b1 LSCX, b0 VCSC; NBG1 b13-8 same.
  LSTA0U/L 0x1800A0/A2, LSTA1U/L 0x1800A4/A6: line scroll table address (18 bits x 4; b18-16 in U, b15-1 in L).
  VCSTAU/L 0x18009C/9E: vertical cell scroll table address (x 4). 4 Mbit: top address bit ignored.
- Rotation (RBG0/RBG1): two parameter sets A and B in VRAM tables, read every line; RBG0 shows A or B or both (switched
  inside the screen); RBG1 only B and needs RBG0 on; no normal screens then. Parameter A can also scale/rotate the VDP1
  framebuffer. Coordinate maths: view point P, centre C, matrix A-I (only A-F used), shift M, screen start Xst/Yst/Zst,
  per-line deltas dXst/dYst, per-dot deltas dX/dY, scale kx/ky, coefficient table KAst/dKAst/dKAx. X = kx (Xsp + dX
  Hcnt) + Xp; Y = ky (Ysp + dY Hcnt) + Yp, with Xsp = A((Xst + dXst Vcnt) - Px) + B((Yst + dYst Vcnt) - Py) + C(Zst -
  Pz), Xp = A(Px - Cx) + B(Py - Cy) + C(Pz - Cz) + Cx + Mx, dX = A dX + B dY, etc. k = perspective coefficient (per
  line for X-axis rotation, per dot for Y-axis rotation) - from the coefficient table.
- RBG0/RBG1 image data can't be shared with NBGs or each other and needs its own banks: RBG1 pattern names in B1,
  characters in B0. RDBS per bank: 00 not RBG0, 01 coefficient table, 10 pattern name table, 11 character/bitmap. Set
  coefficient bank only if per-dot coefficients; no PN bank for bitmap; cycle registers of RBG0 banks ignored; RBG1 on
  -> B0, B1 RDBS must be 00. CRAM coefficients: don't also set 01 in VRAM.
- Parameter formats (32-bit each, 2's complement): Xst, Yst, Zst: sign + 12.10; dXst, dYst, dX, dY: sign + 2.10;
  A-F: sign + 3.10; Px, Py, Pz, Cx, Cy, Cz: 16-bit sign + 13 integer (one word); Mx, My: sign + 13.10; kx, ky: sign +
  7.16; KAst: 16.10 unsigned; dKAst, dKAx: sign + 9.10. Only Xst, Yst, KAst re-read per line by default (the read
  control register can make them read every line).
- Rotation parameter table, 0x60 bytes per set, 2 words per item: +00 Xst, +04 Yst, +08 Zst, +0C
  dXst, +10 dYst, +14 dX, +18 dY, +1C A, +20 B, +24 C, +28 D, +2C E, +30 F, +34 Px (1 word), +36 Py, +38 Pz, +3A
  ignored, +3C Cx, +3E Cy, +40 Cz, +42 ignored, +44 Mx, +48 My, +4C kx, +50 ky, +54 KAst, +58 dKAst, +5C dKAx. Set B
  goes at A + 0x80 (0x60-0x7F unused).
- RPRCTL 0x1800B2 (W): b0 RAXSTRE, b1 RAYSTRE, b2 RAKASTRE; b8-10 the same for B. 1 = re-read that item at the next
  parameter read; the bit then clears itself, so per-line re-reading means setting it every line.
- RPTAU/L 0x1800BC/BE: table address RPTA18-1. RPTA6 ignored (0 = A, 1 = B). Lead A = (high 12 bits RPTA18-7) x 0x100
  + (RPTA5-1) x 4; B = that + 0x80. Example: value 0x00170 or 0x00130 -> A at 0x00260, B at 0x002E0. (Checked: the
  example agrees with the formula.)
- Rotated read-out of the VDP1 framebuffer uses parameter A's Xst, Yst, dXst, dYst, dX, dY. Show the sprite through
  parameter A = rotates with RBG0; through B = rotates on its own. Precision: line-start coordinate 20 bits (sign +
  10.9), horizontal increment 12 bits (sign + 2.9). VDP1 TV mode must be "rotation 16" or "rotation 8".
- RPMD 0x1800B0 (W) b1-0: 0 = parameter A, 1 = B, 2 = switch A/B per dot by the MSB of A's coefficient data, 3 =
  switch via the rotation parameter window (transparent-process window area shows B, the rest A). Always live, so
  time the write. Mode 2: B can't read per-dot coefficients (ignored); mode 3: both can. RBG1 shown -> mode 0.
- Coefficient tables (6.4): per-line coefficients must be in VRAM; per-dot in VRAM (a bank set to RDBS 01) or in the
  second half of CRAM (0x100800-0x100FFF; set CRKTE = RAMCTL b15 and CRAM mode 1; that half then holds no colours; with
  CRKTE=1 no VRAM bank as coefficient). Only the low 10 bits of the integer coefficient address are used for CRAM.
  Coefficient modes: 0 = kx and ky, 1 = kx, 2 = ky, 3 = Xp (after rotation).
- Line colour from coefficient data: the 7-bit field of the coefficient word supplies the low 7 bits, the line colour
  table supplies the top 4 bits of an 11-bit CRAM address. Which coefficient table supplies it: RPMD 0 -> A; 1 -> B;
  2 -> A for both; 3 -> A for A's dots, B for B's; with RBG1 shown -> A for both.
- Coefficient formats: 2 words, modes 0-2: word0 b15 transparent, b14-8 line colour (7 bits), b7 sign, b6-0 integer;
  word1 16-bit fraction. 1 word, modes 0-2: b15 transparent, b14 sign, b13-10 integer (4), b9-0 fraction (10). Mode 3,
  2 words: word0 b15 transp, b14-8 line colour, b7 sign, b6-0 integer high 7; word1 b15-8 integer low 8, b7-0 fraction
  8. Mode 3, 1 word: b15 transp, b14 sign, b13-2 integer (12), b1-0 fraction (2).
- Coefficient MSB: transparent dot when 1, except RPMD 2: A's MSB picks B for that dot. RBG1's MSB always transparency.
- Coefficient table address: 2 words: offset LSB = 0x40000, KAst/dKAst/dKAx integer LSB = 4; 1 word: 0x20000 and 2.
  KTAOF 0x1800B6: RAKTAOS2-0 b2-0, RBKTAOS2-0 b10-8. Lead = offset x 0x40000 (low 2 bits) + KAst int x 4 (2-word), or
  offset (3 bits) x 0x20000 + KAst int x 2 (1-word).
- KTCTL 0x1800B4 (W): b0 RAKTE (use table), b1 RAKDBS (0 = 2 words, 1 = 1 word), b3-2 RAKMD, b4 RAKLCE (line colour
  from coefficients; 2-word only); B in b8-12.
- RAMCTL 0x18000E (R/W): b15 CRKTE, b13-12 CRMD, b9 VRBMD, b8 VRAMD, b7-0 RDBS B1,B0,A1,A0 (2 bits each).
- Chapter 7, line screens. Line colour screen (LNCL; used only in colour calculation): table of 11-bit CRAM addresses,
  one word per line (non-interlace and double-density; double-density stores both fields together), per 2 lines in
  single-density interlace; single-colour mode uses the first entry. CRAM modes 0/2 ignore the MSB of the address.
  LCTAU/L 0x1800A8/AA: b15 of U = LCCLMD (0 single, 1 per line), LCTA18-0; address = value x 2.
- Back screen (BACK; shows where nothing else does): one word per line, RGB 5:5:5 (b14-10 B, b9-5 G, b4-0 R; low 3
  bits padded with 0). BKTAU/L 0x1800AC/AE: b15 BKCLMD (0 single, 1 per line), BKTA18-0; address = value x 2. (Back
  table address register "write-only"; line colour register's access isn't stated.)
- Chapter 8 windows: W0, W1 (normal: rectangle or per-line), SW (sprite window: from the MSB of sprite data). Each
  screen chooses which windows apply, inside or outside, combined AND/OR. Coordinates are TV-screen (H/V counter), not
  scroll. Rectangle border counts as inside; start > end (either axis) = whole screen outside.
- WPSX0 0x1800C0, WPSY0 C2, WPEX0 C4, WPEY0 C6; W1 at C8-CE. X b9-0, Y b8-0. X meaning by graphics mode: normal: X9-1 =
  H8-H0 (b0 invalid); hi-res: X9-0 = H9-H0; exclusive normal: b9 invalid, H8-H0; exclusive hi-res: b9 invalid, X8-0 =
  H9-H1 (2-pixel units). Y: single-density interlace = V counter of each field; double-density: LSB invalid...
- Y bits: non-interlace and single-density interlace: Y8-0 = V8-V0 (single-density: V counter of
  each field); double-density: Y8-1 = V7-V0, Y0 invalid; exclusive monitor: V8-V0.
- Normal line window: per-line H start/end in a VRAM table (10-bit start word, 10-bit end word = 4 bytes per line;
  per line in non-interlace and double-density (both fields stored), per 2 lines in single-density); vertical extent
  from WPSY/WPEY. Border inside; start > end = whole screen outside. LWTA0U/L 0x1800D8/DA, LWTA1U/L 0x1800DC/DE (W):
  b15 of U = W0LWE / W1LWE (make the normal window a line window), LWTA18-1; address = (18-bit value) x 4.
- Sprite window SW: the MSB of frame-buffer sprite data, only when all sprite data is palette format and the type is
  2-7; MSB 1 = inside. SPCTL 0x1800E0 (W): b13-12 SPCCCS, b10-8 SPCCN, b5 SPCLMD, b4 SPWINEN, b3-0 SPTYPE. SPWINEN only
  with SPCLMD 0 and types 2-7; it costs the MSB shadow. Never SPWINEN=1 with SPCLMD=1.
- Window processes (8.2): (1) transparency window - forces the active area transparent, per screen; (2) rotation
  parameter window (RPMD 3) - B's image in the active area, A's outside; (3) colour calculation window - colour
  calculation is NOT done in the active area.
- WCTLA 0x1800D0 (NBG0 or RBG1 b7-0; NBG1 or EXBG b15-8), WCTLB 0x1800D2 (NBG2, NBG3), WCTLC 0x1800D4 (RBG0 b7-0,
  sprite b15-8), WCTLD 0x1800D6 (rotation parameter b7-0 - no SW bits; colour calc b15-8). Per byte: b7 LOG (0 = OR,
  1 = AND), b5 SWE, b4 SWA, b3 W1E, b2 W1A, b1 W0E, b0 W0A; xxE 1 = use window; xxA 0 = inside is active, 1 = outside.
  All enables 0: LOG 0 -> whole screen inactive, LOG 1 -> whole screen active. Using SW needs SPWINEN = 1.
- Chapter 9, sprite data. Framebuffer is all 8-bit or all 16-bit pixels; 16-bit may mix palette and RGB. Types 0-7
  (16-bit), 8-F (8-bit). Bits (MSB first):
  0: PR1 PR0 CC2 CC1 CC0 DC10-0; 1: PR2-0 CC1-0 DC10-0; 2: SD PR0 CC2-0 DC10-0; 3: SD PR1-0 CC1-0 DC10-0;
  4: SD PR1-0 CC2-0 DC9-0; 5: SD PR2-0 CC0 DC10-0; 6: SD PR2-0 CC1-0 DC9-0; 7: SD PR2-0 CC2-0 DC8-0;
  8 (byte): PR0 DC6-0; 9: PR0 CC0 DC5-0; A: PR1-0 DC5-0; B: CC1-0 DC5-0; C: SP0 DC6-0 (SP0 = PR0 and DC7);
  D: SP0 SC0 DC5-0 (DC7, DC6 shared); E: SP1 SP0 DC5-0; F: SC1 SC0 DC5-0. SD = shadow (or sprite window) bit.
  Missing high bits read 0. RGB sprite data: PR, CC, SD treated 0 (uses register 0).
- Sprite colour mode SPCLMD: 0 = all palette; 1 = mixed - MSB 0 palette (that type's MSB then read as 0), MSB 1 RGB
  5:5:5 (B b14-10, G b9-5, R b4-0). Not 1 with 8-bit pixels.
- Priority: PR bits pick one of 8 priority number registers PRISA-D 0x1800F0-F6 (S0 b2-0 / S1 b10-8 at F0, S2/S3 F2,
  S4/S5 F4, S6/S7 F6), 3-bit numbers; higher number = in front; priority 0 = transparent (not shown).
- Colour calculation per sprite: SPCCCS 0: prio <= SPCCN; 1: prio = SPCCN; 2: prio >= SPCCN; 3: colour data MSB = 1
  (RGB sprites then always calculated). Only when SPCCEN in the colour calc control register is 1.
- Ratio: CC bits pick CCRSA-D 0x180100-106 (S0 b4-0, S1 b12-8, ...), 5 bits: value n -> top:second = (31-n):(1+n),
  i.e. 0 = 31:1, 15 = 16:16, 31 = 0:32. Used only when CCMD (colour calc control) = 0.
- Chapter 10 pixels: palette pixels = 11-bit CRAM address; the screen's 3-bit CRAM offset is added to the top 3 bits;
  CRAM modes 0/2 ignore the MSB. Sprite pixel widths: types 0-3,5 11 bits; 4,6 10; 7 9; C-F 8; 8 7; 9-B 6. Line colour
  screen has no offset: its 11-bit value is the address.
- Scroll palette pixel: 16 colours = 7-bit palette no. + 4-bit code; 256 = 3-bit palette (b10-8)
  + 8-bit code; 2048 = 11-bit code. CRAOFA 0x1800E4 (W): N0CAOS b2-0, N1 b6-4, N2 b10-8, N3 b14-12; CRAOFB 0x1800E6:
  R0CAOS b2-0, SPCAOS b6-4. Offset = value x 0x200 (CRAM mode 0/2) or x 0x400 (mode 1).
- RGB pixels skip CRAM: 15-bit (5:5:5, each padded with 3 zero bits) or 24-bit (scroll 16M colours: B b23-16, G
  b15-8, R b7-0). Back screen is 15-bit like a 32K-colour scroll.
- Special function codes (palette scroll screens only): SFSEL 0x180024 (W): b0 N0SFCS, b1 N1, b2 N2, b3 N3, b4 R0 (0
  = code A, 1 = code B). SFCODE 0x180026: A b7-0, B b15-8; bit n = dots whose low 4 bits of colour code are 2n or
  2n+1. Used by special priority mode 2 and special colour calc mode 2.
- Chapter 11 priority: per dot the three highest non-transparent screens are the top, second and third images; back
  screen where all are transparent. Equal priority order: sprite > RBG0 > NBG0 (or RBG1) > NBG1 (or EXBG) > NBG2 >
  NBG3. PRINA 0x1800F8 (N0 b2-0, N1 b10-8), PRINB 0x1800FA (N2, N3), PRIR 0x1800FC (R0 b2-0). 0 = transparent.
- Special priority (changes only the LSB): SFPRMD 0x1800EA (W): 2 bits per screen N0 b1-0, N1 b3-2, N2 b5-4, N3 b7-6,
  R0 b9-8: 0 = register LSB; 1 = special priority bit of the pattern name (bitmap: of the bitmap palette number
  register); 2 = per dot - in characters whose special priority bit is 1, dots matching the special function code get
  LSB 1, others 0 (palette only); 3 = not allowed. EXBG: mode 0 only. Result 0 = transparent.
- Line colour insertion (11.3): LNCLEN 0x1800E8 (W): b0 N0, b1 N1, b2 N2, b3 N3, b4 R0, b5 SP: when that screen is
  the top image, the line colour screen is inserted as the second image (old second -> third...) for colour
  calculation. Sprites only as a whole (per-character via ratio). Not with gradation.
- Chapter 12 colour calculation: top with second image by ratio (5 bits, top:second 31:1 .. 0:32; ratio = n/32) or
  plain add (CCMD = 1; ratios ignored; sums clamp at 0xFF; a fade-in by ramping top colour from 0 can get brighter than
  the original). CCRTMD: 0 = ratio of the top image's screen; 1 = ratio of the second image's screen (sprite, scroll,
  line colour or back screen ratios). Whether to calculate is always decided by the top image's enable bit.
  Hi-res / exclusive monitor modes: CRAM mode 0 any format OK; modes 1/2: only if the second image is RGB.
- Extended colour calculation (EXCCEN, normal TV mode only): second image becomes a fixed mix of second and third
  (and third+fourth when line colour is inserted), giving 3- or 4-screen blends. Table 12.2 ratios (2nd:3rd:4th, in
  quarters): no extended effect = 4:0:0; second-image enable 1 = 2:2:0; with line colour inserted and both enables 1:
  CRAM mode 0 row 2:1:0, CRAM mode 1/2 row (3rd and 4th images RGB) 2:1:1 (checked on the page image: the 2:1:0 is
  really printed; it sums to 3/4 - a misprint for 2:1:1 or a real quirk; check on the console). CRAM modes 1/2: the
  extra blending only where the images below are RGB (palette 3rd image -> 4:0:0). Insertion makes the second image
  palette format.
- Gradation (shading; normal TV mode, CRAM mode 0 only): the chosen screen is horizontally blurred 1:1:2 (2 dots left
  : 1 dot left : this dot), the result forced as the second image where that screen is top or second; no transparent
  dots in it (wrong at edges); excludes line colour insertion and extended calc.
- CCCTL 0x1800EC (W): b15 BOKEN, b14-12 BOKN (0 sprite, 1 RBG0, 2 NBG0/RBG1, 4 NBG1/EXBG, 5 NBG2, 6 NBG3; 3,7
  invalid), b10 EXCCEN (ignored if BOKEN), b9 CCRTMD, b8 CCMD, b6 SPCCEN, b5 LCCCEN, b4 R0CCEN, b3-0 N3-N0CCEN.
  Extended: second/third controlled by the second image's enable, third/fourth by the third's.
- CCRNA 0x180108 (N0 b4-0, N1 b12-8), CCRNB 0x18010A (N2, N3), CCRR 0x18010C (R0), CCRLB 0x18010E (LNCL b4-0, BACK
  b12-8).
- Special colour calc (SFCCMD 0x1800EE, 2 bits/screen like SFPRMD): 0 per screen (enable bit); 1 per character (pattern
  name / bitmap register special colour calc bit); 2 per dot (+ special function code match; palette only); 3 colour
  data MSB = 1 (palette; RGB always). Effective only when that screen is the top image; EXBG: not 1 or 2.
- Chapter 13 colour offset: two 9-bit signed offsets per channel (A, B), chosen per screen, added after colour calc
  (to the top image's screen), clamped 0..0xFF. Fades without touching CRAM.
- CLOFEN 0x180110 (W): b0-3 N0-N3, b4 R0, b5 BACK, b6 sprite - colour offset enable. CLOFSL
  0x180112: same bits, 0 = offset A, 1 = offset B. After colour calc the top image's screen's bits decide. COAR/COAG/COAB
  0x180114/16/18 and COBR/COBG/COBB 0x18011A/1C/1E: 9-bit two's complement (b8-0) per channel.
- Chapter 14 shadow (processed after colour calc and colour offset): a shadow sprite at highest priority is made
  transparent and halves the brightness of whatever is the top image there. Normal shadow: dot colour data with all
  bits 1 except the LSB 0 (within that sprite type's DC width: e.g. 0x7FE for 11-bit types, 0x3FE 10-bit, 0x1FE 9-bit,
  0xFE types C-F, 0x7E type 8, 0x3E types 9-B); draw the shadow sprite after what it shades (VDP1 colour control word
  sets the code). MSB shadow (types 2-7 only): VDP1 "MSB On" sets just the MSB over already-drawn data: MSB 1 + other
  bits nonzero = sprite shadow (shades the sprite itself; if the DC bits meet the normal-shadow pattern it's a normal
  shadow instead); MSB 1 + all 0 = transparent shadow (shades the screen beneath). Not with the sprite window.
- SDCTL 0x1800E2 (W): b0-3 N0-N3SDEN, b4 R0SDEN, b5 BKSDEN (screens that take normal/transparent shadows), b8 TPSDSL
  (1 = transparent-shadow sprites active). Sprite shadows always shade their own sprite.
- Chapter 15 set-up order: TV mode; which screens; per screen cell/bitmap options (colours, character size, PN size,
  plane size, zoom, line scroll, VCS, mosaic / bitmap size, rotation); CRAM mode; windows (line window table); VRAM
  budget (patterns, PN tables, bitmaps, line scroll, VCS, rotation params, coefficients, line colour, back, line
  window tables); bank split and access pattern; characters and PN tables; other tables; sprite priority and colour
  calc; special functions; re-do per scene. Table 15.1 lists which register holds each VRAM table's address.
- CRAM entries' MSB = per-dot colour-calc enable in special colour calc mode 3 (palette).
- Bit configuration map (15.3) - summary of every register. TVMD 0x180000: b15 DISP, b8 BDCLMD (border: 0 black, 1 back
  screen), b7-6 LSMD (00 non-interlace, 10 single-density, 11 double-density), b5-4 VRESO (224/240/256 PAL), b2-0
  HRESO (320, 352, 640, 704 normal/hi-res; 4-7 exclusive: 320 / 352 Hi-Vision / 640 31 kHz / 704 Hi-Vision). EXTEN
  0x180002: b9 EXLTEN (latch HV on external signal vs on read), b8 EXSYEN, b1 DASEL, b0 EXBGEN. TVSTAT 0x180004: b9
  EXLTFG, b8 EXSYFG (cleared by read), b3 VBLANK, b2 HBLANK, b1 ODD, b0 PAL. HCNT 0x180008 b9-0, VCNT 0x18000A b9-0.
  VRSIZE 0x180006 b15 VRAMSZ (0 4 Mbit, 1 8 Mbit). 0x18000C: b8 VRAMCE (VRAM change), b0 VRAMSL. Cycle pattern codes:
  0-3 NBG0-3 PN read, 4-7 NBG0-3 character read, C/D NBG0/1 vertical cell scroll read, E CPU, F no access.
- Map errata: the bit map's CRAM list says mode 2 = "RGB, each 5 bits" - mode 2 is 8 bits each (24-bit), 1024
  colours (chapter 3). The NBG1 LSCY entry says "zoom vertically" - it is vertical line scroll. ZMCTL in the map:
  01 = to 1/2, 10 and 11 = to 1/4 (agrees with HF b0, QT b1).
- BGON 0x180020: b0-4 N0ON-N3ON, R0ON; b8-12 N0TPON-R0TPON (1 = transparent code shown as colour). Not-displayed screens
  don't access VRAM. MZCTL 0x180022: b0-4 N0-R0 MZE, b11-8 MZSZH, b15-12 MZSZV. CHCTLA 0x180028: NBG0 b6-4 CHCN
  (16/256/2048/32K/16M), b3-2 BMSZ, b1 BMEN, b0 CHSZ; NBG1 b13-12 CHCN (16/256/2048/32K), b11-10 BMSZ, b9 BMEN, b8 CHSZ.
  CHCTLB 0x18002A: NBG2 b1 CHCN (16/256), b0 CHSZ; NBG3 b5, b4; RBG0 b14-12 CHCN, b10 BMSZ, b9 BMEN, b8 CHSZ.
  PNCN0-3/PNCR 0x180030-38: b15 PNB (1 = 1 word), b14 CNSM (1 = 12-bit char no., no flip), b9 SPR, b8 SCC, b7-5 SPLT,
  b4-0 SCN. PLSZ 0x18003A: N0 b1-0, N1 b3-2, N2 b5-4, N3 b7-6, RA b9-8 + RAOVR b11-10, RB b13-12 + RBOVR b15-14. MPOFN
  0x18003C (N0 b2-0, N1 b6-4, N2 b10-8, N3 b14-12), MPOFR 0x18003E (RA b2-0, RB b6-4). Maps: NBG0 0x180040-42, NBG1
  44-46, NBG2 48-4A, NBG3 4C-4E (plane A b5-0, B b13-8 per word); RA planes A-P 0x180050-5E, RB 0x180060-6E. BMPNA
  0x18002C: N0BMPR b5, N0BMCC b4, N0BMP b2-0; N1 b13, b12, b10-8. Over process: 00 repeat, 01 repeat the over pattern
  name (RAOPN 0x1800B8 / RBOPN 0x1800BA), 10 transparent outside, 11 area fixed 512x512, transparent outside.
- Rest of the bit configuration map: RBG0 bitmap size R0BMSZ 0x18002A b10 (0 = 512x256, 1 =
  512x512 - RBG0 bitmaps are only 512 wide); BMPNB 0x18002E R0BMPR b5, R0BMCC b4, R0BMP b2-0. RBG1 uses NBG0's
  registers (N0TPON, N0CHCN, N0MZE, PNCN0, ...) with R1ON = BGON b5 and rotation parameter B's plane size, over
  process, map offset and maps. RBG1 character colours listed as up to 16M (N0CHCN).
- Chapter 16 quick reference: register map (by address), register bit list (by name), bit functions, VRAM table list.
  Read/write status from the register map: TVMD, EXTEN, VRSIZE, RAMCTL "read allowed"; TVSTAT, HCNT, VCNT read only;
  the rest write-only.
- VRSIZE 0x180006: b15 VRAMSZ, b3-0 VER3-0 (VDP2 version number).
- MAP DISAGREEMENTS inside the VDP2 manual:
  * 0x18000C: the register map calls it RESERVE (all bits ~); the 15.3 bit configuration map puts VRAMCE (b8) and
    VRAMSL (b0) there. Treat VRAMCE/VRAMSL as dead (left over from a dropped VRAM swap feature) - check other sources.
  * RAMCTL in the register map shows b15 as ~; chapter 6 defines CRKTE there.
  * Colour offset B registers in the 15.3 map are mislabelled COARD/COAGR/COABL (they are COBRD/COBGR/COBBL).
  * SPCAOS in the 15.3 map "bit 4~0"; it is b6-4 (chapter 10, register map).
- Register map names the upper bits held in supplement registers: PNCN SPLT6-4 (b7-5) and BMPNA/B BMP6-4 (b2-0) =
  palette number bits 6-4; MPOFN/MPOFR MP8-6 (map offset = upper 3 bits of the 9-bit map number). Scroll fraction
  bits are named D1 (b15) ... D8 (b8), i.e. 8 fraction bits. Zoom increments: int 3 bits, fraction 8 bits.
- 16.2 bit list and 16.3 bit functions mostly repeat the chapters. New or different:
  * LSMD 01 = not allowed; VRESO 11 = not allowed (256 lines PAL only). ODD reads 1 always in non-interlace.
  * EXTEN DASEL only meaningful with EXBGEN = 1 (0 = image in the set display area only, 1 = standard area).
  * EXLTFG / EXSYFG clear when TVSTAT is read. HV counter is latched on EXTEN read (EXLTEN 0) or external signal.
  * HCNT: normal HCT9-1 = H8-H0 (HCT0 invalid); hi-res HCT9-0 = H9-H0; exclusive normal HCT8-0 = H8-H0; exclusive
    hi-res HCT8-0 = H9-H1. VCNT: normal/hi-res non-interlace and single-density VCT9-1 = V8-V0 (VCT0 invalid);
    double-density VCT9-1 = V8-V0 and VCT0 = field (0 odd, 1 even); exclusive monitor VCT9-0 = V9-V0.
  * VER3-0 "the first is 0".
  * CRMD 11 = not allowed. RAMCTL 16.3 shows CRKTE at b15 (the 16.1 map is the one that omits it).
  * Cycle pattern codes 8-B = not allowed.
  * Colour counts by TV mode: NBG0/RBG0 16M colours only in normal mode; RBG0 can't display at all in exclusive monitor
    mode; RBG1 can't be shown in exclusive monitor mode; NBG1 as EXBG with CHCN = 11 means 16M colours.
  * Mosaic size 1-16 dots each way; vertical doubles in interlace (2-32).
  * BMSZ table in 16.3 is garbled (512x512 repeated) - chapter 4's 512x256 / 512x512 / 1024x256 / 1024x512 stands.
  * Typos in 16.x: HRESO 110/111 labelled "Exclusive Normal" (they are exclusive hi-res); LNCLEN listed at 0x1800F8
    (it is 0x1800E8); RDBS 01 "End table" (= coefficient table); N0TPON "(or RBG0)" (= or RBG1); NBG2/3 scroll names
    swapped (N2SCX/N3SCY).
- 16.3 continued - agrees with chapters 4-8 (plane size 10 = invalid, 11 = 2x2; the 15.3
  bit configuration map's "10 : 2 H pages x 2 V pages" is the misprint). Over process 01 only for cell-format rotation
  screens. ZMCTL 16.3 states the colour limits: 1/2 = 16 or 256 colours, 1/4 = 16 colours. Line scroll intervals:
  non-interlace and double-density 1/2/4/8 lines, single-density 2/4/8/16. N1LZMX printed as "N1LSCX" in 16.3 (typo).
  RPTAU printed "RPYAU" (typo).
- 16.4 table list: character cells 32/64/128/256 bytes (4/8/16/32 bpp), 0x20 boundary;
  dots left to right, rows top to bottom; 32 bpp = upper word then lower word. Pattern name page: 1-word 1x1 = 8 KB
  (0x2000 boundary), 1-word 2x2 = 2 KB (0x800), 2-word 1x1 = 16 KB (0x4000), 2-word 2x2 = 4 KB (0x1000); 64x64 entries
  (32x32 for 2x2 characters), row-major. Bitmap sizes per screen: 512x256: 64/128/256/512 KB at 4/8/16/32 bpp;
  512x512 and 1024x256: 128/256/512/1024 KB; 1024x512: 256/512/1024 KB (no 32 bpp - 2 MB won't fit). Line scroll
  entries: scroll int 11 bits + frac 8 bits; H increment int 3 bits + frac 8 bits, each in two words; only the enabled
  items appear, per interval (e.g. every 2 lines with LSCY+LZMX: V scroll, H increment per pair of lines). Vertical
  cell scroll entries: int 11 + frac 8; NBG0/NBG1 interleave per cell. The remaining tables repeat chapters 6-8.

### SCSP User's Manual ST-077-R2 (doc 052594; 1st ed 30 Nov 1993, 2nd 8 Jan 1994, 3rd 24 Feb 1994)
- Sound system: MC68EC000 (12.5 MHz part run at 11.2896 MHz; auto-vector interrupts 1-7) + SCSP (22.5792
  MHz) + 4 Mbit (512 KB) sound DRAM + DAC. Runs independently of the main system; the 68000 can't reach main memory -
  all exchange is the main side reading/writing sound RAM and SCSP registers through the SCU (B-bus). Undefined
  register bits: write 0.
- Sound-side map: 0x000000-0x07FFFF sound RAM; 0x080000-0x0FFFFF expansion, not fitted, access forbidden;
  0x100000-0x100EE3 SCSP registers. Main-CPU addresses differ (sound RAM 0x05A00000, registers 0x05B00000 - SCU map).
- Start-up: SMPC holds the sound system in reset at power-on. After the SCSP reset is released, ~30 us of register
  initialisation - no access then. Before downloading: write 0x100400 with MEM4MB = 1 (b9) and DAC18B = 0 (b8)
  (0x100400 = b15-b10 0, b9 M4, b8 D8, b7-4 VER, b3-0 MVOL). The 68000 fetches SSP/PC from 0x000000-0x000007 of sound
  RAM, so write the vectors there; then the SMPC releases the 68000 (SNDON). Clearing all 4 Mbit by continuous writes
  takes ~100 ms.
- Interrupts: main -> 68000 by writing 1 to bit 5 (SCIPD) of the interrupt register; every interrupt source the 68000
  can get can also go to the main CPU (SCU sound request, usable as an SCU DMA start factor). 68000 vectors: standard
  68000 table; 0x64-0x7C auto-vector levels 1-7. Sega's sound driver uses level 7 - not available to users. (The
  table prints vector "7" at 0x10 for illegal instruction - it is vector 4.)
- Main CPU interface: 16-bit accesses only (no bytes). Every access is buffered and the SCSP holds MCRDYN (wait)
  until done - avoid long runs of accesses except at power-on. Main CPU has priority over the 68000, so the 68000
  slows when the main side hammers the SCSP.
- Sound RAM arbitration per sample (1/44.1 kHz = 22.68 us = 128 memory cycles): 1 PCM reads / DSP, 2 refresh (2
  cycles per sample -> 126 usable), 3 SCSP DMA, 4 main CPU (SCU), 5 68000. Each sounding slot uses 2 cycles (32 slots
  -> 64); a slot whose EG is at max attenuation (0x3FF) doesn't read - KEY_OFF silent slots. DSP up to 64 cycles
  (use its internal RAM). SCSP DMA slows the 68000.
- SCSP: 32 slots (PCM or FM, any mix; FM 2-32 operators, free feedback), per slot LFO (saw, square, triangle, noise)
  and 4-segment EG; 44.1 kHz fixed output, linear interpolation; 16/8-bit linear two's-complement samples; pitch -8..+7
  octaves, 1024 steps per octave; loops normal/reverse/alternating. DSP 128 steps per sample: program 128 x 60 bits,
  coefficients 64 x 13, temp RAM 128 x 24; 24x13 -> 26-bit multiply; 26-bit adder; 24-bit bus. Mixer: 8 level steps,
  31 pan steps, 16 effect send and 16 return channels, stereo master volume. 3 8-bit timers with prescaler, DMA
  (SCSP <-> sound RAM), interrupt controller (main + sound CPU), MIDI in/out, digital audio input, 16/18-bit DAC
  interface. External interrupt input not connected on Saturn.
- Register map (sound-side): 0x100000-0x1003F7 slot registers, slot n at 0x100000 + n*0x20 (0x18 bytes
  used, 12 words; Table 4.3 prints slot "27" twice - the second is 28); 0x100400-0x10042F common control (24 words);
  0x100600-0x10067F sound data stack SOUS (generation A 0x600-0x63F, B 0x640-0x67F, 32 words each); 0x100700-0x100EE3
  DSP: COEF 0x700-0x77F (64 x 13 bits, b15-3), MADRS 0x780-0x7BF (32), MPRO 0x800-0xBFF (128 steps x 64 bits, 4 words
  each), TEMP 0xC00-0xDFF (128 x 24 bits, 2 words each), MEMS 0xE00-0xE7F (32 x 24), MIXS 0xE80-0xEBF (16 x 20), EFREG
  0xEC0-0xEDF (16 x 16), 0xEE0-0xEE3 (EXTS).
- Slot word layout (offset: fields): +00 KX(b12) KB(b11) SBCTL(b10-9) SSCTL(b8-7) LPCTL(b6-5) PCM8B(b4) SA19-16(b3-0);
  +02 SA15-0; +04 LSA; +06 LEA; +08 D2R(15-11) D1R(10-6) HO(5) AR(4-0); +0A LS(14) KRS(13-10) DL(9-5) RR(4-0); +0C
  SI(9) SD(8) TL(7-0); +0E MDL(15-12) MDXSL(11-6) MDYSL(5-0); +10 OCT(14-11) FNS(9-0); +12 RE(15) LFOF(14-10)
  PLFOWS(9-8) PLFOS(7-5) ALFOWS(4-3) ALFOS(2-0); +14 ISEL(6-3) IMXL(2-0); +16 DISDL(15-13) DIPAN(12-8) EFSDL(7-5)
  EFPAN(4-0). (Checked against the PDF page image of Fig 4.2.)
- Common: 0x400 M4, DB, VER, MVOL; 0x402 RBL, RBP19-13 (DSP ring buffer); 0x404 MIDI flags + MIBUF; 0x406 MOBUF; 0x408
  MSLC (monitor slot) + CA (call address); 0x412 DMEA15-1; 0x414 DMEA19-16 + DRGA11-1; 0x416 GA DI EX + DTLG11-1; 0x418
  TACTL + TIMA; 0x41A TBCTL + TIMB; 0x41C TCCTL + TIMC; 0x41E SCIEB; 0x420 SCIPD; 0x422 SCIRE; 0x424-0x428 SCILV0-2;
  0x42A MCIEB; 0x42C MCIPD; 0x42E MCIRE. (Checked against the PDF image of Fig 4.3. Bits: 0x400 M4 b9, DB b8, MVOL
  b3-0 (VER b7-4 per Table 1.1); 0x402 RBL b8-7, RBP b6-0; 0x404 MOFULL b12, MOEMP b11, MIOVF b10, MIFULL b9, MIEMP b8,
  MIBUF b7-0; 0x408 MSLC b15-11, CA b10-7; 0x40A-0x411 unused; 0x412 DMEA15-1 b15-1; 0x414 DMEA19-16 b15-12, DRGA11-1
  b11-1; 0x416 DGATE b14, DDIR b13, DEXE b12, DTLG11-1 b11-1; 0x418/1A/1C xCTL b10-8, TIMx b7-0; interrupt registers
  b10-0; SCILVn b7-0.)
- Write-only bits read as 0; write 0 to read-only bits.
- KEY_ON: set KYONB per slot (1 on, 0 off), then write 1 to KYONEX in any slot - it applies all slots' KYONB at once
  (KEY_ON of a slot already on is ignored). No need to clear KYONEX.
- SBCTL: b0 invert non-sign bits, b1 invert sign bit of the source data. SSCTL: 0 sound RAM data, 1 noise (from the
  LFO noise generator; LFO params don't affect it), 2 all zeros, 3 not allowed. With LFO waveform = noise (ALFOWS or
  PLFOWS = 3), LFORE and LFOF don't work.
- SA: byte address (20 bits; LSB must be 0 for 16-bit PCM). LSA, LEA: sample counts from SA. PCM8B: 0 16-bit, 1
  8-bit, two's complement. LPCTL: 0 off, 1 normal, 2 reverse, 3 alternating. Reading stops when release reaches max
  attenuation, or (loop off) at LEA. Normal/reverse: the samples at SA+LSA and SA+LEA must be equal (copy LSA's to
  LEA). LSA < LEA always (else undefined); alternating doesn't need equal end samples.
- EG (0x000 loudest .. 0x3FF silent): attack (AR), decay 1 (D1R) to DL, decay 2 (D2R; 0 = sustain), release (RR) from
  the KEY_OFF level. Rates 5 bits, 0 = no change, 0x1F = fastest. EGHOLD = 1: attack jumps to 0x000 and holds for the
  AR time. DL = top 5 bits of the attenuation level at which decay 1 -> decay 2 (0 = loudest). KRS 0-0xE scaling, 0xF
  = off. LPSLNK = 1: decay 1 can't start until the read address reaches the loop start (EG holds at max till then);
  if the loop start comes first, attack ends there, and if the level then is already below DL it never goes to decay 2.
- FM: SOUS = 64-word ring buffer of slot outputs (two generations). MDL 0-4 = none, 5..F = +-pi/16 .. +-64pi
  (doubling; for a 1K-word wave). MDXSL/MDYSL: modulation input slot as a 6-bit two's-complement offset from this slot; 0x1C-0x3B selects
  the newest generation, others the previous sample. STWINH = 1: don't write this slot to SOUS. The modulation
  (average of X and Y inputs x MDL) is added to the phase -> read address. SCSP cycle = one Fs (22.68 us).
- FM details: modulation input = (X + Y)/2 (averaging unit), scaled by MDL, added to the PG phase.
  Slots are computed in order 0..31, one per 708 ns (1/44.1k/32), in a 7-stage pipeline (PG/PLFO; address + MD read;
  wave read; interpolate/EG/ALFO; level x2; stack write) - a slot's output reaches SOUS 6 slot-times after it starts.
  A connection works only if the source is already in SOUS when the carrier reads (OP2):
  (carrier + 32 - source + A) >= 5, A = 32 for the current sample, 0 for the previous.
  MDXSL/MDYSL from J = modulator - carrier: J >= 28 -> J (5 bits), MSB 0 newest / 1 previous; J < 0 -> 32+J, MSB 0
  newest / 1 previous; otherwise J, MSB 1 newest / 0 previous. E.g. self-feedback: 0x20 newest, 0x00 previous (feed
  one of each to X and Y, or it can oscillate); modulator = carrier-1: 0x1F / 0x3F; carrier-2: 0x1E / 0x3E. With one
  modulator, set X and Y alike (averaging halves a single input). Use the same generation for different-slot inputs
  (as older FM chips). Top slot of a stack with no feedback: MDL 0-4 (no modulation). Max 2 modulators per slot.
- MDL maximum address shift: 5 = +-32, 6 = 64, 7 = 128, 8 = 256, 9 = 512, A = 1024 ... F = +-32768 words. For a sine of
  1 cycle = 1024 words that is +-pi/16 (5) .. +-pi (9), +-2pi (A) .. +-64pi (F), as Table 4.15 says (pi = 512 words);
  the pi figures hold only for 1K-word waves. Shifts over 1K words
  are clipped (wrap to 0) - only 10 address bits; keep 3 cycles of wave (1K before SA, 1K after LEA) for FM.
- TL: attenuation per bit 7..0 = 48, 24, 12, 6, 3, 1.5, 0.8, 0.4 dB (0xFF = -95.7 dB); bit 4 alone = half amplitude.
  SDIR = 1: output the raw sample, bypassing EG, TL, ALFO.
- Pitch: OCT (4-bit signed, -8..+7) shifts by octaves; FNS 10 bits within the octave: cents = 1200 log2((1024+FNS)/1024);
  FNS = 1024 (2^(cents/1200) - 1). OCT 0 FNS 0 = the sample's own rate. Table 4.20 (C4 sample at 44.1 kHz): C4# 0x03D,
  D4 0x07D, D4# 0x0C2, E4 0x10A, F4 0x157, F4# 0x1A8, G4 0x1FE, G4# 0x25A, A4 0x2BA, A4# 0x321, B4 0x38D; C5 = OCT 1, FNS
  0; B3 = OCT 0xF, FNS 0x38D. (D4's note number printed 61 - is 62.)
- LFO per slot: LFORE 1 = held in reset, 0 = run; LFOF 0x00-0x1F = 0.17 .. 172.3 Hz (table: 0.17 0.19 0.23 0.27 0.34
  0.39 0.45 0.55 0.68 0.78 0.92 1.10 1.39 1.60 1.87 2.27 | 2.87 3.31 3.92 4.79 6.15 7.18 8.6 10.8 14.4 17.2 21.5 28.7
  43.1 57.4 86.1 172.3). Waves 0 saw, 1 square, 2 triangle, 3 noise (AM and PM sides separate; the PM wave is the AM
  wave with the MSB inverted). ALFOS 0-7: none, 0.4, 0.8, 1.5, 3, 6, 12, 24 dB. PLFOS 0-7: none, +-7, 13.5, 27, 55, 112,
  230, 494 cents.
- Mixer: direct path per slot DISDL (level, 0 = off) + DIPAN; DSP input: ISEL picks one of 16 MIXS, IMXL its level;
  DSP outputs EFREG 0-15 and EXTS 0-1 each with an EFSDL/EFPAN - Table 4.31 (page image): the EFSDL/EFPAN byte of
  slot n (0x100000 + n*0x20 + 0x17) is the return level/pan of EFREG n for n = 0-15, of EXTS0 for slot 16 and EXTS1
  for slot 17 - so those bytes belong to the DSP returns, not to the slot's own sound;
  final MVOL. If the DSP makes both dry and wet, set DISDL 0. While rewriting the DSP program its output is unstable -
  set EFSDL 0 first.
- Mixer levels: IMXL / DISDL / EFSDL 0 = off, 1-7 = -36, -30, -24, -18, -12, -6, 0 dB. MIXS has no
  overflow protection: keep the sum of inputs to one MIXS at or under 0 dB (IMXL 7 = 1 source, 6 = 2, 5 = 4 ... 1 = 64).
  Same idea for the total of direct + effect + external outputs. Pan (DIPAN, EFPAN): 0x00 or 0x10 centre; 0x01-0x0E
  cut the left channel by 3 dB steps (-3 .. -42), 0x0F left off (sound moves right); 0x11-0x1E / 0x1F the same for the
  right channel. Finer panning: run it through the DSP (Fig 4.55). MVOL (W) can't cure clipping - fix the send levels.
  DAC18B: 0 for the Saturn's 16-bit DAC.
- MSLC (W) selects a slot; CA (R) then gives its play position from SA in units of 4096 samples.
- MEM4MB: 0 = 1 Mbit DRAM, 1 = 4 Mbit (Saturn: set 1).
- MIDI: 31.25 kbit/s, 4-byte FIFOs each way; no MIDI circuit or connector on Saturn, so unusable. Flags: MIOVF, MIFULL,
  MIEMP (MIDI-in interrupt when the FIFO goes non-empty, cleared when read empty); MOFULL, MOEMP (MIDI-out interrupt
  while empty). MIBUF (R), MOBUF (W).
- Timers A, B, C: 8-bit up-counters; xCTL 0-7 = count every 1, 2, 4 .. 128 samples (22.68 us .. 2.902 ms). Counting
  starts when TIMx is written; interrupt when it reaches 0xFF. Text: time = (255 - TIMx) x count period; Table 4.37
  gives 0xFE -> 1 period but 0x00 -> 256 periods (5.805 ms at 1 Fs) - one count apart from the formula. Disable the
  interrupt of an unused timer.
- Interrupt controller: SCIEB/SCIPD/SCIRE for the 68000, MCIEB/MCIPD/MCIRE for the main CPU (SCU "sound request";
  also an SCU DMA start factor, so the 68000 can time big DMA transfers). Bits: 0-2 external INT0N-2N (not connected),
  3 MIDI in, 4 SCSP DMA end, 5 CPU (manual) interrupt - write 1 to bit 5 of SCIPD (or MCIPD) to interrupt the 68000 (or
  the main CPU), 6 timer A, 7 timer B, 8 timer C, 9 MIDI out, 10 once per sample. PD bits are read-only except bit 5;
  RE = write 1 to clear. The main CPU's level/vector can't be set from the sound side. 68000 levels: 3-bit code split
  over SCILV0 (bit 0), SCILV1 (bit 1), SCILV2 (bit 2), one bit per source for bits 0-6, and bit 7 shared by timer B,
  timer C, MIDI out and 1 Fs. Example level 6 for timer A: SCILV0 b6 = 0, SCILV1 b6 = 1, SCILV2 b6 = 1; MCIEB b6 = 1
  (0x10042A), SCIEB b6 = 1; set the timer last.
- Typos in that section: the example writes "SCILV0" for all three level registers (0x100424/26/28 are SCILV0/1/2) and
  gives SCIEB as byte 0x100421 / word 0x10042E (it is 0x10041E per Fig 4.3); MCIEB and MCIRE are labelled (R) in the
  text but W in Fig 4.63.
- SCSP DMA: only between sound RAM and the SCSP's own registers (0x100000-0x100EE3, max 0xEE4 = 3812 bytes); words;
  addresses increment; never DMA onto the DMA registers. DGATE = 1: write zeros (clear memory/registers) instead of
  copying. DDIR 0 = sound RAM -> registers, 1 = registers -> sound RAM. DEXE 1 starts, self-clears at the end. DMEA =
  sound RAM word address, DRGA = register address, DTLG = word count. Slows both CPUs.
- DSP ring buffer: RBL 0-3 = 8K, 16K, 32K, 64K words; RBP = start address bits 19-13 (per 4K words = 8 KB).
- Chapter 5 DSP (Fig 5.1 page image): inputs MEMS 24b x 32, MIXS 20b x 16, EXTS 16b x 2 (not CPU-accessible); TEMP 24b x
  128 (ring, pointer decrements each sample); COEF 13b x 64; MADRS 16b x 32; MPRO 128 x 64 bits; EFREG 16b x 16 out to
  the mixer. Datapath: X_SEL (TEMP or INPUTS) x Y_SEL (COEF, Y_REG, ...) 24x13 -> 26-bit, adder with B (TEMP/SFT_REG,
  negate/zero), SFT_REG, shifter, FRC_REG, ADRS_REG, address adder (MADRS + ADRS + MDEC_CT, + RBP) to DRAM, INP_REG/OUT_REG
  with float conversion (NOFL). Microcode field names in the figure: IRA, IWA, IWT, TRA, TWA, TWT, BSEL, ZERO, NEGB,
  XSEL, YSEL, YRL, CRA, SHFT0/1, FRCL, ADRL, ADRGB, MASA, NXADR, TABLE, MWT, MRD, NOFL, EWA, EWT. THE MANUAL GIVES NO
  MICROCODE BIT LAYOUT OR TIMING - look for it in the Tool Kit CD / sound tools docs.

### SMPC User's Manual ST-169-R1 (doc 072694)
- SMPC = System Manager & Peripheral Control: 4-bit CPU with firmware. Resets/NMIs: MSHRES, MSHNMI,
  SSHRES, SSHNMI, SNDRES (68000), SYSRES (VDP1, VDP2, SCSP, SCU), CDRES; DOTSEL to the PLL; two 7-bit parallel ports
  (P1, P2); RTC with battery. Front-panel reset button -> NMI to the master SH-2.
- Power-on state: sound CPU held in reset (SNDON releases it at its reset vector); VDP1, VDP2, SCU, SCSP accessible;
  slave SH-2 held in reset (SSHON); dot clock in 320 mode (PLL NTSC 26.8741 MHz, PAL 26.6875 MHz) - VDP1, VDP2 and
  SH-2 run from it; CKCHG352 -> 352 mode (NTSC 28.6364, PAL 28.4375 MHz); CD block on.
- Registers (byte access only; cache-through addresses): IREG0-6 0x20100001..0x2010000D (odd bytes, W); COMREG
  0x2010001F (W); OREG0-31 0x20100021..0x2010005F (R); SR 0x20100061 (R); SF 0x20100063 (b0, R/W; SH-2 writes 1 to
  set, SMPC clears at command end; other bits undefined). PDR1 0x20100075, PDR2 0x20100077 (7 bits R/W: output bits
  read back the written value); DDR1 0x20100079, DDR2 0x2010007B (W; 1 = output, 0 = input, default input); IOSEL
  0x2010007D (W; b0 IOSEL1, b1 IOSEL2: 0 = SMPC control mode, 1 = SH-2 direct mode); EXLE 0x2010007F (W; b0 EXLE1, b1
  EXLE2: port bit 6 becomes PAD interrupt / VDP2 external latch input - set that DDR bit to input). Write-only
  registers can't be read back.
- Commands. Resettable system management (code, time): MSHON 00 (30 us), SSHON 02, SSHOFF 03, SNDON 06, SNDOFF 07 (30
  us; sound RAM kept), CDON 08, CDOFF 09 (40 us; CD buffer DRAM lost), SYSRES 0D, CKCHG352 0E, CKCHG320 0F (100 ms +
  alpha), NMIREQ 18, RESENAB 19, RESDISA 1A (30 us). Non-resettable: INTBACK 10 (SMPC interrupt; IREG0-2, OREG0-31;
  up to 320 ms), SETSMEM 17 (IREG0-3; 40 us). RTC: SETTIME 16 (IREG0-6; 70 us). All write the command code to OREG31
  when they start.
- Issue types: A (MSHON, SYSRES, NMIREQ, CKCHG352/320 - master SH-2 is reset or takes an exception; loop waiting);
  B (SSHON/OFF, SNDON/OFF, CDON/OFF, RESENAB/RESDISA - no parameters); C (SETTIME, SETSMEM - IREG parameters); D
  (INTBACK - parameters + results + SMPC interrupt). Flow: wait SF = 0, set SF = 1, write IREGs, write COMREG; D: in the
  SMPC interrupt clear the flag, read SR and OREGs, issue continue/break. (The type B/A flowcharts say "Reads command
  code in COMREG" - it is a write; type C's says "Resets SF" - it is set.) Polling the SCU interrupt flag or SF instead
  of using the interrupt is allowed.
- Timing: the SMPC runs its own tasks at V-BLANK-IN; no command for 300 us after V-BLANK-IN (one sentence says "300
  ms" - typo; everywhere else 300 us). INTBACK: issue between VBI + 300 us and V-BLANK-OUT; peripheral collection
  starts at V-BLANK-OUT; status part done ~300 us after issue. After SYSRES/CKCHG320/CKCHG352 (>= 100 ms) wait for the
  next VBI before INTBACK; issue those commands in VBI+300 us .. next VBI. Other commands: VBI+300 us .. next VBI; in a
  frame that also has INTBACK, issue INTBACK before V-BLANK-OUT. RTC count-up once a second and reset-button check
  just after VBI lengthen a command that collides. One task at a time; check SF before every command (else SMPC error
  or deadlock).
- From the slave SH-2: not SSHON, SSHOFF, CKCHG352, CKCHG320, INTBACK; everything else OK from either CPU.
- OREG31 results: MSHON 0x00, SSHON 0x02, SSHOFF 0x03, SNDON 0x06, SNDOFF 0x07, CDON 0x08, CDOFF 0x09 (= the code).
- SYSRES 0D: resets everything, SH-2 takes the power-on vector -> boot ROM; nothing kept but the 256
  Kbit battery RAM. OREG31 0x0D.
- CKCHG352 0E / CKCHG320 0F: an application must NOT issue them - call the boot ROM's clock change routine. After it:
  VDP1, VDP2, SCU, SCSP at power-on defaults; master SH-2 returns from the routine; slave SH-2 off; CD block and work
  RAM kept; VRAM NOT kept.
- NMIREQ 18: NMI to the master SH-2 even if RESDISA. RESENAB 19 / RESDISA 1A: allow / block the reset button's NMI
  (power-on default: disabled). With RESENAB the button gives an NMI if held for 3 VINTs (debounce). With RESDISA the
  button only shows in SR b4 RESB (sampled at V-BLANK-IN). (RESDISA's OREG31 is printed oddly; = 0x1A.)
- INTBACK 10 parameters: IREG0 = 0x00 (no status) or 0x01 (status: time, cartridge code, area code, system status,
  SMEM, reset mode); during continue/break IREG0 b7 = continue (toggle it), b6 = break (write 1). IREG1: b7-6 port 2
  mode, b5-4 port 1 mode (00 15-byte, 01 255-byte, 10 reserved, 11 0-byte), b3 PEN (1 = return peripheral data), b1
  OPE (0 = optimise acquisition time, 1 = don't), b2 and b0 = 0. IREG2 = 0xF0 always.
- Results: SR (0x20100061) b7 0, b6 1, b5 PDE (more peripheral data), b4 RESB (reset button pressed) - readable any
  time. OREG0 b7 STE (1 = SETTIME done since SMPC cold reset), b6 RESD (1 = reset disabled, the default). OREG1-7 RTC:
  year BCD (OREG1 thousands/hundreds, OREG2 tens/units), OREG3 day of week (b7-4, 0 = Sun) + month (b3-0, hex 1-C),
  OREG4 date, OREG5 hours, OREG6 minutes, OREG7 seconds (BCD). OREG8 b1-0 cartridge code. OREG9 area code: 1 Japan, 2
  Asia NTSC (Taiwan, Philippines), 4 North America (US, Canada, Mexico), 5 Central/South America NTSC (Brazil), 6
  Korea, A Asia PAL (East Asia, China, Middle East), C Europe PAL (Europe, Australia, South Africa), D Central/South
  America PAL; 0 and F prohibited; 3, 7, 8, 9, B, E reserved. OREG10 system status 1: b6 DOTSEL (0 = 320, 1 = 352), b3
  MSHNMI, b1 SYSRES, b0 SNDRES (b7 0, b5, b4, b2 1). OREG11 b6 CDRES. OREG12-15 SMEM1-4. OREG31 0x10 (may be overwritten
  by peripheral data).
- SMPC cold reset (time, SMEM cleared): battery-box reset switch, power-on with no/dead battery, battery inserted with
  power off. RTC then starts at 31 Dec 1993, Friday 23:59:59. SETTIME 16 (IREG0-6: year thousands/hundreds, tens/units,
  day-of-week<<4 | month, date, hour, minute, second; BCD except day/month); leap years handled to 2099; impossible
  values -> undefined. (Its OREG31 address is printed as 0x25FC00BC - wrong; OREG31 is 0x2010005F, result 0x16.)
  SETSMEM 17 (IREG0-3 = 4 bytes; write all 4 at once: read with INTBACK, modify, write). Power-off during SETTIME or
  SETSMEM keeps either all-new or all-old data.
- Peripheral control: SMPC control mode (INTBACK fills OREGs) or SH-2 direct mode (SH-2 drives PDR/DDR). Power-on:
  IOSEL 0, EXLE 0, DDR 0 (all input). SMPC mode set-up per port: DDR = 0, EXLE = 0, IOSEL = 0.
- When the OREGs fill, the SMPC raises its interrupt with SR PDE = 1; the SH-2 reads, then continue (toggle IREG0 b7)
  or break (IREG0 b6 = 1). Continue and break together: prohibited. INTBACK ends when all data is read, on time-over
  (collection not finished by V-BLANK-IN), or on break.
- Status-only: IREG0 01, IREG1 00, IREG2 F0. Status then peripherals: IREG0 01, IREG1 08, IREG2 F0; after the status
  interrupt, toggling IREG0 b7 continues into peripheral data. Peripherals only: IREG0 00, IREG1 = port modes | PEN |
  OPE, IREG2 F0.
- Collection timing: without optimisation, collection starts when the SMPC sees V-BLANK-OUT (issue INTBACK after VBI +
  300 us, before VBO; the "300 us prior to V-BLANK-IN" in one sentence is a typo). Two standard pads finish long before
  VBI. With optimisation (OPE = 0) the SMPC measures the collection time, then from the next frame starts collection
  late so that it ends 1 ms before V-BLANK-IN; time-over -> re-measure from VBO. Continue wait time counts in the
  measured time, so answer the interrupt quickly and at a fixed time.
- IREG0 during continue/break: b7 CONT (toggle = continue), b6 BR (1 = break), other bits don't care.
  Mixing direct mode on one port with SMPC mode on the other: give the direct-mode port 0-byte mode in INTBACK.
- Result layout: SR = peripheral control status, then in OREG: [port 1 status][port 1 data...][port 2 status][port 2
  data...] (a 0-byte-mode port is left out entirely). Table 3.4: with neither status nor peripheral data = prohibited.
- SR during INTBACK peripheral collection: b7 1, b6 PDL (1 = this OREG block starts with the first peripheral's data),
  b5 NPE (1 = more data remains), b4 RESB, b3-2 P2MD, b1-0 P1MD. Outside INTBACK only RESB is defined. (Chapter 2's
  status-only SR figure shows b7 0, b6 1, b5 "PDE" - a disagreement in bit 7/6 naming with chapter 3's figure.)
- Port status byte: b7-4 multitap ID (F = direct or nothing; 0-E = multitap; the MD peripheral ID for an UNKNOWN
  device), b3-0 number of connectors (0 = nothing/unknown, 1 = direct, 2-F = taps). SEGA Tap: ID 0, 4 connectors.
  SATURN 6P multitap: ID 1, 6 connectors, max 15 bytes per tap - use 15-byte mode. Unknown devices (e.g. a light gun
  like the Justifier): detect in SMPC mode, then switch that port to SH-2 direct mode.
- Saturn peripheral ID byte: b7-4 type (0 digital, 1 analog, 2 pointing, 3 keyboard; E = Mega Drive devices), b3-0
  data size in bytes; size 0 + type 0-E means an extension size byte follows (16-255 bytes). 15-byte mode truncates a
  big device to 15 bytes; ID 0xFF = tap with nothing connected; type F + size = MD ID = tap with UNKNOWN device.
- Standard formats (buttons 0 = pressed): digital (type 0, 2 bytes): byte1 Right Left Down Up Start A C B; byte2 R X Y
  Z L + 3 extension bits. Analog (type 1, 5 bytes): same 2 bytes + AX, AY (0,0 top-left .. 255,255) + AZ (0 bottom ..
  255 top). Pointing (type 2, 3 bytes): byte1 Yover Xover Ysign Xsign Start Middle Right Left (1 = pressed), XD, YD =
  magnitude of movement. Keyboard (type 3, 4 bytes): 2 pad-compatible bytes (keys: arrows, ESC = Start, Z = A, C = C,
  X = B, Q = R, A = X, S = Y, D = Z, E = L), byte3 0 Caps Num Scroll Make 1 1 Break, byte4 key number.
- SMPC-mode IDs: MD 3-button 0xE1 (1 byte), MD 6-button 0xE2 (2 bytes; byte2 b7-4 Mode X Y Z), Saturn mouse 0xE3,
  Saturn pad 0x02 (byte2 low 3 bits 1), analog joystick 0x15, keyboard 0x34 (byte2 b2-0 KBTYPE: 000 Saturn/IBM via
  adapter, 111 unknown).
- SH-2 direct mode: when the SMPC is too slow, output to a device is needed, an external latch is needed (light gun),
  or the device isn't supported. Set-up per port: PDR, DDR, IOSEL = 1, EXLE = 1 if latching. Port bits b6-0 = TH TR TL
  R L D U (Mega Drive names). MD peripheral ID = {R|L, D|U at TH=1, R|L, D|U at TH=0} (TH, TR output, rest input; read
  2 us after changing TH). Protocols: TH control (MD 3/6-button), TH+TR (Saturn pad), 3-line handshake TH=SEL, TR=REQ,
  TL=ACK (SEGA tap, SEGA mouse, analog joystick, keyboard, 6P multitap). MD IDs: MD 3-button D, 6-button D and C, SEGA
  mouse 3, SEGA tap 7, Saturn pad B, analog joystick / keyboard / 6P multitap 5.
- Direct-mode access: MD ID 5 devices give a Saturn peripheral ID after the MD ID (3-line
  handshake when D,U = 0,1 at both TH=1 and TH=0; other combinations reserved); other IDs: run that device's own
  sequence (no Saturn ID). Read lines 2 us after changing TH/TR.
  * MD 3-button (TH control): TH=1 -> TR C, TL B, R L D U; TH=0 -> TR Start, TL A, R L = 0 0, D U.
  * MD 6-button: 8 TH phases; 6th phase (TH=0) has R L D U = 0000 (ID becomes C), 7th (TH=1) TR C, TL B, R Mode, L X,
    D Y, U Z; 8th (TH=0) Start, A, 1111. Keep TH = 1 for > 2 ms between reads.
  * Saturn pad (TH+TR): TH,TR = 1,1 -> R = L trigger, L D U = 1 0 0; 0,1 -> Right Left Down Up; 1,0 -> Start A C B;
    0,0 -> R X Y Z. (Buttons 0 = pressed.)
  * 3-line handshake (Saturn mouse, SEGA tap, analog joystick, keyboard, 6P multitap): start with TH = 0, then toggle TR
    and wait for TL to follow, reading a nibble each time; end with TH = TR = 1. Mouse: power-on and reset sequences
    (TL = 0 while initialising; reset = TR 0 with TH 1, mouse answers TL 0, TR back to 1 starts init); data nibbles:
    ID 0xB, 0xF, 0xF, flags, buttons, XD hi/lo, YD hi/lo. SEGA tap: per-port device IDs (0 MD 3-button, 1 MD 6-button,
    2 SEGA mouse, F none/unknown) then each device's nibbles. Analog joystick: Saturn ID 0x1 / size 5 nibbles, then pad
    nibbles, L + 3 extra triggers, AX, AY, AZ, end 0 0. Keyboard: MD ID nibble, size nibble, pad nibbles, L + KBTYPE,
    lock bits, Make/Break, key number, end. 6P multitap: port status nibbles (ID 1, 6), then per channel M6ID, DSIZE,
    data.
- vs docs/01: the manual's INTBACK window is VBI + 300 us .. V-BLANK-OUT (collection starts at VBO); docs/01 (from
  SBL's manper.txt, proven on the console) issues it from the V-BLANK-OUT interrupt. Both keep clear of the 300 us after
  VBI; the console result stands.

### hyousi_tutorial.zip - "SEGA SATURN DEVELOPER'S MANUAL, Developer's Documentation Vol.1, Electronic Version Rel.1"
(Sega Enterprises, May 1996; English machine-style translation of the Japanese set). Top menu: Hardware Manual Vol.1
(a: Overview, SCSP, SCU, SMPC), Vol.2 (b: VDP1, VDP2), Programmer's Guide (c), Sound Tools Guide (d), Authoring Tools
Guide (e), SGL Tutorial (tutorial), SGL Reference (refe), Software Creation Standard V2.00 (kijun), supplements
(bessatu1-3). 2,696 HTML pages, 2,185 GIFs. Text extracted to saturn_notes/hy_txt/ (3.45 MB).
- Method for the hardware manuals (a, b), which are the same manuals as the PDFs in a later translation: every page's
  text was checked by tools/factdiff.py - every hex value, address and number-with-unit in the HTML text was looked up
  in the PDF text. Nothing substantive is missing (only formatting: "512 dots" vs "512 H dots", 0x10041E printed as
  "100041EH"). Register maps, tables and most figures are GIF images in this set; they were not compared one by one
  (the PDFs carry the same figures). Pages read in full: the SCU manual's front matter, index and chapters 1-2 (same
  content), plus two pages the PDFs don't have: dspasm.htm and dspsim.htm.
- The 1996 text settles some PDF disagreements: SMPC - "300 us" after V-BLANK-IN everywhere (the PDF's "300 ms" and
  "300 us prior to V-BLANK-IN" are gone); VDP2 - the register-map pages list 0x18000C only as "Reserve" and no page
  mentions VRAMCE/VRAMSL; CRAM mode 2 = 8 bits each (24-bit), 1024 colours. SCSP Table 4.37/formula are images.
- SCU DSP assembler manual ('94/07/08): dspasm [-l list] [-a SH-asm data] [-c C data] [-m MODEL M] file; Motorola S
  output, no linker. Syntax [label[:]] op operands ; comment; up to 6 ops per line for arithmetic instructions (the
  parallel ALU/X/Y/D1 slots); "\" continues lines; max 255 bytes/line; numbers $hex, decimal, %binary; ORG, EQU (=),
  ENDS, IF/IFDEF/ELSE/ENDIF (16 deep). Program RAM is 256 instructions (it can emit up to 2048 with a warning, for the
  simulator only). Reserved words ALH ALL ALU M0-3 MC0-3 MUL. Samples: RAM0->RAM1 copy with LPS; 2x3+4x5 (optimised
  by packing X/Y/D1 moves on one line); 4x4 matrix translate using DMA D0,MC0,#2 from external (address >> 2) and
  JMP T0 wait for the DMA.
- SCU DSP simulator ('94/08/25): MS-DOS / SPARC / HP; commands A assemble, B breakpoints, D dump (P program, R0-R3
  data, M external bus), E edit, F fill, G go, H history, L load (S-record), M move, P program size (E = 2048, R =
  256), Q quit, R registers (PC TOP LOP CT0-2 RX RY PH PL ACH ACL TN0 RA0 WA0; flags PREP T1 T0 S Z C V E ES EX), S
  step, U disassemble, V model (S or M), W write. External addresses in bytes; "L" suffix = longword address x 4.
- Programmer's Guide (c): c01 Introduction, c02 BOOT ROM User's Manual, c03 Disc format standard, c04 System Library
  User's Guide, c05 Program Library 1 (CD: file system, stream, MPEG), c06 Program Library 2 (VDP1, VDP2, math, DSP
  I/F), c07 Program Library 3 (sound I/F, DMA, cache, interrupt, memory, timer, debug, compression, DLL), c08 Saturn
  Sound Driver manual, c09 sample game, c10 sample data, c11 simple CD simulator, c12 virtual CD, c13 write-once
  system, c14 virtual CD supplement, c15.
- c01: release 1 targeted the BIGBOX target, release 2 the MODEL M target; release 3 = final - re-test with it.
  Tools: Hitachi C compiler/assembler/linker/debugger, MFCAT (SIMM CD simulator), CDSIM (SCSI), VCD (VCDEMU, VCDBUILD),
  write-once writer software, DXFTO3DT (DXF converter), CMPRUN (compression). Libraries install under \SATURN\; extra
  manuals in \SATURN\xxxxx\MAN\.
- c02 BOOT ROM: checks and initialises hardware, shows the logo, checks for a GAME-CD (boot code) and starts it, else
  runs the multiplayer (CD/CD+G/CD+EG player). A cartridge game takes priority over the CD. After an SMPC cold reset the
  date/time screen comes first. Reset + A held -> multiplayer; reset + L or R -> save data management; any of Start A
  B C X Y Z L R skips the logo animation. A+B+C+Start -> back to the title is a game's job (required by the standard,
  not the boot ROM). Target box adds SCSI/SIMM boot (IP.BIN on the SIMM) and write-once CDs without a system disc.
  Retail fails if the boot code or maker ID is wrong or no system disc was used. Services games must use: system
  program (interrupt routine registration, SCU mask, semaphore, clock change, interrupt priority, multiplayer start,
  power-on clear memory) and the backup library (only way to the internal backup RAM). User settings: date/time (games
  may use it but must not set it), language (EN, DE, FR, ES, IT, JA - multilingual games default to it, and if they let
  the user change it they must write it back the prescribed way), mono/stereo (same rule), help window and multiplayer
  sound effects (games must not touch). "I can't play with this SEGASATURN CD" = wrong region (or dirty disc).
- c03 Disc format standard (HTML; samples dated 1994-11-11) read in full against ST-040 (17 May 1995). Same rules,
  except: (1) STACK-S default 0x06000E00-0x06000FFF (ST-040: 0x06000D00-0x06000FFF); (2) new ranges: STACK-M
  0x0600B000-0x06100000, STACK-S 0x0600A200-0x06100000; (3) 1st READ ADDRESS range 0x00200000-0x00300000 (RAM-L) or
  0x06002000 + IP SIZE .. "0x0600000" [typo for 0x06100000] (ST-040: RAM-H only, "> 60020000H + IP SIZE" typo, <
  0x06100000 - 4); (4) "four types" of area code, "make sure the order of the compatible area symbols and the area
  codes is the same" (ST-040: eight types, order need not match); (5) last sector FAD 283649 (= 283499 + 150; ST-040
  prints 283647 - typo); (6) IP is 2-16 sectors (min 0x1000). Area symbols: J; T = Asia NTSC (Taiwan, Philippines,
  Korea); U = North America + Latin America NTSC (Brazil); E = Europe PAL, East Asia PAL, Latin America PAL - files
  SYS_AREJ/T/U/E.OBJ. Also: IP structure System ID 0x100 + security 0xD00 + area group 0x20-0x100 + AIP 0x100-0x71E0
  (total 0x1000-0x8000); RESERVED fields 00, unused text 20h, left-justified; hardware id must contain "SEGA
  SEGASATURN "; version "V" + digit + "." + 3 digits (V1.000 = final); release date YYYYMMDD of the master; device
  "CD-n/m". Volume ids: VolumeIdentifier <= 32 chars, no spaces; VolumeSet, Publisher, DataPreparer <= 128; copyright,
  abstract (game outline) and bibliographic (original title of a port) files are required, 8.3, in the root.
- c04 System Library User's Guide - System Program (boot ROM services):
  * After boot the master's vector table is at the start of work RAM-H (VBR = 0x06000000), the slave's at +0x400
    (VBR = 0x06000400). Default entries are dummy routines (illegal instruction and address error loop forever). FRT
    input capture (vector 0x64) is the master<->slave signal, priority 15; all other on-chip interrupts priority 0
    (off). SCU vectors 0x40-0x5F fixed by hardware; slave gets only H-blank-in (0x41) and V-blank-in (0x43) on IRL2/IRL6.
  * SYS_SETSINT(num, hdr) writes VBR + num*4. From the master, 0x06000000 + 0x164*4 = 0x06000590 = 0x06000400 +
    0x64*4 = the slave's FRT input-capture vector. (The manual documents num as 0..0x7F and "no range check"; 0x164
    works because the tables are adjacent.) **Correction (Tool Kit CD):** this pass first concluded here that 0x94 was
    wrong. It is not: 0x06000000 + 0x94*4 = 0x06000250 is the boot ROM's slave dispatch address - the slave leaves its
    boot-ROM dummy loop for whatever is stored there after SSHON (SBL SPR_SLV.C, STN-28 §4.3). So the entry is set
    with 0x94 and the FRT input-capture handler with 0x164; see the table row.
  * SYS_SETSINT(num, hdr): hdr must save/restore registers and end in RTE (#pragma interrupt); hdr = 0 re-installs
    the SCU interrupt dispatcher for SCU vectors (0x40-0x4D, 0x50-0x5F) or a dummy otherwise. Master or slave (each
    VBR). SYS_SETUINT(num, fn): registers an SHC C function in the boot ROM's SCU dispatcher (saves/restores per SHC
    rules; too slow for H-blank work); a SETSINT on the same vector bypasses the dispatcher. SYS_GETSINT /
    SYS_GETUINT read them back. UINT functions: master only.
  * SCU mask: IMS can't be read back, so SYS_SETSCUIM(mask) / SYS_CHGSCUIM(and, or) keep a copy (SYS_GETSCUIM) and
    after writing IMS also write the status register (and clear the A-bus ack if A-bus interrupts are enabled). All
    code must change the mask only through these. Not from SCU interrupt handlers (value undefined there); an SCU
    interrupt arriving during the call can be lost (SCU behaviour). Master only.
  * Semaphores: 256 bytes of boot-ROM memory; SYS_TASSEM(n) (TAS, returns 1 if acquired), SYS_CLRSEM(n). 0-127 free
    for applications, 128-255 for the libraries (e.g. DMA). Both CPUs. Cleared at reset.
  * SYS_CHGSYSCK(0 = 26 MHz 320/640, 1 = 28 MHz 352/704) - the only allowed way to change clock (not an SMPC command
    from the game). Resets SCU (re-initialised: bus, interrupt mask from SYS_GETSCUIM), VDP1, VDP2 (set TV mode
    quickly - after reset it's in 320 mode and the sync is wrong in 352), SCSP (off), slave SH-2 (off), work RAM-L
    DRAM contents destroyed; SDRAM (RAM-H), CD, SIMM kept. Master is in standby: FRT and SCI reset, WDT used, an NMI
    follows (may suspend on-chip DMAC). SMPC hot reset is left enabled. ~110 ms. Master only (slave call hangs).
    SYS_GETSYSCK returns the last mode.
  * SYS_CHGUIPR(table[32]): the dispatcher's priority table - one long per SCU source (VBI first ... including two for
    vectors 0x4E/0x4F), high word = SR value while handling, low word = mask OR'ed into the SCU mask. Default VBI
    0x00F0FFFF, VBO 0x00E0FFFE, HBI 0x00D0FFFC ... external 15 0x0070FE00. Alternative: SR 0 and SCU masks only. Never
    use SR levels other than 0 or 15 without changing the SCU mask. A wrong table hangs. Reset restores the default.
  * SYS_EXECDMP(): start the CD multiplayer (doesn't return; master only). SYS_PCLRMEM: pointer to 8 bytes cleared at
    power-on, kept across the reset button (NMI).
- c04 SMPC I/F library (PER_*): non-INTBACK commands PER_SMPC_MSH_ON / SSH_ON / SSH_OFF / SND_ON / SND_OFF / CD_ON /
  CD_OFF / SYS_RES / NMI_REQ / RES_ENA / RES_DIS (wait for completion), PER_SMPC_SET_SM(u32), PER_SMPC_SET_TIM(u8[7]:
  sec, min, hour, date, dow<<4|month, year tens/units, year thousands/hundreds - BCD). INTBACK: PER_Init(kind
  {PER_KD_SYS, PER_KD_PER, PER_KD_PERTIM}, num (0-31 = 1-32 players), id, size, work[n], vblank skip) with n =
  num*A/4 + B rounded up (A/B: digital 12/1, analog 36/2, pointing 36/2, keyboard 20/1, MD3 6/1, MD6 12/1); work must
  be global. PER_GetPer, PER_GET_TIM, PER_GET_SYS (~300 us after PER_Init), PER_GET_HOT_RES. Call right after
  V-blank processing, from the main loop, never from an interrupt; the library's SMPC interrupt blocks other
  interrupts. Rules: no command within 300 us of VBI; no command from INTBACK issue to the next VBI; issue INTBACK at
  least 14 ms before the target VBI; the SMPC collects during the display period and aims to finish 1 ms before VBI;
  data not collected by VBI is lost, repeated time-outs = treated as disconnected; "V-BLANK IN skip count" = how many
  VBIs to skip (for 2-frame games). The once-a-second RTC update can stretch a command by 20-100 us. Multitasking:
  the library has no locking - add your own. Asked-for ID != connected: data is converted (analog read as digital).
  PER_GS_SM (SMPC memory, shared with the boot ROM - keep the format): language (JA, EN, FR, DE, IT, ES), SE (0 on),
  STEREO (0 stereo, 1 mono), HELP (0 on). Device data bits: 0 = pressed. Pointing x/y -128..127; XO/YO 0 = overflow.
- c04 Backup library (BUP_*): the library lives compressed in the boot ROM; BUP_Init(load address, work[2048 longs],
  BupConfig conf[3]) expands it into application RAM. Must be used for all backup devices. Devices are split into
  partitions (BUP_SelPart, BUP_Stat for free space before writing). Internal backup RAM = 32 KB. No clock access: pass
  dates via BUP_SetDate. Writes interrupted = data destroyed: disable the reset button (PER_SMPC_RES_DIS) around
  BUP_Init/Format/Write/Delete. Example: BUP_Init; BUP_Stat(0) == BUP_UNFORMAT -> BUP_Format(0); re-enable reset.
- c04 Backup library details: BUP_Init(libaddr - 16 KB, work 8192 bytes (u32 array), conf[3]); devices 0 internal,
  1 cartridge or parallel interface, 2 serial interface; BupConfig {unit_id (0 = none, 1 internal, 2 cartridge),
  partitions}. BupStat {totalsize, totalblock, blocksize, freesize, freeblock, datanum (records of the asked size
  that fit)}. BupDate {year - 1980, month, day, hour, min, week}. BupDir {filename[12] (11 + NUL), comment[11] (10 +
  NUL), language (BUP_JAPANESE/ENGLISH/FRANCAIS/DEUTSCH/ESPANOL/ITALIANO), date (packed), datasize (bytes),
  blocksize}. BUP_SelPart, BUP_Format (BUP_WRITE_PROTECT), BUP_Stat (BUP_NON, BUP_UNFORMAT), BUP_Write(dev, dir, data,
  owsw: ON = don't overwrite -> BUP_FOUND), BUP_Read (BUP_NOT_FOUND, BUP_BROKEN), BUP_Delete, BUP_Dir (prefix search;
  negative = table too small, -count), BUP_Verify (BUP_NO_MATCH), BUP_GetDate / BUP_SetDate (pack/unpack).
- c04 CD Communication Interface (CDC_*, CD part) - the CD block as the host sees it:
  * Host <-> CD block via registers: commands/responses, data through a FIFO data register (DATATRNS), interrupt
    factor HIRQREQ, mask HIRQMSK, MPEGRGB (MPEG frame buffer as RGB). All 16-bit. Reserved bits 0.
  * CD drive: XA and multisession; 1x/2x (CD-DA always 1x). CD buffer 200 sectors (~460 KB), 24 selectors (filters
    + buffer partitions), R-W subcode decode (24-pack buffer), ISO9660 file system in the block. Sector = 2352 bytes.
    The block is addressed by FAD (LSN = FAD - 150); file identifier = index in the directory (0 = self, 1 = parent).
  * HIRQREQ bits: 0 CMOK (command may be issued), 1 DRDY (data transfer ready), 2 CSCT (a sector stored/erased), 3
    BFUL (buffer full), 4 PEND (play ended: FAD out of range), 5 DCHG (disc change / tray opened), 6 ESEL (soft reset
    or selector set-up done), 7 EHST (host I/O done), 8 ECPY (copy/move done), 9 EFLS (file system done), 10 SCDQ
    (subcode Q updated), 11 MPED, 12 MPCM, 13 MPST. Host can only clear bits (write 0); clear the bit, then wait for
    1. IRQ = OR of unmasked bits. Initial 0x0BC1 (CMOK + end flags); DCHG is 1 after hard reset, the boot ROM clears
    it (software reset writes 0x0BE1). HIRQMSK: 1 = enabled, masked bits still set in HIRQREQ (poll), initial 0, not
    reset by soft reset.
  * Rules: all interrupts off during a command/response (the CDC functions do this); timeout by software poll count.
    At most 30 commands in any 6.7 ms and 60 in 16.7 ms; subcode reading up to 34 in 13.3 ms. Don't issue a command of
    the same end-flag group until the previous one ended. No polling by repeated commands - use the periodic
    response, HIRQREQ, SCDQ/CSCT or VSYNC timing.
  * End-flag groups: ESEL - CdSetCon, SetFiltRange/Subh/Mode/Con, ResetSelector, CalActSiz, ExeFadSearch, SetSctLen
    (and soft reset CdInit); EHST - GetSctData, DelSctData, GetdelSctData, PutSctData; ECPY - CopySctData,
    MoveSctData; EFLS - ChgDir, ReadDir, ReadFile (also set by CdOpen, AbortFile). CDC keeps its own copy of the end
    flags (REJECT/WAIT don't set them) - only one copy of the CDC code may be resident; another program must soft-reset
    first.
  * Response = status byte + 7-byte report. Status: REJECT (invalid command, response invalid), WAIT (not now; drive
    status/CD report valid), data transfer request, periodic-response flag, drive status. Periodic response every
    drive communication: 13.3 ms (1x), 6.7 ms (2x), 16.7 ms when not playing (longer on read trouble).
  * Data transfer: command -> wait DRDY (CDC_DataReady) -> move data through DATATRNS (CDC_GetDataPtr; CPU, CPU DMA or
    SCU DMA) -> CDC_DataEnd. If the status asked for a transfer, always end it (even on error); never end before DRDY
    = 1. Errors: DRDY timeout; no free sector for a write (DRDY 0, EHST 1).
  * Drive states: BUSY, PAUSE, STANDBY, PLAY, SEEK, SCAN, OPEN, NODISC, RETRY, ERROR, FATAL (needs a stop). Drive
    commands: CdInit, CdOpen, CdPlay, CdSeek (seek, pause, stop), CdScan. Every drive command except open also closes
    the tray. Soft reset doesn't change OPEN/NODISC; otherwise it pauses at the current position.
  * Drive commands always answer BUSY (unless REJECT); the latest command wins (a quick second one may override the
    first) - wait for a non-BUSY state. After TOC read: PAUSE at FAD 150 (0x96). Transition table: any state + play
    -> PLAY, seek -> SEEK, pause -> PAUSE, stop -> STANDBY, scan -> SCAN, open -> OPEN; NODISC + anything -> OPEN;
    PLAY/SEEK/SCAN/RETRY end automatically in PAUSE; PAUSE times out to STANDBY. RETRY -> PLAY or ERROR; ERROR holds
    until the next drive command; FATAL: issue stop and wait for two SCDQ updates before the next drive command (or
    open/close the tray). Tray close with no readable TOC -> NODISC. Multisession: last session's TOC; PAUSE at 2 s of
    the last session.
  * PLAY: the reported FAD is the sector being read - not yet in the buffer; the host can take sectors up to FAD - 1.
    At the end FAD = end + 1 (even into the lead-out). Leaving PLAY: whether the sector in progress is stored is
    unknown until a non-BUSY state. Repeat: max repeat count 0-F (F = for ever?), reported count 0-E; at the end with
    count < max -> seek to start and play again (count++ up to E); else PAUSE at end+1 and PEND = 1. Changing the range
    or max resets the count. Seek home (stop): motor stops, pickup to the inner rest position, STANDBY, report FFs.
    Buffer full -> PAUSE + BFUL; resumes when space frees.
  * Subcode Q updated every frame with SCDQ; R-W 4 packs per frame into a 24-pack ring. Read them when SCDQ = 1; at
    most 16 packs per 13.3 ms; finish each transfer within 3.2 ms; WAIT when empty. R-W decoding is switched on in
    CdInit and runs only during CD-DA PLAY (starts 2 frames before PLAY; buffer cleared at decode start, kept over
    pause/seek). Overrun -> pointer skips; CRC on P/Q series with correction.
  * Buffer model: 2352-byte sectors; host-visible length 2048-2352 (CDC_SetSctLen). Devices (CD, MPEG, host) connect
    through selectors = filter ("aperture": FAD range + subheader conditions; true output -> its buffer partition,
    false output -> another filter, unconnected outputs discard) + buffer partition. Initial state: filter n -> buffer
    n. Device outputs go only to filter inputs; device inputs only from partition outputs; several true outputs may feed
    one partition (OR). Copy/move between partitions by connecting a partition output to a filter. CSCT per stored
    sector (irregular with multi-pass ECC); the block remembers which partition got the last sector. Selector settings
    take effect at ESEL; during play they apply within +1 frame of the reported FAD - set them >= 10 sectors early.
    Partition access with 0 sectors (or count 0) always WAITs - call CDC_GetSctNum first. An erasing take that fails
    still erases the whole range. Mode != 2: subheader = 0; Mode 1 data right after the header, others at Form 1's
    position; non-CD sources look like Mode 2 Form 1 with 24 zero bytes. FAD from header BCD: ((M*60)+S)*75+F (no
    check).
  * Initialisation: tray open clears TOC/session and file info; soft reset clears file info, host info (init params,
    play range/repeat, selectors, buffer contents, sizes, search results, sector length, MPEG off) and block registers
    (HIRQREQ except DCHG; ends any data transfer). CdInit without soft reset clears nothing. Tray open sets DCHG and
    EFLS; CDC_CdOpen re-initialises even if the tray doesn't move.
  * Block file system (GAME-CD only): table of 256 file entries (0 = current dir, 1 = parent, 254 others, 12 bytes
    each). First CDC_ChgDir to the root (needs an ISO9660 "CD001" disc; failure shows as REJECT on GetFileScope);
    CDC_ReadDir to hold entries from a given identifier; CDC_ReadFile(file id, sector offset, filter number) reads into
    the selector's partition - take data while it reads; buffer-full pauses and resumes; EFLS = done; CDC_AbortFile
    cancels (pauses the drive). Needs a working selector with >= 1 free sector; it reconfigures that filter (input from
    CD, true -> same-number partition, false disconnected, FAD range + FN conditions) and clears the partition. Play
    range reset to whole disc; drive commands still act (and can disturb it); CdInit settings (ECC, retries) apply.
    Multisession: uses the last session's volume descriptor (at 00:02:16 = FAD 166 of that session).
  * Error codes: CDC_ERR_OK, CMDBUSY (end flag not 1), CMDNG (CMOK not 1), TMOUT, PUT (no free sector for a write),
    REJECT, WAIT, TRNS (transfer size wrong), PERI (no periodic response). CDC_SPOS_END / CDC_SNUM_END; CDC_PARA_DFL (0)
    / CDC_PARA_NOCHG (-1); CDC_NUL_SEL, CDC_NUL_FID.
  * Status byte: FF = REJECT; bits 7-5 exclusive flags; low nibble = drive state: 00 BUSY, 01 PAUSE, 02 STANDBY, 03
    PLAY, 04 SEEK, 05 SCAN, 06 OPEN, 07 NODISC, 08 RETRY, 09 ERROR, 0A FATAL. CD report: flags (high nibble) + repeat
    count, CONTROL/ADR, track (binary), index (binary), FAD (from the header for CD-ROM, else subcode Q). OPEN, NODISC,
    ERROR, seek-home STANDBY: report FFs. Read the report only after a non-BUSY status. Subcode Q (ADR 1): TNO 1-99 /
    AA lead-out / 00 lead-in (X = A0/A1/A2), P_FAD (track-relative), Q_FAD (absolute).
  * CdcHw: hardware flag, CD block version, MPEG version (0 = no MPEG card - also use the boot ROM's MPEG check), drive
    info, revision. CdcPos: type DFL (play: whole disc FAD 150 .. lead-out - 1; seek: home), FAD (end given as a sector
    count), TNO + index, NOCHG.
  * Position rules: FAD start 0 -> 150, beyond end -> end+1 (lead-out); end = start + count - 1 (count 0 -> start-1 =
    nothing). Track/index: TNO 0 = first/last track, X 0 = whole track (X 1 start / 99 end); TNO past the end -> last
    track. End < start: range kept, nothing plays (PAUSE). Seek DFL = stop (home); seek NOCHG = pause; play NOCHG/NOCHG
    + CDC_PM_NOCHG = resume. Track and FAD forms can't be mixed in one range (REJECT). Range and max repeat persist
    until reset. Play mode: CDC_PM_DFL (no repeat, move pickup), REP_NOCHG, PIC_NOCHG, NOCHG; replaying during PLAY
    changes range/repeat without interrupting.
  * CdcSubh filter: FN, CN, submode mask/value, coding-info mask/value ((SM & mask) == value). CdcSct: FAD, FN, CN,
    SM, CI. CdcFile: start FAD, size (bytes, without interleave gaps), unit size, gap size, FN (0 if no XA system use),
    attributes (b1 directory when no XA info; b7 directory and b3-7 XA attributes otherwise).
  * Functions: CDC_GetCurStat (asks the block), GetLastStat (kept from the last command), GetPeriStat (periodic
    response - no command, may poll; returns CDC_ERR_PERI right after a command - repeat until OK), GetHwInfo,
    TgetToc (102 longs = 408 bytes; WAIT while reading TOC; FFs when OPEN/NODISC), GetSes(0-99), CdInit(iflag,
    standby, ecc, retry), CdOpen, DataReady(CDC_DRDY_GET/PUT), DataEnd(&cdwnum) (compare with what the host moved:
    short = interrupted, equal = complete, host > normal = overrun, dummy data), CdPlay, CdSeek, CdScan(FWD/RVS),
    TgetScdQch (5 words), TgetScdRwch (12 words + flag), CdSetCon/CdGetCon (CD device -> filter), CdGetLastBuf (in step
    with CSCT to stream one sector at a time), SetFiltRange(filt, fad, count)/Subh/Mode/Con + Get*, ResetSelector,
    GetBufSiz, GetSctNum, CalActSiz/GetActSiz, GetSctInfo, ExeFadSearch/GetFadSearch, SetSctLen, GetSctData,
    DelSctData, GetdelSctData, PutSctData, CopySctData, MoveSctData, GetCopyErr, ChgDir, ReadDir, GetFileScope,
    TgetFileInfo, ReadFile, AbortFile, GetDataPtr, Get/ClrHirqReq, Get/SetHirqMsk, GetMpegPtr. "Tget" functions move
    data by CPU inside.
  * CdInit: soft reset (iflag bit 0) waits ~3 ms and forces the command regardless of CMOK; no commands until ESEL = 1;
    other parameters then ignored (defaults); allowed in OPEN/NODISC. iflag: Mode 2 subheader recognition (ECC
    correction; selectors always see subheaders), Form 2 retry, read speed (applies at the next PAUSE; CD-DA always 1x).
    Standby: 0 = 180 s, 60-900 s, FFFF unchanged. ECC: 00 once real-time (default), 01-05 up to 2-6 passes, 80 none, FF
    unchanged (Mode 1/Form 1). Retry: 00 stop output on error (ERROR) (default), 01-0F n retries then stop, 40 output
    without retry, 41-4F n retries then output anyway, 80 infinite, FF unchanged. Non-reset CdInit also closes an open
    tray (front loader closes itself; top loader: BUSY until closed) and opens on NODISC.
  * CdPlay: CD-DA plays, CD-ROM reads; don't play the gap/pause between them; CD-DA audio needs SCSP set up (EXTS
    path); mute lifts 4 frames before the start. Use pause, not stop, between accesses (stop = slow restart). Scan:
    -12 dB audio from PLAY in CD-DA, muted otherwise; no sectors read; reversing near a range edge (3-6 s) can leave
    the range.
  * Selector details: SetFiltRange(count 0 = no valid range -> all sectors go false if range mode on). Filter mode
    can invert the subheader test (true = in range AND NOT match). Init values: range 0/0, subheader all 0, mode 0.
    SetFiltCon(filter, flags, true -> partition, false -> filter; CDC_NUL_SEL = disconnect). ResetSelector(flag, buf):
    flag 0 = clear that partition only; otherwise reset everything (all partitions erased, partition outputs and filter
    inputs disconnected, filter n -> partition n, false outputs disconnected). GetBufSiz: 200 sectors (0xC8) total, 24
    partitions (0x18) = 24 selectors, free size (0 free isn't always "full" - the system uses some). CalActSiz/
    GetActSiz = words the host would get (sector length applied). ExeFadSearch(buf, spos, fad) -> largest FAD <=
    target from spos upward (CDC_SPOS_ERR / CDC_FAD_ERR). Buffer I/O commands disconnect whatever was on the partition
    output.
  * SetSctLen(get, put): 2048 (default; Form 2 gives 2324), 2336 (from subheader), 2340 (from header), 2352 (whole),
    NOCHG - don't change during a transfer or size calculation. GetSctData / GetdelSctData (EHST set after DataEnd;
    Getdel erases the whole range even if the transfer stopped early), DelSctData (later sectors move up), PutSctData
    (filter, count: write count sectors even if the transfer is cut short - undefined data; WAIT if no space), Copy/
    MoveSctData (2352-byte sectors, ECPY; copy needs free space, move works when full; GetCopyErr OK/NG/BUSY).
  * ChgDir(filter, fid / CDC_NUL_FID = root) reads up to 254 entries (REJECT if not a directory); ReadDir(filter,
    fid) re-reads from fid; GetFileScope(first fid, count, last-record flag); TgetFileInfo(fid or CDC_NUL_FID = all
    254, 12 bytes each) - wait >= 16.7 ms after ReadFile before it (else it overwrites the command); ReadFile(filter,
    fid, sector offset); AbortFile (drive pauses; buffer and selectors kept; aborting ChgDir/ReadDir clears the table;
    tray open also aborts).
  * DATATRNS / MPEGRGB access: 32-bit only (SCU DMA, CPU DMA or CPU copy) - data is upper word then lower; an odd word
    count leaves the last low word undefined. Declare the pointer volatile. ClrHirqReq(pattern): 0 bits clear; never
    clear CMOK; DCHG is the boot ROM's (clear only if handling DCHG yourself). SetHirqMsk(pattern): 1 = enabled.
    (Register addresses are not given in this manual - they are behind CDC_GetDataPtr; the hardware CD block manual
    isn't in this set.)

**Part 2 - the rest of the Programmer's Guide (c05-c15), read in full.** What a Saturn game here needs from it:

* **CD library (c05, c15).** Three layers over the CD block: GFS (ISO9660 files by *file identifier* = order in the
  directory; 0 = self, 1 = parent; names only if the directory was loaded with names), STM (XA streams selected by
  subheader FN/CN/SM/CI with masks, prefetched into the 200-sector CD buffer; one filter + one partition per open
  file or stream, 24 of each) and MPG (the MPEG card). Facts to design by:
  * GFS_Init sets the CD block up as: mode-2 subheader recognition on, max speed (2x), standby 180 s, ECC 5, retry
    15; it erases the buffer; it enables the SCU level-0 DMA end interrupt (vector 0x4B) for SCU-mode transfers.
    GFS_Init(dirtbl = NULL) uses the CD block's own file system instead: less RAM, no names, a disc access per
    directory change, one partition fewer for the game.
  * Reading past the end of a file is allowed (the requested count is read). Prefetch with GFS_NwCdRead keeps the
    drive running while the host takes data in chunks; completion of a prefetched read must be polled by byte count
    (GFS_NwGetStat), never GFS_NwIsComplete (endless loop).
  * **While an SCU DMA from the CD block runs, the CPU must not touch the A-bus or the B-bus** (Developer's Information
    STN-10 No.08), so only the server/close/status calls are allowed then. This is the library form of the SCU
    precaution already in the notes above.
  * STM changes to filters (open, close, key, connect) take effect only after a delay: issue them at least **10
    sectors** before the position they are for. STM_ExecServer must run at least once a second. To read a file with
    GFS during a stream, pause the stream group first (STM_SetExecGrp(NULL)).
  * Transfer modes everywhere: CPU (default), SH-2 DMA ch0/ch1 (cycle steal), SCU DMA (destination on the B-bus,
    CPU free). Buffers 4-byte aligned except for SCU mode. The data port is read with a fixed address (dadr = 0).
  * The disc tray open is HIRQREQ DCHG (bit 5). A drive in FATAL state: retry, then show a message or go to the
    multiplayer.
  * MPEG: MPG_Init goes CDC_CdInit -> CDC_GetHwInfo (card present?) -> boot ROM SYS_CHKMPEG -> CDC_MpInit;
    MPG_CaptStat once per frame from V-BLANK-OUT (Sega: "it is difficult for the application to obtain the VSYNC
    timing on this machine"); host-transfer output doubles X (halve the size, ratio 2000/1000); still-image streams
    need a sequence end code plus 16 words of zero.
  * Branch playback (BPL, c15 - the c05 index points to it): prefetch every candidate while the current stream
    plays, inside the 200-sector buffer; interleave candidates right after the current stream.
* **Graphics libraries (c06, SBL).** SBL's skeleton is: SCL_Vdp2Init, all sprite priorities 7, sprite type 1 mixed,
  SPR_Initial, V-BLANK-IN/OUT handlers that call SCL_VblankStart / SCL_VblankEnd, and SCL_DisplayFrame per frame.
  SCL keeps a shadow of the VDP2 registers and copies it in the next V-BLANK (its stated reason: VDP2 registers and
  colour RAM only during V-BLANK, many registers unreadable) - the same rule docs/01 learned on the console for
  palette writes. SPR_2 double-buffers the VDP1 command list in VRAM (areas 0/1, toggled by a jump command at the
  top) and sorts commands into priority buckets by rewriting link words. Frame-change modes: auto (1/60), fixed N
  V-BLANKs, or manual (0xFFFF: wait for draw end, no erase - clear with a polygon; 0xFFFE: V-BLANK erase, don't
  wait). **Changing horizontal resolution between the 320/640 and 352/704 families switches the SH-2 clock (26 <->
  28 MHz) and resets VDP1/VDP2** (SCL_SetDisplayMode; same as SYS_CHGSYSCK). VDP2 cycle-pattern budget: more than 8
  accesses per bank per cycle breaks the display (16-colour char 1/2/4 for x1, 1/2, 1/4 reduction; 256 col 2/4;
  32K 4/8; 16.7M 8). MTH runs culling, lighting and transforms on the SCU DSP (MTH_PolyDataTrans*); the DSP library
  is load/write/read/start/stop/check.
* **System libraries (c07).** The SCU interrupt mask register is write-only, so SBL shadows it - write it only
  through INT_SetMsk/INT_ChgMsk if SBL is linked. SCU vectors are master-only. The PCM/ADPCM library owns the SH-2
  FRT (divider 128) and the SH-2 DMA, needs PCM_Task at least once per V-BLANK and PCM_VblIn in V-BLANK-IN; measured
  CPU cost 10% for 44 kHz stereo PCM, 29-33% for 37.8-44 kHz stereo ADPCM. SND sample loads the 68K driver from
  0x22002400 (cart space) with SCU DMA.
* **Sound driver (c08) - what any Saturn sound start-up here must match.** Stop the 68000 (SMPC SNDOFF); write byte
  **0x02 to 0x25B00400** (MEM4MB = 1, DAC18B = 0); clear 0x25A00000-0x25A0AFFF; copy SDDRVS.TSK to 0x25A00000 and
  the area map to 0x25A0A000; start the 68000 (SNDON). The first 44 KB of sound RAM belong to the driver; data from
  0x25A0B000; DSP work RAM on a 0x2000 boundary. Commands: 8 x 16-byte blocks at 0x25A00700 (code written last, or
  the v1.30+ timing-flag handshake at 0x25A004E0/4E1); status at 0x25A00780. **Host access to sound RAM stalls the
  68000 - split long copies into ~1 ms pieces.** Liveness: byte 0x25A08827 counts every 2 ms; version string at
  0x25A01010; master volume 0x0F at 0x25B00401. PCM streams: SCSP always plays at 44.1 kHz, so other rates use the
  pitch word (OCT in bits 14-11, FNS in 9-0; 16 kHz = 0x71CE); 2-16 buffers of 4K samples, position reported in 4K
  steps. Always change maps after Sound Initial (10h), and send Mixer Change (87h) after every map change.
* **Development flow (c09, c11-c14).** Programs are loaded at 0x06010000 (sample game) or 0x06002000+ and run with
  the ICE after the boot ROM has shown its logo; SIMM images at 0x04020000; the CD simulator and the virtual CD
  stand in for the drive. The virtual CD's builder enforces a usable **disc checklist**: track 1 MODE1; CD-DA never
  track 1 and always last; lead-in MODE1; lead-out type = last track (CDDA if audio), >= 300 blocks; SEMIXA session
  for XA discs with a MODE1 track (lead-in PSEC = 00h at POINT A0h); system area 16 sectors (IP.BIN); PVD at
  00:02:16 (LBA 16) at the earliest; 2 s pause before audio tracks; CD-DA data little-endian in the source files.
  Sample game warns it reads the pad in direct mode, which the standards forbid - games use SMPC commands.

**Part 3 - the Software Creation Standard, Sound Tool Guide, Authoring Tool Guide, SGL Reference and SGL Tutorial,
read in full.** What a Saturn game here needs from them:

* **Software Creation Standard 2.00 (kijun) and its three volumes - what Sega's check expects of a disc.** The
  order on power-on is licence SEGA logo (boot ROM data, unaltered) -> optional company logo -> title (title logo,
  "PRESS START BUTTON", "(C) COMPANY, YEAR") -> ~30 s demo labelled DEMO PLAY. **A+B+C+Start** works on every screen:
  in the game it goes to the game's title, in the title loop to the boot ROM's multiplayer screen; opening the CD
  door in a single-disc game goes to the multiplayer screen. Pause on Start only. Nothing important outside the
  **40x28-cell safe area** (2 cells in from left/right, 1 from top/bottom). The game must not start without a pad on
  port 1, must keep working when a pad is pulled, must work with the **Multi Terminal 6** on either port, and must
  **never rewrite the boot ROM's settings** (language, stereo/mono, clock). **Area codes since 4 Apr 1995: J, T, U, E
  only** (B, K, A, L abolished). **A CD-ROM title must carry at least one audio track >= 4 s after the data track**
  (at least 2 tracks; Sega supplies the "This CD is for Sega Saturn only" announcement for it). Backup: record names
  11 chars [A-Z0-9_] (8-char game prefix + "_nn", assigned by Sega), comment <= 10 chars, size shown as (bytes + 32) /
  64 blocks, records > 256 KB can't be copied by the boot ROM, and the game must stay playable with no space to save.
  Multi-disc: each disc boots through the multiplayer screen with its own logo and title; state crosses only through
  backup RAM.
* **Sound Tool Guide (d).** Sound RAM is **1024 KB on the dev board but 512 KB on the console** - size maps for the
  console (the SGL tutorial: last map data <= 0x7FFFF, or **<= 0x77FFF when SGL streams PCM**, because SGL keeps
  0x78000- for its PCM buffers). The driver ticks every **2 ms** (480 ppq at 120 bpm plays as if quantised to 250).
  SMF type 1 only; per track bank select (CC#32), program change, volume (CC#7), one loop CC#31 (value 0 at loop
  start and end), notes from the third clock; <= 6143 events per track; no SysEx. **Send MIXER CHANGE after every MAP
  CHANGE** or CD-DA and DSP effects stop. **The Saturn's 68EC000 can't use TAS** (and RESET doesn't reset devices).
  The SCSP DSP model (dAsms): 128 steps of 64-bit microwords, COEF 64 x 13-bit (entry 0 = zero), ADRS 32 x 16-bit,
  TEMP a 128-word ring that moves one place per sample, MEMS/MIXS/EFREG/EXTS, YREG/ADREG/FREG, four store modes;
  the bit layout of the microword is still not given anywhere in this set.
* **Authoring Tool Guide (e).** 2x CD = 300 KB/s; movies **<= 290 KB/s** to branch seamlessly. Cinepak for Saturn
  (320x224 32K colours at 24-30 fps, 16M at 15-18; Mode 1 / Form 1 only; up to 4 movies) **owns the SH-2 DMA and FRT**,
  needs its work and ring buffers in **RAM-H**, and keeps a header of (L x F + 4L - 1) x 16 + 80 bytes in RAM - so a
  game playing Cinepak can't use the FRT or SH-2 DMA itself, the same as with the PCM library.
* **SGL Reference and Tutorial (refe, tutorial) - Sega's own 3D library, and what it takes from the machine.**
  * Memory SGL claims: **0x40000 bytes of RAM-H** for sprite/scroll control, **system variables at 0x060FFC00**
    (event pointers, frame counters, matrix pointer, polygon/vertex counts, and a shadow of every VDP2 register at
    +0x0C0..+0x1DE, flushed in the blank - again the "VDP2 only in V-BLANK" rule), the first and last areas of VDP1
    VRAM (plus 264 bytes for Gouraud tables when lighting textures), and its ASCII font in VDP2 VRAM (cells
    0x25E60000 x 0x2000, map 0x25E76000 x 0x1000, palette CRAM 0x25F00000 x 0x20, on NBG0). SGL programs start at
    **0x06004000**. Defaults at init: 320x224, every scroll 256 colours, 1-word pattern names, CRAM mode 1, back
    screen one colour at 0x25E3FFFE.
  * Rules it states that hold for any code: VRAM and CRAM written during the display period make noise - write in
    the blank, or with the display or that plane off. Normal- and rotation-scroll data in different VRAM banks;
    pattern-name data only in A0+B0 or A1+B1; a coefficient table takes a whole bank. NBG0 in 2048/32K colours kills
    NBG2, NBG1 in 2048/32K kills NBG3, NBG0 in 16.7M kills NBG1-3. With 1/4 reduction no 2x2 plane. Polygons are
    always 4 vertices (triangle = repeat the last), one texture per polygon, texture width a multiple of 8.
  * slInitSystem's frame count is 1-127 frames (1/60 s non-interlaced, 1/30 s interlaced). At most two 3D windows
    per frame. 64 events of 128 bytes in 8 KB; returning a live event corrupts the list. Matrix stack 20 deep.
    slDivFX(a, b) returns **b / a**. slSoundRequest takes raw driver commands (the table repeats c08's 01-8A).
  * SGL CD: slCdOpen fails with more than 24 keys (the CD block's 24 selectors); buffers 4-byte aligned; NULL/0
    buffer = prefetch only; pause or abort SGL's read before using GFS/STM (Cinepak, MPEG).
  * Backup through BUP_* with **reset disabled** around init/format/write/delete.
  * Tools and hand-over: PC DOS 8.3 names; CD-DA files little-endian; `vcdbuild` -> `.rti`/`.dsk`, `vcdmktoc` ->
    `.toc`, `segacdw -s 2 -t name` (test) then without -t. Sound hand-over is the shipped driver + map (loaded at
    68K 0xA000, <= 4 KB, <= 128 maps of <= 32 bytes) + banks, or driver + map + one dump of 68K 0xB000 onward.

Five more disagreements from these are in the table above (sequences per bank, rotation parameter area, pan range,
the text plane, CRAM mode 2 colours); the area-code row now has the 1995 standard's answer.

### Developer Tool Kit CD - "SEGASATURN DEVELOPMENT TOOL KIT" (L21-1000, release notes 25 Aug 1997)

Read from the archive in the repository root (3 parts, md5 a69540b49cddd952d562cf85f22e218e). It is a disc image: a
MODE1 data track and a 1.76 MB audio track. The data track is an ISO9660/HFS hybrid. Its Macintosh partition (sound,
graphics and movie tools) can't be read here. The ISO side holds 5,183 files (253 MB), and its root also boots on a
Saturn: Sega's "Flash Sega Saturn" shop-demo system runs the SBL, SGL and Cinepak samples. Everything is in Japanese
(Shift-JIS). It contains SBL 6.21 and SGL 3.20 with library source, GCC-SH 96/09/04, the CD tools, sound driver 2.20,
the SCU-DSP assembler and simulator, Cinepak 1.21, and online manual **2.50**. That manual is a newer edition of the
whole English set above, plus Software Creation Standard 3.00, Developer's Information and the FAQ. It was turned into
UTF-8 text (3.09 million characters).

**Part 1 - release notes, the 2.50 change history and Developer's Information STN-1..52, read in full.** The change
history is Sega's errata list against "Developer's Documentation Vol.1 Electronic Version Rel.1", which is the English
set read above. The STNs are Sega's binding technical notes. Together they are the most direct list of console rules in
any document here:

* **Corrections to what the earlier documents say.**
  * The slave SH-2's start address is set with **SYS_SETSINT(0x94, entry)**. That writes 0x06000250, the boot ROM's
    slave dispatch address (SBL SPR_SLV.C; STN-28). 0x164 is the slave's FRT input-capture vector. Part 1 above has
    been corrected.
  * CLUT RGB codes have MSB = 1.
  * The polyline command is 0101b.
  * The SCU indirect table order is count, write address, read address.
  * SCU DMA status and forced-stop registers are gone.
  * Area symbols are J/T/U/E only. K, B, A and L were remapped to T, U, E, E, and 05h/06h/0Ah/0Dh are SEGA RESERVED
    (STN-31).
* **SCU (STN-10, STN-39, STN-49, errata).**
  * SCU registers are accessed **only through cache-through addresses**.
  * Never write the interrupt status register (0x25FE00A4) or unused addresses.
  * **No SCU-DMA write to the A-bus, no SCU-DMA read from VDP2, no SCU-DMA with work RAM-L.**
  * **During an A-bus<->B-bus DMA the CPU must not touch the A-bus or B-bus: the wait can stop SDRAM refresh and hang
    the machine.**
  * Only 2 DMA channels at once keep their priority, and a DSP DMA counts as one.
  * Never start level 2 while level 1 runs, and never rewrite a running level's registers.
  * **No indirect mode from the CD block.** An A-bus source must use the +4 read add.
  * Count registers are write-only. Count 0 means the maximum: 1 MB for level 0, **4 KB for direct levels 1/2**, and
    1 MB for indirect transfers on any level.
  * Reading the DSP program-control port clears V and can lose the DSP-end interrupt. DSP pause/step corrupt its data
    RAM.
  * The A-bus interrupt mask stays 1 except for modems. Don't touch the A-bus refresh enable.
* **SMPC (errata, STN-42).**
  * **Games must not issue MSHON, CDON, CDOFF, SYSRES or the clock-change commands.** Change the clock only with
    SYS_CHGSYSCK.
  * **SSHOFF is allowed only while the slave runs from its cache alone.**
  * **With the 68000 stopped (SNDOFF), the SH-2s must not go 0.5 s without touching sound RAM.** Stop it only to load
    the driver, then restart it at once. A game that doesn't use the 68000 runs an endless loop on it.
  * SH-2 direct mode is forbidden except for the Virtua Gun. Reserved peripheral bits must not be used.
* **SCSP / 68000 (STN-51).** **TAS and RESET must not be used on the 68EC000.** MEM4MB must be 1.
* **VDP1 / VDP2 (STN-22-25, STN-36, errata).**
  * **Initialise VDP1, VDP2 and the SCSP yourself.** The boot ROM's settings are left in the chips, and undefined
    behaviour differs between Saturn models.
  * VDP1 polygon commands need ECD = SPD = 1. Setting Clip requires a user-clip command.
  * VDP2 normal mode with VDP1 hi-res or HDTV is forbidden.
  * LSMD 00 with VDP1 DIE 1 can't display VDP1.
  * **TVSTAT's VBLANK bit is valid only while DISP = 1** (it reads 1 with the display off).
  * NBG0/1 flip bits only at 16/256 colours.
  * Double-density interlace windows can't end at Y 0x1FC-0x1FF.
  * The pattern-name bank table (Table 3.2) applies.
  * **Some palette-sprite pixel values are taken as VDP2 "normal shadow" and vanish** (Table 9.2 / STN-25).
* **CD (STN-1, 2, 5, 19, 21, 29; GFS errata).**
  * **Drive seek duty <= 33 % over 10 minutes.**
  * No pre-emphasis on CD-DA.
  * **Always enable read retry.** GFS_Init sets ECC 5 / retry 15. MPG_Init clears them, so set them again.
  * On an error, pause, wait for PAUSE, then retry at least 3 times. If it still fails, show a message or go to the
    multiplayer (SYS_EXECDMP). Tray open (DCHG) also goes to the multiplayer. In a product the boot ROM clears DCHG,
    and the game must not.
  * **CD-DA level 6 dB below maximum** (EFSDL 110b, driver 80h C0h/C0h).
  * During an SCU-DMA from the CD only six GFS calls are allowed.
* **Memory and carts (STN-35, 46, 47, 52).**
  * **0x06000000-0x06001FFF is the system's**, except the stacks 0x06000E00-0x06001FFF.
  * **The extended RAM cart and the data cartridge are data only: no program code, run in place or copied**
    (STN-46/47, "絶対厳守"). That is the rule docs/01 rediscovered on the console when code in the cart corrupted itself
    (V12-V16).
  * The RAM cart is set up by writing 1 to 0x257EFFFE, then 0x25FE00B0 = 0x23301FF0 and 0x25FE00B8 = 0x13. Its ID at
    0x24FFFFFF is 5Ah (8 Mbit) or 5Ch (32 Mbit). Check both.
  * The cart takes no SCU-DMA writes and no burst writes. It is about 4x slower than RAM-L. **SYS_CHGSYSCK destroys
    its contents.**
  * The backup library's work area is Uint32[2048 + 30].
* **Peripherals.** The notes give the formats and IDs of the mission stick (15h/19h), racing controller (13h), multi
  controller (02h/16h), shuttle mouse (E3h), keyboard (34h), twin stick (pad, 02h) and Virtua Gun (direct mode). They
  also give the System ID peripheral characters: A J K M S T C D E F G P X R W.

Why this part matters to the next project: docs/01 learned several of these rules by losing builds on the console (no
code in the cart, the cart's setup values, the A-bus write timing, SMPC timing). Sega had written them down by 1997.
Every remaining STN rule is one the console will enforce whether or not an emulator does.

**Part 2 - the FAQ (Ver. 1.03), read in full.** All eleven sections were read: development environment, programming
in general, SBL, SGL, movies, graphics tools, sound, network, Software Creation Standard and other. These are Sega
Technical Support's answers to developers' questions. They often give the measured figure or the exact address that
the manuals leave out.

* **Memory and boot.**
  * **The 1st Read File loads from 0x06002000 + IP size up to 0x060FEFFF.** The boot ROM uses 0x060FF000-0x060FFFFF
    during the load, so never load there; it is free afterwards. That settles STN-35's garbled range.
  * 0x06000000-0x06001FFF belongs to the system: vectors and resident routines up to 0x06000DFF, the slave stack at
    0x06000E00-0x06000FFF, the master stack at 0x06001000-0x06001FFF. The game may use the stack area once it moves
    its stacks.
  * The 1st Read File is the first file in ASCII order on the disc (file identifier 2). The program area may be at
    most 63:04; beyond that it overwrites the security area.
  * **Applications may use only trap vectors 0x20-0x3F.** 0x48-0x7F are not for users. Set vectors only with
    SYS_SETSINT, and never rewrite the NMI vector, which handles the reset button.
  * The white Saturn's boot ROM shows version 1.01, and no development board carries it. Sega's advice: check on a
    retail console.
* **Measured costs.**
  * A RAM-H cache-line fill takes about 7 clocks per 16 bytes; RAM-L takes 56. A longword write takes 4 clocks to RAM-H
    and 14 to RAM-L. The write buffer holds one longword.
  * RAM-L is outside the SCU, so SCU-DMA can't reach it. **SCU-DMA only works between different buses.**
  * Copying 256 bytes from RAM-H, in clocks per 4 bytes:

    | Destination | CPU | CPU-DMA | SCU-DMA |
    |---|---|---|---|
    | VDP1 | 15.4 | 12.4 | **2.25** |
    | VDP2 | 15.4 | 7.6 | **2.2** |
    | SCSP | 32.8 | 32.7 | 26.8 |

    SCU-DMA costs at least 20 clocks to set up and 12 to finish. It bursts: while it runs, a CPU cache miss or write
    stalls until it ends.
  * **The SH-2 divider at 0xFFFFFF00 (about 37-39 clocks) is not interrupt-safe.** SGL uses it, and the MAC
    registers, internally.
  * The GCC SH ABI:
    * r0 holds the return value. r0-r3 are scratch.
    * Arguments 1-4 go in r4-r7; the rest go on the stack.
    * r8-r15 and PR are callee-saved. MACH and MACL may be clobbered.
    * **SGL keeps GBR pointing at its system variables.**
  * No C++ (hello world is 448 KB). Use unsigned types for right shifts: the SH-2 has no multi-bit arithmetic right
    shift.
* **Display.**
  * **352 mode is 5 + 320 + 5 dots.** The aspect ratios are tabulated: 320 is 1:0.90 on NTSC and 1:1.10 on PAL. There
    is no 1:1 mode.
  * Switching between 320 and 352 always glitches the picture, because the dot clock changes. 320 <-> 640 and
    352 <-> 704 don't, if the cycle patterns are right.
  * **CRAM colour 2047 (in 2048-colour mode) is used by normal shadow.** Sprites must not use it.
  * In VDP1 colour mode 5, **RGB codes 0x0001-0x7FFE are forbidden**.
  * **VDP1 shows pixel value 0x8000 as transparent** (TrueMotion's advice: encode it as 0x8001).
  * Hi-res modes get only cycle slots T0-T3. Hi-res Gouraud writes only the low 8 bits.
  * VDP1 draws in command order whatever the priority bits say.
  * **Load character, CLUT and Gouraud data into VDP1 VRAM only in V-blank or after drawing ends (EDSR)**, or textures
    in use get corrupted. That is the same fault docs/01 met as "VDP1 list rewritten while drawn".
* **SGL.**
  * The FAQ lists slInitSystem's defaults in full (Part 1's SGL section has them).
  * **VDP1 output appears 2 slSynch calls after it is registered.**
  * Z sort uses only the integer part of Z. SGL clips only in Z; large X/Y overflow and draw garbage.
  * A scale of 1.0 draws one dot too large; use ORIGINAL (0.99999).
  * slSynch drops frames when late; slInitSynch always waits.
  * **SGL functions must not run on the slave**, and **SGL programs must not live in RAM-L**.
  * slInitSystem also loads an ASCII set at 0x25E00000 for RBG0.
  * SBL's CD libraries can be used under SGL, if each side is re-initialised when switching.
* **CD.**
  * The tray-open check is `if (CDC_GetHirqReq() & CDC_HIRQ_DCHG) SYS_EXECDMP();`. Make it only from the main loop,
    the V-blank interrupt or the CD error handler.
  * Retry read errors a few times, never forever, then go to the multiplayer without a message.
  * The CD buffer can be used as memory (GFS resident mode, up to 200 sectors).
  * Pausing CD-DA to read data and resuming it is given step by step.
  * **SCU-DMA from the CD block can make peripheral reads fail**, because it holds the bus. Read fewer sectors per
    task.
* **Peripherals.**
  * PER_Init is forbidden; use PER_LInit with PER_KD_SYS.
  * Sega Tap: ID 00 with 4 connectors. Multi Terminal 6: ID 10 with 6.
  * **When devices on a multitap go dead:**
    * lighten the V-blank work;
    * don't let DMA bursts run from V-blank-in past V-blank-out;
    * use PER_KD_PER;
    * re-run PER_LInit a few times before believing "not connected".
  * A mission stick on a multitap can't be read correctly (hardware).
  * Digital-only games must still work with analog pads, keyboards and Mega Drive pads.
* **Sound.**
  * **Wave memory is at most ~468 KB.** The driver and its work take 0x0000-0xAFFF, and a map over 0x80000 doesn't
    play on the console.
  * The tick is 1 clock = 2 ms, with time bases 24-960. A waveform is at most 0xFFFF samples. Sequence volume is
    0-255, default 128.
  * **SND_Init and slInitSound initialise different shared work**: use one family.
  * The driver files are **SDDRVS.TSK for the console**, SDDRV + SYSTBL for the sound box and SDDRVT for ST-V.
  * The PCM pitch formula is given, as are the DIPAN mapping (00h centre; 01-0Fh attenuate left, 11-1Fh right, 3 dB
    steps) and the direct-MIDI command format. The FAQ lists the driver 2.10 status codes.
  * ADPCM: level B is 37.8 kHz and level C is 18.9 kHz. Decoding is all software and costs about twice a PCM stream.
    Pad a non-44.1 kHz stream's end with ~0.21 s of silence, or the tail is cut.
  * **A CD-DA track keeps `Pause 150`, and the track before it needs `PostGap 150`.**
  * The SCSP's DSP runs 128 steps per sample (177 ns each), and CPU access to the SCSP is paced to that step.
  * The DSP delay-buffer float format is a Yamaha secret. The FAQ doesn't give the microword layout either.
* **Movies.** Raw video can't stream from a 2x CD. Clockwork Knight ran 288x144 at 30 fps. Decoding Cinepak into
  RAM-H and then SCU-DMAing to VRAM beats decoding into VRAM. A TrueMotion index is 8 bytes per frame.
* **Software Creation Standard answers.**
  * The game must work with a multitap even for 1-2 players.
  * **Opening the tray goes to the multiplayer at once, multi-disc games included.** The disc swap is: save, prompt,
    tray open goes to the multiplayer, the new disc boots and checks the save.
  * A, B and C must all do something.
  * Saves should fit the internal 32 KB (512 blocks of 64 bytes; the multiplayer shows 461 free).
  * Users' music CDs can't be played in-game.
* **Development hardware.**
  * CartDev + DevSaturn is a modified retail Saturn, and like one **it won't boot a CD-R until a system disc has been
    booted ("COMPLETE")**. The unlock lasts until SMPC reset or power-off.
  * The Programming Box's SIMM sits at 0x24000000 (16 MB). A data-cartridge emulation measured ~25 clocks per word
    (4x RAM-L). The SS Checker catches only the hatched forbidden regions of the SCU map.

Why this part matters to the next project: the FAQ is where Sega answered the questions this project will ask: where the 1st Read File
may load, which vectors are free, how fast each copy path is, why a multitap goes dead, how a CD-DA track must be laid
out. Several answers (VDP1 VRAM writes only in the blank, no code in the cart, retry then the multiplayer) are rules
docs/01 learned on the console.

**Part 3 - Software Creation Standard 3.00 and the Tone Editor manual, read in full.** Standard 3.00 comes in a
licensee version (31 Jan 1997) and a Sega-brand version (19 Mar 1997), with three common volumes: backup,
input peripherals and multi-disc. Part 1 above has the English 2.00. The page filed on the CD as the Standard's `soft/hon` is in
fact a byte-identical copy of the Tone Editor manual (`sndt/tool/tone/hon`), so it is noted here too.

* **Changes from 2.00 that a disc here must follow.**
  * **Area codes (table dated 20 Dec 1996).** The codes are J (Japan), T (Taiwan, Philippines, Korea), U (North America
    and Brazil) and E (PAL). **Korea is now JT; 2.00 said UT.** B, K, A and L are abolished.
  * **Stereo/mono and language default to the boot ROM's settings.** When the player deliberately changes one in the
    game's options, the game writes it back to the boot ROM. A change the game makes on its own must not be written
    back. 2.00 said never to rewrite the boot ROM's settings.
    * The language is written back only if the game and the boot ROM both have both languages.
    * The fallback order is English, German, French, Spanish, Italian, Japanese.
  * Setting the internal clock is forbidden, except in PLGS games (modelled on Christmas NiGHTS).
  * Peripherals are now in three classes:
    * **Must work:** Control Pad, Virtua Stick, Multi Controller in digital mode.
    * **Provisional:** the Multi Terminal. A 1-2 player game reads only its terminal 1.
    * **Unsupported:** mouse, mission stick and racing controller count as not connected, unless the game supports
      them fully.
* **Unchanged rules, now spelt out.**
  * The sequence is licence logo, own logo, title, demo, start/option menu.
    * The title shows [PRESS START BUTTON] and the copyright at the bottom, and responds only to Start.
    * The demo lasts about 30 s and has sound.
  * The A+B+C+Start soft reset works from every used port. In the game it goes to the title; in the title loop, to the
    multiplayer.
  * Opening the CD door goes to the multiplayer at once.
  * Pause is on Start and shows [PAUSE]. X+Y+Z hides the pause text. The sound stops during the pause and the BGM
    resumes where it stopped.
  * Important information stays inside the safe area (2 cells from the left and right edges, 1 cell from the top and
    bottom).
  * The lives shown don't count the one in play.
  * **At least one audio track of 4 s or more follows the data track.**
* **The backup volume.** Always go through the BACKUPRAM BIOS, and format only with SEGASATURN_BACKUP_FORMAT.
  * Record names are 11 characters long: an 8-character prefix plus "_01" to "_99", digits, capitals and '_' only, not
    starting with a digit. Sega assigns the names.
  * A record holds at most 256 KB, because the boot ROM can't copy anything larger. The comment is 10 ASCII characters
    or fewer. The timestamp is mandatory.
  * **Every save must be storable in both the internal RAM and the cartridge.**
  * The volume gives the banned words ("file", "format", "error", "broken") and the recommended wording of six warning
    messages.
* **Peripherals and multi-disc volumes.**
  * With a Multi Terminal on either port, players are numbered from the left and never reversed.
  * The volume gives the rules for pulling out, reinserting and swapping devices during play, the mouse defaults and
    the racing controller defaults.
  * In a multi-disc game, every disc boots through the multiplayer (the security check). State passes between discs
    only through backup RAM. A recommended "transition data" record skips disc 2's title.
* **The tone bank format (Tone Editor manual, appendix 3).** This is the binary the sound driver loads, in a version
  that corrects YAMAHA's omissions:
  * It starts with 2-byte offsets to the Mixer, Velocity, PEG and PLFO tables and to each voice.
  * A mixer is 18 bytes: Effect Send in bits 7-5 and Effect Pan in bits 4-0.
  * **A voice is a 4-byte header (FM flag + bend range, portamento, layer count, volume bias) followed by 32 bytes per
    layer.**
  * **A layer is:**
    * the note range;
    * **a 23-byte image of the SCSP slot registers** (SA, LSA, LEA, the EG, TL, the FM link, the LFOs, ISEL/IMXL and
      DISDL/DIPAN);
    * the base note and fine tune;
    * the FM link bytes and the velocity, PEG and PLFO numbers.
  * The driver itself writes KYONEX, KYONB, SBCTL, SSCTL, LSLNK, STWINH, SDIR, OCT and FNS.
  * The wave data is raw samples with no header.
  * The pan parameter is 0 = centre, 1-15 = right 1-15, 16 = centre, 17-31 = left 1-15.

Why this part matters to the next project: the Standard is what a Saturn disc was checked against, and it sets
behaviour the boot ROM itself relies on (the multiplayer on tray open, the boot ROM's audio and language settings,
backup records it can copy). The tone bank layout is what a port's own sound converter must produce if it uses Sega's
driver.

**Part 4 - the sound manuals, read in full.** These are the Sound Driver 2.20 Programmer's Guide, the Sound Development
Know-how, the sequence error list, the Sound Box check and the tool manuals: development overview, Sound Simulator
3.21, DSP Linker 2.0, the dAsms assembler, pEdit and ADPCM Encoder 1.01. They supersede the English driver manual
(c08) and Sound Tool Guide. Where the guide contradicted itself, the library source on the CD settled it.

* **Starting the driver.**
  1. Stop the 68000 (SNDOFF).
  2. Write 02h to 0x25B00400 (MEM4MB = 1).
  3. Zero 0x25A00000-0x25A0AFFF.
  4. Copy SDDRVS.TSK to 0x25A00000 and the area map (4096 bytes at most) to 0x25A0A000.
  5. Start the 68000 (SNDON).
  6. Enable the handshake, then issue SOUND INIT.
  7. Load the data from 0x25A0B000 and set the "transferred" bits at 0x25A00500.
  8. Issue MAP CHANGE, then EFFECT CHANGE, then **MIXER CHANGE (always, even without the DSP)**.
* **Commands.** Commands go in eight 16-byte blocks at 0x25A00700. Write the parameters first and the code last.
  * Use the timing-flag handshake. The command-code handshake is for 1.x compatibility and drops sound effects.
  * **The guide prints the wrong addresses for the handshake bytes.** Its table is 0x40 low throughout. SBL's source and
    the SGL samples settle it:
    * the timing flag is 0x25A004E0;
    * the enable byte is 0x25A004E1 (Cinepak needs it cleared);
    * the stereo/mono byte is 0x25A00483, where **bit 7 = 1 means mono**.

    The FAQ's 0x25A004A1 and "bit 7 = 1 means stereo", and the know-how's 0x25A00443, are wrong. A write to 0x443 lands
    in the driver's system information table.
  * Sega's recommended block use is one block each for init/map, pause, PCM stream, CD-DA, SE volume, SE start/stop,
    BGM volume and BGM start/stop. Sega says **never** to ring-buffer the eight blocks from the SH-2.
  * The guide gives the full command set with its parameter layouts:
    * SEQ START: bank 0-15, song 0-127.
    * VOLUME: 0-255 with 128 as the centre; fade rate 1 is the fastest and 255 the slowest.
    * TEMPO: ±4096 per octave of speed.
    * PCM STREAM: buffer of up to 64K samples per channel; play position reported in 4K-sample steps.
    * Also CD-DA level/pan, MIXER, HARDWARE CHECK, and PCM SLOT ALLOCATE/RELEASE.

    The guide also gives the status and error bitmaps at 0x416, 0x420 and 0x780, and the history of the last 128
    commands at 0x800-0xFFF, kept for debugging.
* **Limits that shape a port's audio.**
  * The 68EC000 runs at 11.3 MHz and the SCSP at 22.58 MHz. The driver ticks every 2 ms.
  * A waveform holds at most 64K samples (0.72 s at 44.1 kHz). The data area is 0xB000-0x80000 (468 KiB).
  * The DSP work RAM must start on a 0x2000 boundary.
  * **The SH-2 must not hold sound RAM for long: copy in pieces of about 1 ms or less.**
  * **The DSP has priority over the 68000 on the sound DRAM bus.** Reverb-type effects and heavy FM make sequences drag
    and cause commands to be missed. The guide lists each effect module's step count and memory accesses; a program
    holds 128 steps, 64 coefficients and 32 addresses.
  * The SH-2 can decode only about one ADPCM voice at a time. XA level B is 37.8 kHz and level C is 18.9 kHz.
  * PAL needs no change to the driver or the data.
* **The DSP microword.** The dAsms manual gives the assembler's model:
  * MEMS, MIXS, TEMP (a ring buffer), EFREG and EXTS (the CD-DA input);
  * 13-bit coefficients;
  * store shifts S1, S2 and S3;
  * the .EXC text format, with each 64-bit word as four hex groups.

  It does **not** give the bit layout of the 64-bit microword. No file on the CD does: not the driver source, the
  libraries or the samples. The open row in the table above stays open, and the layout is undocumented by Sega in
  this kit.

Why this part matters to the next project: a Saturn port either uses Sega's driver or writes its own 68000 program.
These manuals give the driver's whole interface, the addresses as the library actually uses them, and the bus rules
(SH-2 access in short pieces, the DSP's priority over the 68000). A port that ignores those rules makes the music drag
on the console.

**Part 5 - CD tools (XBLD 1.83, ADDCDW 1.81), the MPEG library and the Japanese Cinepak manual, read in full.**
None of these is in the English set except Cinepak. The Japanese Cinepak manual has the same core as the English
chapter and adds the 1.2x functions.

* **Building a disc.**
  * XBLD is VCDBUILD's successor: the same script grammar and the same `.DSK` image.
  * It always writes the `.TOC` itself (VCDMKTOC is no longer needed).
  * It supports `#if` in scripts and on-the-fly writing with ADDCDW.
  * Its limits are 99 tracks, 99 indexes per CD-DA track, a system area of at most 16 sectors, directory depth 8, and
    ISO names in 8.3 form. File numbers run 1-254 and channel numbers 0-254.
  * **XBLD's image has EDC but no ECC for Mode 1 / Form 1 sectors.** Something downstream must fill the ECC in (Sega's
    writer did). The builder this repository plans writes raw 2352-byte sectors, so it has to compute both itself.
* **Writing a disc.**
  * ADDCDW can append to a CD-R many times. A debug disc takes full or file-by-file updates; a master is written disc
    at once and can't be appended to.
  * The system area (the IP) is at most 32768 bytes.
  * **Gaps must be at least 225 sectors before a Mode 2 track and 150 before any other track.**
  * Debug discs ignore index 2 and above.
  * Appending a CD-DA track renumbers the tracks.
* **MPEG library** (MPEG card only).
  * MPG_CaptStat runs once a frame from V-BLANK-OUT. No other MPG call may run in an interrupt, and none during SCU-DMA.
  * Host output doubles the X pixels.
  * **MPG_Init clears the CD block's ECC/retry setting: restore it with `CDC_CdInit(0,0,0x05,0x0f)`** (STN-5).
  * The appendix's example SCSP set-up for MPEG audio writes `0x25B00400 = 0x000F`. That clears MEM4MB, which STN-51
    says must be 1. It also sets EFSDL to 7, where STN-29 requires 6. Use 0x020F and level 6.
* **Cinepak 1.2x additions.**
  * The SCU-DSP can be the PCM transfer path. The library owns the DSP; share it with CPK_AllocScuDsp/FreeScuDsp.
  * **`CPK_SetCpu(CPK_CPU_DUAL)` makes the slave SH-2 decode too, 15-20 % faster.** The game then can't use the slave.
  * Also new: slow motion, a start trigger size against data-rate peaks, data-on-hand queries for safe branching, and
    random access to frames with CPK_DecodeFrameSafety.
  * CPK_SetPan's table runs the opposite way to the driver's DIPAN table. Check it by ear.

Why this part matters to the next project: the README plans a `build.sh` and `tools/` that write a `.cue/.bin`
image of 2352-byte sectors, which a burner or the Fenrir takes as it is. Sega's tools show what a correct image needs:
EDC and ECC in every Mode 1 sector, the track gaps, the 16-sector system area and the TOC. The Cinepak and MPEG
libraries show the slave-CPU and SCU-DSP sharing, and the V-BLANK-OUT timing, that a port's own video code has to get
right.

**Part 6 - the Graphic Tools Guide, read in full.** It covers six Mac tools and five Windows 95 (SSSDK) tools, and
their file formats. Most of it is how to drive Sega's editors. The parts a port can use are the formats, if it
converts its own art into Sega's layouts or reads data made with these tools.

* **2D formats.**
  * DGT and DGT2 are image files. DGT2 has a 2-character ID: PP, DC, RL, FP, FC, pp or fp.
  * SEGA2D holds a VDP2 scroll: map pages of 512x512 dots, pattern names, cells, palette and a free attribute word
    per character.
  * **SEGA2D's 2-word pattern-name diagram puts HF in bit 15 and VF in bit 14 of the first word.** VDP2 has VF in bit
    15 and HF in bit 14. Follow the VDP2 manual.
  * Sprite Editor's binary and C/ASM output is VDP1-shaped:
    * the size word is H/8 in bits 13-8 and V in bits 7-0, the same as CMDSIZE;
    * colour modes 0-5;
    * colour and CG offsets are stored divided by 8;
    * a sprite's display priority is the order it was registered in.
* **3D formats.**
  * SEGA3D is a text format with quad faces. They are clockwise, and a triangle repeats its last vertex.
  * SG3D/SGTX are little-endian IFF chunk files. "SSAt" holds a per-polygon attribute word whose bits match SGL's
    attribute flags.
  * POF/STT/MDB come from 3DME, the background modeller. MDB is a table of PDATA pointers per grid cell, ready for
    slPutPolygon. 3DME also writes a collision table (normal, attribute, group, centre).
* **Facts in the tool manuals.**
  * The "Gouraud offset" in the 3D Editor is not a Saturn hardware feature.
  * The Windows 3D Editor can cut a picture into per-polygon textures, pre-distorted for VDP1's distorted sprites.
  * The SSSDK monitor loads programs to SGL's user area at **0x06004000**.
  * The tools' target screen sizes are 320/352 x 224/240.

Why this part matters to the next project: a port that draws with VDP1 and VDP2 must produce exactly these layouts.
Sega's own tools show the conventions SBL and SGL expect, such as vertex order, the size word and the pattern-name
bits. The one place this guide disagrees with the VDP2 manual is now written down.

**Part 7 - the TXT manuals, readmes and release notes, read in full; the SGL text reference and the CD tool manuals
machine-compared with the online pages.** These are the plain-text files beside the libraries and samples: the CD's
own notes, the SBL 6.20/6.21 and SGL 1.0-3.20 release notes, the sound driver history, SEGALIB/MAN (one manual per SBL
library, plus CAUTION.TXT), the SEGASMP sample manuals, the SGL DOC folder (SYSTEM, MEMORY, HOSOKU, SGL_FAQ, SOUND,
SND_SEQ, SMPC_COM, WORKAREA, the function reference), the tool notes (GCC-SH, DSPASM, DSPSIM, TOCCHK, MFCAT, SCRGEN,
VCD) and the sample readmes. The SGL function reference in text (28 files) was compared token by token with the
online 2.50 reference: it is the same text, with two typos. MEMORY.TXT is not in the online set at all. XBLD's and
ADDCDW's text manuals were compared the same way (results below). The method: small scripts list every hex number,
name and option in one copy that is missing from the other, and every flagged line was then read.

* **Rules for any SH-2 code on this machine (CAUTION.TXT, SYS 2.50, SGL 3.10/3.20 notes).**
  * The SH-2's divide unit gives a wrong result when an interrupt handler also divides between the start and the
    read. Sega rebuilt almost every library to divide in software (SHC `-div=cpu`). Our own code must not use the
    divide unit in both main code and interrupt handlers.
  * Every Sega library is built `-macsave=0`: MACH/MACL are not kept across calls. Interrupt handlers registered with
    the boot ROM's SETUINT did not save MAC before SYS 2.50; from 2.50 SYS_SETUINT is SYS_SetUintMacSave. SGL 3.10+
    must link `-lsgl ... -lint -lsys`.
  * The master's SR interrupt mask may only be 0 or 15 with SETUINT handlers. The SCU interrupt status register must
    never be written: SYS_CHGSCUIM and INT_SetMsk can cancel an interrupt that arrives in the same clock, so use the
    `_NR` calls (SGL 3.20 bans SYS_CHGSCUIM outright). SCU version register 0x25FE00C4 reads 1-4 for SCU 1.5-2.2.
  * Reading the SCU DSP control port (0x25FE0080) clears its overflow and end flags. Read it in one place only, and
    poll bit 16 (EXEC) for completion.
* **The boot ROM interface (SYS 2.50, MANSYS; the library itself is closed source).**
  * Calls go through pointers in low Work RAM-H: SYS_CHGSYSCK [0x06000320] (R4 0 = 26 MHz 320/640, 1 = 28 MHz
    352/704), SYS_GETSYSCK [0x06000324], SYS_CHGUIPR [0x06000280] (a 32-longword table: high word = SR on entry, low
    word ORed into the SCU mask), SYS_EXECDMP [0x0600026C]. SYS_PCLRMEM is 8 bytes at 0x06000210 cleared only at
    power-on.
  * SETSINT vector 0x94 is where the slave starts after SSHON; 0x100-0x17F are the slave's vectors 0x00-0x7F, set from
    the master. Slave H-blank-in is IRL2 (vector 0x41) and V-blank-in IRL6 (vector 0x43), both level-triggered.
  * A clock change resets the SCU, VDP1, VDP2 and SCSI, stops the slave and the SCSP, destroys Work RAM-L, leaves the
    master in post-NMI state with its FRT and SCI to set up again, and takes about 130 ms. Work RAM-H and VRAM keep
    their contents (HOSOKU); all VDP registers and sound RAM must be reloaded. An extended RAM cart (ID byte at
    0x24FFFFFF: 0x5A = 1 MB, 0x5C = 4 MB) must be initialised again after it.
  * Low Work RAM-H: 0x06000000-0x06000DFF vectors and resident routines, 0x06000E00-0x06000FFF slave stack,
    0x06001000-0x06001FFF master stack, 0x06002000 the IP. The IP is System ID 0x100 + security code 0xD00 + area
    codes + sys_init.obj 0x80 + the application initial program. The 1st Read loads to 0x00200000-0x002FFFFC or
    0x06002000 + IP size up to 0x060FEFFC; 0x060FF000 up is used while loading.
  * Sega's sample IP 1.31 has an optional check that refuses to boot when the A-bus cartridge header at 0x22000000
    reads "SEGA SEGASATURN  DATEL " (23 bytes). It targets that one region-unlock adapter, not every self-booting
    cartridge (Part 9 read the code).
* **CD rules (CDC 1.22, GFS 2.14, STM 2.12, BPL 1.02, TOCCHK 1.05, MANWRN, readmes).**
  * No CD library call while an SCU-DMA runs; never SCU-DMA from the CD buffer in indirect mode; the CD buffer holds
    at most 200 sectors.
  * GFS_Init sets ECC 5, retry 15, standby 180 s. A tray change is HIRQREQ DCHG (bit 5); a product leaves clearing it
    to the boot ROM. Read status with CDC_GetPeriStat, not CDC_GetCurStat (that one sends a command).
  * Files are laid out in script order, not name order: put files that are read alternately next to each other, and
    issue the next read only in PAUSE or STANDBY.
  * TOCCHK's rules for a Saturn disc: every track at least 4 s, the first track 01/01 at 00:02:00, the last track
    CD-DA, the disc no longer than 63:04:00, a 2 s post-gap (PostGap 150) before an audio track. The warning file
    SEGA_WRN.ROM goes first in track 1 right after EndVolume, and the disc needs at least one CD-DA track.
* **Sound (SND 1.31, MAPCHG, SMPC_COM, SOUND, SND_SEQ, MANSND).**
  * A map change: stop all sequences, transfer the data, slWaitSound(slSndMapChange(n)), then set the load flag of
    every entry in the driver's current map at 0x25A00500 (8-byte entries, flag at offset 4), then the effect, then
    always the mixer. Forget the flags and nothing plays.
  * Never leave the 68000 stopped with no SH-2 access to sound RAM for 0.5 s or more; after SNDON leave the SCSP alone
    for 30 us. The driver ignores sequence priority; driver 2.x volume is 0-255 with 128 = unity; driver error codes
    133-138 name missing banks, tones and unsupported play modes.
* **SGL internals (SYSTEM, MEMORY, HOSOKU, SGL_FAQ, INIT).**
  * System variables at 0x060FFC00 (GBR points there); +0xC0 is a shadow of the VDP2 registers (VDP2_TVMD at
    0x060FFCC0), the only way to read them back.
  * SGL's resources: SCU-DMA ch1 sprites/polygons every frame, ch2 PCM and blanking transfers; CPU-DMA both channels
    (see the table); the FRT at /128 times the 300 us no-SMPC window after V-blank-in, so its divider must not change.
  * The slave waits on its FRT input capture; writing -1 to 0x21000000 fires it. Never call the peripheral library
    from the slave.
  * Zero `.bss` and the system-variable area yourself: cinit.c up to 3.01 cleared nothing (`*dst = 0` without `++`).
    slDispSprite at scale 1.0 draws one dot too large; use ORIGINAL (0.99999).
  * MEMORY.TXT maps SGL's Work RAM-H use (0x060C0000-0x060FFFFF: sort list, Z buffers, double sprite buffer, vertex
    buffer, light table, slave command buffer, transfer list, stack, system variables), VDP1 VRAM (commands from
    0x25C00000, Gouraud table at 0x25C7FEF8, the rest free) and the VDP2 VRAM split after slInitSystem. Its own numbers
    do not agree with each other (see the table), so a port must take the layout from the workarea.c of the SGL
    version it links. Its rules for a custom layout: SortList and TransList are SCU indirect tables, aligned to the
    power of two above their size; CommandBuf about calls x 80 + 0x100; MaxPolygons/MaxVertices count entries, not what
    is shown.
* **Peripherals (PER 1.11, MANPERLB).** IDs: digital 0x02-0x0F, analog 0x12-0x1F, pointing 0x22-0x2F, keyboard
  0x33-0x3F, Mega Drive 0xE1/0xE2/0xE3 (the library rewrites the Shuttle Mouse's 0xE3 to 0x23). Trust only data within
  the multitap's connector count: unconnected data is not cleared. Heavy V-blank work makes multitap devices read
  "unconnected". The Virtua Gun is not read by INTBACK: its trigger comes from SMPC direct mode and its position from
  the VDP2 HV counter.
* **What the comparisons found.**
  * The SGL text reference equals the online one (typos only: "any" in slSpriteWinMode, "slChslCharNbg0" in
    slCharRbg0).
  * XBLD's text manual and the online one both say 1.83 but are different edits. Only the online one has `#if/#else/
    #endif`, the Attributes syntax and SameName/EscapeSequences in the no-on-the-fly list. Only the text one says a
    directory's date defaults to RecordingDate, else VolumeModificationDate, else build time (so
    VolumeModificationDate gives every directory, root included, one date). Their notes on subheader files in direct
    DOS access differ; both send you to `-vcd`.
  * ADDCDW's two copies match; the text one adds release dates.
* **Licence.** readme1.txt gives a use right for developing Saturn software only. The source of the program libraries
  and the samples may be copied, modified and adapted; the documents, binaries and data may not be passed on. That is
  the line for what this public repository may carry.

Why this part matters to the next project: these files are where Sega wrote down what its libraries do to the
machine - which DMA channels, timers and interrupt levels they take, what a clock change destroys, which register reads
clear flags - and the rules it learned from broken games. A port that mixes its own code with SBL or SGL, or replaces
them, collides with exactly these resources. The low-RAM map, the 1st Read range and the TOC rules are the boot and
disc contract the owner's `.cue/.bin` builder has to meet.

**Part 8 - the online 2.50 hardware manuals, Programmer's Guide and SGL pages compared with the English set.** The
online manual 2.50 is the Japanese original that the English set was translated from, two years newer. Its hardware,
Programmer's Guide and SGL pages were compared with the English text and Sega's PDFs by script: every hex value and
every number with a unit on each online page, and every numbered section, was looked up in the English. Each flagged
page was read, and two manuals that exist only online were read in full.

* **What matched.** The VDP1, SCU and SMPC pages hold nothing that the English set lacks, apart from the changes the
  2.50 change history already lists (Part 1). The SGL tutorial and the CD builder script grammar (2nd ed., 1.71) match
  the English; their flags are formatting.
* **Clocks (Overview manual, new tables).** SH-2: NTSC 26.8741 MHz (320 mode) and 28.6364 MHz (352 mode); PAL 26.6877
  and 28.4377 MHz. The SCU-DSP runs at half the SH-2 clock (13.34 to 14.32 MHz).
* **SCSP, chapter 1 (rewritten for 2.50).**
  * Start-up: after the SMPC releases the SCSP, wait about 30 us, then write 0x0200 to 0x25B00400 (MEM4MB = 1,
    DAC18B = 0) before loading anything.
  * The SH-2 side may not use byte accesses to the sound block. The 68000's RESET and TAS instructions are forbidden,
    and user interrupts are levels 1-6.
  * **CD-DA set-up.** CD-DA comes into the mixer as slots 16 (left) and 17 (right). The manual's values are
    0x25B00216 = 0x00FF, 0x25B00236 = 0x00EF and 0x25B00400 = 0x020F: EFSDL 7, pans 0x1F/0x0F, MVOL 0xF.
  * EFSDL 7 (0 dB) is for CD-DA playing alone; lower it when other sounds play, or the mix clips. For mono, set both
    pans to 0 and EFSDL one lower. CD-DA and MPEG audio can't play together.
* **SCSP register map.** The DSP program sits at 0x100800-0x100BFF: 128 steps of four words, MPRO[63:0]. The bit
  layout of a step is still only in a figure. The timers count up and interrupt at 0xFF, which supports 255 - TIM,
  but the table's 0x00 row still gives 256 periods (see the table above).
* **VDP2: new material, not in the English set.**
  * When switching vertical cell scroll off, change that plane's cell-scroll read command in the cycle pattern
    (0xC/0xD) to 0xF in the same V-blank.
  * A new section 15.4 gives six techniques:
    * a bitmap of any width (multiple of 8) with contiguous VRAM, using line scroll plus vertical cell scroll, with
      the formulas;
    * VRAM A/B double buffering through the cycle patterns;
    * rotation parameter mode 2 versus mode 3;
    * translucent palette sprites through the sprite window and the colour-calculation window;
    * darkening sprites with depth through the sprite colour-calculation ratios instead of VDP1 Gouraud;
    * when to use normal shadow and when to use MSB shadow.
* **CD Communication Interface, MPEG part (only online; read in full).**
  * Start-up order: CD soft reset, then check for the card, then SYS_CHKMPEG (up to two tries), then CDC_MpInit(ON).
  * **A running MPEG system slows the CD part, so switch it off when only the CD is used.**
  * MPEG commands take effect on VSYNC. Issue them from V-blank-out, or after the MPCM flag (HIRQREQ bit 12) is set.
  * Host output is RGB555 through the MPEGRGB register.
  * With the decoder idle, the card's memory works as 256 x 2048-byte sectors (512 KB) of extra storage, moved through
    the CD buffer.

Why this part matters to the next project: where the 1994-95 English manuals and the 1997 Japanese originals differ,
the Japanese ones are the later word from Sega. This part shows where they add to the English set: the SCSP start-up
and CD-DA mixer settings, the VDP2 techniques, and the MPEG card interface. Elsewhere the English set can be trusted
as it stands.

**Part 9 - the SBL/SGL headers and library source, checked by machine; the closed CD library disassembled.** The CD
holds 885 distinct source and header files (385,835 lines). 201,603 of those lines are data tables (sequences, tones,
models, maps), and 28,746 are GCC-SH's stock GNU C/C++ headers, which hold nothing Saturn-specific. All of it was
checked by script:

* every `#define` in every header was checked against all the manuals (2,615 names appear in none; they are internal
  names whose hardware values are documented);
* every address-like hex literal in the code was checked against the manuals, and each one no manual has was read in
  context;
* the closed CD library (SEGA_CDC.A, CDC 1.22, SH big-endian COFF) was parsed and disassembled.

The SBL library and sample code has not been read line by line; the next reading should do that.

* **The CD block, which no manual describes at register level.**
  * Registers:
    * HIRQREQ 0x25890008 and HIRQMSK 0x2589000C;
    * command/response registers CR1-CR4 at 0x25890018, 0x2589001C, 0x25890020 and 0x25890024;
    * a 16-bit data port at 0x25898000, and the DMA data port 0x25818000;
    * the MPEG image register at 0x25810028.
  * HIRQ bits: 0 CMOK, 1 DRDY, 2 CSCT, 3 BFUL, 4 PEND, 5 DCHG, 6 ESEL, 7 EHST, 8 ECPY, 9 EFLS, 10 SCDQ, 11 MPED, 12 MPCM,
    13 MPST.
  * The library's protocol:
    1. Mask interrupts for the whole exchange.
    2. Require CMOK = 1 and the command's prerequisite end flags.
    3. Clear them by writing ~(flags | CMOK) to HIRQREQ (0 clears, 1 keeps).
    4. Write CR1-CR4 in order.
    5. Poll for CMOK, giving up after 0x240000 tries.
    6. Read CR1-CR4. A status byte of 0xFF means REJECT; bit 7 set means WAIT.
  * The command code is the first byte of CR1. The families: 0x00-0x06 status, TOC, session, init, open, end of
    transfer; 0x10-0x12 play, seek, scan; 0x20 subcode; 0x30-0x32 device connection; 0x40-0x48 filters; 0x50-0x56
    buffer information; 0x60-0x67 sector data; 0x70-0x75 file system; 0x90-0xAF MPEG. The full list is in the notes.
  * Licensed games had to go through this library (STN-6). A port that drives the CD itself needs exactly these
    facts.
* **The boot ROM service table (SEGA_SYS.H).**
  * Pointers called through: SETUINT/GETUINT 0x06000300/304, SETSINT/GETSINT 0x06000310/314, CHGSYSCK 0x06000320,
    TASSEM/CLRSEM 0x06000330/334, SETSCUIM/CHGSCUIM 0x06000340/344, CHGUIPR 0x06000280, EXECDMP 0x0600026C, CHKMPEG
    0x06000274.
  * Values read directly: the current clock at 0x06000324 and the current SCU mask at 0x06000348.
  * Also in this area: the backup library's pointers at 0x06000354/0x06000358, the boot work DIP-switch word at
    0x06000248, and development SCSI/SIMM file hooks at 0x060003C0-0x060003DC.
* **Two open rows narrowed.** The SMPC status-register layout is chapter 3's, as Sega's own sample header defines it.
  The SCSP timer period is (0xFF - TIM) x prescale in Sega's own sound driver.
* **What Sega's sample IP does during the licence screen** (all in SMPSYS 1.31):
  * VDP2: clears VRAM and colour RAM except what the logo uses (VRAM up to 0x25E08003, CRAM up to 0x25F0001F), in
    four V-blank steps.
  * VDP1: loads a clip, local-coordinate and end command list.
  * Sound: stops the 68000 and sets MEM4MB, then gives the 68000 a `NOP; BRA -2` loop at 0x400 with SP 0x7FFFC and
    restarts it.
  * Fills the SCU DSP program with END and clears its data RAM.
  * Resets both SH-2 DMA channels and turns off the divider interrupt.
  * Clears the SCSP DSP program.
  * Its MEM4MB write is a byte write, which the SCSP manual forbids (see the table).
  * The DATEL check matches only that cartridge's header string; Part 7's line is corrected.
* **Still not found anywhere:** the bit layout of an SCSP DSP step. The sound driver only clears the program area,
  and DSP3D.OBJ holds a DSP program as plain data.

Why this part matters to the next project: a Saturn port that doesn't link Sega's closed libraries has to do what
they do. The CD block registers and command protocol, the boot ROM's service pointers and the IP's start-up work are
that work. Until this part they were only in binaries and sample code.

### R-Type Leo Saturn's notes (MicroNut99/SegaSaturn-RType-Leo, the 20 notes docs/01 cites, README, CLAUDE.md)

Read in full: notes 01, 07-10, 21, 29, 32-36, 38-40, 45, 46 and 50-52, with the README and the CLAUDE.md. docs/01 and
the "Console rules" section above already hold most of their rules. These notes add the measurements behind them, and
some places where they meet the manuals:

* **The clock, measured.** The FRT at clock/128 gave 209,954 ticks a second in the 320-pixel modes. That is 26.874 MHz,
  the online Overview manual's 26.8741 MHz (Part 8), measured on a console.
  * At /32 the 16-bit FRT wraps every 2,097,152 cycles, which is shorter than a busy frame took. Count at /128.
* **The memory test behind the console model.** One loop turn cost, in cycles:

  | | cache miss | cache hit | 16-bit write |
  |---|---|---|---|
  | RAM-H | 13.10 | 9.13 | 9.02 |
  | RAM-L | 62.84 | 9.90 | 9.21 |
  | 4 MB cart | 110.08 | 10.67 | 9.15 |

  * With these region times, Ymir comes within 5-14 % of the console: `YMIR_T="6000000-7ffffff:9:1,200000-3fffff:59:1,2000000-4ffffff:106:1"`
    plus `ymir_fetch.patch`. Ymir does not model the two CPUs waiting for the bus (ST-202), which is part of the gap.
  * Moving code out of RAM-H always cost more than moving data out.
* **The cart's changed bits.** Every changed bit was bit 4 of a 16-bit word. The changed blocks sat at the same offset
  128 KB and 1 MB apart: one address seen through three address lines, in code and graphics alike. That looks like a
  write nobody asked for, which fits Sega's FAQ rule against overlapping CD and cart reads.
  * The A-bus lock and keeping code out of the cart made the game run through.
  * Graphics blocks still changed slowly in play.
  * A failing cart read ID 0xFF; test it before trusting it.
* **VDP1 shows a list the frame after it is written.** Hold the VDP2 half of a picture one blank, or the sprites lag the
  layers.
* **On the console the upload took twice the model's time** and ran past the blank on most pictures.
* **A stuck master can be caught.** Trap the CPU exceptions on both CPUs. If there is no exception and no blank, the
  slave asks the SMPC for an NMI of the master (NMIREQ).
* **The SCSP sample clock can be checked from the SH-2.** Timer A's overflow sets MCIPD bit 6 even when its interrupt is
  masked; time it against the FRT. The notes left open whether a period is 255 or 256 counts. Sega's driver source
  (Part 9) uses 255 - TIM.
* **SAROO's details.**
  * Its program at 0x02000000 replaces the BIOS backup library, so the backup pointer at 0x06000358 then points into
    0x02xxxxxx. That is the pointer SEGA_BUP.H calls the library address (Part 9).
  * It finds the games it patches by product number, so a blank product number gets no patch.
* **Method.**
  * Compare a capture's sound by spectrum with the emulator's before searching the code.
  * Match a capture frame by frame against MAME before calling anything a fault: the board has flickers of its own.
  * Test scripts must cover the attract mode and both start frames, because a scene can have a second form.

Why this matters to the next project: these notes are the only measurements of this kit's console, an ODE plus the
4 MB cart, against Sega's documents. The manuals give rules. These notes show what breaking a rule looks like on the
screen, and what it costs in cycles.
