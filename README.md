<p align="center">
  <img src="res/banner.png" alt="Vixhor: the main window with the command palette open">
</p>

# Vixhor

**A native file manager for Windows, designed for speed and deep customization.**

**[vixhor.com](https://vixhor.com)** · [Español](https://vixhor.com/es/) · [Download](#download-and-install) · [Features](#features) · [Widget](#desktop-widget) · [Privacy](#privacy) · [License](#license)

Vixhor is a native program written in C (Win32, Direct2D/DirectWrite, WIC), with no framework to install. It needs no account and has no telemetry; it connects to the internet only when you ask it to, and once a day to check for a newer version, which you can turn off (see [Privacy](#privacy)).

- **Speed.** Folders load in the background, so the window never waits for the disk: 10,000 files are drawn in 1–2 ms. Copying many small files is about three to four times faster than the Windows copy function in the project's own benchmark (see [Performance](#performance)).
- **Customization.** Over 160 searchable settings, 25 color schemes, every shortcut can be changed, Vim keys, a view per folder, and profiles to save and share your whole setup.
- **Navigation and preview.** Up to four panels with their own tabs, a command palette (Ctrl+Shift+P) that reaches every command, and a preview of almost anything with Space: Office documents, PDF, pictures, audio, video and books.
- **Safe copying.** Its own copy engine, not the Windows one, designed not to leave half-written files, even after a crash.
- **Everyday tools included.** Batch rename, duplicate finder, folder comparison, checksums, PDF tools, converters, archives and audio tags, so they are at hand without opening another program.

**Intended for** people who handle many files every day (photos, documents, music, backups) and want a faster, more configurable alternative to Explorer. It is not a replacement for specialized software such as a full PDF editor, a photo editor or a backup suite.

**Status:** beta (0.9.6). **Requirements:** Windows 10 or 11, 64-bit; see [Technical details](#technical-details).

## Features

<p align="center"><img src="res/readme/features-highlights.svg" alt="Highlights" width="100%"></p>
<p align="center"><img src="res/readme/showcase-overview.png" alt="Panels, tabs and a preview that plays" width="100%"></p>
<p align="center"><img src="res/readme/features-browse.svg" alt="Browse" width="100%"></p>
<p align="center"><img src="res/readme/features-preview.svg" alt="Preview" width="100%"></p>
<p align="center"><img src="res/readme/features-find.svg" alt="Find and organize" width="100%"></p>
<p align="center"><img src="res/readme/showcase-tidy.png" alt="Find duplicates and Compare and synchronize" width="100%"></p>
<p align="center"><img src="res/readme/features-files.svg" alt="File operations" width="100%"></p>
<p align="center"><img src="res/readme/showcase-rename-print.png" alt="Batch rename and Print list" width="100%"></p>
<p align="center"><img src="res/readme/showcase-inspect.png" alt="Text statistics, checksums and Split file" width="100%"></p>
<p align="center"><img src="res/readme/features-convert.svg" alt="Convert" width="100%"></p>
<p align="center"><img src="res/readme/showcase-convert.png" alt="Convert pictures and PDF pages" width="100%"></p>
<p align="center"><img src="res/readme/showcase-music.png" alt="Audio tags and Convert audio" width="100%"></p>
<p align="center"><img src="res/readme/features-yours.svg" alt="Customization" width="100%"></p>

<h3 align="center">Watch it work</h3>

<p align="center"><b>Quick preview of most files</b></p>

https://github.com/user-attachments/assets/31bd9a81-0778-41b6-9d12-30c653f52603

<p align="center"><b>Compress files into archives</b></p>

https://github.com/user-attachments/assets/2c1879dd-1032-4d21-a17a-76619b9a8585

<p align="center"><b>Copy and move files</b></p>

https://github.com/user-attachments/assets/35e337ed-fdbf-4764-9d11-6d857962fe40

<p align="center"><b>Panes, tabs and layouts, your way</b></p>

https://github.com/user-attachments/assets/1d5c8d55-f0b8-45fe-aa01-a7ee4a3e6eb1

<details>
<summary><b>The same list as text</b></summary>

## Highlights

| | |
|---|---|
| <kbd>Speed</kbd> | Folders load in the background, so the window never waits for the disk. |
| <kbd>Customization</kbd> | Over 160 searchable settings, 25 color schemes, and profiles to save and share your whole setup. |
| <kbd>Command palette</kbd> | Every command one keystroke away. Every shortcut can be changed. |
| <kbd>Safe copy engine</kbd> | Vixhor's own, not the Windows one. Checks the free space first, writes under a temporary name and renames at the end, so a crash never leaves a half-written file. Optional verify. |
| <kbd>Quick View</kbd> | Press Space to preview almost anything: Office, PDF, pictures, audio, video, books, e-mail messages. |
| <kbd>Picture viewer</kbd> | In its own window: zoom, a film strip, details, turn, mirror, full screen, and delete with Undo. |
| <kbd>Compare & sync</kbd> | Two folders side by side, three modes, and Undo, even after a restart. |
| <kbd>Compare files</kbd> | Text, CSV and TSV tables, Word, OpenDocument, RTF and PDF side by side, with their differences. |
| <kbd>Phones & cameras</kbd> | Connected by USB: browse them with thumbnails and copy files in both directions. |
| <kbd>Find duplicates</kbd> | Identical files, and similar pictures that were resized or re-saved. |
| <kbd>Smart eject</kbd> | Says which program holds the drive, and can close it for you. |
| <kbd>Audio tags</kbd> | Identify songs by their sound, find covers online, rename from tags. |
| <kbd>Converters</kbd> | Pictures, audio, PDF, documents and data into other formats, in one click. |
| <kbd>PDF tools</kbd> | Merge, split, rotate and extract pages. PDF to Word and Excel. A lighter copy of PDF and PowerPoint files. |
| <kbd>Archives</kbd> | Built in, no 7-Zip or WinRAR needed. ZIP, 7z, RAR and tar (also tar.gz and tar.xz) open as folders; CAB, self-extracting .exe and single .gz, .xz, .bz2 and .zst files are extracted. Extract with a password (AES) and multi-part RAR. Create ZIP and 7z with AES-256, one archive for all or one per item. Add, rename and delete files inside a ZIP or 7z, with Undo. **Remove Password in one click** for a ZIP or 7z: it uses a saved password or asks for the current one, and makes an unprotected copy; it does not crack passwords. |

## Browse

| | |
|---|---|
| <kbd>Tabs</kbd> | Drag, pin and lock tabs. The whole session comes back next time. |
| <kbd>7 views</kbd> | Details, list, icons (32–256 px), tiles, tree, columns and flat. |
| <kbd>Columns view</kbd> | Cascading columns, as in the macOS Finder. |
| <kbd>Flat view</kbd> | Every file of every subfolder in one list. |
| <kbd>Tree view</kbd> | Open folders in place, with guide lines to the item you point at. |
| <kbd>Group by</kbd> | Category, type, date, size or name, with four header styles. |
| <kbd>Per-folder views</kbd> | Each folder remembers its view, sort, columns and groups. |
| <kbd>Folder sizes</kbd> | Real sizes of folders, in the background, per kind of drive. |
| <kbd>Long paths</kbd> | Paths up to 32,767 characters work everywhere. |
| <kbd>Network</kbd> | The computers on your network and their shared folders. Map and disconnect network drives. |
| <kbd>Taskbar menu</kbd> | Right-click the Vixhor icon on the taskbar for your first bookmarks, recent folders, New window and Search files. |

## Preview

| | |
|---|---|
| <kbd>Documents</kbd> | Word, Excel, PowerPoint and PDF, safely out of process. |
| <kbd>Pictures</kbd> | Zoom, pan, a mini-map, and rotate the file for good. |
| <kbd>Audio player</kbd> | Cover, tags, waveform and a live glowing spectrum. Play all the songs of a folder with a playlist and a mini player, and read their lyrics (from a .lrc file, the tags or lrclib.net) or save them in the song, with Undo. |
| <kbd>Video</kbd> | Plays in Vixhor's own player: sound with a choice of device, speed without a change of pitch, audio tracks, subtitles and a cinema mode. Before you press play: codec, tracks and four frames of the film. |
| <kbd>Books & comics</kbd> | Read EPUB, CBZ and CBR in the preview. |
| <kbd>Markdown</kbd> | Rendered, with working links and headings. |
| <kbd>HTML pages</kbd> | Web pages shown as in Microsoft Edge, through WebView2. |
| <kbd>E-mail</kbd> | .eml messages with who wrote them, to whom and when; open and save their attachments. |
| <kbd>Inside archives</kbd> | See what a ZIP, 7z, RAR, ISO or tar holds without extracting; also the start of what is packed alone in a .gz, .xz, .bz2 or .zst. |
| <kbd>Folder map</kbd> | A folder's structure as a tree with sizes. |
| <kbd>Hex</kbd> | The bytes of any file. |
| <kbd>Own window</kbd> | Move the preview to another screen; it follows the selection, and opens again at once after you close it. Lock a window on its file and the next file opens in another one. |
| <kbd>DNA files</kbd> | FASTA and FASTQ records as cards, with a band of statistics (GC, N50, quality) on a solid-state drive, and AB1 chromatograms with bases and quality. |
| <kbd>CSV / TSV tables</kbd> | A grid with a fixed header row, search, and copying of cells, rows or columns, even for files of several GB. |
| <kbd>Fonts</kbd> | A sample you can edit, sizes and characters. Install and uninstall fonts for your user, with no administrator rights. |

## Find and organize

| | |
|---|---|
| <kbd>Search</kbd> | Names or the text inside files, Office documents included. Results as they are found. |
| <kbd>Query syntax</kbd> | `ext:pdf size:>10MB modified:<7d tag:work`, with suggestions. |
| <kbd>Advanced search</kbd> | A simple form that builds the query for you, regular expressions included. Save searches. |
| <kbd>Tags</kbd> | Colors and words, kept even when files are renamed or moved. |
| <kbd>Workspaces</kbd> | Collect files from anywhere into one virtual folder. |
| <kbd>Comments</kbd> | A note on any file or folder, in its own column. |
| <kbd>Folder colors</kbd> | Ten colors or your own, plus 40 glyphs on the folder. |
| <kbd>Folder contents</kbd> | Big folder icons show what they hold, photos included. |

## File operations

| | |
|---|---|
| <kbd>Undo / Redo</kbd> | Rename, move, copy, create and delete, all undoable. |
| <kbd>Batch rename</kbd> | 15 kinds of steps, EXIF and regex, a live preview and templates. |
| <kbd>Advanced paste</kbd> | Paste only newer, only changed, or verified. |
| <kbd>Edit dates</kbd> | Change created, modified and accessed dates of many files at once. |
| <kbd>Drag & drop</kbd> | Between panels, tabs, the sidebar and other programs. |
| <kbd>Context menu</kbd> | Searchable, with pinned commands. Three styles, Windows 11 included. |
| <kbd>Recycle Bin</kbd> | Browse it, restore files, see where they came from. |
| <kbd>Clean up</kbd> | Find and remove empty files and folders. |
| <kbd>Unlock file</kbd> | See which program holds a file, and close it. |
| <kbd>Checksums</kbd> | MD5, SHA-1, SHA-256, SHA-384, SHA-512, CRC-32, xxHash64. Create and verify. |
| <kbd>Split & join</kbd> | Cut big files into parts and put them back together. |
| <kbd>Print list</kbd> | A folder's contents to the printer, PDF, Excel, CSV or HTML. |
| <kbd>Text statistics</kbd> | Lines, words, encoding and line endings of many text files at once. |
| <kbd>Passwords</kbd> | Remember the password of an archive or a PDF and it opens by itself next time. A lock on protected files. Remove Password makes an unprotected copy of a PDF, ZIP or 7z and needs the current password (a saved one is used by itself, and for a ZIP or 7z it is one click): it does not crack or guess passwords. |
| <kbd>Copy to / Move to</kbd> | F6 and Ctrl+Shift+F6 send the selection to a recent or bookmarked folder, or to another panel. |
| <kbd>Reduce file size</kbd> | A lighter copy of a PDF or PowerPoint file, with its size shown before you save it. The original is never changed. |

## Convert

| | |
|---|---|
| <kbd>Pictures</kbd> | Resize, and convert to JPEG, PNG, BMP, TIFF, GIF or ICO. |
| <kbd>To PDF</kbd> | Pictures or text files into PDF. |
| <kbd>From PDF</kbd> | PDF to Word, Excel, text, PNG or JPEG. |
| <kbd>Audio</kbd> | To WAV, FLAC, MP3 or M4A. Change the volume. |
| <kbd>Text</kbd> | Line endings, encodings, Base64. |
| <kbd>Data</kbd> | CSV, TSV, JSON and Markdown tables. SRT ↔ VTT subtitles. |

## Customization

| | |
|---|---|
| <kbd>Themes</kbd> | 25 color schemes, 13 dark and 12 light, following Windows. |
| <kbd>Icon styles</kbd> | Nine toolbar icon styles. |
| <kbd>Settings</kbd> | Over 160 options, all searchable. |
| <kbd>Profiles</kbd> | Save, load and share your whole setup. |
| <kbd>Keyboard first</kbd> | Vim keys, type to filter, every command with a key. |
| <kbd>Explorer menu</kbd> | "Open in Vixhor" in the File Explorer menu (optional). |
| <kbd>Instead of Explorer</kbd> | Optional: Vixhor opens the folders that other programs open, and Win+E. |
| <kbd>Backup</kbd> | Your tags, comments, workspaces, settings and shortcuts in one file, by hand or automatically. |
| <kbd>Frosted glass</kbd> | Windows and menus that blur what is behind them. |
| <kbd>Shortcuts and tips</kbd> | A window with every key and what is special about the program, searchable. |

</details>

## Desktop widget

<p align="center"><img src="res/readme/widget-unified.webp" alt="The widget in the Unified style, in its three sizes: glass cards with graphs" width="100%"></p>
<p align="center"><img src="res/readme/widget-calm.webp" alt="The widget in the Calm style, in its three sizes: large thin figures" width="49%"> <img src="res/readme/widget-relief.webp" alt="The widget in the Relief style, in its three sizes: raised keys and sunken gauges" width="49%"></p>

**Your PC at a glance:** CPU, GPU, memory, network and drives, always in view on your desktop. It is a small program apart from Vixhor that also works on its own. The pictures show example data.

- **Three styles, three sizes.** Unified, Calm and Relief, each in mini, medium and full size. Put it anywhere, on top if you like. In Unified and Calm you choose how transparent the glass is.
- **An eye on your drives.** The free space of every drive, network ones included. A notification tells you when an internal drive is almost full, and a click opens it in Vixhor.
- **What is using your PC.** The full size lists the programs that use the most CPU, GPU or memory. Open the folder of any of them in Vixhor, or end it.

**How to get it:** download [`VixhorWidget.exe`](https://github.com/edukode-lab/Vixhor/releases/download/v0.9.6-beta/VixhorWidget.exe) (322 KB) and open it: there is nothing to install. It is a separate download; the Vixhor installer does not include it. Its SHA-256 is on the [release page](https://github.com/edukode-lab/Vixhor/releases/tag/v0.9.6-beta).

**Good to know:** the widget never connects to the internet, so it does not tell you about new versions. Its menus are in English, and the glass effect needs Windows 11 22H2 or later. Like Vixhor, it is not code-signed yet, so SmartScreen may warn you the first time.

## Download and install

Vixhor is distributed with an installer, on the [Releases](https://github.com/edukode-lab/Vixhor/releases) page of this repository.

> [!NOTE]
> **Vixor is now called Vixhor.** If you installed it under the former name, run the new installer: your settings and data are kept.

**Check your download.** Every release lists the **SHA-256** of its installer. After downloading, compare it with the one on the Releases page. In PowerShell:

```powershell
Get-FileHash .\Vixhor-0.9.6-beta-Setup.exe -Algorithm SHA256
```

If the two values are not identical, do not run the file. Delete it and download it again from this page.

> [!WARNING]
> **Download Vixhor only from this repository or from well-known, trusted sites.** Unofficial copies, mirrors and files shared by strangers can hide malware. If you are not sure where a file came from, do not run it.

> [!NOTE]
> **Windows SmartScreen may warn you the first time.** You may see "Windows protected your PC" when you run the installer. This happens because Vixhor is a new program from an independent developer and is not yet signed with a code-signing certificate, not because anything was found in it. If you downloaded it from this page, choose **More info** and then **Run anyway**.

**Vixhor is a beta (version 0.9.6). Use it at your own risk.** It has been tested carefully, but it copies, moves, renames, deletes and can even format files and drives, so expect rough edges, review each operation before you confirm it, and keep a backup of anything that matters. Vixhor is provided "as is", without warranty, as the [license](LICENSE.md) explains. If you find a problem, please [open an issue](https://github.com/edukode-lab/Vixhor/issues).

### What the installer does

<p align="center"><img src="res/readme/showcase-installer.png" alt="The Vixhor installer: the welcome and license pages, in the light and dark modes of Windows" width="100%"></p>

- It installs Vixhor for the whole computer in Program Files (Windows asks for administrator permission once) and adds a Start menu shortcut. Two options are offered: a desktop shortcut, and "Open in Vixhor" in the right-click menu of folders and drives.
- A newer installer updates an installed Vixhor in place; if Vixhor is running (or its background copy), the installer closes it first and starts it again afterwards.
- It does **not** make Vixhor the program that opens your folders, does not take over Win+E and does not start with Windows. Those are switches inside Vixhor, off until you turn them on, and Vixhor can put Windows back as it was.
- Uninstalling turns off what those switches changed, removes the menu entries and asks whether to delete your data in `%APPDATA%\Vixor` (settings, tags, comments, workspaces, saved searches, saved passwords and the undo of synchronizations). The default answer keeps it.
- The installer follows the light or dark mode of Windows.

## Technical details

- **Requirements:** Windows 10 or 11, 64-bit. A processor with 2 or more cores and 4 GB of RAM are enough to use it; 4 cores and 8 GB or more are recommended. Vixhor uses several threads to keep the window responsive while it reads folders, sizes, thumbnails and previews, so a very old single-core processor will feel slow. Using it on an SSD is recommended. HTML previews use the Microsoft Edge WebView2 Runtime, which comes with Windows 11 and with an up-to-date Windows 10; without it, an HTML file is shown as code.
- **A native Windows program,** written in C with Win32, Direct2D, DirectWrite and WIC. It has no framework to install and needs no Visual C++ redistributable.
- **PDF pages and searching inside PDFs** use PDFium (the PDF engine of Chrome), shipped beside the program as `pdfium.dll`.
- **Fast by design:** a folder of 10,000 files is drawn in 1–2 ms, and reading a folder never freezes the window. Folder sizes are calculated in the background, and paths up to 32,767 characters work everywhere.
- **Safe copy:** designed not to leave half-written files, even after a crash, and temporary files are cleaned up at the next start.
- **Archives:** reads ZIP, 7z, RAR and tar (gzip, xz, bzip2, zstd). Makes ZIP and 7z (with AES-256 passwords) and tar. RAR can only be read.
- **Audio:** reads WAV, FLAC, MP3 and Ogg Vorbis with its own decoders when Windows cannot open them.
- **Where it keeps things:** settings, tags, the session and the undo journals are in `%APPDATA%\Vixor`. The optional "Open in Vixhor" entry in the File Explorer menu needs administrator rights once, and can be turned off from the same place. **Back Up Vixhor Data** (Settings) saves your tags, comments, workspaces, settings and shortcuts in one `.vixhorbak` file, by hand, or by itself when Vixhor starts and the last one is more than 7 days old; if `store.dat` is found damaged at the start, Vixhor keeps a copy of it beside itself before writing anything.
- **Built with:** libarchive, zlib, xz, zstd, bzip2, UnRAR (read only), PDFium, WebView2, Chromaprint, dr_libs, stb_vorbis and the Inter, Geist, Atkinson Hyperlegible and JetBrains Mono fonts. Thanks to all their authors.

## Performance

### Copy speed

Measured with Vixhor's own benchmark: the same folder copied inside the same SSD, with every copy checked against its source afterwards. "Windows" is the system's own copy function, the one File Explorer uses.

| Copying 20,000 small files (633 MiB) | Time | Speed |
|---|---|---|
| Windows | 40–48 s | 13–16 MiB/s |
| Vixhor | 10–16 s | 39–63 MiB/s |

That is about three to four times faster. The time counts until the last file is written to the disk. With big files Vixhor was also faster in the same test. The results depend on your disk, your antivirus and the files; these were measured on a single computer with an NVMe drive (December 2026).

## Privacy

Vixhor does not collect or send any data about you. It has no telemetry and no accounts, and everything works offline.

It uses the internet in only four cases. Three start only when you ask; the fourth, the check for updates, runs once a day unless you turn it off in Settings:

- **Check for updates:** once a day (on by default; the setting **Check for updates every day** turns it off), and whenever you press **Check for updates** in About, Vixhor asks GitHub for the list of published versions and tells you if there is a newer one. It sends nothing about you or your files, and it never downloads or installs anything by itself.
- **Find cover online** sends the artist and album (or the song title) to MusicBrainz and the Cover Art Archive, and downloads the cover you choose.
- **Identify** sends an audio fingerprint, never the file, to AcoustID to recognize the song.
- **Find lyrics** sends the artist, the title, the album and the length of the song, never the file, to lrclib.net, a free lyrics database, and shows what it finds.

Each of the three audio functions (cover, identify and lyrics) asks for your agreement the first time.

## About the project

Vixhor was developed with two goals: to be fast, and to be customizable in depth. It also includes the tools that used to need separate programs.

It is built with agentic coding: Claude Code writes much of the implementation, while I make the design and architecture decisions, review the changes and test them in the real application.

Because a file manager must not lose data, quality is checked in layers: automated tests on every build, static analysis, AddressSanitizer builds, fuzzing of the file parsers, copy and delete stress tests and repeated audits. See [How it was tested](#how-it-was-tested).

### How it was tested

- Automated tests run on every build; a single failing check stops it, and compiler warnings count as errors.
- Static analysis of the whole code before every commit, with no warnings accepted.
- A debug build with AddressSanitizer, which catches memory errors that normal testing misses.
- Fuzzing: the code that reads untrusted files (archives, documents) is fed with random and malformed files to see if it breaks.
- Stress tests for copying and deleting, because losing a user's data is the worst possible bug.
- More than ten audit rounds of the whole program (errors, data safety, untrusted files, threads, logic, performance). Every finding was rated by severity and written down with how it was checked, and nothing was called fixed until it had been run.
- The latest round (A13, December 2026) looked only for ways to lose or damage files: more than a thousand random moves between drives, 582 injected failures (short writes, a source that changes, a process killed halfway), disks filled on purpose, hostile archives, and a USB stick pulled out in the middle of a move. It found 48 problems, all fixed or accepted, each with a test that fails without the fix.
- Every change tried by hand in the real app before it was committed.

## Roadmap

Planned next:

- **Smart folders:** folders that fill themselves from a search.
- **System icon customization:** change the icons of drives, folders and file types.
- **More interface languages.**
- **A shelf** to gather files from several folders and copy or move them together.
- **And more...**

Suggestions are welcome: [open an issue](https://github.com/edukode-lab/Vixhor/issues).

## License

Vixhor is free for personal, educational and non-profit use. Commercial use needs a commercial license.
Read the full terms in [LICENSE.md](LICENSE.md) (English) or [LICENCIA.md](LICENCIA.md) (Spanish; it prevails if they differ).

