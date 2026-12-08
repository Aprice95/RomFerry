# RomFerry — plug-and-sync ROM library for macOS and Windows (design)

*Status: approved, 2026-12-08. Revision 2: Windows support added; Android limited to internal storage.*

## Why

The user has one big retro ROM collection spread across many devices: an Android phone, a Miyoo Mini, SD cards and hard drives. Games added or renamed on a device never make it back to the main computer. Devices also differ in what they can run and how much they can hold, and every handheld OS names its system folders differently.

The goal is **one central library on a computer**. You plug in any device, and both sides catch up: changes on the device flow to the library, and changes in the library flow to the device. Each device has a profile that decides which systems it gets and how its folders are named.

The user may distribute the tool, so it must run on **macOS and Windows** from one codebase.

## Goals

- A **central library** on the computer that uses the ES-DE folder layout (`psx/`, `ps2/`, `snes/`, `switch/` …), which is the user's existing structure. ES-DE short names are the tool's canonical system IDs.
- **Plug and sync.** The tool notices when a device is connected: a USB drive, an SD card in a reader, or an Android phone over USB. It recognises the device and loads its profile. It shows a preview of what will change, then syncs.
- **Two-way.**
  - Additions and renames on a device flow to the central library.
  - Additions, renames and deletions in the central library flow to the device, for the systems that device has enabled.
- **Device profiles**, set once per device:
  - which systems are synced (checkboxes),
  - the folder-name layout,
  - where the ROMs root is on the device,
  - per-system custom folder names,
  - extra ignore rules.
- **Built-in layout presets** for major frontends and handheld OSes, so folder names are translated automatically. The user can still override any system's folder name per device.
- **Android works from the start.** It covers the phone's **internal storage** over ADB. A phone's removable SD card is handled by putting the card in a reader, where it's just another drive.
- **One codebase**, shipped for macOS and Windows. Linux should come nearly free, but it isn't a v1 target.

## Non-goals (v1)

- Cloud storage (Google Drive, Dropbox, iCloud). This is deliberately deferred. The transport layer stays pluggable so a cloud transport can be added later.
- Syncing saves or save states.
- Scraped media, gamelists and box art.
- BIOS files.
- Converting formats (for example to CHD or RVZ) or compressing.
- iOS. Its emulators are sandboxed, and there's no plug-in file access.
- Wireless sync, including ADB over Wi-Fi.
- Android removable SD cards over ADB. The user removes the card and uses a reader.
- More than one hub computer per library. Profiles and snapshots live on the one computer that holds the library.

## Anti-goals (failure even if it "works")

- Deleting a ROM from the central library without the user explicitly confirming it.
- Leaving computer junk on device cards. These files break or clutter handheld menus:
  - from macOS: `._*` AppleDouble files, `.DS_Store`, `.Spotlight-V100`, `.fseventsd`,
  - from Windows: `System Volume Information`, `$RECYCLE.BIN`, `desktop.ini`, `Thumbs.db`.
- Touching anything outside the enabled system folders on a device, such as OS files, saves, media folders or caches.
- Treating an unchecked system as "deleted" and wiping it from either side.
- Starting multi-hour transfers without a preview saying how much data will move.

## Constraints and facts found in research

### Android

- **macOS has no built-in MTP support**, and Google's Android File Transfer app is effectively dead. Windows does support MTP natively, but one transport for both platforms is simpler. So the Android transport on both is **ADB over USB**.
  - On the phone: Developer options and USB debugging switched on.
  - On the computer: `adb` installed. Windows may also need the phone maker's USB driver.
  - What ADB provides: `adb shell` gives toybox `find`, `stat`, `mv`, `rm`, `mkdir`, `md5sum`, `dd`/`head`/`tail`, and `adb push`/`pull` move the files.
- **The ADB shell user can generally read and write shared internal storage** (`/sdcard/…`, for example `/sdcard/ROMs`) on current Android versions. Writing to removable cards is unreliable, which is why it's out of scope.

### Folder names

Folder names differ per OS, and are case-sensitive on Linux handhelds.

- **Onion OS** (Miyoo Mini) uses `Roms/<CODE>` with codes like `FC`, `SFC`, `PS`, `GBA`, `MD`. It keeps `Imgs/` folders and `*_cache6.db` files inside the ROM folders.
- **MinUI and NextUI** use display names with a tag in brackets, for example `Roms/Game Boy Advance (GBA)`, optionally with a number prefix for sorting. The tag selects the emulator.
- **muOS** has no fixed names. It matches folder names against known aliases in `/MUOS/info/assign.json`, under `ROMS/`.
- **ES-DE, Batocera, Knulli, ROCKNIX, ArkOS and EmuDeck** use ES-style short names. They mostly agree with each other, with a few differences (for example `3ds` vs `n3ds`).
- These OSes advise using the folders the OS already created on the card, not new ones.

### Filesystems

- **FAT32** cards, common on the Miyoo, have a 4 GB per-file limit.
- **exFAT and NTFS** are case-insensitive.
- **Characters not allowed in names on FAT/exFAT/NTFS:** `: * ? " < > |`
- **Windows also rejects:**
  - reserved names (`CON`, `PRN`, `AUX`, `NUL`, `COM1`–`COM9`, `LPT1`–`LPT9`),
  - names ending in a dot or a space,
  - paths longer than 260 characters, unless the app uses long-path APIs.
- **macOS copy behaviour:** copying with metadata writes `._` AppleDouble files to FAT/exFAT volumes. Rust's `std::fs::copy` on macOS copies extended attributes, so file contents must be copied as a plain byte stream.

### Large files

Switch and PS2 images can be tens of GB. Transfers over USB and ADB must show progress, be cancellable, and be safe to interrupt.

## Approaches considered

### The overall approach

1. **All ready-made.** FreeFileSync jobs per device, plus FolderSync for Android over the cloud. Rejected:
   - profiles end up spread across apps,
   - adding a system means editing folder pairs by hand for every device,
   - nothing happens automatically when a device is plugged in.
2. **Hybrid**: ready-made cloud sync for phones, plus a custom tool for plug-in devices. **Chosen by the user, then narrowed:** the cloud part is set aside, which leaves the custom plug-and-sync tool as the whole of v1.
3. **RomM server.** Rejected: games are pulled from a server, so additions made on a device don't flow back, and a computer has to run as a server.

### The tech stack *(builder's call, revised for Windows)*

- **Rust core + Tauri v2 tray app** *(chosen)*.
  - One codebase covers macOS, Windows and Linux.
  - Tauri v2 supports system-tray and menu-bar icons and native notifications.
  - Installers are small (a few MB) because Tauri uses the OS's own web view.
  - Rust is a good fit for the core: file I/O, hashing, and driving `adb` as a subprocess, with fast tests.
- **Native Swift/SwiftUI** *(the previous pick)*. Rejected now that Windows is needed: there's no practical Windows UI story.
- **Electron.** Rejected: it works, but ships around 150 MB per platform for a small utility.
- **.NET + Avalonia.** A viable alternative with a native-feeling cross-platform UI. Not picked because Tauri gives smaller installers and an easier UI for the preview and profile screens.

## Design

### Structure

- **`romferry-core`** (a Rust library) holds all the logic:
  - catalog and layouts,
  - profiles,
  - scanning,
  - planning (the three-way diff),
  - executing the plan,
  - transports,
  - snapshots.
- **`romferry`** is a command-line tool on the core, for scripting, debugging and headless use: `romferry devices`, `romferry plan <device>`, `romferry sync <device>`.
- **The tray app** is Tauri v2 with a web UI:
  - a menu-bar icon on macOS and a system-tray icon on Windows,
  - a device list, the profile editor and the preview and sync window,
  - native notifications.
  The UI only calls into the core; it has no sync logic of its own.

### App data location

The data folder is the platform's standard one: `~/Library/Application Support/RomFerry/` on macOS, `%APPDATA%\RomFerry\` on Windows. It holds settings, profiles, snapshots and user-edited layout copies.

### Data files (bundled JSON; user-editable copies in the app data folder override them)

**`systems.json`** is the system catalog.

- The canonical ID is the ES-DE short name.
- Each entry has a display name, common file extensions, and a rough "generation" tag so the UI can group systems.

**`layouts/*.json`** holds one preset per OS or frontend. Each preset has:

- a detection signature: files or folders that identify the OS on a volume, such as Onion's `.tmp_update/`, MinUI's `.system/` and `MinUI.zip`, muOS's `MUOS/`, spruceOS's `spruce/`, Batocera's `batocera-boot.conf`, ES-DE's `ES-DE/` or `ROMs/`,
- the default ROMs root (`Roms/`, `ROMS/`, `roms/`, `ROMs/` …),
- a map from canonical ID to folder name,
- **aliases**, to recognise folders that already exist,
- ignore patterns for that layout (Onion: `Imgs/`, `*_cache6.db`, `miyoogamelist.xml`; MinUI: `.res/`, `map.txt`; Batocera: `images/`, `videos/`, `gamelist.xml`, and so on).

Initial presets:

- ES-DE
- EmuDeck/RetroDECK
- Batocera/Knulli/REG-Linux
- ROCKNIX/JELOS/ArkOS/AmberELEC
- Onion OS
- spruceOS
- MinUI/NextUI
- muOS (the tool reads `assign.json` from the device when it's there)
- GarlicOS

Each preset's mapping table is compiled during implementation from that OS's docs or source, with the source noted inside the file.

**Global ignores**, always applied and never created by the tool: `._*`, `.DS_Store`, `.Spotlight-V100/`, `.fseventsd/`, `.Trashes/`, `System Volume Information/`, `$RECYCLE.BIN/`, `desktop.ini`, `Thumbs.db`, `.romferry/`.

### Device identity and profiles

- **Marker file.** On first setup, the tool writes `.romferry/device.json` at the device's root, containing a UUID and the profile name. For Android, the root is shared storage (`/sdcard`). The marker makes the device recognisable whatever port, drive letter or volume name it shows up under.
- **Profiles** live in the app data folder, in `profiles/<uuid>.json`. Each profile holds:
  - name and transport (volume or ADB),
  - layout preset and ROMs root,
  - for each system: enabled, folder-name override, exclusion list,
  - optional space reserve (leave X GB free),
  - auto-sync flag.
- **First-time setup for an unknown device:**
  1. Detect the layout from its signature.
  2. Scan the existing folders and match them to canonical IDs through the preset's aliases.
  3. Propose a profile. Systems whose folders already exist are checked, and each system's estimated size is shown against the device's free space.
  4. The user adjusts the checkboxes and folder names, then saves.
- Folders on the device that match nothing are listed as "unmapped". The user can assign them to a system or ignore them.

### Sync model: three-way, per device

The tool stores a **snapshot** per device: what both sides looked like after the last successful sync, recorded per file as relative path, size, mtime and a quick hash. Each sync compares the central library now, the device now, and that snapshot, for the enabled systems only.

| Change detected | Action |
|---|---|
| New file on device | Copy to central, into the canonical folder |
| New file in central | Copy to device, if the system is enabled, the file isn't excluded, it fits, and the device's filesystem allows it |
| Rename on device (path gone, new path with same size and quick hash) | Rename in central. Other devices pick it up as a central rename on their next sync |
| Rename in central | **Rename on the device** (`mv`) rather than re-copying. This matters for multi-GB files |
| File deleted on device | **Central is not touched.** The file goes on that device's exclusion list so it isn't pushed again. The exclusion is shown in the profile and can be undone *(builder's call; the user didn't object when it was proposed)* |
| File deleted in central | Delete it on the device. Listed in the preview; bulk deletes are highlighted |
| Same path changed on both sides, or the same file renamed differently | Conflict. Nothing happens until the user picks a side in the preview. The default is to keep both, renaming the device copy with a ` (device-name)` suffix |
| System unchecked in the profile | The device's folder is left alone and never read. A separate explicit "Remove from device" action exists |

- **First sync with no snapshot:** the two sides are merged as a union. Files matching by path and size are treated as the same. Nothing is deleted on either side.
- **Quick hash:** size plus a hash of the first and last 1 MiB.
  - On a volume it's computed directly.
  - Over ADB it's computed on the phone with toybox `dd`/`head`/`tail` piped to `md5sum`, so whole files never cross the cable just to be compared.
- The **central library** has its own snapshot too, so central renames and deletions are detected the same way.
- **Path comparison** follows the destination filesystem: names that differ only in letter case are treated as a collision when the target is case-insensitive.

**Edge cases (builder's calls):**

- **The same game under different names on the first sync.** During the first-sync merge, files in the same system with matching size and quick hash but different paths are treated as one game. The preview asks which name wins, defaulting to the central library's name.
- **Multi-file and folder games** (`.cue` + `.bin`, `.m3u` with a disc subfolder, PS3/Switch game folders, Switch update and DLC files). These sync file by file, recursively, inside the system folder. A folder rename is detected as a group (every file under the old path reappears under one new path) and is shown and applied as a single folder rename.
- **Many-to-one folders**, for example a handheld's single `ARCADE` folder against ES-DE's `arcade`/`mame`/`fbneo`.
  - Each device folder maps to exactly one *primary* canonical ID, which is where files pulled from the device go.
  - A profile can also send other canonical systems into the same device folder when pushing.
  - This is defined in the layout preset and can be overridden per device.
- **Not enough space.** The plan compares the size of all enabled systems with free space minus the reserve. If it doesn't fit, nothing runs automatically, and the preview shows each system's size so the user can uncheck systems or exclude games.
- **Central library path.** This is a setting. On first launch the user points it at their existing ES-DE ROMs folder; there is no default.

### Plug-in flow

1. **Watch for devices.** The tray app polls the list of mounted volumes every couple of seconds; this one mechanism works on both platforms. On Windows it skips the system drive and network drives. It also runs `adb track-devices` to see phones.
2. **Identify the device.** On connect it reads the marker. A known device gets its profile loaded; an unknown one gets a "Set up this device" offer.
3. **Build the plan.** It scans both sides and builds the plan, then sends a notification, for example "Miyoo Mini: ↑3 ↓12 ↻1 rename, 4.2 GB", with **Review** and **Sync** actions.
4. **Preview.** The preview window groups changes by system and direction, with the totals and how much free space will be left afterwards. Problems are flagged:
   - files over 4 GB on FAT32,
   - illegal or reserved file names,
   - name collisions when only case differs,
   - paths that are too long,
   - not enough space.
5. **Auto-sync.** Profiles marked "auto-sync" run without the preview, **but only when the plan has no deletions and no conflicts**.
6. **Run.** During the sync, the tray icon shows progress and the sync can be cancelled. Afterwards the snapshot is saved, and the volume can be ejected from the tray menu.

### Transfer safety

- **Partial files.** Each file is written to `name.romferry-partial`, its size is checked, and then it's renamed into place. Leftover partial files are cleaned up on the next run.
- **Data-only copies.** File contents are copied as a plain stream (not with `std::fs::copy`, which carries macOS extended attributes), so no `._` files are created. Existing `._*` files on a device are ignored and can be cleaned up from the profile.
- **Resumable.** The snapshot is updated per file as each one completes, so an interrupted sync resumes rather than starting over.
- **Windows long paths.** The tool uses long-path-safe APIs on Windows.

### Transports (an interface, so cloud can be added later)

`list(root) / quickHash(path) / read / write / rename / delete / mkdir / freeSpace`.

- **VolumeTransport** covers USB drives, SD cards in a reader (including a phone's card), and the Miyoo card.
- **AdbTransport** covers Android internal storage over USB.
  - **Finding `adb`:** in this order: a path the user set, `PATH`, then common install locations (Homebrew on macOS; the Android SDK `platform-tools` under `%LOCALAPPDATA%` on Windows).
  - **Multiple phones:** told apart by serial number.
  - **Missing `adb`:** if it can't be found, the UI explains how to install Android platform-tools and how to switch on USB debugging.
- **The first implementation milestone is an ADB spike** on the user's actual phone, under the folder where ES-DE keeps its ROMs. It checks:
  - listing with sizes and mtimes,
  - the on-device quick hash,
  - push, pull, rename and delete,
  - transfer speed for a multi-GB file.

### Distribution *(builder's notes; not needed for the user's own use)*

- **macOS:** a universal build, signed and notarised. This needs an Apple Developer account.
- **Windows:** an installer (MSI or NSIS), ideally code-signed to avoid SmartScreen warnings.
- **`adb`:** not bundled in v1. The tool finds it or guides the user to install it, so Android's platform-tools licence terms don't have to be dealt with yet.
- **Updates:** Tauri's updater can be added later.

## Left to the builder

- The exact folder-name tables for each preset (compiled from sources, cited in each file).
- The UI layout details.
- How large the quick-hash windows are.
- The format of the snapshot storage (JSON or SQLite).
- Launch-at-login on each platform.
- Test approach: the core is tested against temporary directories and a fake transport. The ADB transport gets an integration test that runs only when a phone is attached. Volume tests cover a FAT32 disk image on both platforms.
