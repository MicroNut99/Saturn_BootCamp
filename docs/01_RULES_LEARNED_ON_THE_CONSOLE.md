# 01 - Rules learned on the console (R-Type Leo Saturn)

What [R-Type Leo Saturn](https://github.com/MicroNut99/SegaSaturn-RType-Leo) found, 3-9 Dec 2026. That port runs
Irem's arcade game as software on a Saturn. A translated V33 program runs on the master SH-2. The slave SH-2 turns the
arcade board's video state into VDP1 sprites and VDP2 planes. The sound is CD audio plus SCSP effects. The 4 MB RAM
cart is used as a store. It was tested on the owner's consoles, V12 to V30:

- a Saturn with a Fenrir, 20-pin;
- a Saturn with a Fenrir, 21-pin;
- the 4 MB cart: an Action Replay with Pseudo Saturn Kai;
- a SAROO, through other players' photographs and fixes.

Each rule names the R-Type Leo note (`docs/NN` there) it comes from. It also says whether it was **measured on the
console**, **taken from Sega's manuals**, or **inferred**. A rule that rests only on an emulator run says so.

## 1. Testing: what an emulator run is worth

- **The PC proves the code, the emulator filters it, the console decides.** Every fault in sections 3-6 first showed
  on the console, after a clean run in Ymir.
- **Ymir out of the box is too fast.** It charges ~2 cycles for any cache miss. The console model
  ([README](../README.md#the-console-model-in-ymir): `ymir_fetch.patch` + `YMIR_T`) came within 5-14 % on timing
  discs (docs/09-10).
- **The model is still optimistic where both CPUs use the bus at once.** Ymir does not count one CPU waiting for the
  other (Dual CPU User's Guide, ST-202). Measured: the slave's VDP upload took 44-56 k cycles on the console against
  22-24 k in the model (docs/46).
- **Some faults Ymir never draws.** Colour RAM written outside the blank (section 4) shows as dots on the console, never
  in Ymir. A colour bar on the last boss, seen on the console, was never reproduced in Ymir (docs/46).
- **Test the slow paths, not only the fast ones:**
  - leave a menu after more than 3 s (docs/36: a watchdog's clock was not reset when the menu closed);
  - start the game on two frames next to each other (docs/40: one start frame took code no test had run);
  - run the attract mode for minutes with no input (docs/29).
- **Keep the build's inputs off the container.** R-Type Leo lost its build workspace (coverage, packs, lists) with a
  cloud container. Rebuilding it from the shipped disc took a night, and the result is equal in structure but not byte
  for byte (docs/52, 56). Back up everything a build needs that is not in git.

## 2. Memory and speed (measured on the console)

| | a cache line read on a miss | source |
|---|---|---|
| WORK RAM-H (0x06000000) | ~10-13 cycles | docs/09, a timing disc on the console |
| WORK RAM-L (0x00200000) | ~60-63 cycles | docs/09 |
| 4 MB RAM cart (0x02400000) | ~107-110 cycles | docs/09 |

Hits and writes cost ~9-11 cycles everywhere. Sega's FAQ (Developer Tool Kit CD, 1997) gives 7 and 56 clocks for a
miss in RAM-H and RAM-L, and ~25 clocks for a word from the cart at its 3-wait setting.

- **A frame in the 320-pixel modes is ~447,000 SH-2 cycles** (26.85 MHz), measured by the FRT (docs/07).
- **Run code from WORK RAM-H.** The same translated game needed 2.5-3.4 times Ymir's stock cycles on the console. Most
  of the difference was code and data in RAM-L and the cart (docs/08-10).
- **Do not run code from the cart** (measured, docs/34). With 1.4 MB of code in the Action Replay cart, the game stopped
  twice:
  - single bits had changed: bit 4 of 16-bit words, in the same cart blocks each run, with no write to the cart after
    the load;
  - the cause was not found: lost cells or bad reads, perhaps the refresh starved by both CPUs on the bus.

  After the code left the cart (V16), the game played through (docs/36).
- **Treat the cart as a store you check** (docs/35, docs/39, docs/45):
  - sums on every piece kept there;
  - a piece copied into work RAM before it is used;
  - a bad piece read again from the disc.

  In play, 21 of the cart's 4 KB blocks of graphics changed in 35 minutes (docs/39). The game showed nothing wrong:
  games keep graphics there, and a wrong bit in a picture goes unseen.
- **Never read the cart while the CD is read.** Sega's FAQ: "program so that reads from the CD and reads from the
  cartridge do not overlap". R-Type Leo keeps them apart with a lock (`pgs.c`, docs/35).

## 3. The two SH-2s (from the manuals; broken before V15, docs/33)

- **One writer per shared word**, writing through the cache: a write always reaches memory (SH7604 8.4.2). **The other
  CPU reads it past the cache** (the cache-through address). A write past the cache does not update the writer's own
  cached copy (SH7604 8.4.3, 8.5.3; ST-202 §7).
- **Purge the whole cache with the cache off**: CE = 0, then CP (SH7604 8.4.6, 8.5.5).
- **Purge the destination after every DMA into a cached address** (SH7604 8.5.2: "when a DMA transfer is performed to
  the cache area, cache lines corresponding to the rewritten address area must be purged"). The DMAC writes memory, not
  the cache: a buffer read through the cache before keeps its old lines. **Ymir hides it** - its DMA writes through the
  CPU's cache. Metal Slug X's first console test stopped there (its docs/19: the CD's root directory read over the
  volume descriptor's cached lines); `tools/ymir/ymir_dma_cache.patch` in that repository makes Ymir do as the console.
- **Before RTE, after clearing an interrupt's source**, read the device once and run an instruction (SH7604 5.7). The
  SCU's mask written as a handler's last act broke this.
- **If each CPU watches the other** (no frame for N seconds = a report), **reset both clocks during a long, legitimate
  pause**, such as a menu or a disc read (docs/36).

## 4. VDP1 and VDP2

- **VDP2 VRAM in two banks, CPU access during display** (VDP2 manual 3.3, figures 3.7-3.8): the CPU's slot must be in
  **both** banks' cycle-pattern registers. The slot before the first CPU slot must be "no access" in both. R-Type Leo's
  working set, A0 / A1 / B0 / B1 (docs/33):

  ```
  4567 FEEE   FFFF FEEE   0123 FEEE   FFFF FEEE
  ```

- **Write colour RAM only inside the vertical blank** (measured, docs/36). Writes outside it showed as dots on the
  picture's first two lines on the console, and never in Ymir. Write only changed colours, and watch VCNT.
- **Never rewrite the VDP1 command list VDP1 is drawing** (measured, docs/32). Doing it made sprites vanish for single
  frames. Keep two lists: build the next one while VDP1 draws the other, then switch with one word.
- **Budget the upload for the console, not the model** (docs/46). The slave's VRAM and colour upload ran past the blank
  on the console in most pictures, at twice the model's time.
- **An RGB sprite pixel takes sprite priority register 0** (docs/46). An overlay drawn in RGB sprites (diagnostics,
  menus) needs register 0 high enough to sit over every plane.

## 5. SMPC, SCU, A-bus

- **No SMPC command within 300 µs of V-BLANK-IN** (SMPC manual 2.2). Issue INTBACK from the V-BLANK-OUT interrupt, as
  SBL's `manper.txt` does (docs/33). Jo Engine issued it from V-BLANK-IN.
- **Write the A-bus set registers after an A-bus read has ended** (SCU Precautions ST-210, No. 11). Read the cart once
  first.
- **The 4 MB RAM cart, as Sega gives it:** write 1 to 0x257EFFFE, then ASR0 (0x25FE00B0) = 0x23301FF0, AREF
  (0x25FE00B8) = 0x13. **Except on SAROO** (section 7).
- **Clear the CD block's DRDY before each "get sector data" (0x61 / 0x63), then wait for it.** The CD block raises
  DRDY when the data is at the port and never clears it itself; a DRDY left from the read before lets the transfer
  start at once, before the sector is there. On the owner's console that read zeros (Metal Slug X's v4, its docs/20).
  Jo Engine and libyaul clear it; **Ymir hides it** (DRDY with CMOK, the data at once) - Metal Slug X's
  `tools/ymir/ymir_drdy_late.patch` makes it later.
- **Loading the cart: keep the CD block's DMA path that works.**
  - Up to V30, the disc's files went straight into the cart: Jo Engine's reader DMAs from the CD block's port. That
    path worked on the Fenrir with the Action Replay cart, checked by sums after the load.
  - V31-V33 read each file into work RAM, copied it into the cart by the CPU and read it back. They stopped at the load
    on the console (`NO COLD.BIN`), and ran in Ymir. Why is not known (docs/50, 52).

## 6. Sound

- **CD audio reaches the speakers through the SCSP** (its EXTS input and mixer). If the SCSP's sample clock is wrong,
  the CD audio is wrong too.
- **Once, on one console run, the SCSP's sample clock ran at about 1/7.8 speed and sinking.** Every effect played at an
  eighth of its pitch, and the CD audio was ruined (measured from a capture, docs/38). The sound code was byte for byte
  the run before's. After a power cycle it was gone and never came back. The cause is not found.
  - The manuals put the sound clock on a PLL; one forum post says it comes from the CD unit's clock. With an ODE that
    is the ODE's, but that is an inference.
  - R-Type Leo V19 measured the clock with the SCSP's timer A at the load, so such a run says so.

## 7. Booting on optical drive emulators and SAROO

**Fenrir, DirectBoot** (its launch choice A, which skips the BIOS; docs/52-54):
- The same disc DirectBoots on the 20-pin Fenrir and never starts on the 21-pin one. The 21-pin unit stops at its
  LOADING screen ("...failed at retry").
- A 612-byte first file that turns the screen blue at its first instruction never showed blue. The Fenrir's loader
  never hands over, so nothing on the disc can reach it.
- Launch choices Z (full boot) and C (boot the cartridge) work on that unit.
- Header fields Jo Engine leaves unlike commercial discs (none of them shown to matter): maker "JO-ENGINE", the product
  number blank, the 1st read size 0. A product number (V35) did not help.

**Pseudo Saturn Kai** (on the Action Replay) sits in the cart slot as the 4 MB cart. The console boots it first; it
then boots the Fenrir's menu, or the disc through the BIOS.

**SAROO** (an ODE in the cart slot; github.com/tpunix/SAROO):
- One FPGA answers for both the CD block and the RAM cart.
- Its own program at 0x02000000 (CS0) replaces the BIOS's backup library.
- **It sets ASR0 to 0x38803880, and Sega's 0x23301FF0 breaks it** (docs/51, 57):
  - with 0x23301FF0, the cart kept bad data (56 of 64 KB blocks wrong after the load);
  - SAROO's own save code crashed with an address error at 0x0200xxxx.
- SAROO's firmware patches that write out of the cart games it knows. A SAROO user's fix for R-Type Leo V30 did the
  same: in `SAROO/saroocfg.txt`, `M_605DB42=0009`, an SH-2 NOP over the ASR0 store.
- **Detect SAROO before writing ASR0:**
  1. the BIOS's backup library pointer at 0x06000358 is 0x02xxxxxx (SAROO's program);
  2. **and** SAROO's ID register at 0x25807000 reads 0x5253 ("SR").

  Check the pointer first, so other consoles never make the CS2 read. On SAROO, leave ASR0 alone; elsewhere write
  Sega's value. This is R-Type Leo V39 (`main.c jo_main`); not yet run on SAROO at the time of writing.

## 8. Saving

- **The BIOS's backup library runs on the master and uses the SMPC**, so a save takes the master away from the game for
  a while (docs/21). Do it where a pause is not seen: R-Type Leo saves after BEST PILOTS and from the options menu.
- **On SAROO the backup library is SAROO's**, with the saves on its SD card. A crash inside 0x02000000 during a save is
  a SAROO-side fault, made worse by the wrong A-bus timing (section 7).
