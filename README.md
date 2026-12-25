# TabGarden releases

Prebuilt Windows and Mac builds of TabGarden, a guitar tab player and editor: open Guitar Pro (.gp, .gp5, .gpx) and MIDI
files, play, loop, slow down, edit fret numbers, keep a library of your tabs, and save as .gp (Guitar Pro 7 and 8),
MIDI, MP3, WAV or PDF.

Download from **Releases**. `TabGarden-x.y.z-portable.exe` runs without installing.
`SHA256SUMS.txt` lists each build's SHA-256. TabGarden updates itself from a signed list of these files and can go back to
either of the last two versions (Settings › Updates).
The builds are not code-signed yet, so Windows SmartScreen asks first: More info, then Run anyway.

Mac (Apple silicon): `TabGarden-x.y.z-mac-arm64.dmg` (drag TabGarden to Applications) or the `.zip`, on releases that list
them. The Mac build is not notarized: the first time, right-click TabGarden in Applications and choose Open, then Open again.

## Terms

- Provided **AS IS**, without warranty of any kind. Use at your own risk; keep backups of your tab files.
- The prebuilt builds are for personal use. Do not redistribute or resell them.
- This repository holds builds only, no source.

## Credits

- [alphaTab](https://github.com/CoderLine/alphaTab) (MPL 2.0) renders, plays and writes the tabs. Its source is available at that link.
- GeneralUser GS SoundFont by S. Christian Collins (free to use, license included in the app).
- FluidR3 Mono SoundFont (MIT; FluidR3 by Frank Wen, mono version by Michael Cowgill, MS General edits by S. Christian Collins), license included in the app.
- [lamejs](https://github.com/zhuker/lamejs) (LGPL 3.0) encodes MP3s. It is a separate, unmodified file in the app; its source is at that link.
- Bravura music font (SIL Open Font License).
- The MIDI Engine instruments are TabGarden's own.
