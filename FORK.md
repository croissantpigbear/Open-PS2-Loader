# What this fork changes

The `udpfs` branch is a fork of [hacan359's OPL-RA](https://github.com/hacan359/Open-PS2-Loader)
(branch `ra`), which is itself a fork of
[Open PS2 Loader](https://github.com/ps2homebrew/Open-PS2-Loader). It is up to
date with `ra` as of 19 December 2026 (`8e6ffa5`). What it is for and how to use
it: [README-UDPFS.md](README-UDPFS.md).

Much of the RetroAchievements work was done for the Wii first and is now being
applied to the PS2: sending only what changed, operation nodes and the achievement
count. The Wii's side is in [USB Loader GX RA](https://github.com/croissantpigbear/usbloadergx-ra)
and the [xeRAbora fork](https://github.com/croissantpigbear/xerabora) that both consoles use.

## Finding the changes

    git grep -n '\[FORK\]'               every change to a file of OPL-RA's: what it does and why
    git grep -n 'OPL change'             the same in the files from Neutrino
    git diff 8e6ffa5 -- src/bdmsupport.c  one file against OPL-RA's

`[FORK]` is on the changed line or just above it. "OPL change" marks a change
to Neutrino's code, in hacan359's branch and here, so it stays there.

## What was added

| what | why | where |
|---|---|---|
| **Games from a UDPFS server** | games from a folder or a disk image on a PC, with RetroAchievements | new folder `modules/network/udpfs`; `src/bdmsupport.c`, `src/system.c`, `ee_core/src/iopmgr.c` |
| the server's device in the menu | one more BDM page, which appears when the server answers | `src/bdmsupport.c`, `include/bdmsupport.h` |
| its settings | UDPFS on or off; UDPFS Games as the default menu | `src/gui.c`, `src/dialogs.c`, `src/opl.c`, `include/config.h`, `lng_tmpl/_base.yml` |
| **Four snapshot slots** | with one buffer, a third of the frames of a busy game never reached the PC, and achievements could be missed | `modules/network/common/ra_snap.h` (the note "Slots"), `ee_core/src/ra.c`, `iopmgr.c`, `raudp.c` |
| **1440 pointer chains** instead of 512 | 1000 achievements in 30 games could not unlock for it | `modules/network/common/ra_watch.h`, `src/rawatch.c`, `src/ranet.c` |
| **Changes only** for a long snapshot | one of more than three packets went out every second or third frame, so a moment of one frame was missed; now what changed goes every frame, as on the Wii. Needs the xeRAbora fork; with another it is as before | `ra_watch.h` (the note "Changes only"), `modules/network/raudp/raudp.c`, `ee_core/src/ra.c` |
| **Operation nodes**: an address from two memory values added, multiplied, divided, and so on | about 750 achievements in 16 games could not unlock for it, 90 of Darkwatch's 96 among them | `ra_watch.h` (the note "Operation nodes"), `src/rawatch.c`, `ee_core/src/ra.c` |
| **Achievement count in the games list** | how many of each game's achievements the player has, asked of the xeRAbora fork once when the menu starts; a theme without a list of names shows it with the element `RACountText`, and `ra_count=0` in an ItemsList takes it out of the list | `src/ranet.c` (`raCountText` and the note above it), `src/themes.c` |
| telemetry at a higher priority on the UDPFS stack | the disc's network traffic kept it waiting | `modules/network/raudp/raudp.c` |
| **Themes:** `CoverRow`, `horizontal_list`, `#LongName`, ZSO and CSO badges | what the two themes need | `src/themes.c`, `src/menusys.c`, `src/supportbase.c`, `include/themes.h` |
| a fix: `GameCountText` wrote past its buffer | starting a game could hang at "Loading config" | `src/themes.c` |
| two fixes in Neutrino's stack | reconnecting used up the ports; a full send queue could stall | `modules/network/udpfs_ministack`, `udpfs_smap` |
| three fixes in Neutrino's UDPRDMA | a lost packet could freeze the disc | `modules/network/udpfs/udpfs/udprdma.c`; its README explains them |
| builds | the two variants of the block device; a release made by hand; no `EXTRA_FEATURES=1` | `Makefile`, `.github/workflows` |

## Taken from Open PS2 Loader

Not ours and not marked in the code, so that they merge cleanly when OPL-RA
takes them too. `git log` has their authors.

| commit here | what |
|---|---|
| `fa2b4fc` | unaligned BDM reads through an aligned buffer |
| `6a228e0` | Ratchet & Clank 3 over SMB |
| `ecc644c` | Ratchet & Clank 3, Korean and Japanese |
| `405bd3f` | the missing languages |
| `dec8332` | the real media size for out-of-bounds reads |
| `373cf3e` | the per-game parental lock |

Left out on purpose: the reset-button check without VBLANK (`da6f6f5` there: made
for one game, and it rewrites code that the RetroAchievements hooks are in), the
newer in-game sio2man (`e87ba68`, `7af5fdb`), and remembered cheat choices
(`7cef247`: OPL-RA has no cheat engine).

## Which client

The xeRAbora fork and this build tell each other what they can do: the console says
at the end of `RAQ1` how many chains it follows and whether it takes operation nodes, and the client's `RAO1` ends in
` changes`. Either works with hacan359's of the other, with 512 chains and whole snapshots.
A game that gains by it needs "RA: check game support" once, for its longer list.

The test for this runs the code of `ra.c`, `raudp.c` and `rawatch.c` against the
client, without a console: `wii/test/ps2_changes.py` and `ps2_ops.py` in the xeRAbora fork.

## Rules for a change

- A comment with `[FORK]` that says what it does and why, on the line or just above.
- In a file from Neutrino: "OPL change", and a line in the folder's `ORIGIN.txt` or
  `README.md`.
- A new file says at its top what it is.
- Something that a user or the next merge has to know goes in this file too.
