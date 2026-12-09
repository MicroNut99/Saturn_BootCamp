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
6. **Measured costs decide the design.** A cache miss costs ~10 cycles in RAM-H, ~60 in RAM-L, ~107 in the cart;
   a frame is ~447,000 cycles. Where code and data live is the first design decision, not an optimisation.

## Reading status (this pass)

Read in full, every line: README.md, docs/01, and the PDFs *Saturn Introduction Manual* (ST-155), *Introduction to
Saturn Game Development* (1994), *Saturn Overview Manual* (ST-103), *Developer Technical Support Saturn Training*
(1994), *Disc Format Standards Specification Sheet* (ST-040), *SCU User's Manual* (ST-097), *VDP1 User's Manual* (ST-013) and its supplement, *Dual CPU User's Guide* (ST-202), *SCU Final
Specifications: Precautions* (ST-210), *Developing PAL Compatible Software*.

Not yet read at the time of writing (this reading continues; this document grows with it until it is complete):
*VDP2 User's Manual* (ST-058),
*SCSP User's Manual* (ST-077), *SMPC User's Manual* (ST-169), `hyousi_tutorial.zip` (2,696 HTML pages: Sega's
hardware manuals, Programmer's Guide, sound tools, SGL tutorial and reference), the Developer Tool Kit CD (SBL/SGL,
samples, tools, Japanese HTML docs and FAQ), and the R-Type Leo Saturn notes docs/01 cites.

## Where the documents disagree (so far)

| Subject | One says | Other says | Use |
|---|---|---|---|
| Work RAM | 1.5 MB (Intro to Game Dev, Apr 1994; DTS slides) | 2 MB = 16 Mbit (Overview, DTS block diagram) | 2 MB (later; README agrees) |
| A-bus clock | 28 MHz (Intro to Game Dev) | 14 MHz (DTS Training) | open - the SCU manual gives no A-bus clock (SCU, DSP D0 bus 28 MHz, X/Y 14 MHz) |
| VDP1 mesh | pixels where x+y even are drawn (Overview) | x+y odd (DTS slide) | even: the VDP1 manual (XLSB XOR YLSB = 0) |
| Slave entry | SYS_SETSINT(0x164, ...) (ST-202 §4.3) | SETSINT(0x94, ...) in its own sample (§8.1) | open - check Programmer's Guide / boot ROM docs |
| 1st Read Address minimum | "> 60020000H + IP SIZE" (ST-040, typo) | System ID at 0x06002000 (same doc) | > 0x06002000 + IP SIZE |
| SCU indirect DMA table | read, write, count; end flag bit 31 of the last count (SCU manual v3, Jul 1994) | count, write, read; bit 31 of the last read address; table aligned to its size (ST-210 No.25, Oct 1994) | ST-210 (later) |
| SCU DMA status register 0x25FE007C | described in full (SCU manual v3) | "deleted" (ST-210 No.13: 0x25FE0070-7C) | don't rely on it |
| SCU DMA channels | "2 ch" (Overview Table 2.1) | 3 levels CPU + 1 DSP (Overview Table 3.2, DTS) | 3 levels (2 at once keep priority, ST-210 No.20) |
| VDP1 manual's first edition | 20 Feb 1994 (ST-013-R3 revision history) | 20 Mar 1994 (ST-13-SP1) | either; it is the version-1 chip edition |
| CLUT entry MSB for RGB | "If RGB code, MSB = 0" (VDP1 manual 5.2) | RGB codes have MSB 1 (everywhere else in the same manual) | MSB 1 |
| VDP1 jump mode 100b | "Jump Next" (DTS slide) | the pattern gives "Skip Next" | Skip Next |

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
  (sample code) - note discrepancy 0x164 vs 0x94 in the same doc.
- Boot ROM init of slave: VBR = 0x06000400, SP = 0x06001000, only FRT input capture interrupt enabled (0x64, level 1).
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

### VDP1 User's Manual ST-013-R3 (16 Jun 1994; rev 7.1 6 Dec 1993, 1st ed 20 Feb 1994 added EOS in FBCR, HSS and
### Pclp in PMOD)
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
