# Evolution 2 - the bridge between the documents and the console (from 9 Dec 2026)

**This file stays open until the Metal Slug X translation is finished** (owner, 9 Dec 2026). It does two things:

- It closes the gaps Evolution1 listed, reading as it goes, so a later session (or this one after its memory is
  summarised) works from the file, not from recall:
  1. the PDFs' figure and table pages, looked at as images (Evolution1 read them as extracted text; only the SCSP
     manual's figure pages and VDP2 Table 12.2 were viewed);
  2. the SBL library and sample source, read line by line (Evolution1 Part 9 checked it by machine);
  3. the GIF figures of the HTML sets;
  4. the Macintosh (HFS) half of the Developer Tool Kit CD;
  5. the bit layout of an SCSP DSP step.
- It **bridges the documents to what the port meets**: each time the work (Saturn_MetalSlugX) hits something the
  manuals get wrong, leave out or only hint at, it goes in "Where the documents are wrong or silent" below - the
  page, what it says or doesn't, what Ymir and the console showed, and the port note it came from. How much of the
  reading matters will only be known at the end; the section is what makes it usable before then.

## Where the documents are wrong or silent (found by the work)

| what | the documents | what happened | source |
|---|---|---|---|
| The AIP must start the program | ST-040 gives the IP layout and the 1st Read Address, but does not say the boot ROM only loads the 1st Read File and returns to the AIP | an AIP of one `rts` left the disc on the licence screen, in Ymir and on the owner's console (Fenrir via Pseudo Saturn Kai); the Tool Kit's sample IPs (SMPSYS) end with a call to 0x06004000 | MSX docs/03; `tools/disc/make_ip.py` |
| VBLANK cannot be waited on with the display off | VDP2 manual p.16: DISP must go 0 -> 1 inside the V-blank; p.22 TVSTAT VBLANK does not say it is meaningless while DISP = 0 | with DISP = 0 Ymir reads VBLANK = 1 throughout, so a wait for V-BLANK-IN hangs; SBL turns the display on from its V-BLANK-IN interrupt, which still comes | MSX docs/03; SBL `SCL_VBLV.C` |
| N0TPON = 1 shows pen 0 | VDP2 manual p.48: TPON 1 "invalidates the transparency code" - easy to read as "transparency on" | a text layer with BGON 0x0101 covered the whole picture (Ymir) | MSX docs/03 |
| Pre-clipping on small sprites | VDP1 manual p.83 (a figure page Evolution1 had as text only): Pclp = 0 costs up to 5 clocks a line; Pclp = 1 is faster when parts are inside the area | not yet measured: V3's CELLS NO PCLP row on the console will say how much | MSX docs/03, V3 |
| When to change VDP1's buffers and start drawing | VDP1 manual p.38-41 (Evolution1): FBCR right after V-BLANK-OUT (not from its first HBI to the next), the change at the next field; PTMR 01 starts at once | On the console (V7): FBCR after V-BLANK-OUT's second HBI and PTMR = 1 after the next V-BLANK-OUT - VDP1 stopped at the third command (COPR 8) and never ended; FBCR at V-BLANK-IN and PTMR = 1 at the next V-BLANK-IN - ends; 1-cycle mode with PTMR = 2 - ends. Ymir draws all three. Why the manual's timing fails is not known | MSX docs/03 (V5, V7) |
| A drawing still going on at VDP1's manual buffer change | VDP1 manual p.38-41 (Evolution1): FCM/FCT are not to be written from the first H-blank-in after V-BLANK-OUT to the next, so the change is made in that line, but the manual does not say when in it; p.52-53 (EDSR): CEF is reset at a change, and CEF/BEF "might not become 1" when the END fetch meets a change. Silent on a drawing the change catches | On the owner's console (12 Dec, msx_play_v6, SCREEN DIAGS on): the slave started the next drawing (PTMR = 1) at the end of the first H-blank after the V-BLANK-OUT interrupt, with a change pending, and the picture stood for good on the NEO GEO logo, light pictures one a field, the game and its music running. That drawing never ended, as V7's did (stopped at the clear polygon). Ymir changes at the last blank line's H-blank end and lets a drawing go on. Ymir with the change at the second H-blank-in and a drawing caught by it stopped (`ymir_vdp1_swap.patch`) stands v6 the same way. The fix: PTMR and FBCR at least ~4 lines (253 µs) after the poll that saw the interrupt (on the console from MSX v7 on) | MSX docs/32 |
| VDP1's drawing cost | The VDP1 manual: "1 pixel per 28 MHz clock" (drawing); nothing on a cost per line or per command | On the console (V7): about 1.5 µs (40 clocks) per sprite line plus 0.012 µs per pixel - 1,070 16x16 sprites 28.7 ms, the same area as 268 32x32 sprites 16.0 ms (the clear excluded); Pclp = 1 saves 10 %; a CPU writing VDP1 VRAM during a drawing slows it by 7 ms in 32. Ymir's VDP1 is 4-9 times too fast | MSX docs/03 (V7) |
| SR mask with SETUINT handlers | Evolution1 (Sega's SYS notes): the master's SR mask "may only be 0 or 15 with SETUINT handlers"; nothing in the SCU or SH-2 manuals says so | Ymir takes the interrupts at mask 1 too. On the console (21-pin Fenrir in 21-pin mode): mask 0 works, the sprite-draw-end interrupt 4 of 4 (V7). V3/V4's failures were run in the wrong Fenrir mode and do not count | MSX docs/03 (V3-V7) |
| The SCU DMA status registers | SCU manual pp.9, 47-48 describe DSTA in full; ST-210 No. 13 deletes 0x25FE0070-7C | DMA end taken from the level-0 DMA-end interrupt, as SBL's DMA library does | Evolution1 table; MSX V3 |
| VCNT's bits and when it is valid | VDP2 manual (Evolution1): VCNT 0x18000A, normal non-interlace VCT9-1 = V8-V0 (bit 0 invalid); the HV counters latched on an EXTEN read (EXLTEN 0) or the external signal; nothing on the values in the blank | Ymir returns the latch of the last EXTEN read (stale without one), VCNT not shifted, lines 237-262 of an NTSC field as VCNT + (0x200 - 263); the manual's shift and Ymir disagree. Not measured on the console. MSX times the blank with the slave's own FRT instead (the time since the last poll that saw the picture) | MSX docs/17 |
| The SH-2's DMA and the cache | SH7604 8.5.2-8.5.3 say it plainly (no snoop; purge the lines a DMA rewrote); ST-202 section 7 speaks only of the two CPUs; the CD block manual and the Tool Kit's samples are silent on the reader's side (SBL's GFS and Jo Engine purge for you) | stock Ymir's DMAC moves data with the CPU's cached accesses, so a DMA write updates a cached line and a missing purge never shows. On the owner's console a CD read over a buffer read before found stale bytes (MSX v3: the root directory walk ended at a stale 0). Ymir patched to write past the cache reproduces the console's stop | MSX docs/19; `tools/ymir/ymir_dma_cache.patch` |
| DRDY after a get-sector command | the CD block manual is not in this set; the Tool Kit's libraries and Jo Engine, libyaul clear DRDY themselves (Jo before 0x63, libyaul after 0x06), so their users never see it | the host must clear DRDY: a stale one let Metal Slug X's v4 read the root directory as zeros on the owner's console. Ymir raises DRDY with CMOK and has the data at once, so it never showed; with DRDY made later (a model, not a measurement) Ymir stops as the console did | MSX docs/20; `tools/ymir/ymir_drdy_late.patch` |
| The 4 MB RAM cart's refresh, and its contents in play | SCU manual p.72 (AREF, 0x25FE00B8): ARFEN turns the A-bus refresh on and ARWT sets its wait; Sega's set-up for the cart is AREF = 0x13 (Evolution1). Silent on how often the refresh comes and on what can hold it off (both CPUs and the DMAC on the A-bus) | The owner's cart (an Action Replay, 4 MB) changes bits by itself while a game runs: R-Type Leo saw bit 4 of 16-bit words changed in the same places each run, nothing written there (its docs/34), and 21 of its 4 KB blocks of graphics in 35 minutes (docs/39). Metal Slug X v7 read its program's data straight from the cart, checked in turn: four pages found changed in ~8 minutes (B 4 R 4), and the game stopped in the attract's two-player demo where Ymir and the PC go on. Since v8 the program's data is read from 1 KB copies in work RAM-L, each checked against its sum when it is copied (MSX `sat/blk.c`); the cart holds only a store and graphics | MSX docs/33 |
| CD audio on a disc with many tracks, played by track number | the CD block's play command takes a track number or a frame address; nothing in this set says an optical drive emulator may answer the two differently | Metal Slug X msx_play_v8, a 20-track image on the owner's Fenrir (21-pin mode): requests for tracks 2-13 played those tracks, requests for 14 and up played others from their start (19 -> 13, 14 -> 9, 16 -> 10), where Ymir played every track as the cue had it. Whether the Fenrir's table of contents or its seek by track is at fault was not found out. The port now carries every piece in one audio track and plays by frame address (track 2's start from the table of contents + the piece's offset); its options show what the drive reports. Not yet run on the console | Metal Slug X docs/34 |
| CD audio played again after a data read in play | the CD manuals read here give no time for a play command to sound after the pickup has been reading data; Ymir plays in the field the command is given | **Not measured. The entry of 12 Dec ("silent for 2 to 5 seconds after each such read", off the owner's videos of Metal Slug X msx_play_v10) is withdrawn, 13 Dec 2026:** a waveform search of those videos' sound, proven on the emulator's own recording and on the capture's boot sound, finds none of the disc's music in them at all (row below) - their silences are pauses between effects and say nothing of the audio's return. A disc that reads one sector in play and times the audio's return is still to be made. Until then: no data read in play where the music matters | Saturn_MetalSlugX docs/35 sections 8 and 13 |
| A cue sheet's `INDEX 00` line and the Fenrir (21-pin mode) | nothing in the manuals read here speaks of an image's cue sheet; Ymir reads `INDEX 00` / `INDEX 01` as meant | Metal Slug X msx_play_v9 to v13 (12-13 Dec 2026): the disc's music as one audio track, the cue sheet `TRACK 02 AUDIO / INDEX 00 11:36:68 / INDEX 01 11:38:68` (the 2 s pregap in the file). **The owner's console gave, on the disc's own DISC page, track 2 at frame address 222282 where the image has 52568, and the disc's end at 289782 for 168147** (49:23:57 and 64:23:57 for 11:40:68 and 37:21:72: a track 2 of 15:00:00 beyond the real disc's end). Every piece, played by frame address from that entry, was asked for past the end: **no music at all, in five kits**, found only from the sound of his videos (a waveform search: the capture's boot sound at r 0.99-1.00, no piece of the disc above the floor). msx_play_v8's cue sheet (`POSTGAP 00:02:00` after track 1, `PREGAP 00:02:00` and `INDEX 01` alone) had music on the same console. Where 222282 comes from was not found. **Until a console says otherwise: no `INDEX 00` in a cue sheet for this Fenrir; and a disc that plays by frame address shows the drive's table of contents on a page of its own and is looked at on the console before anything is built on it** | Saturn_MetalSlugX docs/35 section 13, docs/37 |
| The table of contents after the cue sheet is put right (Fenrir, 21-pin mode) | the CD block notes (Evolution1, line 1499) say only the tray's opening clears the table; nothing in the set says what an optical drive emulator hands over at a disc's start | Metal Slug X msx_play_v19 (13 Dec 2026), v8's cue sheet form again (no `INDEX 00`), 20 tracks: **the owner's DISC page gave TRACKS 01 TO 02, track 2 at 222282, end 289782 - v10's figures to the frame**; at the select the drive sought 222282 and stood (past the disc's end); by track number nothing (tracks 3-20 not in that table); v14's music by the image's own frame addresses silent (they lie in what that table calls data). Ymir's CD block, for its part, does not close the tray on a drive command (only from its user interface): `tools/ymir/ymir_tray_close.patch` there. v20 read the table again at start-up by opening the tray with the CD block's command (0x05) and closing it with an init: **on this Fenrir that loses the disc - the game stood at its loading and the console went back to the Fenrir's menu (14 Dec). Not a way to read the table again on an optical drive emulator**. After it Pseudo Saturn Kai read the disc in the drive: **"FENRIR LOADER", maker Ced2911, product CD0000001** - the 2-track table is most likely that loader disc's, which the CD block keeps when the game's image is put in its place (the game's own start: `is_cd_auth` 2, Pseudo Saturn Kai's jhl hack). v21 plays the pieces at that table's track 2 plus their distance from the disc's own track 2 (v18's one right piece came from there): **on the console the music is right (14 Dec)** - a game started this way addresses its CD audio from the loader's track 2, not by its own table | Saturn_MetalSlugX docs/43 |
| A track's entry in the table of contents against its `INDEX 01` (cue sheets without `INDEX 00`) | the CD manuals read here give the entry as the track's start; what an image reader does with a cue sheet's gaps is nobody's manual | Measured in Ymir (Metal Slug X docs/37: the disc's DISC page and the recorded sound, 13 Dec 2026), D the data track's sectors, `INDEX 01` at file sector D + 150: with `POSTGAP 00:02:00`, `PREGAP 00:02:00`, `INDEX 01` the entry is 150 + D + 150 and the disc's end 300 past the file's; with `INDEX 01` alone the entry is 150 + D; **in both the sound of `INDEX 01` is 150 sectors after the entry** (the 2 s before `INDEX 01` taken as the track's pregap); with `INDEX 00` at D the entry is `INDEX 01` itself. The owner's Fenrir with v8's cue sheet (the first form): every piece began 2 s early, by ear - the same reading. **So a piece played by frame address is counted from the entry + 150 when the cue sheet has no `INDEX 00`, and has silence before it in the file in any case** | Saturn_MetalSlugX docs/37 section 3 |
| The Fenrir's table of contents for a many-track image, and where it plays an address (21-pin mode) | the CD manuals read here give each entry as its track's start and a play by frame address as that address; nothing says an optical drive emulator may map one through the other | Metal Slug X v21-v24 (14 Dec 2026), a 20-track image, the DISC page: **each drive entry is the one before it plus the disc's own entry less 150** (2:51949 = the disc's; 3: 51949 + 52699 - 150 = 104498; 4: 157572; ... wrapping at 720000: 13: 90963), and the drive's end 522331. **An address is played through that table**: one in its entry n's span sounds the disc's track n that far in. The Mission 2 boss's piece at the disc's 121849 lies in the table's track 3 span: it sounded the disc's 52699 + (121849 - 104498) = 70050, track 08 at 59.3 s - the owner's video: track 08 from 59.4 s. Below the table's track 3 (104498) the span is track 2's, which is the disc's: every address there plays itself (tracks 2-13 right since v21). The same reading fits v8 (right until the entries wrapped) and v18 (the loader's 222282 sounded our track 2). **So on this Fenrir a disc that plays by frame address has one audio track** (v25: every piece in it, at the addresses it had). Also: the drive's answer to where it is playing (status, the frame address) lay outside the piece it was playing, every few seconds' read; the game takes its own count of the time then | Saturn_MetalSlugX docs/48 |
| One audio track again, after the running sum (Fenrir, 21-pin mode) | as the row above | Metal Slug X v25-v26 (14 Dec 2026) put every piece in one audio track to step round the running sum: **the DISC page showed the loader's table again (TRACKS 01 TO 02, track 2 at 222282) and no music played anywhere** - the v9-v17 result. So the row above holds only for images with many audio tracks, and an image for this Fenrir keeps many. v27: 19 audio tracks, track 2 long enough that every piece lies below the table's entry 3 (51949 + the disc's track 3 start - 150), where an address plays itself | Saturn_MetalSlugX docs/50 |

**Method for 1.** A page is "a figure page" if PyMuPDF finds 40 or more drawn path items on it or an image over
20,000 pt² (the "SEGA Confidential" watermark is a 287x450 image on alternate pages and does not count). That gives
VDP1 116 of 178 pages, its supplement 3/14, SCU 145/189, ST-210 10/14, Dual CPU 2/12, Overview 42/67, SMPC 85/118,
VDP2 372/440, Disc Format 18/43, DTS Training 268/268, Intro to Game Dev 4/40, Introduction Manual 1/10, PAL 1/4.
Each was rendered at 1.25x, two pages to an image, and read. Below, per manual: only what the images hold that the
extracted text (and so Evolution1) lost or got wrong. "Nothing new" is said when a manual's figures added nothing.

## 1. The PDFs' figures

### VDP1 User's Manual (ST-013-R3)

- p.4-11 (Table 1.1, Figs 1.2-1.9): the parts as Evolution1 has them. Fig 1.6: the "anti-aliasing" of distorted
  sprites and polygons copies the colour code into the pixel beside each diagonal step (both directions shown), so
  those pixels are written twice. Fig 1.7: a polygon is filled by lines, and a concave one shows the fill spilling
  past the edge between B and D.
- p.22-23, 34, 36-37: the frame-buffer pixel layouts, Tables 2.1/4.1/4.2 as Evolution1 has them. Table 4.1's "internal
  update period" column: TVMR - PTM as needed, VBE per field; FBCR - FCM/FCT per field, the rest at the buffer change;
  PTMR - 01 at once, 00/10 at the buffer change; EWDR/EWLR/EWRR - at the buffer change; ENDR - at once.
- **p.41 Table 4.3(a) (FBCR use, VBE = 0) holds a fact the text does not say**: in "manual mode (change)" (FCM = FCT =
  1) the field in which the change is pending shows the displayed buffer as **"Display and erase/write"** - the erase
  (EWDR over EWLR-EWRR) runs on the displayed buffer behind the beam in that field, so the buffer that becomes the draw
  buffer at the change is already erased. Then the next row ("Display" / "Draw", no setting) runs at "20 frames/sec"
  in the example. So a program using manual change gets its clear from the erase function and needs no clear polygon
  (if EWLR/EWRR cover the screen and EWDR is the clear colour). Footnotes: the setting is written right after V-BLANK-
  OUT; a change takes effect "from the first of the field"; going back to 1-cycle needs an erase specified in the field
  just before.
- p.42 Table 4.3(b) (the VBE timing chart): as Evolution1's erase-and-change sequence. Nothing new.
- p.70-86 (CMDCTRL, Table 6.1, jump modes, zoom points Figs 6.1-6.3, Dir Fig 6.4, CMDPMOD, HSS Fig 6.5, mesh Figs
  6.8-6.9, end codes): as Evolution1, plus:
  - **Pre-clipping (p.83, Fig 6.6)**: a drawing command is drawn as a group of lines; with Pclp = 0 VDP1 checks each
    line against the drawing area first, which costs "up to five CPU clock cycles for one line". For small parts
    whose points are mostly inside the drawing area that check is pure overhead: "When most of the picture is inside
    the drawing area ... greater efficiency is achieved when Pclp = 1". For large parts reaching far outside, Pclp = 0
    is faster. (Table: Pclp 0 = "pre-clipping with horizontal inversion", 1 = "no pre-clipping and no horizontal
    inversion" - the inversion meaning a line that starts outside is drawn from its inside end.) **So 16x16 sprites
    that are on screen should be drawn with Pclp = 1.** Evolution1 had the overhead (from the supplement) but not
    this advice. Pclp and HSS exist only on VDP1 version 1 (MODR bits 15-12 = 1); on version 0 they must be 0
    (supplement Table 3.1, pages 6-7, as Evolution1 has it).
- Supplement (ST-13-SP1) pages 6-7, Table 3.1: as Evolution1. Nothing new.
- VDP1 pages viewed: all 116 figure pages and the supplement's 3. Command-table layouts (Figs 5.5, 7.x, 8.x) were
  checked field by field against the M1 test disc's lists (tools/vdp1bench in Saturn_MetalSlugX): system clip XC/YC
  at +14/+16, local XA/YA at +0C/+0E, polygon PMOD with ECD = SPD = 1, sprite PMOD ECD = 1 / SPD = 0 (allowed; ECD =
  0 with SPD = 1 is the forbidden pair, p.87), Dir bit 4 = horizontal flip, CMDSIZE X/8 << 8 | Y.
  - End codes (p.86): with ECD = 0 a second end code (FH in 16 colours) ends the row and the rest is skipped; the end
    code then cannot be a colour. With HSS = 1 and reduction, use ECD = 1.
  - Mesh (p.85): drawn pixels are those with (X + Y) even; a 45-degree line starting on an odd point draws nothing.

### SCU Final Specifications: Precautions (ST-210) and Dual CPU User's Guide (ST-202)

- ST-210, all 10 figure/table pages (items No. 01-36, Table of No. 21's start factors, No. 25's indirect table): as
  Evolution1 has them, item by item. Nothing new.
- ST-202's two (cover, update history: v1.2 9 Dec 1994 corrected 0x28000000 to 0x21800000 in 6.1): nothing new.

### SCU User's Manual (ST-097-R5), pages 2-89 so far (registers, DMA, interrupts, A-bus; chapter 4 DSP begun)

- Figs 1.1-1.23, 2.1-2.22, 3.1-3.32, Tables 2.1-3.24: as Evolution1 has them. Checked against the M1 test disc's SCU
  use: D0R/D0W/D0C/D0AD/D0EN/D0MD offsets (Fig 1.7, 3.1-3.10), D0AD 0x101 = read +4 / write +2 for the B-bus (Fig
  3.6-3.8: the B-bus is 16 bits, so the write add counts in 2-byte units), factor 111 = start bit (Table 3.4), level-0
  DMA end = IST/IMS bit 11, vector 0x4B, level 5; sprite draw end = bit 13, 0x4D, level 2; V-BLANK-IN = bit 0, 0x40,
  level F (Table 2.1).
- Fig 3.12 (p.48) shows what the text only implies: a higher level started while a lower one runs **interrupts** the
  lower ("interrupted" state) until it ends; a lower one started while a higher runs **waits** ("standby").
- Timer 1 counts down at "7 MHz, about 1/4 the system clock" (p.31): a dot clock, so timer 1 values are in dots
  (ST-210 No. 31's limits 0x1AA for 320 px etc. are the dots in a line).
- **Sega's own DMA code agrees** (SBL DMA_SCU0.C / DMA_SCU1.C, read line by line): `DMA_ScuMemCopy` uses level 0,
  direct mode, read +4, write +2 for a B-bus destination (+4 otherwise), keep (no update), factor 7; it refuses work
  RAM-L (memcpy instead, ST-210 No. 04); `DMA_ScuSetPrm` writes DxR, DxW, DxC, DxAD, DxMD and `DMA_ScuStart` writes
  DxEN = GO | EN last, with interrupts masked, after hooking the DMA-end interrupt (SYS_SETUINT_NO_MACSAVE); its
  "busy" status comes from that interrupt (`dma_int_status`), not from the deleted status register.

### VDP2 User's Manual (ST-058-R2): the pages the M1 test disc uses (14-60, 76-79, 127-130, 175-176, 180-209)

- **p.16: TVMD's DISP must go from 0 to 1 inside the V-blank.** With DISP = 0 the whole frame is blank, so TVSTAT's
  VBLANK cannot be waited on to find the V-blank (Ymir reads it 1 throughout). SBL's SCL writes TVMD from its
  V-BLANK-IN interrupt (`SCL_VBLV.C` / the register flush in `SCL_FUNC.C`), and the interrupt still comes with the
  display off. Evolution1 did not have this.
- p.28: VRSIZE (0x180006) bit 15 VRAMSZ (0 = 4 Mbit) "must be set before data is written to VRAM"; bits 3-0 the
  VDP2 version (first = 0). SBL writes it in its register flush. Evolution1 lists the register but not the order.
- p.32-36, Figs 3.2-3.8, Tables 3.2-3.5: the cycle-pattern rules as Evolution1 and BootCamp docs/01 section 4 have
  them, plus: "be sure to set 'do not access' for the remaining access time"; in normal mode a pattern-name read at T0
  lets the character read be at T0-T2 or T4-T7 (Table 3.4); when VRAM is not split, the A1/B1 registers are ignored.
- p.45-46: in colour RAM mode 0, a write to the first half is also written to the second half; colour data must be
  written after CRMD is set.
- p.48-49 BGON, p.60 CHCTLA, p.76-79 PNCN, p.127-130 zoom and ZMCTL, p.175-176 BKTA (word address), p.188 SPCTL,
  p.201-202 sprite types (type 0 = PR 15-14, CC 13-11, DC 10-0, confirming Evolution1's from-memory note), p.209
  PRIS: as Evolution1 has them.

### Every raster image in the 14 PDFs (53 pages)

Most figures in these PDFs are vector drawings with their text extractable (Evolution1 read that text). The pages
whose content is a raster image - what text extraction cannot see at all - were found by PyMuPDF (any image over
15,000 pt² that is not the watermark or the Sonic logo): DTS Training 25, Overview 9, VDP1 7, SCSP 7, Disc Format 2,
SCU 2, SMPC 1; none in the other seven. All 53 were viewed.

- **DTS Training** (slides 2, 30, 40, 104, 132, 144, 146, 160-212, 236, 256, 258): title slide (Emiko Takahashi and
  Rudy Rugebregt for SOA DTS); rotation-mode and rotation-scroll illustrations; VDP1 textured-parts illustration;
  screenshots of the Macintosh tools - Sound Tool map editor (map entries: start, size, type Tone Bank / Sequence
  Bank / DSP Program / DSP Work, an "Auto Loader" box), waveform editor, effect options (resample, size/pitch shift,
  scale, LPF/HPF/BPF filter), EG screen (SOR/S1R/S2R/S1L/S3R/KRS, EGHOLD, LPSLNK, EGDIS), DSP ring buffer 8/16/32/64
  kword and coefficient tables, SMF convert, song collect, the 68000/Z80 assembler project and linker options
  (Motorola S / Intel HEX / binary), sound simulator, and the debugger's bus trace, software break, hex editor and
  register windows. The rest are "intentionally left blank" fillers. **Nothing that changes the hardware facts.**
- **Overview** (pp.3, 7, 19-21, 34, 36, 40, 46): the console drawing, the block diagram Fig 2.1 (CPU block: 2 SH-2,
  SCU, SMPC, RAM 2 MB, ROM 512 KB; video: VDP1 + RAM 1 MB, VDP2 + RAM 512 KB; sound: SCSP + 68EC000 + RAM 512 KB;
  subsystem: SH-1, ROM 64 KB, RAM 512 KB, optional MPEG with 2 x 512 KB), sprite/scaled/distorted/polygon
  illustrations, windows, priority, line colour screen, shadow, reverb, MPEG window. As Evolution1.
- **SCU** pp.160-161: the full SCU register bit map (rotated). Every bit name matches Evolution1's register notes.
- **Disc Format** pp.14, 20: Fig 3.1 (system area LSN 0 = FAD 150; volume descriptors from LSN 16; then root directory,
  path table, files; the system area, volume descriptors, root and path table must be on the mode 1 track) and Table
  3.6 (ISO 9660 directory record). As Evolution1.
- **SMPC** p.4: the standard pad drawing. VDP1 and SCSP raster pages: seen with their manuals above / in Evolution1.

**So for the 14 PDFs, item 1 of Evolution1's list is closed**: every figure page of VDP1 (116) and its supplement (3),
ST-210 (10), ST-202 (2), SCU 2-89 and 160-161, the VDP2 pages the test disc uses, SMPC 2-20, and every raster page,
viewed. What remains of item 1 is the vector-figure pages of SCU chapter 4 (DSP, pp.90-189), SMPC 21-118, SCSP
(Evolution1 viewed those), VDP2 outside the pages above, Disc Format and Overview - their text was read by Evolution1,
the drawings themselves not yet looked at. They are next.
