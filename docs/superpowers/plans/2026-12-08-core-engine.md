# RomFerry Core Engine + CLI Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `romferry-core`, the sync engine, and the `romferry` command-line tool on top of it. Together they sync a central ES-DE library with USB volumes and Android phones over ADB, using per-device profiles, layout translation and a three-way diff.

**Architecture:**
- A Rust workspace with two crates.
- **`romferry-core`** holds all logic behind a `Transport` trait, with three implementations: a local volume, ADB, and an in-memory fake for tests. It scans both sides, builds a `Plan` from a three-way diff against a SQLite snapshot for each device, and runs the plan with atomic writes.
- **`romferry-cli`** is a thin `clap` front end.
- The tray app (Plan 2) and packaging (Plan 3) are separate plans built on the `Session` API defined here.

**Tech Stack:** Rust (edition 2024), `serde`/`serde_json`, `thiserror`, `uuid`, `md-5`, `globset`, `unicode-normalization`, `rusqlite` (feature `bundled`), `directories`, `fs4`, `sysinfo`, `clap` (derive), `ctrlc`. For tests: `tempfile`, `assert_cmd`, `predicates`. GitHub Actions CI.

**Spec:** `docs/superpowers/specs/2026-12-08-romferry-design.md`

## Global Constraints

### Toolchain and platforms

- Rust stable, `edition = "2024"`, `rust-version = "1.85"`. No async runtime.
- CI must pass on `macos-latest`, `windows-latest` and `ubuntu-latest`: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --workspace`.

### Names, paths and constants

- The canonical system ID is the ES-DE short name. The central library uses the `esde` layout with an empty ROMs root.
- App data folder: `directories::BaseDirs::new().data_dir().join("RomFerry")`. On macOS that's `~/Library/Application Support/RomFerry`; on Windows, `%APPDATA%\RomFerry`. The env var `ROMFERRY_HOME` overrides it (used in tests).
- Marker file: `.romferry/device.json`. Partial-file suffix: `.romferry-partial`. ADB device root: `/sdcard`.
- Quick-hash window: `1_048_576` bytes. A file of `≤ 2 × window` bytes is hashed whole with MD5. A larger file is hashed as MD5 of (first window ‖ last window).
- Global ignores, used verbatim and never created: `._*`, `.DS_Store`, `.Spotlight-V100/`, `.fseventsd/`, `.Trashes/`, `System Volume Information/`, `$RECYCLE.BIN/`, `desktop.ini`, `Thumbs.db`, `.romferry/`, plus `*.romferry-partial`. Partial files are collected separately for cleanup, not synced.

### Safety rules

- **Never use `std::fs::copy` for ROM contents.** Copy with `std::io::copy` between plain `File`s, so macOS doesn't write `._` files.
- Nothing is ever deleted from the central library. Deletions only happen on devices, only via `DeleteOnDevice`, and only after confirmation unless the plan `is_safe()`.

### Code and commit conventions

- **Code comments:** the maintainer is learning (he comes from Swift). The first time a file uses a Rust idea (ownership and borrowing, traits and `dyn`, `Result` and `?`, lifetimes), add a 1–2 line comment explaining it, comparing to Swift where that helps.
- **Commit messages** end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

1. **Library drive not mounted, or the central folder emptied.**
   - Expected: no plan full of device deletions. Instead, a `LibraryMissing` error, or a blocking `MassDeletion` issue.
   - Tests: Task 10 `mass_deletion_blocks_plan`, Task 13 `central_missing_is_error`.
2. **FAT timestamps.** FAT stores times in 2-second steps and in local time, so a daylight-saving change shifts every file by 1 hour.
   - Expected: neither shows up as a modification.
   - Test: Task 8 `dst_shift_is_not_a_change`.
3. **A device unplugged mid-copy.**
   - Expected: the next run removes partial files and finishes. No duplicates, and the snapshot only lists completed files.
   - Test: Task 11 `interrupted_sync_resumes`.
4. **Unicode filenames.** macOS can return NFD names while Android and Windows use NFC, for example `Pokémon`.
   - Expected: one game, not two.
   - Tests: Task 2 `relpath_normalizes_to_nfc`, Task 8 `nfd_and_nfc_are_same_file`.
5. **Names differing only in case on case-insensitive devices** (`Mario.zip` vs `mario.zip`).
   - Expected: treated as the same game. A case-only rename succeeds.
   - Tests: Task 3 `volume_case_only_rename`, Task 9 `case_only_difference_is_rename_not_conflict`.

---

## File Structure

```
Cargo.toml                                  workspace
.github/workflows/ci.yml                    CI (fmt, clippy, test; FAT image tests)
scripts/adb-spike.sh                        Task 0 manual phone check
crates/romferry-core/
  Cargo.toml
  data/systems.json                         system catalog (from ES-DE es_systems.xml)
  data/layouts/{onion,spruce,minui,muos,garlic,batocera,rocknix,emudeck,esde}.json
  src/lib.rs            module wiring + re-exports
  src/error.rs          Error enum, Result alias
  src/catalog.rs        SystemId, SystemInfo, Catalog
  src/paths.rs          RelPath (normalized relative path)
  src/fsrules.rs        FsKind, FsRules, NameProblem
  src/ignore.rs         IgnoreSet
  src/quickhash.rs      QuickHash, quick_hash_reader, QuickHasher
  src/transport/mod.rs  Transport trait, FileEntry
  src/transport/volume.rs  VolumeTransport
  src/transport/memory.rs  MemoryTransport (cfg test / feature "test-util")
  src/transport/adb.rs  AdbTransport, CommandRunner, find_adb, list_adb_devices
  src/layout.rs         Layout, LayoutSystem, LayoutSet
  src/settings.rs       AppDirs, Settings
  src/marker.rs         Marker read/write
  src/profile.rs        Profile, SystemSetting, SystemMapping, Proposal, propose_profile
  src/snapshot.rs       Snapshot (SQLite)
  src/scan.rs           Resolver, Inventory, scan
  src/plan/mod.rs       Action, Plan, PlanIssue, build_plan entry
  src/plan/diff.rs      three-way diff + change detection
  src/plan/renames.rs   rename detection, folder coalescing, name mismatch
  src/plan/checks.rs    fs rules, exclusions, space, mass deletion
  src/execute.rs        execute(), Progress, ExecReport
  src/discovery.rs      VolumeInfo, list_volumes, Target, connected_devices, open_transport
  src/session.rs        Session (orchestration used by CLI and tray app)
  tests/fat_volume.rs   FAT image integration (ignored unless env set)
  tests/adb_device.rs   phone integration (ignored unless env set)
crates/romferry-cli/
  Cargo.toml
  src/main.rs           clap commands
  src/render.rs         plan/device text output
  tests/e2e.rs          end-to-end via assert_cmd
```

Unit tests live inline in each file (`#[cfg(test)] mod tests`). The test commands below filter by test name.

---

### Task 0: ADB spike script (manual, needs the maintainer's phone)

**Files:**
- Create: `scripts/adb-spike.sh`
- Create: `docs/adb-spike-results.md`

**Interfaces:** Produces nothing in code. The results confirm the shell commands that Task 12 relies on.

- [ ] **Step 1: Install adb:** `brew install --cask android-platform-tools`. Check it with `adb version`, which should print `Android Debug Bridge version`.
- [ ] **Step 2: Write `scripts/adb-spike.sh [serial] [roms_dir=/sdcard/ROMs]`.**
  - It works inside `/sdcard/romferry-spike/` and prints `PASS`/`FAIL` for each check. The checks:
    1. `find … -type f -exec stat -c '%s %Y %n' {} +` lists a file whose name has spaces and an `'`.
    2. `stat -c %s` matches the local size after `adb push` of a 1 GiB file. Print MB/s.
    3. `{ head -c 1048576 F; tail -c 1048576 F; } | md5sum` equals the same calculation done locally.
    4. `adb exec-out cat F` round-trips byte-identical (compared with `cmp`).
    5. `mv` works, including a case-only rename done through a temporary name.
    6. `rm` then `rmdir` work.
    7. `df -k /sdcard` prints an available-space number.
    8. `ls "$roms_dir"` lists the ES-DE system folders.
  - Clean up at the end.
- [ ] **Step 3: Ask the maintainer to run it** with the phone connected and USB debugging on. Paste the output into `docs/adb-spike-results.md`. If any check FAILs, record the replacement command that works and use it in Task 12.
- [ ] **Step 4: Commit:** `git add scripts docs/adb-spike-results.md && git commit -m "chore: ADB spike script and results"`

### Task 1: Workspace, CI, errors and system catalog

**Files:**
- Create: `Cargo.toml`, `crates/romferry-core/{Cargo.toml,src/lib.rs,src/error.rs,src/catalog.rs,data/systems.json}`, `crates/romferry-cli/{Cargo.toml,src/main.rs}`, `.github/workflows/ci.yml`

**Interfaces:**
- Produces:
  - `pub enum Error { Io(std::io::Error), Json(serde_json::Error), Sql(rusqlite::Error), Adb(String), NotFound(String), Invalid(String), LibraryMissing(std::path::PathBuf), Cancelled }`, using `thiserror` with `#[from]` for the first three.
  - `pub type Result<T> = std::result::Result<T, Error>;`
  - `#[derive(Clone, Debug, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)] #[serde(transparent)] pub struct SystemId(pub String)`, with `Display` and `From<&str>`.
  - `pub struct SystemInfo { pub id: SystemId, pub name: String, pub extensions: Vec<String>, pub group: String }`
  - `pub struct Catalog`, with `fn bundled() -> Catalog`, `fn get(&self, &SystemId) -> Option<&SystemInfo>` and `fn ids(&self) -> impl Iterator<Item = &SystemId>`.

- [ ] **Step 1: Install Rust:** `brew install rustup && rustup default stable`. `cargo --version` should print 1.85 or later.
- [ ] **Step 2: Create the workspace and both crates.**
  - Add the dependencies from Tech Stack to the core crate.
  - Add a `[features] test-util = []` feature to the core crate.
  - The CLI's `main.rs` only prints `romferry` for now.
- [ ] **Step 3: Write `data/systems.json`.**
  - Source: ES-DE's `resources/systems/unix/es_systems.xml` on the `stable` branch (cite the URL in a top-level `"source"` field).
  - It's an array of `{id, name, extensions, group}`. `group` is the manufacturer (`"Nintendo"`, `"Sony"`, `"Sega"`, …).
  - Include every ES-DE system.
- [ ] **Step 4: Write failing tests in `catalog.rs`.**
  - `bundled_catalog_has_core_systems`: `psx`, `ps2`, `switch`, `gba`, `snes`, `nes`, `n3ds` are present, and `get(&"psx".into()).unwrap().name` contains `"PlayStation"`.
  - `catalog_ids_unique`: the number of IDs equals the size of a set built from them.
- [ ] **Step 5: Run `cargo test -p romferry-core catalog`.** Expected: FAIL.
- [ ] **Step 6: Implement `Catalog::bundled()`** by parsing `include_str!("../data/systems.json")`.
- [ ] **Step 7: Run `cargo test -p romferry-core catalog`.** Expected: PASS.
- [ ] **Step 8: Write `.github/workflows/ci.yml`.**
  - Runs on push and pull request, with a matrix of the three OSes.
  - Steps: `dtolnay/rust-toolchain@stable` with clippy and rustfmt, then `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --workspace`.
- [ ] **Step 9: Commit** with message `feat(core): workspace, CI, error type, system catalog`.

### Task 2: RelPath, filesystem rules, ignore set

**Files:**
- Create: `src/paths.rs`, `src/fsrules.rs`, `src/ignore.rs`

**Interfaces:**
- Produces:
  - **`RelPath`**: `#[derive(Clone, Debug, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)] pub struct RelPath(String)`.
    - `fn new(&str) -> Result<RelPath>` turns `\` into `/`, trims leading and trailing `/`, rejects `..` and empty segments, and normalizes to Unicode NFC.
    - Also: `fn root() -> RelPath` (empty), `fn join(&self, &RelPath) -> RelPath`, `fn join_str(&self, &str) -> Result<RelPath>`, `fn parent(&self) -> Option<RelPath>`, `fn file_name(&self) -> &str`, `fn as_str(&self) -> &str`, `fn strip_prefix(&self, &RelPath) -> Option<RelPath>`, `fn fold_case(&self) -> String` (lowercase).
  - **`FsKind`**: `pub enum FsKind { Fat32, ExFat, Ntfs, Apfs, Hfs, Ext, Android, Other(String) }`.
    - `fn from_name(&str) -> FsKind` is case-insensitive. `msdos`/`vfat`/`fat32`/`fat` → `Fat32`; `exfat` → `ExFat`; `ntfs` → `Ntfs`; `apfs` → `Apfs`; `hfs` → `Hfs`; `ext2`/`ext3`/`ext4`/`f2fs`/`btrfs` → `Ext`.
    - `fn rules(&self) -> FsRules`.
  - **`FsRules`**: `pub struct FsRules { pub max_file_size: Option<u64>, pub case_insensitive: bool, pub forbid_windows_chars: bool, pub windows_reserved_names: bool, pub max_name_len: usize }`, with `fn check(&self, path: &RelPath, size: u64) -> Vec<NameProblem>`.
  - **`NameProblem`**: `pub enum NameProblem { TooLarge { size: u64, max: u64 }, ForbiddenChar(char), ReservedName(String), TrailingDotOrSpace, NameTooLong(usize) }`.
  - **`IgnoreSet`**: `fn global() -> IgnoreSet`, `fn with_patterns(&self, &[String]) -> Result<IgnoreSet>`, `fn is_ignored(&self, &RelPath) -> bool`, `fn is_partial(&RelPath) -> bool`.

Rule values:

| FsKind | max size | case-insens. | forbid `:*?"<>\|\` | reserved | max name |
|---|---|---|---|---|---|
| Fat32 | 4_294_967_295 | yes | yes | yes | 255 |
| ExFat, Ntfs | none | yes | yes | yes | 255 |
| Android | none | yes | yes | no | 255 |
| Apfs, Hfs | none | yes | no | no | 255 |
| Ext, Other | none | no | no | no | 255 |

- **Reserved names** are checked against each path segment's stem, case-insensitively: `CON PRN AUX NUL COM1–COM9 LPT1–LPT9`. `TrailingDotOrSpace` is checked on each segment whenever reserved names are checked.
- **Ignore patterns:**
  - A pattern ending in `/` matches a directory name at any depth, and everything under it.
  - Any other pattern is a glob matched against the last segment.
  - All matching is case-insensitive.

- [ ] **Step 1: Write failing tests.**
  - `relpath_normalizes_to_nfc`: `RelPath::new("Poke\u{0301}mon.gba") == RelPath::new("Pok\u{00e9}mon.gba")`.
  - `relpath_rejects_dotdot`: `RelPath::new("a/../b").is_err()`.
  - `relpath_backslashes`: `RelPath::new("\\psx\\a.bin").unwrap().as_str() == "psx/a.bin"`.
  - `fat32_flags_4gb`: `FsKind::Fat32.rules().check(&p("x.iso"), 4_294_967_296)` contains `TooLarge`.
  - `ntfs_flags_reserved_and_chars`: `check(&p("CON.zip"), 1)` contains `ReservedName`; `check(&p("a:b.zip"), 1)` contains `ForbiddenChar(':')`; `check(&p("game ."), 1)` contains `TrailingDotOrSpace`.
  - `ext_allows_colon`: `FsKind::Ext.rules().check(&p("a:b"), 1).is_empty()`.
  - `fs_from_name`: `from_name("msdos") == Fat32`, `from_name("exFAT") == ExFat`, `from_name("NTFS") == Ntfs`.
  - `global_ignores`: ignores `._x.gba`, `Roms/.DS_Store`, `System Volume Information/x`, `.romferry/device.json` and `a.bin.romferry-partial`. Does not ignore `psx/game.chd`.
  - `layout_patterns`: `global().with_patterns(&["Imgs/".into(), "*_cache6.db".into()])` ignores `GBA/Imgs/a.png` and `GBA/GBA_cache6.db`.
- [ ] **Step 2: Run `cargo test -p romferry-core -- relpath fat32 ntfs ext_ fs_from global_ layout_patterns`.** Expected: FAIL.
- [ ] **Step 3: Implement the three files.** Use `unicode_normalization::UnicodeNormalization::nfc` and `globset::GlobBuilder::case_insensitive(true)`.
- [ ] **Step 4: Run the same command.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(core): RelPath, filesystem rules, ignore set`.

### Task 3: Quick hash, Transport trait, memory and volume transports

**Files:**
- Create: `src/quickhash.rs`, `src/transport/{mod.rs,memory.rs,volume.rs}`, `crates/romferry-core/tests/fat_volume.rs`
- Modify: `.github/workflows/ci.yml` (add the FAT image jobs)

**Interfaces:**
- Consumes: `RelPath`, `FsKind`, `Result` (Tasks 1–2).
- Produces:
  - **Quick hash:**
    - `pub const QH_WINDOW: u64 = 1_048_576;`
    - `pub struct QuickHash(pub [u8; 16])`, with lowercase-hex `Display`, `FromStr`, and serde as a hex string.
    - `pub fn quick_hash_reader<R: Read + Seek>(r: &mut R, size: u64) -> Result<QuickHash>`
    - `pub struct QuickHasher`, with `fn new(size: u64) -> Self`, `fn update(&mut self, &[u8])` and `fn finish(self) -> QuickHash`. It keeps the first window plus a rolling last window, so a hash is computed for free while streaming a copy.
  - **`FileEntry`:** `pub struct FileEntry { pub path: RelPath, pub size: u64, pub mtime: i64 }`. `mtime` is Unix seconds.
  - **`pub trait Transport: Send + Sync`.** All paths are relative to the transport root.
    - `fn describe(&self) -> String`
    - `fn fs_kind(&self) -> FsKind`
    - `fn exists(&self, path: &RelPath) -> Result<bool>`. Works for files and directories.
    - `fn list_dirs(&self, dir: &RelPath) -> Result<Vec<String>>`. Immediate subdirectory names; `Ok(vec![])` if `dir` is missing.
    - `fn list_files(&self, dir: &RelPath) -> Result<Vec<FileEntry>>`. Recursive; full relative paths; `Ok(vec![])` if `dir` is missing.
    - `fn quick_hash(&self, path: &RelPath, size: u64) -> Result<QuickHash>`
    - `fn open_read(&self, path: &RelPath) -> Result<Box<dyn Read + Send>>`
    - `fn write_file(&self, path: &RelPath, src: &mut dyn Read, size: u64, progress: &mut dyn FnMut(u64)) -> Result<()>`. Creates parent directories and writes `<path>.romferry-partial`. If the byte count doesn't equal `size`, it returns `Error::Invalid` and deletes the partial. Otherwise it renames the partial over `path`.
    - `fn rename(&self, from: &RelPath, to: &RelPath) -> Result<()>`. Creates the parents of `to`. When `from.fold_case() == to.fold_case()` and the fs is case-insensitive, it renames through `<to>.romferry-case-tmp`.
    - `fn delete_file(&self, path: &RelPath) -> Result<()>`
    - `fn remove_dir_if_empty(&self, dir: &RelPath) -> Result<()>`
    - `fn read_small(&self, path: &RelPath) -> Result<Option<Vec<u8>>>`
    - `fn write_small(&self, path: &RelPath, data: &[u8]) -> Result<()>`
    - `fn free_space(&self) -> Result<u64>`
  - **`pub struct VolumeTransport`**, with `fn new(root: PathBuf, fs: FsKind) -> Self` and `fn root(&self) -> &Path`.
  - **`pub struct MemoryTransport`**, under `#[cfg(any(test, feature = "test-util"))]`.
    - Constructor: `fn new(fs: FsKind, free: u64) -> Self`.
    - Helpers: `fn put(&self, path: &str, bytes: &[u8], mtime: i64)`, `fn get(&self, path: &str) -> Option<Vec<u8>>`, `fn mkdir(&self, path: &str)`, `fn set_mtime(&self, path: &str, mtime: i64)`.
    - Failure injection: `fn fail_writes_after(&self, bytes: Option<u64>)`. Makes `write_file` error after that many bytes, leaving the partial behind.
    - Call log: `fn listed_dirs(&self) -> Vec<RelPath>` records every `list_files` argument.
    - Case-insensitive lookups when `fs.rules().case_insensitive`.

- [ ] **Step 1: Write failing tests.**
  - `qh_small_file_is_md5_of_whole`: `quick_hash_reader(Cursor::new(b"hello"), 5)` prints as `5d41402abc4b2a76b9719d911017c592`.
  - `qh_large_file_uses_head_and_tail`: a 3 MiB buffer of `[a;1MiB][b;1MiB][c;1MiB]` hashes the same as md5 of `[a;1MiB][c;1MiB]`.
  - `qh_streaming_matches_reader`: for sizes 0, 5, 2 MiB, 2 MiB + 1 and 5 MiB + 7, fed to `QuickHasher` in 64 KiB chunks, the result equals `quick_hash_reader`.
  - `volume_write_is_atomic`: `write_file` with `size` one larger than the bytes provided returns Err, and neither the target nor any `*.romferry-partial` exists afterwards.
  - `volume_list_recursive`: after writing `psx/a/b.bin`, `list_files(&p("psx"))` returns exactly `psx/a/b.bin`, and `list_files(&p("nope"))` returns `[]`.
  - `volume_case_only_rename`: `rename(Mario.zip → mario.zip)` on `VolumeTransport` with `FsKind::Apfs` ends with `read_dir` showing exactly `mario.zip`.
  - `memory_fail_after`: with `fail_writes_after(Some(10))`, writing 100 bytes errors and leaves a `.romferry-partial` entry.
- [ ] **Step 2: Run `cargo test -p romferry-core -- qh_ volume_ memory_`.** Expected: FAIL.
- [ ] **Step 3: Implement.**
  - **`VolumeTransport`:**
    - Copy with `std::io::copy` into a `BufWriter<File>`, never `fs::copy`.
    - Get `mtime` from `metadata.modified()`.
    - Get free space from `fs4::available_space(root)`.
    - Windows long paths: Rust's std already adds the `\\?\` prefix for long paths, so pass ordinary paths.
  - **`MemoryTransport`:** `Mutex<BTreeMap<String, (Vec<u8>, i64)>>` plus a set of directories.
- [ ] **Step 4: Run the same command.** Expected: PASS.
- [ ] **Step 5: Write `tests/fat_volume.rs`.**
  - Every test is `#[ignore]` and skips unless `ROMFERRY_FAT_VOLUME` (a mount path) is set.
  - `fat_no_appledouble`: write `GBA/x.gba` through `VolumeTransport(FsKind::Fat32)`; raw `std::fs::read_dir` of `GBA` contains no name starting with `._`.
  - `fat_case_only_rename`: `Zelda.gba → zelda.gba` works.
  - `fat_mtime_two_second_granularity`: after writing, `list_files` mtime is within 2 s of `SystemTime::now()`.
- [ ] **Step 6: Add CI jobs for the FAT image.**
  - **macOS:** `hdiutil create -size 64m -fs "MS-DOS FAT32" -volname RFTEST rf.dmg && hdiutil attach rf.dmg`, then `ROMFERRY_FAT_VOLUME=/Volumes/RFTEST cargo test -p romferry-core --test fat_volume -- --ignored`.
  - **Windows:** a `diskpart` script that runs `create vdisk file=%RUNNER_TEMP%\rf.vhdx maximum=64 type=expandable`, `attach vdisk`, `create partition primary`, `format fs=fat32 quick`, `assign letter=R`. Then the same test with `ROMFERRY_FAT_VOLUME=R:\`.
- [ ] **Step 7: Commit** with message `feat(core): quick hash, Transport trait, volume and memory transports`.

### Task 4: Layout presets

**Files:**
- Create: `src/layout.rs`, `data/layouts/{onion,spruce,minui,muos,garlic,batocera,rocknix,emudeck,esde}.json`

**Interfaces:**
- Consumes: `SystemId`, `Catalog`, `Transport`, `RelPath`.
- Produces:
  - `pub struct Layout { pub id: String, pub name: String, pub source: String, pub detect: Vec<String>, pub roms_root: String, pub ignore: Vec<String>, pub systems: Vec<LayoutSystem> }`
  - `pub struct LayoutSystem { pub id: SystemId, pub folder: String, #[serde(default)] pub aliases: Vec<String>, #[serde(default)] pub primary: bool }`
  - `impl Layout`:
    - `fn folder_for(&self, &SystemId) -> Option<&str>`
    - `fn match_folder(&self, name: &str) -> Option<SystemId>`. Matches `folder` or `aliases`, case-insensitively. When several systems share a folder, the one with `primary: true` wins.
  - `pub struct LayoutSet`:
    - `fn bundled() -> LayoutSet`. Order: onion, spruce, minui, muos, garlic, batocera, rocknix, emudeck, esde.
    - `fn with_overrides(self, user_dir: &Path) -> Result<LayoutSet>`. A `<id>.json` file in `user_dir` replaces the bundled layout with the same ID.
    - `fn get(&self, id: &str) -> Option<&Layout>`
    - `fn all(&self) -> &[Layout]`
    - `fn detect(&self, t: &dyn Transport) -> Result<Option<&Layout>>`. Returns the first layout, in order, whose `detect` paths all exist.
  - `pub fn muos_aliases(t: &dyn Transport) -> Result<Vec<(String, SystemId)>>`. Reads `MUOS/info/assign.json` if it's present, and returns `Ok(vec![])` if it isn't.

Data rules:
- Each JSON file's `"source"` field cites the doc or repo path its table came from, for example Onion's `onionui.github.io/docs/emulators/folders` and MinUI's release-zip `Roms/` names.
- `esde` has `roms_root: ""`, `detect: ["ES-DE"]`, and a `folder` equal to `id` for every catalog system. Generate it from `systems.json` with a small `#[test] #[ignore] fn regenerate_esde()`, or hand-write it.
- `onion` has `detect: [".tmp_update"]`, `roms_root: "Roms"`, and `ignore: ["Imgs/", "*_cache6.db", "miyoogamelist.xml"]`.
- `minui` has `detect: [".system"]` and `roms_root: "Roms"`. Folders are full names with a tag, for example `"Game Boy Advance (GBA)"`. Aliases include the bare tag (`"GBA"`), and `match_folder` strips a leading `^\d+\)\s*` number prefix before comparing.
- `muos` has `detect: ["MUOS"]`, `roms_root: "ROMS"`, and folders are muOS's common names. The format of `assign.json` comes from the muOS source; cite it.
- `spruce` has `detect: ["spruce"]`. `batocera` has `detect: ["batocera-boot.conf"]`, `roms_root: "roms"`, and `ignore: ["images/", "videos/", "manuals/", "gamelist.xml"]`.
- `rocknix`, `emudeck`, `garlic`: take the detection signature and root from their docs.

- [ ] **Step 1: Write failing tests.**
  - `all_layout_systems_exist_in_catalog`: every `LayoutSystem.id` in every bundled layout is `Some` in `Catalog::bundled()`.
  - `shared_folders_have_one_primary`: in each layout, every folder name used by two or more systems has exactly one `primary`.
  - `esde_is_identity`: `get("esde").folder_for(&"psx".into()) == Some("psx")`.
  - `onion_gba`: `get("onion").folder_for(&"gba".into()) == Some("GBA")`.
  - `minui_matches_numbered_folder`: `get("minui").match_folder("02) Game Boy Advance (GBA)") == Some("gba".into())`.
  - `detect_onion_before_esde`: a `MemoryTransport` with dirs `.tmp_update` and `ES-DE` → `detect` returns `onion`.
  - `detect_none`: an empty transport → `None`.
  - `user_override_replaces`: writing `onion.json` with `name: "Mine"` into a temp dir → `with_overrides(dir).get("onion").name == "Mine"`.
- [ ] **Step 2: Run `cargo test -p romferry-core layout`.** Expected: FAIL.
- [ ] **Step 3: Compile the nine JSON files from their sources, and implement `layout.rs`.** Load the bundled files with `include_str!`.
- [ ] **Step 4: Run `cargo test -p romferry-core layout`.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(core): layout presets for nine frontends/OSes`.

### Task 5: Settings, marker, profiles and profile proposal

**Files:**
- Create: `src/settings.rs`, `src/marker.rs`, `src/profile.rs`

**Interfaces:**
- Consumes: `Transport`, `Layout`, `LayoutSet`, `SystemId`, `RelPath`.
- Produces:
  - **App folders:** `pub struct AppDirs { pub root: PathBuf }`.
    - `fn resolve() -> Result<AppDirs>` uses `ROMFERRY_HOME`, else `BaseDirs::data_dir()/RomFerry`.
    - `fn profiles(&self) -> PathBuf` (`root/profiles`), `fn snapshots(&self) -> PathBuf` (`root/snapshots`), `fn layouts(&self) -> PathBuf` (`root/layouts`).
  - **Settings:** `#[derive(Default, Serialize, Deserialize)] pub struct Settings { pub library: Option<PathBuf>, pub adb_path: Option<PathBuf> }`.
    - `fn load(&AppDirs) -> Result<Settings>` returns the default if the file is missing.
    - `fn save(&self, &AppDirs) -> Result<()>` writes `root/settings.json` atomically (temp file, then rename).
  - **Marker:**
    - `pub const MARKER_PATH: &str = ".romferry/device.json";`
    - `pub struct Marker { pub id: Uuid, pub name: String }`
    - `pub fn read_marker(t: &dyn Transport) -> Result<Option<Marker>>`
    - `pub fn write_marker(t: &dyn Transport, m: &Marker) -> Result<()>`
  - **Profile types:**
    - `pub enum TransportSpec { Volume, Adb { serial: String } }`, serialized with `#[serde(tag = "kind")]`.
    - `pub struct SystemSetting { pub enabled: bool, #[serde(default)] pub folder: Option<String>, #[serde(default)] pub excluded: BTreeSet<RelPath> }`
    - `pub struct Profile { pub id: Uuid, pub name: String, pub transport: TransportSpec, pub layout: String, pub roms_root: String, pub systems: BTreeMap<SystemId, SystemSetting>, pub reserve_bytes: u64, pub auto_sync: bool }`
    - `impl Profile`: `fn load(dir: &Path, id: Uuid) -> Result<Profile>`, `fn save(&self, dir: &Path) -> Result<()>` (atomic), and `fn mappings(&self, layout: &Layout, rules: &FsRules) -> Result<Vec<SystemMapping>>`.
  - **`pub struct SystemMapping { pub system: SystemId, pub device_folder: RelPath, pub primary: bool }`**
    - Built for enabled systems only.
    - `device_folder` is `roms_root/(override or layout folder)`.
    - An enabled system with neither an override nor a layout folder → `Error::Invalid("no folder for <id>")`.
    - Systems sharing a `device_folder` (compared case-insensitively if `rules.case_insensitive`): exactly one is `primary`. That's the layout's primary if it's enabled, otherwise the alphabetically first. A folder used by one system is always primary.
  - **`pub struct Proposal { pub layout: Option<String>, pub roms_root: String, pub systems: BTreeMap<SystemId, SystemSetting>, pub unmapped: Vec<String>, pub central_sizes: BTreeMap<SystemId, u64>, pub free_space: u64 }`**
  - **`pub fn propose_profile(device: &dyn Transport, layouts: &LayoutSet, layout_override: Option<&str>, central: &dyn Transport, central_layout: &Layout) -> Result<Proposal>`**
    1. Detect the layout, unless one is given.
    2. List the folders under `roms_root`.
    3. Match each folder with `match_folder` (plus `muos_aliases` for muOS). Matched systems become `enabled: true`. Every other system the layout knows becomes `enabled: false`. Folders that don't match go in `unmapped`.
    4. `central_sizes` is the sum of file sizes in each central system folder.

- [ ] **Step 1: Write failing tests.**
  - `appdirs_respects_env`: with `ROMFERRY_HOME` set to a temp dir, `resolve().root` equals it.
  - `settings_roundtrip`: save then load keeps `library`.
  - `marker_roundtrip`: `write_marker` then `read_marker` on `MemoryTransport` returns the same id and name, and the bytes are stored at `.romferry/device.json`.
  - `profile_roundtrip`: save then load is equal (derive `PartialEq`).
  - `mappings_use_override`: onion layout with `gba.folder = Some("GBA2")` → the mapping `device_folder` is `Roms/GBA2`.
  - `mappings_shared_folder_one_primary`: an override pointing two enabled systems at `Roms/ARCADE` → exactly one `primary`.
  - `mappings_error_without_folder`: enabling a system the layout lacks, with no override → `Err`.
  - `propose_detects_onion_and_existing_folders`: a device with `.tmp_update`, `Roms/GBA`, `Roms/FC` and `Roms/Weird` → `layout == Some("onion")`, `gba` and `nes` enabled, `psx` disabled, `unmapped == ["Weird"]`.
- [ ] **Step 2: Run `cargo test -p romferry-core -- appdirs settings_ marker_ profile_ mappings_ propose_`.** Expected: FAIL.
- [ ] **Step 3: Implement the three files.**
- [ ] **Step 4: Run the same command.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(core): settings, device marker, profiles and proposals`.

### Task 6: Snapshot store

**Files:**
- Create: `src/snapshot.rs`

**Interfaces:**
- Produces:
  - `#[derive(Clone, Debug, PartialEq)] pub struct SnapEntry { pub system: SystemId, pub path: RelPath, pub size: u64, pub qhash: QuickHash, pub central_mtime: i64, pub device_mtime: i64 }`. `path` is relative to the system folder. An entry means both sides held identical content at the last sync.
  - `pub struct Snapshot`, with:
    - `fn open(path: &Path) -> Result<Snapshot>`. Creates the table `entries(system TEXT, path TEXT, size INTEGER, qhash TEXT, central_mtime INTEGER, device_mtime INTEGER, PRIMARY KEY(system, path))`.
    - `fn entries(&self, system: &SystemId) -> Result<BTreeMap<RelPath, SnapEntry>>`
    - `fn upsert(&self, e: &SnapEntry) -> Result<()>`
    - `fn remove(&self, system: &SystemId, path: &RelPath) -> Result<()>`
    - `fn rename(&self, system: &SystemId, from: &RelPath, to: &RelPath) -> Result<()>`
    - `fn rename_prefix(&self, system: &SystemId, from_dir: &RelPath, to_dir: &RelPath) -> Result<usize>`
  - Snapshot file location: `AppDirs::snapshots()/<profile uuid>.sqlite`. This one file per device records both sides, which covers the spec's "central library snapshot" for that device.

- [ ] **Step 1: Write failing tests.**
  - `snapshot_upsert_and_read`
  - `snapshot_rename`
  - `snapshot_rename_prefix_moves_only_children`: renaming `Game/` to `Game2/` moves `Game/a` and `Game/b`, but not `GameX/c`.
  - `snapshot_persists_across_open`
- [ ] **Step 2: Run `cargo test -p romferry-core snapshot_`.** Expected: FAIL.
- [ ] **Step 3: Implement with `rusqlite`.** `rename_prefix` uses `path = ?from || '/' || …` matching on the `from/` prefix only. Turn on `PRAGMA journal_mode=WAL`.
- [ ] **Step 4: Run `cargo test -p romferry-core snapshot_`.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(core): SQLite snapshot store`.

### Task 7: Scan

**Files:**
- Create: `src/scan.rs`

**Interfaces:**
- Consumes: `Transport`, `IgnoreSet`, `SystemMapping`, `Layout`, `Snapshot`, `RelPath`.
- Produces:
  - **`Resolver`:** `pub struct Resolver { … }`.
    - `fn new(central_layout: &Layout, mappings: &[SystemMapping]) -> Result<Resolver>`
    - `fn central(&self, s: &SystemId, rel: &RelPath) -> RelPath` returns `central folder/rel`.
    - `fn device(&self, s: &SystemId, rel: &RelPath) -> RelPath` returns `device_folder/rel`.
    - `fn central_folder(&self, s: &SystemId) -> &RelPath`, `fn device_folder(&self, s: &SystemId) -> &RelPath`, `fn systems(&self) -> impl Iterator<Item = &SystemId>`.
  - **Inventory types:**
    - `#[derive(Clone, Copy, Debug, PartialEq)] pub struct SideFile { pub size: u64, pub mtime: i64 }`
    - `pub struct SystemInventory { pub central: BTreeMap<RelPath, SideFile>, pub device: BTreeMap<RelPath, SideFile> }`. Keys are relative to the system folder.
    - `pub struct Inventory { pub systems: BTreeMap<SystemId, SystemInventory>, pub central_partials: Vec<RelPath>, pub device_partials: Vec<RelPath> }`. Partial paths are full transport paths.
  - **`pub fn scan(central: &dyn Transport, central_ignore: &IgnoreSet, device: &dyn Transport, device_ignore: &IgnoreSet, resolver: &Resolver, mappings: &[SystemMapping], snapshot: &Snapshot) -> Result<Inventory>`**
    - Scans **only** enabled systems' folders.
    - Ignored files are dropped, and partial files are collected.
    - **Shared device folders** are listed once. Each file goes to the system whose snapshot already has that path, and otherwise to the primary.

- [ ] **Step 1: Write failing tests.**
  - `scan_maps_device_folder_to_system`: central `gba/a.gba`, device `Roms/GBA/b.gba` (onion) → `systems["gba"]` has `central["a.gba"]` and `device["b.gba"]`.
  - `scan_skips_disabled_systems`: with `psx` disabled, `MemoryTransport::listed_dirs()` for the device contains no `Roms/PS`.
  - `scan_drops_ignored_collects_partials`: device `Roms/GBA/Imgs/x.png`, `Roms/GBA/._b.gba` and `Roms/GBA/c.gba.romferry-partial` → no device entries, and `device_partials == ["Roms/GBA/c.gba.romferry-partial"]`.
  - `scan_shared_folder_uses_snapshot_then_primary`: `arcade` (primary) and `mame` share `Roms/ARCADE`. The snapshot has `mame/x.zip`. The device has `x.zip` and `y.zip`. Result: `x.zip` is under `mame`, `y.zip` under `arcade`.
- [ ] **Step 2: Run `cargo test -p romferry-core scan_`.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run `cargo test -p romferry-core scan_`.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(core): scan both sides into an inventory`.

### Task 8: Planner, part 1: three-way diff and change detection

**Files:**
- Create: `src/plan/mod.rs`, `src/plan/diff.rs`

**Interfaces:**
- Consumes: `Inventory`, `SnapEntry`, `QuickHash`, `Profile`, `FsRules`.
- Produces, in `plan/mod.rs`:
  - `pub enum Side { Central, Device }`
  - `pub enum Resolution { KeepBoth, UseCentral, UseDevice }`
  - `pub enum ConflictKind { BothModified, BothNew, RenamedDifferently { central_to: RelPath, device_to: RelPath } }`
  - `pub enum Action`. Each variant carries `system: SystemId`; paths are relative to the system folder.
    - `Push { system, path, size, qhash: Option<QuickHash> }`
    - `Pull { system, path, size, qhash: Option<QuickHash> }`
    - `RenameOnDevice { system, from, to }`
    - `RenameInCentral { system, from, to }`
    - `RenameFolderOnDevice { system, from, to }`
    - `RenameFolderInCentral { system, from, to }`
    - `DeleteOnDevice { system, path, size }`
    - `Exclude { system, path }`
    - `Adopt { system, path, size }`
    - `Forget { system, path }`
    - `Conflict { system, path, kind: ConflictKind, resolution: Resolution }`
    - `NameMismatch { system, central: RelPath, device: RelPath, keep: Side }`
  - `pub struct PlanIssue { pub system: Option<SystemId>, pub path: Option<RelPath>, pub kind: IssueKind }`
  - `pub enum IssueKind { Name(NameProblem), InsufficientSpace { needed: u64, available: u64 }, MassDeletion { side: Side, missing: usize, total: usize }, CaseCollision { other: RelPath } }`
  - `pub struct Plan { pub actions: Vec<Action>, pub issues: Vec<PlanIssue>, pub push_bytes: u64, pub pull_bytes: u64, pub device_free_after: i64 }`
  - `pub trait Hasher { fn hash(&self, side: Side, system: &SystemId, path: &RelPath, size: u64) -> Result<QuickHash>; }`. This lets the planner hash lazily through the right transport, and lets tests use a fake.
  - `pub struct PlanInput<'a> { pub inventory: &'a Inventory, pub snapshot: &'a BTreeMap<SystemId, BTreeMap<RelPath, SnapEntry>>, pub profile: &'a Profile, pub device_rules: FsRules, pub device_free: u64, pub hasher: &'a dyn Hasher }`
  - `pub fn build_plan(input: &PlanInput) -> Result<Plan>` runs `diff`, then `renames` (Task 9), then `checks` (Task 10).
- Produces, in `plan/diff.rs`: `pub(crate) fn diff(input: &PlanInput) -> Result<Vec<Action>>`, run for each system with C = central now, D = device now, S = snapshot.

**Change detection.** A file is "changed" compared with S when either:
- its size differs, or
- its mtime differs by more than 2 s, *and* it isn't within 2 s of exactly ±3600 s, *and* `hasher.hash(...)` differs from `S.qhash`.

The hash is computed only in that last case.

| S | C | D | Result |
|---|---|---|---|
| yes | yes | yes | Nothing changed: nothing. One side changed: `Push` (C changed) or `Pull` (D changed). Both changed: `Conflict{BothModified, KeepBoth}` |
| yes | no | yes | `DeleteOnDevice` |
| yes | yes | no | `Exclude` |
| yes | no | no | `Forget` |
| no | yes | no | `Push`, unless `path` is in `profile.systems[s].excluded` |
| no | no | yes | `Pull` |
| no | yes | yes | Same size: `Adopt`. Different size: `Conflict{BothNew, KeepBoth}` |

- [ ] **Step 1: Write failing tests in `diff.rs`.** Use a `FakeHasher` built on a `HashMap`, and build the inventory by hand.
  - One test per table row: `row_unchanged_noop`, `row_central_modified_pushes`, `row_device_modified_pulls`, `row_both_modified_conflict`, `row_central_deleted_deletes_on_device`, `row_device_deleted_excludes`, `row_both_deleted_forgets`, `row_new_central_pushes`, `row_new_central_excluded_skipped`, `row_new_device_pulls`, `row_both_new_same_size_adopts`, `row_both_new_diff_size_conflict`. Each asserts the exact single `Action` in the result.
  - `dst_shift_is_not_a_change`: same size, device mtime = S + 3600 → no actions, and `FakeHasher` records zero calls.
  - `mtime_change_same_hash_is_not_a_change`: mtime + 100, hash equal to S → no action.
  - `nfd_and_nfc_are_same_file`: the central key built from `"Poke\u{301}mon.gba"` and the device key from `"Pokémon.gba"` (both via `RelPath::new`) → `Adopt`, not `Push` + `Pull`.
- [ ] **Step 2: Run `cargo test -p romferry-core row_ dst_ mtime_ nfd_`.** Expected: FAIL.
- [ ] **Step 3: Implement `diff()`, and a `build_plan` that calls it.** `renames` and `checks` stay as identity stubs for now.
- [ ] **Step 4: Run the same command.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(core): three-way diff planner`.

### Task 9: Planner, part 2: renames, folder renames, name mismatch, case

**Files:**
- Create: `src/plan/renames.rs`
- Modify: `src/plan/mod.rs` (wire into `build_plan`)

**Interfaces:**
- Produces: `pub(crate) fn detect_renames(input: &PlanInput, actions: Vec<Action>) -> Result<Vec<Action>>`.

Rules, applied per system in this order:

1. **Device rename.** Pair an `Exclude{old}` with a `Pull{new}` on the same system when `size(new) == S[old].size` and `hasher.hash(Device, new) == S[old].qhash`. Replace the pair with `RenameInCentral{old → new}`. Each `old` pairs with at most one `new`; on ties, take the lexicographically first `new`.
2. **Central rename.** Pair a `DeleteOnDevice{old}` with a `Push{new}` in the same way, hashing the Central side. Replace the pair with `RenameOnDevice{old → new}`.
3. **Renamed differently.** If `old` was renamed on both sides to different names → `Conflict{RenamedDifferently, KeepBoth}`.
4. **Folder coalescing.** Group `RenameOn{X}` actions by `(old parent, new parent)`. If the group covers every S entry under the old parent and nothing else remains there on that side, replace the group with one `RenameFolder{On|In}{X}{old parent → new parent}`.
5. **First-sync name mismatch.** Only for systems whose S is empty. Pair a `Push{c}` with a `Pull{d}` when they have equal size and equal hash (Central for c, Device for d). Replace the pair with `NameMismatch{central: c, device: d, keep: Central}`.
6. **Case-only difference.** When `device_rules.case_insensitive` and a `Push{c}`/`Pull{d}` pair has `c.fold_case() == d.fold_case()`:
   - equal size → `RenameOnDevice{d → c}`;
   - otherwise → `Conflict{BothNew, KeepBoth}`.

- [ ] **Step 1: Write failing tests.**
  - `device_rename_detected`: S has `a.gba`, C has `a.gba`, D has `b.gba` with the same hash → exactly `[RenameInCentral{a → b}]`.
  - `central_rename_detected`: the mirror case → `[RenameOnDevice{a → b}]`.
  - `rename_needs_hash_match`: same size, different hash → `Exclude` + `Pull` stay as they are.
  - `renamed_differently_conflict`.
  - `folder_rename_coalesced`: S has `Game/1.bin`, `Game/2.bin` and `Game/g.cue`; all three are renamed on the device to `Game (USA)/…` → exactly `[RenameFolderInCentral{Game → Game (USA)}]`.
  - `partial_folder_move_not_coalesced`: only 2 of the 3 files are moved → two file renames.
  - `first_sync_name_mismatch`: S is empty, C has `Zelda.gba`, D has `Legend of Zelda.gba` with the same hash → `[NameMismatch{keep: Central}]`.
  - `case_only_difference_is_rename_not_conflict`: case-insensitive rules, S is empty, C has `Mario.zip`, D has `mario.zip` with the same size → `[RenameOnDevice{mario.zip → Mario.zip}]`.
- [ ] **Step 2: Run `cargo test -p romferry-core -- rename folder_ first_sync case_only partial_folder`.** Expected: FAIL.
- [ ] **Step 3: Implement, and wire it into `build_plan`.**
- [ ] **Step 4: Run the same command, then `cargo test -p romferry-core`.** Expected: all PASS.
- [ ] **Step 5: Commit** with message `feat(core): rename, folder-rename and name-mismatch detection`.

### Task 10: Planner, part 3: device checks, space, mass-deletion guard, safety

**Files:**
- Create: `src/plan/checks.rs`
- Modify: `src/plan/mod.rs`

**Interfaces:**
- Produces:
  - `pub(crate) fn apply_checks(input: &PlanInput, actions: Vec<Action>) -> (Vec<Action>, Vec<PlanIssue>, PlanTotals)`
  - `pub const MASS_DELETE_MIN: usize = 20;`
  - `pub const MASS_DELETE_RATIO: f64 = 0.5;`
  - `impl Plan`:
    - `fn is_blocked(&self) -> bool`: any `InsufficientSpace` or `MassDeletion` issue.
    - `fn is_safe(&self) -> bool`: not blocked, and no `DeleteOnDevice`, `Conflict` or `NameMismatch` actions.
    - `fn deletions(&self) -> usize`
    - `fn summary(&self) -> PlanSummary`
  - `pub struct PlanSummary { pub push: usize, pub pull: usize, pub renames: usize, pub deletes: usize, pub conflicts: usize, pub push_bytes: u64, pub pull_bytes: u64 }`

**Checks:**

1. **Device file rules.** For every `Push`, run `device_rules.check(device_path, size)`. The device path is given by `Resolver::device`, so `PlanInput` gains `pub resolver: &'a Resolver`; update the Task 8 tests' builder. If there are problems, drop the `Push` and add `IssueKind::Name` issues.
2. **Case collisions.** On case-insensitive devices, two `Push` actions whose device paths fold to the same string → drop the second and add a `CaseCollision` issue.
3. **Mass deletion.** For each system with `S.len() >= MASS_DELETE_MIN`:
   - If C is missing more than `MASS_DELETE_RATIO × S.len()` of the S entries → a `MassDeletion{side: Central}` issue.
   - Do the same for D with `side: Device`.
4. **Space.** `device_free_after = device_free + delete bytes − push bytes − bytes overwritten by Push-over-existing`. If `device_free_after < profile.reserve_bytes` → `InsufficientSpace{needed: push_bytes, available: device_free − reserve}`.

- [ ] **Step 1: Write failing tests.**
  - `push_too_big_for_fat_dropped_with_issue`
  - `reserved_name_dropped_on_ntfs`
  - `case_collision_detected`
  - `mass_deletion_blocks_plan`: S has 30 entries, C has 0 → `is_blocked()`, and the issue is `MassDeletion{Central, 30, 30}`.
  - `small_system_no_mass_guard`: S has 5, C has 0 → not blocked.
  - `insufficient_space_blocks`
  - `reserve_respected`
  - `is_safe_false_with_delete`
  - `is_safe_true_for_push_pull_rename`
- [ ] **Step 2: Run `cargo test -p romferry-core -- push_too reserved_name case_collision mass_ small_system insufficient reserve_ is_safe`.** Expected: FAIL.
- [ ] **Step 3: Implement, and wire into `build_plan`.**
- [ ] **Step 4: Run `cargo test -p romferry-core`.** Expected: all PASS.
- [ ] **Step 5: Commit** with message `feat(core): plan checks, space and mass-deletion guard`.

### Task 11: Executor

**Files:**
- Create: `src/execute.rs`

**Interfaces:**
- Consumes: `Plan`, `Action`, `Transport`, `Resolver`, `Snapshot`, `Profile`, `QuickHasher`, `Inventory` (for the partial lists).
- Produces:
  - `pub enum Progress { Started { index: usize, total: usize, label: String }, Bytes { done: u64, total: u64 }, Finished { index: usize, ok: bool } }`
  - `pub struct ExecReport { pub done: usize, pub failed: Vec<(String, String)>, pub cancelled: bool }`. Each failure is `(action label, error text)`.
  - `pub struct ExecContext<'a> { pub central: &'a dyn Transport, pub device: &'a dyn Transport, pub resolver: &'a Resolver, pub snapshot: &'a Snapshot, pub profile: &'a mut Profile, pub profiles_dir: &'a Path, pub device_name: &'a str, pub cancel: &'a AtomicBool }`
  - `pub fn execute(plan: &Plan, partials: (&[RelPath], &[RelPath]), ctx: &mut ExecContext, progress: &mut dyn FnMut(Progress)) -> Result<ExecReport>`
  - `pub fn keep_both_name(path: &RelPath, device_name: &str) -> RelPath`. Turns `dir/Game.zip` with `Miyoo` into `dir/Game (Miyoo).zip`.

**Order:**
1. Delete the central and device partial files.
2. Folder renames, then file renames.
3. `DeleteOnDevice`.
4. `Exclude`. Add the path to `profile.systems[s].excluded`, then save the profile once.
5. `Adopt`. Snapshot upsert, with qhash from `central.quick_hash`.
6. `Forget`.
7. `NameMismatch`: rename the side that isn't kept to the kept side's name, then Adopt.
8. `Pull`.
9. `Push`.
10. `Conflict`:
    - `KeepBoth`: rename the device copy to `keep_both_name`, then Pull it, then Push the central original.
    - `UseCentral`: Push.
    - `UseDevice`: Pull.

**Rules:**
- **Copies** go `open_read` on the source → wrap in a reader that feeds `QuickHasher` → `write_file` on the target. After each copy, upsert the snapshot with the streamed qhash and both sides' new mtimes (from `list_files` on the parent or a stat). One action, one snapshot write.
- **Cleanup.** After deletes and renames, call `remove_dir_if_empty` on each parent up to, but not including, the system folder.
- **Cancel.** Check `cancel` before each action and between 1 MiB chunks. On cancel, stop and return `cancelled: true`. The partial file is left for the next run's cleanup.
- **Errors.** An error in one action is recorded in `failed`, and execution continues. An error from `Snapshot` itself aborts with `Err`.

- [ ] **Step 1: Write failing tests**, using `MemoryTransport` for both sides.
  - `push_copies_and_records_snapshot`: after execute, the device has the bytes and the snapshot entry's qhash equals `quick_hash_reader` of those bytes.
  - `rename_on_device_moves_and_updates_snapshot`.
  - `folder_rename_updates_all_children`.
  - `delete_removes_empty_parent_dirs`: deleting `Roms/PS/Game/a.bin`, the last file in `Game/` → `Roms/PS/Game` is gone and `Roms/PS` remains.
  - `exclude_saves_profile`: reload the profile from `profiles_dir` → the path is in `excluded`.
  - `keep_both_produces_two_copies_each_side`.
  - `keep_both_name_format`: `keep_both_name(&p("a/Game.zip"), "Miyoo") == p("a/Game (Miyoo).zip")`.
  - `interrupted_sync_resumes`:
    1. Set `device.fail_writes_after(Some(1500))` on a plan with two 1000-byte pushes. The first push succeeds; the second is recorded in `failed`, and its partial remains.
    2. Clear the failure, re-scan, re-plan and execute.
    3. Result: the partial is deleted, the second file exists once, and the snapshot has exactly two entries.
  - `cancel_stops_before_next_action`: with `cancel` set to true, the first action isn't run and `cancelled == true`.
- [ ] **Step 2: Run `cargo test -p romferry-core -- push_copies rename_on folder_rename delete_removes exclude_saves keep_both interrupted cancel_`.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run `cargo test -p romferry-core`.** Expected: all PASS.
- [ ] **Step 5: Commit** with message `feat(core): plan executor with atomic copies, resume and cancel`.

### Task 12: ADB transport

**Files:**
- Create: `src/transport/adb.rs`, `crates/romferry-core/tests/adb_device.rs`

**Interfaces:**
- Consumes: `Transport`, `FileEntry`, `QuickHash`, `Settings`, and the commands confirmed in Task 0.
- Produces:
  - **`CommandRunner`:** `pub trait CommandRunner: Send + Sync`, with:
    - `fn output(&self, args: &[String]) -> Result<Vec<u8>>`. Returns stdout. A non-zero exit becomes `Error::Adb(stderr)`.
    - `fn stream(&self, args: &[String]) -> Result<Box<dyn Read + Send>>`
  - `pub struct AdbRunner { pub adb: PathBuf, pub serial: String }`. Prefixes every call with `-s <serial>`.
  - `pub fn find_adb(settings: &Settings) -> Option<PathBuf>`. Order:
    1. `settings.adb_path`
    2. `adb` on `PATH`
    3. `/opt/homebrew/bin/adb`
    4. `/usr/local/bin/adb`
    5. `~/Library/Android/sdk/platform-tools/adb`
    6. `%LOCALAPPDATA%\Android\Sdk\platform-tools\adb.exe`
  - `pub struct AdbDevice { pub serial: String, pub state: String }`
  - `pub fn parse_adb_devices(out: &str) -> Vec<AdbDevice>`
  - `pub fn list_adb_devices(adb: &Path) -> Result<Vec<AdbDevice>>`
  - `pub fn sh_quote(s: &str) -> String`. Wraps in single quotes and turns each `'` into `'\''`.
  - `pub struct AdbTransport`, with `fn new(runner: Box<dyn CommandRunner>, root: &str) -> Self`. The root is `/sdcard`, and `fs_kind()` is `FsKind::Android`.

**Commands** (`P` = `sh_quote(root/path)`; trim `\r` from all output):

| Method | Command |
|---|---|
| `list_files` | `shell find P -type f -exec stat -c '%s %Y %n' {} +` (missing dir → `[]`) |
| `list_dirs` | `shell find P -mindepth 1 -maxdepth 1 -type d` |
| `exists` | `shell "[ -e P ] && echo y \|\| echo n"` |
| `quick_hash`, size ≤ 2 × window | `md5sum P` |
| `quick_hash`, larger | `{ head -c 1048576 P; tail -c 1048576 P; } \| md5sum` |
| `open_read` | `exec-out cat P` (streamed) |
| `write_file` | Copy `src` to a temp file under `std::env::temp_dir()`, reporting progress. Then `push tmp P.romferry-partial`, check the size with `stat -c %s`, then `shell mv -f P.romferry-partial P`. The temp file is always removed |
| `rename` | `shell mkdir -p parent && mv -f FROM TO`, with a temp name for case-only renames |
| `delete_file` | `rm -f` |
| `remove_dir_if_empty` | `rmdir P 2>/dev/null; true` |
| `free_space` | `shell df -k root`, last line, 4th column × 1024 |
| `read_small` | `exec-out cat`, after `exists` |
| `write_small` | `write_file` |

- [ ] **Step 1: Write failing tests** with a `FakeRunner` that records args and returns canned stdout per command prefix.
  - `parse_devices_states`: `"List of devices attached\nABC\tdevice\nXYZ\tunauthorized\n\n"` → 2 devices with the correct states.
  - `sh_quote_escapes`: `sh_quote("it's") == "'it'\\''s'"`.
  - `list_files_parses_spaces`: stdout `"123 1700000000 /sdcard/ROMs/gba/Super Mario (USA).gba\r\n"` → `FileEntry{path: "ROMs/gba/Super Mario (USA).gba", size: 123, mtime: 1700000000}`.
  - `quick_hash_uses_head_tail_for_large`: the recorded command contains `head -c 1048576` when `size = 3 MiB`, and `md5sum` alone when `size = 10`.
  - `free_space_parses_df`.
  - `find_adb_prefers_setting`.
- [ ] **Step 2: Run `cargo test -p romferry-core adb`.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run `cargo test -p romferry-core adb`.** Expected: PASS.
- [ ] **Step 5: Write `tests/adb_device.rs`.** It's `#[ignore]` and runs only when `ROMFERRY_ADB_SERIAL` is set. `adb_roundtrip` works in `/sdcard/romferry-test`:
  - `write_file` 3 MiB
  - `list_files` shows it
  - `quick_hash` equals the local `quick_hash_reader`
  - `open_read` bytes are equal
  - `rename` case-only
  - `delete_file`
  - `remove_dir_if_empty`
- [ ] **Step 6: Ask the maintainer to run** `ROMFERRY_ADB_SERIAL=<serial> cargo test -p romferry-core --test adb_device -- --ignored` with the phone attached. Expected: PASS.
- [ ] **Step 7: Commit** with message `feat(core): ADB transport for Android internal storage`.

### Task 13: Volume discovery and Session

**Files:**
- Create: `src/discovery.rs`, `src/session.rs`
- Modify: `src/lib.rs` (re-export the `Session`, `Target`, `Plan`, `Action`, `Progress` and `Profile` types)

**Interfaces:**
- Consumes: everything above.
- Produces:
  - **Volumes:**
    - `pub struct VolumeInfo { pub mount: PathBuf, pub name: String, pub fs: FsKind, pub free: u64, pub removable: bool }`
    - `pub fn list_volumes() -> Vec<VolumeInfo>`. Uses `sysinfo::Disks`. Excludes:
      - `/`, and anything under `/System/Volumes/`,
      - the Windows `%SystemDrive%`,
      - network filesystems (`smbfs`, `nfs`, `afpfs`, `webdav`).
    - `pub fn fs_kind_for_path(p: &Path) -> FsKind`. Finds the mount with the longest matching prefix; falls back to `Other`.
  - **Targets:**
    - `pub enum Target { Volume(PathBuf), Adb(String) }`
    - `impl FromStr for Target`: `adb:SERIAL` → `Adb`, anything else → `Volume`.
    - `impl Display for Target`
  - `pub struct ConnectedDevice { pub target: Target, pub label: String, pub marker: Option<Marker>, pub adb_state: Option<String> }`
  - `pub struct Session { pub dirs: AppDirs, pub settings: Settings, pub catalog: Catalog, pub layouts: LayoutSet }`, with:
    - `fn open(dirs: AppDirs) -> Result<Session>`
    - `fn set_library(&mut self, path: PathBuf) -> Result<()>`. Must be an existing directory.
    - `fn central(&self) -> Result<VolumeTransport>`. Returns `Error::LibraryMissing` if unset, or if it isn't an existing directory.
    - `fn connected_devices(&self) -> Result<Vec<ConnectedDevice>>`. Lists volumes, plus ADB devices when `find_adb` succeeds.
    - `fn open_transport(&self, t: &Target) -> Result<Box<dyn Transport>>`
    - `fn profile_for(&self, t: &Target) -> Result<Option<Profile>>`. Reads the marker, then loads the profile.
    - `fn propose(&self, t: &Target, layout: Option<&str>) -> Result<Proposal>`
    - `fn setup_device(&self, t: &Target, name: &str, proposal: Proposal) -> Result<Profile>`. Writes the marker and saves the profile.
    - `fn save_profile(&self, p: &Profile) -> Result<()>`
    - `fn plan(&self, t: &Target) -> Result<(Profile, Plan, Inventory)>`
    - `fn sync(&self, t: &Target, plan: &Plan, inv: &Inventory, cancel: &AtomicBool, progress: &mut dyn FnMut(Progress)) -> Result<ExecReport>`
    - `fn remove_system_from_device(&self, t: &Target, system: &SystemId) -> Result<usize>`. Deletes that system's device folder contents and disables it in the profile.
    - `fn clean_appledouble(&self, t: &Target) -> Result<usize>`. Deletes `._*` files under the profile's `roms_root`.
  - The `Hasher` given to the planner maps `Side::Central` to the central transport and `Side::Device` to the device transport.

- [ ] **Step 1: Write failing tests**, with `ROMFERRY_HOME` set to a temp dir and the library and device as temp dirs used through `Target::Volume`.
  - `central_missing_is_error`: the library is set to a dir, which is then deleted → `plan()` errors with `LibraryMissing`.
  - `target_parse`: `"adb:R5CT"` → `Adb("R5CT")`; `"/Volumes/MIYOO"` → `Volume`.
  - `setup_then_profile_for_finds_device`.
  - `plan_then_sync_roundtrip`: library `gba/a.gba`, an onion-layout device with `Roms/GBA/b.gba` → after sync, both sides have both files. A second `plan()` has no actions.
  - `remove_system_from_device_deletes_and_disables`.
- [ ] **Step 2: Run `cargo test -p romferry-core -- central_missing target_parse setup_then plan_then remove_system`.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run `cargo test -p romferry-core`.** Expected: all PASS.
- [ ] **Step 5: Commit** with message `feat(core): device discovery and Session orchestration`.

### Task 14: CLI and end-to-end test

**Files:**
- Modify: `crates/romferry-cli/src/main.rs`
- Create: `crates/romferry-cli/src/render.rs`, `crates/romferry-cli/tests/e2e.rs`

**Interfaces:**
- Consumes: the `Session` API (Task 13).
- Produces these commands (clap derive):

| Command | Behaviour |
|---|---|
| `romferry init --library <PATH>` | `set_library` |
| `romferry devices` | One line per device: `<target>  <label>  <profile name or "new">` |
| `romferry setup <TARGET> --name <NAME> [--layout ID] [--enable a,b] [--disable c]` | Prints the proposal (layout, enabled systems with central sizes, free space, unmapped folders), applies the flags, then `setup_device` |
| `romferry profile <TARGET> [--enable ..] [--disable ..] [--folder sys=Name]... [--reserve <SIZE>] [--auto-sync on\|off]` | Edits and saves the profile. `SIZE` accepts `500M`, `2G` or plain bytes |
| `romferry plan <TARGET>` | Prints the plan via `render::plan`, grouped by system, then a summary line and the issues |
| `romferry sync <TARGET> [--yes] [--resolve keep-both\|central\|device]` | Plans and prints. Blocked → exit code 2. Not `is_safe()` and no `--yes` → prompts `Proceed? [y/N]`. Ctrl-C (`ctrlc` crate) sets the cancel flag. Progress goes to stderr. Exit code 1 if anything failed |
| `romferry include <TARGET> <system>/<path>` | Removes an exclusion |
| `romferry remove-system <TARGET> <system>` | Asks for confirmation, or accepts `--yes` |
| `romferry clean-appledouble <TARGET>` | |

- **Summary line format**, used by `render::summary`: `↑{push} ↓{pull} ↻{renames} ✕{deletes} ⚠{conflicts}  {bytes} to copy`. Bytes are shown in human units (`4.2 GB`).
- The `render` functions are `pub fn plan(p: &Plan) -> String`, `pub fn summary(s: &PlanSummary) -> String` and `pub fn bytes(n: u64) -> String`.

- [ ] **Step 1: Write failing tests in `tests/e2e.rs`** using `assert_cmd` with `ROMFERRY_HOME` set to a temp dir. A `lib/` folder holds `gba/a.gba`, `psx/x.bin` and `snes/s.sfc`. `dev/` is an Onion-style folder with `.tmp_update/`, `Roms/GBA/b.gba` and `Roms/SFC/`.
  - `e2e_first_sync`:
    - Run `init`, then `setup dev --name Miyoo`, then `sync dev --yes`.
    - Expected: `lib/gba/b.gba` and `dev/Roms/GBA/a.gba` exist, `dev/Roms/SFC/s.sfc` exists, and `dev/Roms/PS` doesn't (psx wasn't enabled).
  - `e2e_device_rename_flows_to_central`:
    - After the first sync, rename `dev/Roms/GBA/b.gba` to `c.gba`, then `sync dev`.
    - Expected: `lib/gba/c.gba` exists, `lib/gba/b.gba` doesn't, and the exit code is 0 with no prompt, because the plan is safe.
  - `e2e_device_delete_keeps_central_and_excludes`:
    - Delete `dev/Roms/GBA/a.gba`, sync, then sync again.
    - Expected: `lib/gba/a.gba` still exists and `dev/Roms/GBA/a.gba` is not re-created.
  - `e2e_blocked_exit_code`:
    - Create 25 files in `lib/gba`, sync, then delete all 25 from `lib` and run `sync dev --yes`.
    - Expected: exit code 2, and stdout contains `Blocked: 25 of 25 files are missing from the library (gba)`. `render::plan` uses exactly this wording for `MassDeletion{Central}`, with `from the device` for the `Device` side.
  - `render_bytes`: `bytes(4_200_000_000) == "4.2 GB"`.
- [ ] **Step 2: Run `cargo test -p romferry-cli`.** Expected: FAIL.
- [ ] **Step 3: Implement `main.rs` and `render.rs`.**
- [ ] **Step 4: Run `cargo test --workspace`, then `cargo clippy --all-targets -- -D warnings`.** Expected: PASS, no warnings.
- [ ] **Step 5: Manual check.**
  - Run `cargo run -p romferry-cli -- devices` with a USB stick inserted. It should be listed.
  - With the phone attached, an `adb:<serial>` line should appear. Run `setup` and `plan` against it, and ask the maintainer to review the proposal.
- [ ] **Step 6: Update `README.md`.**
  - Change the status line to "CLI usable; tray app in progress".
  - Add a "Try the CLI" section with the `init`, `setup`, `plan` and `sync` commands.
- [ ] **Step 7: Commit** with message `feat(cli): romferry command-line interface and end-to-end tests`.

---

## Later plans (not in scope here)

- **Plan 2, tray app.** Tauri v2 app, identifier `com.aaronprice.RomFerry`, accent `#FF9500`. It covers:
  - polling `Session::connected_devices` every 2 s,
  - notifications with Review and Sync,
  - the profile editor,
  - the preview window, including picking resolutions for conflicts and name mismatches,
  - progress, cancel and eject.
- **Plan 3, distribution.**
  - Signed and notarized universal macOS build.
  - Signed Windows MSI or NSIS installer.
  - Release workflow and updater.
  - In-app help for installing `adb` and enabling USB debugging.
