# ⛴️ RomFerry

**Plug-and-sync for your retro ROM library.** Keep one central ROM collection on your computer. Plug in a handheld, an SD card, a hard drive or an Android phone, and RomFerry syncs changes in both directions, using that device's own folder names and only the systems you've chosen for it.

> **Status:** early development. The design is done; the code isn't written yet. Nothing here is usable yet.

## Why

When ROMs are scattered across a phone, a Miyoo Mini and a few SD cards, they drift out of sync. A game downloaded on your phone never makes it back to your main library. The Miyoo can't run PS2 games and doesn't have room for them anyway. And every handheld OS has its own idea of what the PlayStation folder should be called: `psx`, `PS` or `Sony PlayStation (PS)`.

## Planned features

- 🗂️ **One central library**, in the ES-DE folder layout.
- 🔌 **Plug and sync.** RomFerry recognises a device when it's connected, shows a preview of what will change, and syncs both ways.
- ✅ **A profile for each device.** Choose which systems each device gets, set a space reserve, and turn on auto-sync for safe changes.
- 🔤 **Automatic folder-name translation** for ES-DE, EmuDeck/RetroDECK, Batocera/Knulli, ROCKNIX/ArkOS, Onion OS, spruceOS, MinUI/NextUI, muOS and GarlicOS. You can also set your own folder names per device.
- 🤖 **Android over USB** (ADB, internal storage).
- 🛡️ **Safe by default:**
  - a ROM is never deleted from your library without confirmation,
  - no `._*` or `.DS_Store` junk is written to SD cards,
  - files too large for FAT32 and file names a device can't store are flagged before syncing,
  - interrupted copies resume where they left off.
- 💻 **macOS and Windows.** Built in Rust with Tauri.

See the full [design document](docs/superpowers/specs/2026-12-08-romferry-design.md).

## Not planned (for now)

Cloud sync, save-file sync, box art and scraping, format conversion, and iOS.

## License

[MIT](LICENSE)
