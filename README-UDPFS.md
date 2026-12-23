# OPL-RA with UDPFS

This branch (`udpfs`) adds UDPFS to [hacan359's OPL-RA](https://github.com/hacan359/Open-PS2-Loader):
games served from a PC or Mac over the network, with RetroAchievements.

- **Folder mode**: point the server at your OPL folder (DVD, CD, CFG, ART,
  VMC...) and the games show up in OPL's list; ISO, ZSO and CSO.
- **VHD mode**: a whole disk image served as a block device.
- Reconnects when the server restarts, in the menu and in a game.
- **More achievements can unlock**: 1440 pointer chains instead of 512, addresses
  worked out from two memory values, and long sets sent every frame.
- **"RA 12/76" in the games list**: how far you are in each game.
- Themes: `#Format` (ZSO/CSO badges), `#LongName`, a `CoverRow` element
  with `horizontal_list=1` for a row of covers, and `RACountText`.

Longer sets and "RA 12/76" need [our xeRAbora](https://github.com/croissantpigbear/xerabora);
with hacan359's everything else works, and sets are as in his OPL. For a game
that you had checked before, run "RA: check game support" once more.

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
