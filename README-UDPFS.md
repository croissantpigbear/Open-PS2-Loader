# OPL-RA with UDPFS

This branch (`udpfs`) adds UDPFS to [hacan359's OPL-RA](https://github.com/hacan359/Open-PS2-Loader):
games served from a PC or Mac over the network, with RetroAchievements.

<p align="center">
  <img src="gfx/achievement-count.jpg" alt="Trophy Night on a TV: a list of games, and Crash Bandicoot The Wrath of Cortex with 38 of 87 achievements" width="49%">
  <img src="gfx/achievement-count-shelf.jpg" alt="Shelf on a TV: a row of covers, and the same game with its achievement count" width="49%"><br>
  <em>The achievement count on a real PS2, in the Trophy Night and Shelf themes.</em>
</p>

- **Folder mode**: point the server at your OPL folder (DVD, CD, CFG, ART,
  VMC...) and the games show up in OPL's list; ISO, ZSO and CSO.
- **VHD mode**: a whole disk image served as a block device.
- Reconnects when the server restarts, in the menu and in a game.
- **More achievements can unlock**: 1440 pointer chains instead of 512, addresses
  worked out from two memory values, and long sets sent every frame.
- **Achievement count in the games list**: how many of each game's achievements
  you have.
- Themes: `#Format` (ZSO/CSO badges), `#LongName`, a `CoverRow` element
  with `horizontal_list=1` for a row of covers, and `RACountText`.

Longer sets and the achievement count need [this xeRAbora fork](https://github.com/croissantpigbear/xerabora),
in a release newer than 2.8.0-wii. With hacan359's xeRAbora everything else works,
and sets are as in his OPL. For a game that you had checked before, run "RA: check
game support" once more.

## From the Wii to the PS2

Much of the RetroAchievements work here was done for the Wii first, in
[USB Loader GX RA](https://github.com/croissantpigbear/usbloadergx-ra) and
the same xeRAbora fork, and is now being applied to the PS2:

- **Sending only what changed.** Wii sets can be very large, so the Wii sends
  what differs from the frame before. Large PS2 sets now do the same, and are
  followed every frame.
- **Addresses worked out from two memory values**, in the same format on both.
- **The achievement count** in the games list, as in USB Loader GX RA.

## More about this branch

[FORK.md](FORK.md) lists every change to hacan359's code, and why.

The server and the apps (UDPFS Server, OPL Library) are in
[croissantpigbear/udpfs-server](https://github.com/croissantpigbear/udpfs-server),
with ready builds of this ELF and two themes on its Releases page.

OPL-RA has its own, separate UDPFS since December: "RA games from the PC
(experimental)", where xeRAbora holds a disc image and starts the game.
This branch keeps both. They share one network driver and stack in game
(`modules/network/udpfs_smap`, `udpfs_ministack`) and the telemetry module
on it (`raudp_ms`); a game picked in OPL from a UDPFS server loads the
block device (`modules/network/udpfs/udpfs`), a game xeRAbora starts
loads `udpfs_fhi`.

Up to date with hacan359's `ra` branch as of 19 December 2026, plus these
fixes from [Open PS2 Loader](https://github.com/ps2homebrew/Open-PS2-Loader):
unaligned BDM reads, Ratchet & Clank 3 over SMB, Korean and Japanese UYA,
the missing languages, the real media size for out-of-bounds reads, and
the per-game parental lock.

UDPFS comes from [Neutrino](https://github.com/rickgaiser/neutrino) by Rick
Gaiser. Build as usual for OPL (`make` in the ps2homebrew Docker image).
