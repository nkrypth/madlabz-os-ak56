# MADLABZ OS 2.15 for Akai S5000/S6000

MADLABZ OS 2.15 is a drop-in replacement OS with 50+ stability improvements and bug fixes. The OS is fully compatible with stock 2.14. Nothing that affects the sound engine, timing or playback was changed in this release. SysEx dumps all completed round-trip with a stock 2.14 machine. The 30-year-old quirks are still left intact.

To report issues go to [GitHub Issues](../../issues).

---

![MADLABZ OS 2.15 for Akai S5000/S6000](assets/Madlabz_ak56.jpg)

---

## AI Disclaimer

If you doesn't want to touch anything created with AI with a 10 foot pole then you may skip this project. AI was used to assist with reverse engineering the code. However, all architecture decisions were mine. If there are bugs in the code then it's on me because I didn't test it enough. 

---

## Download & Updating your hardware sampler

Disk images are published in [Releases](../../releases) page:

| Madlabz OS diska image   | File Type      |
| ------------------------ | -------------- |
| ak56-madlabz-os-2.15.img | RAW Disk Image |
| ak56-madlabz-os-2.15.hfe | HxC Disk Image |

Use Gotek or a standard PC 1.44MB Floppy disk to write the disk image. Windows user might try `WinImage` or `RawWrite` (or similar software), while Linux/Mac users can simply use `dd` to write disk. The OS update procedure is identical to stock. Simply insert the OS update disk and power on your Akai sampler. After few seconds you should see the familiar boot screen. 

Optionally you can write the new OS to the flashrom. To return to stock firmware you simply insert disk with stock OS and follow the same procedure.

---

## What's fixed

Grouped by what you'd be doing when the old OS could misbehave. **Each line is one fix** —
the effect is in plain terms and the name in parentheses is the internal handle, so you can
strike any individual line if you want to trim the set. Nothing here touches the sound
engine, timing or playback, and files/SysEx still round-trip with stock 2.14.

### 1 · Importing files from other samplers — E-mu EIII/EIV, Roland, Akai S1000/S3000, AKP *(14 fixes)*
Reading another machine's or an old library disk was where the OS was most fragile: a truncated or foreign file could crash outright or load garbage. 

- **Foreign program with no keygroups no longer crashes the machine** — it used to write into system memory corrupting the machine state
- **E-mu banks with a corrupt or unterminated table no longer read past the file** — stops wrong sample/program counts and garbage positions.
- **Half-failed E-mu stereo load is no longer silently reported as OK**, and an empty header no longer sizes memory off a stale value.
- **E-mu fine-tuning imports at the right pitch** — extreme fine-tune values used to wrap to the wrong semitone/direction.
- **Corrupt Akai file name now skips decoding bad characters** — the file still appears and loads correctly
- **Failed sample-header read no longer uses up a file slot** — no longer exhausting the 128-file table.

### 2 · File storage, disk operations *(15 fixes)*
- **Bad SCSI command during SAVE should no longer HALT the machine** A filesystem bug could freeze **SAVE SAMPLE** on certain cards/drives and leave the card scrambled.
- **Failing drive or volume scan no longer spins forever** at start-up or on media insert.
- **Writing to a full root directory correctly shows a disk error instead of success**
- **Failed file-open reports a clean error instead of crashing**
- **Fixed stale byte used on Read error on a CD-ROM or a DOS directory** — cosmetic
- **Fixed directory cache overflow** that could potentially cause a crash when deleting or renaming a MULTI on disk
- **Formatting clears the whole FAT** — certain disk sizes used to leave a few stale bytes in the last entry.
- **Foreign FAT32 / MO disks report their free space correctly** instead of reading past the sector.
- **Long filename over a disk-API request no longer overruns its buffer.**
- **Saving a stereo sample to floppy no longer fails with a bogus copy error.**
- **Unusual SCSI transfers and a USB open with no file now return a defined result** instead of a leftover value.

### 3 · Sample & wave editing *(7 fixes)*
- **NORMALISE on a silent/empty sample is safe** — previously it would trigger divide-by-zero into the error screen
- **Assigning a sample to a zone no longer reports a false "out of memory."**
- **Joining an L/R pair with the sample in a keygroup's last zone no longer corrupts the memory** 
- **The sample loop-lock no longer throws a spurious disk-error page** on a second change.
- **LOAD SAMPLE "override type" actually loads the sample** instead of silently loading nothing.
- **Internal wave compaction/splitting can't corrupt memory on a failed allocation.**

### 4 · Programs, songs, multis & the SET LIST *(9 fixes)*
- **Copying a PROGRAM when memory is full is now properly handled**
- **Fixed handling of a missing or deleted song/set item**
- **SONG DELETE → ALL with no songs reports success instead of a random disk-error** 
- **The SET LIST part-info field no longer blanks when a multi's 10th part is muted**
- **Replacing a multi no longer rebinds the wrong song item to the new multi**
- **Improvements to OS handler that could leave the sample list locked potentially stalling other OS tasks**
- **Fixed a memory leak with keygroup key-lookup**

### 5 · Front-panel display & editing *(6 fixes)*
- **Currently selected MIDI filter tab is preseved between UI screen transitions**
- **The RECORD-page level gauge no longer crashes** after a settings save/reload with the record range at zero.
- **Renaming an item can't crash** on a failed text load (a stack-balance bug)
- **Very long or empty names in the display/editors no longer overrun their buffers** which could corrupt nearby data
- **Stepping a name character past the top of the range no longer wraps to the wrong character**

### 6 · SysEx / USB — editor & librarian software *(4 fixes)*
- **Disk free space of 4 GB or more is reported correctly over SysEx**
- **An Alt-FX "by index" returns the correct item**
- **A set-list name renamed over SysEx has all trailing spaces trimmed** - previously only the last one got trimmed
- **A USB file-pair save no longer reports a false failure after a fully successful write**

---

## Why it's special

**MADLABZ OS is compiled from a complete, human-readable reconstruction of the original Akai source code** — the actual C, C++ and assembly, rebuilt from scratch. The whole OS is **6,044 functions** across 72 C, 14 C++ and 30 asm source files and total of ~104,000 code statements/branches when compiled match 97% byte-exact original Akai 2.14 machine code. There are only 2 functions that differ - one with a width conversion of a single value and second one with a 1 byte extra in shared exit block. Both are behaviour-neutral. 

| Match to the original                                                    | Func. | %     |
|--------------------------------------------------------------------------|-------|-------|
| **Byte-exact** — compiled to machine code identical to stock OS          | 5,862 | 97.0% |
| **Logic-exact** — instruction for instruction except register allocation |   180 | 2.98% |
| **Benign divergence** — minimal differences in compiled code             |     2 | 0.03% |
|

The whole reconstruction is tested extensively with a 4074 test suite against the stock Akai OS.

| Test coverage            | %     |
|--------------------------|-------|
| Functions** executed     | 100%  |
| Instructions** executed  | 98.5% |
| Branches** all condtions | 97.0% |

## Fun facts 

- It took 2 months with 4064 commits to complete this reconstruction. This excludes all the extra work on the development toolchain and custom emulator.
- I created a dedicated handbook with 95 idioms to help recreate the source code forms that made for byte/logic-exact code
- I went through ~60 watcom builds with every possible version I could find to match the one Akai used (and even then it required some patches)
- The compiler had to run on dosbox with specific memory settings to match the original compiler flush settings
- I even found evidence that someone hand-edited the compiled code by hand-removing functions but leaving their prologues
- C++ went through compilation to C first and then to assembler. 
- During the reconstruction 94 stock OS bugs were identified.

## FAQ

In case you have questions:
- **You found 94 but only fixed 50 bugs?** — Well, after 30 years some bugs become permanent features. I intentionally didn't want to change the sound engine, playback behavior.
- **Why no new features?** — I decided to release maintenance release first. Designing useful new features is laborious process on its own but the work already started.
- **When V3 is comming** — No dates yet but certainly in 2027. 

---

## Documentation

- [Changelog](CHANGELOG.md) — version history

---

*MADLABZ OS 2.15 is an independent project and is not affiliated with or endorsed by Akai.*
