# MusicPlayer

MusicPlayer is an experimental desktop player and local music-library manager written in C++ with Qt Widgets. It was started in 2019 and uses Qt Multimedia for playback, TagLib for reading audio-file metadata, and SQLite for the library catalog.

**Design direction:** The original concept was an Apple Music-inspired desktop music library and player. The mockups (which label the application “muse”) show a dark interface, library and playlist sidebar, genre/artist/album browsers, a track list, and a persistent now-playing area with artwork. This is an intended visual direction for local music playback, not an implementation of the Apple Music streaming service.

**Status:** unfinished prototype. The last source update reviewed for this documentation was [October 30, 2019](https://github.com/aesycos/MusicPlayer/commit/2c723ca9fff0889c3d453ce8c706f8cbbe8145eb). The source contains known integration problems; it is not a ready-to-install player.

## What the project contains

- A custom frameless player window with a library table and genre, artist and album lists.
- Local-file playback, volume controls, playback progress, and now-playing metadata and artwork via `QMediaPlayer`.
- An experimental recursive MP3 importer that reads tags and track duration through TagLib.
- A SQLite-backed library model and JSON settings for library location, database name, columns, watched folders and volume.
- Search, dashboard, settings and metadata-editor layouts; these are not all implemented end to end.

## Screenshots

These screenshots show the original interface at different window sizes.

![Fullscreen view](fullscreen.png)

![Floating window](floating.png)

![Smallest window](smallest.png)

## Development setup

The original README specified the following minimum versions:

- Qt 5.12.3 (Core, GUI, Widgets, Multimedia, Multimedia Widgets and SQL).
- TagLib 1.11.1 (including its development headers/library).
- SQLite 3.29.0, with Qt's QSQLITE driver available at runtime.

You also need a C++11 compiler, Qt 5's `qmake` and a compatible build tool such as Make. Qt Creator is optional. Use Qt 5 rather than Qt 6: the project uses Qt 5 APIs such as `QMediaContent` and `QMediaPlayer::setMedia`. Multimedia playback also depends on the platform's Qt multimedia backend and codec support.

The intended development workflow on a Unix-like platform is:

```sh
git clone https://github.com/aesycos/MusicPlayer.git
cd MusicPlayer
mkdir -p build
cd build
qmake ../MusicPlayer.pro
make
```

Use the Qt 5 qmake executable if your distribution ships multiple versions. The qmake project links `-ltag`; make sure the compiler can find TagLib headers and the linker can resolve the library. The expected executable, when the existing source issues have been resolved, is `./MusicPlayer`.

Alternatively, open [MusicPlayer.pro](MusicPlayer.pro) directly in Qt Creator and select a Qt 5 Desktop kit. The checked-in `MusicPlayer.pro.user` is an old machine-specific Qt Creator configuration, not a portable setup file.

**Build status:** the commands above describe the intended build, not a tested successful build. The source was statically reviewed for this documentation, and likely compile/runtime blockers are listed below.

## Configuration and local data

[config/config.json](config/config.json) shows the original settings format. It is embedded as a Qt resource by [resources.qrc](resources.qrc), but the startup code does not yet reliably load that resource. There are also machine-specific example paths in the file. The library is intended to catalog tracks in an SQLite database; the selected paths should point to disposable test data while restoring the project.

| JSON setting | Intended use |
| --- | --- |
| `Library Path` | Directory containing the library database |
| `Database` | SQLite database file name (original example: `library.db`) |
| `Watched Folders` | Directories selected for library import |
| `Default Columns` | Track table column labels |
| `Volume` | Initial playback volume |

The current settings implementation is incomplete: external configuration loading and persistence are not functional, and the add-folder UI does not yet invoke the import routine.

## Repository layout

| File or directory | Responsibility |
| --- | --- |
| [main.cpp](main.cpp) | Qt application entry point |
| [mainwindow.cpp](mainwindow.cpp), [mainwindow.h](mainwindow.h), [mainwindow.ui](mainwindow.ui) | Main interface, media player, folder selection and library display |
| [dbmanager.cpp](dbmanager.cpp), [dbmanager.h](dbmanager.h) | SQLite schema, catalog queries and metadata operations |
| [settings.cpp](settings.cpp), [settings.h](settings.h) | JSON settings parsing and configuration state |
| [editmetadata.ui](editmetadata.ui) | Draft metadata editor form |
| [MusicPlayer.pro](MusicPlayer.pro) | qmake target, Qt dependencies and source/resource declarations |
| [resources.qrc](resources.qrc), [icons/](icons/), [config/](config/) | Packaged icons and default settings |

## Current limitations and next steps

The following are observations from the source, not claims of runtime verification:

1. **Restore a clean build.** The MP3 importer references old enum names such as `PATH` and `ARTIST`, while the database header defines `TAG_PATH` and `TAG_ARTIST`. Align the importer with the current API.
2. **Repair first-run configuration.** Startup constructs settings from an unnamed `QFile`, rather than loading the bundled JSON resource. Guard failed loading and initialize defaults before accessing settings and the database.
3. **Finish the database migration.** Schema creation uses singular table names (e.g. `Artist`, `Album`, `Genre`), while older insertion and lookup methods still use plural names and refer to a track artist column not defined by the current schema. Reconcile the schema and queries, and test with a fresh SQLite database.
4. **Complete import and playback workflows.** Wire the selected-folder list to the importer, handle unsupported or invalid audio files safely, reconcile library column order with playback path lookup, and correct the play/pause control.
5. **Add tests and packaging.** Verify a clean build, startup with fresh settings, MP3 import and track selection/playback against a disposable library before offering releases. No automated test suite was found in the reviewed tree.

## License

(c) 2019 Jacob Petriella

The original README states:

> This is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
>
> This software is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.
>
> You should have received a copy of the GNU General Public License along with this app. If not, see <https://www.gnu.org/licenses/>.

The committed [LICENSE](LICENSE) instead contains the GNU Lesser General Public License version 3 (LGPL-3.0). Both original notices are retained; the discrepancy requires the copyright holder to clarify the intended license.
