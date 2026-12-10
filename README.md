# Saturn BootCamp

The **Sega Saturn** counterpart of [CD32X BootCamp](https://github.com/MicroNut99/CD32X-BootCamp): one place
to learn how a Saturn disc boots, how its two SH-2s, SCU, VDP1, VDP2 and sound system work together, and
eventually to build and boot **your own game from a CD-R**.

It grows out of **[R-Type Leo Saturn](https://github.com/MicroNut99/SegaSaturn-RType-Leo)**, where the rules, the emulator
set-up and the console's measured costs below were worked out, as CD32X BootCamp grew out of OpenLara CD32X.

> **Where it stands:** so far this repository holds Sega's own Saturn manuals (listed under
> [Documents](#documents)). There's no boot stack, example game or build script yet. The sections below
> marked *planned* follow the layout of CD32X BootCamp and fill in as the kit grows.

What the finished kit is meant to give you, as CD32X BootCamp does for the Sega CD + 32X:

- a boot disc layout (IP, security code, area codes, first read file) that builds from a script;
- a small example game that shows the pad, VDP1 sprites, a VDP2 background, a file loaded from the CD,
  CD audio and a save in the backup RAM;
- the rules learned on the console, written down, so a new game doesn't have to find them again.

> **For an AI working here:** read [Evolution1.md](Evolution1.md) first - the record of the first full reading of
> this repository, what each document says, where they disagree, and why every one of them matters to a game here.

## What you need

| | |
|---|---|
| Console | Sega Saturn (NTSC or PAL), and a way to boot a CD-R or a disc image on it. The owner's: a Saturn with a **Fenrir** (optical drive emulator) and the **4 MB RAM cart** |
| Toolchain | an `sh-elf` GCC for the two SH-2s, with **[libyaul](https://github.com/yaul-org/libyaul)** or **[Jo Engine](https://github.com/johannes-fetz/joengine)**, both allowed (R-Type Leo Saturn's rule 5) |
| Host | Linux or WSL, `make`, Python 3 |
| Emulator | **[Ymir](https://github.com/ymir-emu/Ymir)** for every emulator run (R-Type Leo Saturn's rule 7), built as a library with its SH-2 cache emulation on, plus the **console model** ([below](#the-console-model-in-ymir)). **MAME 0.264** is the reference for what the game should show (rule 2). A pass in an emulator never counts as a pass on the console |
| Burning | a CD-R and a burner that writes `.cue/.bin` (data + audio) |

## How to build

*Planned.* The aim is the same one-line build as CD32X BootCamp:

```
bash build.sh            # hello/ -> disc/BootCamp.cue + .bin, ready to burn
```

## How it boots, in one picture

From Sega's *Disc Format Standards Specification Sheet* (ST-040-R4, §4):

```
Power on ─► Saturn boot ROM
   ├─► reads the IP (Initial Program) from the start of the disc's system area
   │     the IP: System ID (0x100 bytes: title, product number, version, stack and 1st read settings)
   │             + Security Code (0xD00 bytes, Sega's SYS_SEC.OBJ, used unchanged)
   │             + Area Code Group (SYS_AREJ / AREU / AREE / ARET ...: which regions may boot it)
   │             + Application Initial Program (AIP: your start-up code, the file system ...)
   ├─► checks the System ID, the security code and the area codes; shows the SEGA SATURN logo
   ├─► while the logo shows (2 to 3.5 s): loads the 1st Read File (file identifier 2) into work RAM
   │     at the 1st Read Address - loaded, not started
   └─► runs the AIP on the master SH-2; from here the game is in control
```

The figures that matter when you build the IP (System ID fields, same document):

| Field | Offset | Rule |
|---|---|---|
| IP SIZE | 0xE0 | 0x1000 to 0x8000 bytes, a multiple of 4 |
| STACK-M | 0xE8 | master SH-2 stack; 0 means 0x06001000-0x06001FFF |
| STACK-S | 0xEC | slave SH-2 stack; 0 means 0x06000D00-0x06000FFF |
| 1st READ ADDRESS | 0xF0 | where the 1st Read File goes; 0 means don't load one |
| 1st READ SIZE | 0xF4 | ignored for CDs |

Sega's sample IP starts its System ID at 0x06002000.

## The machine, in one table

From Sega's *Saturn Overview Manual* (ST-103) and *Introduction to Saturn Game Development* (1994):

| Part | What it is |
|---|---|
| 2 × Hitachi SH-2 | 32-bit RISC, 28.6 MHz (26.8 MHz in the other clock mode), master and slave on **one bus** |
| SCU | System Control Unit: owns the A-bus, B-bus and CPU bus, DMA controller, and a DSP |
| VDP1 | sprites and polygons, drawn into two frame buffers (2 Mbit each) |
| VDP2 | up to five background planes, scroll and rotation, and the colour RAM |
| SCSP + 68EC000 | sound: Yamaha's sound processor with its effects DSP, driven by a 68EC000 at 11.3 MHz |
| CD block | its own Hitachi SH-1 at 20 MHz and a 4 Mbit (512 KB) buffer |
| SMPC | resets, the pads and other peripherals, the battery-backed clock |
| RAM | 32 Mbit in all: 16 Mbit (2 MB) work RAM for the CPUs, 4 Mbit (512 KB) for sound, 12 Mbit for video |

The April 1994 *Introduction to Saturn Game Development* gives 1.5 MB of work RAM; the later overview's
16 Mbit is the figure to use.

## The console model in Ymir

Out of the box, Ymir charges about 2 cycles for a cache miss anywhere and nothing for an instruction fetch, so code
runs far faster in it than on a Saturn. R-Type Leo Saturn measured the console and made Ymir charge the same
([docs/09](https://github.com/MicroNut99/SegaSaturn-RType-Leo/blob/main/docs/09_WHERE_THINGS_LIVE.md),
[docs/10](https://github.com/MicroNut99/SegaSaturn-RType-Leo/blob/main/docs/10_A_CONSOLE_MODEL.md)):

- **[`tools/ymir/ymir_fetch.patch`](https://github.com/MicroNut99/SegaSaturn-RType-Leo/blob/main/tools/ymir/ymir_fetch.patch)**
  (on Ymir `166a7fd`): an instruction fetch that misses the cache, or reads through it, costs the region's access
  time, as a data read does.
- **`YMIR_T`**, each region's read and write time, from the console's own memory test:

  ```
  YMIR_T="6000000-7ffffff:9:1,200000-3fffff:59:1,2000000-4ffffff:106:1"
  ```

  With it, the test gives the console's figures: a cache miss costs about **13 cycles from the high work RAM, 63 from
  the low work RAM and 110 from the cart**.
- `tools/ymir/ymir_run` runs a disc this way, and `tools/ymir/bench_run.sh` runs a timing disc and prints its screen.

On the console's timing discs the model came within 5-14 % of the console.

## Booting a game with Jo Engine

**[docs/02](docs/02_BOOTING_A_GAME_WITH_JO_ENGINE.md)**: how R-Type Leo Saturn uses Jo Engine for the build, the disc and
the start-up (`jo_main` step by step: the cart, SAROO's check, the files by Jo's DMA read, the slave, the hand-over
to the game), and what to keep from it.

## Rules learned on the console

**[docs/01](docs/01_RULES_LEARNED_ON_THE_CONSOLE.md)**: what R-Type Leo Saturn found on real consoles (Fenrir 20-pin and
21-pin, the Action Replay 4 MB cart with Pseudo Saturn Kai, SAROO). The short form:

- **No code in the RAM cart**: on the console its contents changed bit by bit while code ran from it. Keep it as a
  store with sums and a way to read a piece again from the disc. Never read it while the CD is read.
- **A cache miss costs ~10 cycles in WORK RAM-H, ~60 in RAM-L, ~107 in the cart**, and a 320-pixel frame is ~447,000
  cycles.
- **Colour RAM only inside the blank** (dots on the console, none in Ymir). **Two VDP1 lists**, never the one being
  drawn. **VDP2's CPU slots in both banks' cycle registers.**
- **SMPC INTBACK from V-BLANK-OUT.** The A-bus registers written after an A-bus read.
- **One writer per shared word**; the other CPU reads past the cache.
- **SAROO: do not write ASR0 = 0x23301FF0.** Detect it by 0x06000358 = 0x02xxxxxx, then 0x25807000 = 0x5253.
- **Fenrir DirectBoot** may never hand over to a disc on some units; launch through the BIOS (Z or C) there.

## Rules from the manuals

These come straight from Sega's documents in this repository.

- **The two SH-2s share every external device.** When both reach for the bus at once, one waits
  (*Dual CPU User's Guide*, ST-202, §1).
- **The caches don't snoop.** Data passed between the CPUs must be read through the cache-through
  addresses, or after invalidating the cache lines (ST-202, §7).
- **The CPUs signal each other through their FRT input capture.** Write any 16-bit value to `0x21000000`
  to signal the slave, or to `0x21800000` to signal the master. Take it as an interrupt (vector 0x64) or
  poll the flag with that interrupt off (ST-202, §5-6).
- **A change of system clock resets the slave SH-2.** Restart it with the SMPC's SSH_ON command (ST-202).
- **PAL runs at 5/6 of NTSC's frame rate.** Read VDP2's TVSTAT (`0x25F80004`, bit 0: 1 = PAL) and either
  scale speeds by 1.2 or run the game logic twice on every fifth frame (*Developing PAL Compatible
  Software on the Sega Saturn*).

## The folders

| Folder | What | Do you edit it? |
|---|---|---|
| *(top level)* | Sega's Saturn manuals, as PDFs | No |
| `stack/` | *planned:* the IP (System ID, security and area codes) and the start-up code for both SH-2s | No |
| `hello/` | *planned:* the example game | Copy it and make it yours |
| `tools/` | *planned:* building the IP and the disc image | No |
| `docs/` | the rules learned on the console ([01](docs/01_RULES_LEARNED_ON_THE_CONSOLE.md)); booting a game with Jo Engine, as R-Type Leo Saturn does ([02](docs/02_BOOTING_A_GAME_WITH_JO_ENGINE.md)); *planned:* memory maps | Read it |
| `build.sh` | *planned:* builds the game and the disc | `GAME=yourfolder` |

## Documents

Sega's manuals, by subject. The document numbers and dates are Sega's.

| Subject | Document | Pages |
|---|---|---|
| **Start here** | [Saturn Introduction Manual](<Saturn Introduction Manual - [ST-155-062094].pdf>) (ST-155, June 1994) | 10 |
| | [Introduction to Saturn Game Development](<Introduction to Saturn Game Development - [1994-04-13].pdf>) (April 1994) | 40 |
| | [Saturn Overview Manual](<Saturn Overview Manual (temporary version 1) - [ST-103-R1-040194].pdf>), temporary version 1 (ST-103, April 1994) | 67 |
| | [Developer Technical Support Saturn Training](<Developer Technical Support Saturn Training - Ver 1.1 [1994-05-19].pdf>), ver 1.1 (May 1994) | 268 |
| **Booting a disc** | [Disc Format Standards Specification Sheet](<Disc Format Standards Specification Sheet - Ver 1.0 [ST-040-R4-051795].pdf>), ver 1.0 (ST-040, May 1995): the system area, the IP, the security and area codes, the 1st Read File | 43 |
| **The two SH-2s** | [Sega Saturn Dual CPU User's Guide](<Sega Saturn Dual CPU User's Guide - [ST-202-R1-120994].pdf>) (ST-202, Dec 1994): sharing the bus, signalling, caches | 12 |
| **SCU** | [SCU User's Manual](<SCU User's Manual - Third version [ST-097-R5-072694].pdf>), third version (ST-097, July 1994): buses, DMA, DSP, interrupts | 189 |
| | [Saturn SCU Final Specifications - Precautions](<Saturn SCU Final Specifications - Precautions (Version 1) [ST-210-110194].pdf>), version 1 (ST-210, Nov 1994) | 14 |
| **Graphics** | [VDP1 User's Manual](<VDP1 User's Manual - [ST-013-R3-061694].pdf>) (ST-013, June 1994): sprites, polygons, frame buffers | 178 |
| | [VDP1 User's Manual Supplement](<VDP1 User's Manual Supplement - [ST-013-SP1-052794].pdf>) (ST-013-SP1, May 1994) | 14 |
| | [VDP2 User's Manual](<VDP2 User's Manual - Ver 1.1 [ST-058-R2-060194].pdf>), ver 1.1 (ST-058, June 1994): backgrounds, rotation, colour, priority | 440 |
| **Sound** | [Saturn SCSP User's Manual](<Saturn SCSP User's Manual - [ST-077-R2-052594].pdf>) (ST-077, May 1994) | 119 |
| **System, pads** | [SMPC User's Manual](<SMPC User's Manual - [ST-169-R1-072694].pdf>) (ST-169, July 1994): resets, peripherals, the clock | 118 |
| **Regions** | [Developing PAL Compatible Software on the Sega Saturn](<Developing PAL Compatible Software on the Sega Saturn.pdf>) | 4 |

Two archives, as the owner has them:

| Archive | What is in it |
|---|---|
| [hyousi_tutorial.zip](hyousi_tutorial.zip) (46 MB, 5,048 files) | Sega's developer documents as HTML, in English (the "SSDDV1R1E" set: open `hyousi.htm`): Hardware Manual vol. 1 (`a/`: overview, SCSP, SMPC, SCU) and vol. 2 (`b/`: VDP1, VDP2), the Programmer's Guide (`c/`), the sound tools (`d/`), the SGL tutorial (`tutorial/`) and the SGL reference (`refe/`) |
| `SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z` in three parts, [.001](<SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z.001>), [.002](<SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z.002>), [.003](<SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z.003>) (199 MB) | Sega's Developer Tool Kit CD of 25 Aug 1997 as a disc image (`.cue` + two `.bin` tracks): the SBL and SGL libraries with their samples and manuals, the tools, and the developer documents and FAQ as HTML in Japanese (`segahtml/`) |

GitHub takes no file over 100 MB, so the Tool Kit's `.7z` is cut into three plain pieces. Join them before opening
(7-Zip opens `.7z.001` and finds the rest by itself):

```
cat "SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z."00? > "SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z"
md5sum "SegaSaturn - Developer Tool Kit - [L21-1000] (1997-08-25).7z"     # a69540b49cddd952d562cf85f22e218e
```

Windows: `copy /b "...7z.001"+"...7z.002"+"...7z.003" "...7z"`.

Several of these are 1994 drafts ("temporary version", "third version"). Where two of them disagree, the
later one wins, and the disagreement belongs in a note here.

## Status

| What | Status |
|---|---|
| Manuals | 14 Sega documents, in the top folder |
| Boot stack, example game, build | Not started |
| Emulators | Ymir with the console model for testing, MAME 0.264 as the reference for the picture. The patch, the run tools and the measurements are in [R-Type Leo Saturn](https://github.com/MicroNut99/SegaSaturn-RType-Leo) (`tools/ymir/`, docs/09-10) |
| Console tests | None of this kit's own yet; R-Type Leo Saturn's (V12-V39, Fenrir 20/21-pin, SAROO) are in [docs/01](docs/01_RULES_LEARNED_ON_THE_CONSOLE.md) |

## Credits

- **Sega:** the Saturn manuals in this repository.
- **[Ymir](https://github.com/ymir-emu/Ymir):** the Saturn emulator the tests run on.
- **MicroNut99:** R-Type Leo Saturn, where this kit's rules and console measurements come from; CD32X BootCamp,
  whose layout it follows; and this repository.

No game data, BIOS or disc images are included. Sega and Sega Saturn are Sega's trademarks; this
project is not affiliated with Sega.
