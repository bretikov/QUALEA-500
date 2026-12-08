# QUALEA-500

A 4-track loop MIDI sequencer with five sequencer types and a drum unit for the Roland MC-500 and MC-50.

**Web / manual:** https://bretikov.github.io/QUALEA-500/

**Download:** coming soon

## Sequencer types
- **EUC** – Euclidean rhythms with a random melody
- **TUR** – Turing machine, shift register with mutation
- **USR** – your own recording from MIDI IN, overdub
- **CRD** – chords, rhythm templates, arpeggio, strum
- **INF** – Per Nørgård's infinity series, self-similar melodies

Plus **RYT**, a fifth unit on the TRACK T/R key: a drum generator with 9 styles on a 3×3 map, 5 lanes, density, chaos and open hi-hat.

## Also
- 17 scales, chord progressions, probability, density, slide, tie, accent, clock divider and shuffle
- 64 patterns in memory, switching while playing, song mode with 99 rows, 3 banks per floppy
- MIDI channel and output per track, program change for tracks and drums, software MIDI THRU
- **Two machines together:** slave to MIDI clock on MIDI IN (SETUP page 5, `CLK EXT`) and MERGE of everything arriving at MIDI IN
- Panic: STOP while stopped sends All Notes Off on all 16 channels

## First steps
On first power-on all four tracks are USR and empty, so PLAY plays nothing yet. On the track screen press ← to reach the type field (top left), turn the dial to e.g. EUC and press REC to generate a melody. Drums start muted: hold TRACK T/R. The full manual with an interactive panel and all screens is on the [website](https://bretikov.github.io/QUALEA-500/).

## Requirements
- Roland MC-500 MkI or MkII, MC-500B (MkI with the OM-500 board) or MC-50 mkI / mkII – one disk for all, tested on all five
- 3.5" 2DD (720 KB) floppy disk – 2HD does not work
- a floppy drive to write the image

## Writing the floppy
On Windows use the **DiskWrite** app (tested by the author). On macOS and Linux, use `dd` in the terminal and always write **whole tracks** (`bs=9216`):

**macOS**

1. Insert the floppy, then run `diskutil list`. Find the disk that is external, physical and about 737.3 KB – that is your floppy (e.g. `/dev/disk4`). The number changes from time to time, so check it every time.
2. ⚠️ Double-check the number. Writing to the wrong disk erases your SD card or hard drive.
3. Write the image (replace `disk4` with your number):

```
diskutil unmountDisk /dev/disk4
sudo dd if=QUALEA-500.dsk of=/dev/disk4 bs=9216
diskutil eject /dev/disk4
```

**Linux**

```
sudo dd if=QUALEA-500.dsk of=/dev/sdX bs=9216
```

Do **not** write sector by sector (`bs=512`, often with `conv=noerror,sync`): with USB floppy drives this produces disks the MC-500 reads with CRC errors – even Roland's own system disk then fails to boot. `conv=noerror,sync` also hides write errors.

## Thanks
Thanks to the beta testers **Sunshine** (MC-500B, MC-50 mkII), **Tim** (MC-50 mkI) and **John** (MC-500 MkI) for testing QUALEA-500 on their machines ❤️

## Terms of use
QUALEA-500 is free for personal use. Redistributing the disk image (modified or not) and selling it are not allowed – please link to this page instead. All rights reserved.

## Disclaimer
QUALEA-500 is an independent project, not made by or affiliated with Roland Corporation. Roland and MC-500 are trademarks of Roland Corporation. The software neither uses nor distributes any Roland code. Use at your own risk.

## Support
If you like QUALEA-500, you can [buy me a coffee](https://buymeacoffee.com/bretikov). ☕
