# CLAUDE.md

## What this is

**umcut** = fork of [Shotcut](https://github.com/mltframework/shotcut) (Qt 6 / C++ / QML video editor on MLT) for Unutrašnja monarhija. Upstream code is mostly untouched; umcut adds a few features marked `UM` / `um-` in names.

- Remotes: `origin` = markostojanovic087/umcut, `upstream` = mltframework/shotcut.
- `master` mirrors upstream; umcut work lives on `dev` and `feat/*` / `feature/*` branches (PRs into `dev`).
- Commit style: `feat: ...` (conventional-ish, lowercase).

## Build

CMake + Ninja, out-of-tree in `build/` (gitignored; Qt Creator kit `Desktop_Qt_6_9_1-Debug`).

```
cmake --build build -j$(nproc)
```

Requirements: Qt 6 >= 6.4 with modules Charts, Multimedia, Network, OpenGL(Widgets), QuickControls2, QuickWidgets, Sql, Widgets, Xml, DBus (Linux), **WebSockets** (needed since upstream sync Dec 2026; install it in the Qt maintenance tool or `cmake` configure fails), MLT++ >= 7.32 (`mlt++-7`), FFTW. Runtime needs MLT, FFmpeg, Frei0r, SDL.

C++ standard set in CMake is 11 but code uses newer features; follow surrounding code. No test suite in repo.

## Layout

- `src/main.cpp`, `mainwindow.*` — app entry, main window, actions/menus.
- `src/mltcontroller.*` — MLT singleton (`MLT`), playback/producers.
- `src/docks/` — dock widgets (timeline, subtitles, playlist, filters, ...).
- `src/models/` — Qt models (timeline `MultitrackModel`, `SubtitlesModel`, ...).
- `src/commands/` — `QUndoCommand`s; all edits go through `MAIN.undoStack()`.
- `src/jobs/` — background jobs (encode, whisper, ...) queued via `JOBS`.
- `src/qml/` — QML UI: timeline, filter UIs (`filters/*/meta.qml` + `ui.qml`), views.
- `src/widgets/` — C++ widgets; `src/dialogs/`, `src/controllers/`, `src/qmltypes/`.
- `src/util.*` — helpers (`Util::`). `src/settings.*` — `Settings` singleton.
- `CuteLogger/` — logging (`LOG_DEBUG()`, `LOG_ERROR()`). `icons/`, `translations/`, `packaging/`, `scripts/`.

New source files must be added to `src/CMakeLists.txt`; new icons to `icons/resources.qrc`.

## Style

`.clang-format` (Qt Creator style, 4 spaces, 100 cols) is present; CMake option `CLANG_FORMAT` is ON. Format touched code only, avoid reformatting upstream lines (keeps merges clean).

## umcut-specific features (keep when merging upstream)

- **Create Short Tracks** — `TimelineDock::createShortTracks()` (`src/docks/timelinedock.cpp`); duplicates the selected video track into N short-form (1080 wide crop) tracks using an `affineSizePosition` filter. Triggered by `UMMenuLabel` entry in the track menu.
- **Split subtitles** — action `subtitleSplit` in `SubtitlesDock::splitSubtitles()` -> `SubtitlesModel::splitItems()` -> `Subtitles::SplitSubtitlesCommand` (`src/commands/subtitlecommands.*`) -> `Util::splitSentence()` (`src/util.*`, min length `kSubtitleSplitMinSize`). Breaks each subtitle into two lines at the space nearest the middle.
- `src/widgets/ummenulabel.*`, `ummenulabelstyle.*` — custom menu label widget.
- Branding: umcut logo icons (`icons/shotcut-logo-*.png`) and `um-split.png` icons in each icon theme dir. On merge conflicts in these PNGs, take ours.

Hot spots for upstream conflicts: `subtitlesdock.*`, `subtitlesmodel.*`, `timelinedock.*`, `util.*`, `src/CMakeLists.txt`.

## Syncing with upstream

```
git fetch upstream
git checkout -b merge/upstream-shotcut <base>
git merge upstream/master
```

Conflicts so far were additive: keep both sides, then check that function bodies still have their closing braces. Use ours for logo PNGs. Rebuild after merge (upstream adds Qt modules/deps over time).
