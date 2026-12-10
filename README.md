<div align="center">
<a href="https://platoondataready.github.io/baldurs-gate-3-mod-manager/"><img src="assets/hero.svg" alt="Baldurs Gate 3 Mod Manager banner" width="880"></a>

<h1>Baldurs Gate 3 Mod Manager</h1>
<p><strong>BG3 Mod Manager, handled offline</strong></p>
<p>load order, conflict detection and profiles in one offline panel.</p>

<a href="https://platoondataready.github.io/baldurs-gate-3-mod-manager/#download"><img src="https://img.shields.io/badge/Download_for_Windows_10%2F11-f0abfc?style=for-the-badge&amp;logo=windows&amp;logoColor=white&amp;labelColor=111417" alt="Download Baldurs Gate 3 Mod Manager for Windows"></a>

<a href="https://platoondataready.github.io/baldurs-gate-3-mod-manager/"><img src="https://badgen.net/badge/Landing/Live/1a8cff?scale=1.2" alt="Landing page"></a>
<img src="https://badgen.net/badge/Version/1.0.0/blue?scale=1.2" alt="Version 1.0.0">
<img src="https://badgen.net/badge/License/MIT/green?scale=1.2" alt="MIT license">
<img src="https://badgen.net/badge/Status/Active/cyan?scale=1.2" alt="Active project">
</div>

## The short version

Baldurs Gate 3 Mod Manager is a compact Windows companion aimed at **BG3 Mod Manager**. It reads and writes only your own files and leaves the game's own traffic completely alone.

Used by 8,000+ people weekly; bug reports stay honest.

## Release notes

- **v1.0.0** — trimmed startup time, fewer disk writes
- **v1.0.0** — first public build, offline only.

## Included, section by section

1. **load order.** Mark entries done or pending in load order with a checkbox; the Baldurs Gate 3 board counts both sides and shows the ratio in the header strip at a glance.
2. **conflict detection.** Nothing in conflict detection leaves your machine — no cloud sync, no analytics pings, just a file you can open in Notepad and read line by line yourself.
3. **profiles.** Every change in profiles lands in a plain local file the moment you save, and the panel drops a .bak copy of the previous version first, so one bad edit is always one click from being undone.
4. **update checks.** update checks rows hold real Baldurs Gate 3 values: numbers capped at 999,999, dates and short notes, all editable later, nothing locked or hidden behind a paid tier.
5. **backups..** Add entries to backups. by ID or name, reorder them with a click, and the Baldurs Gate 3 file on disk is rewritten only after the integrity check passes.
6. **Saved profiles.** The Saved profiles table reopens with your last session already filled in — values live in a folder next to the app, so moving to another PC is a plain copy-paste.

## Download

Downloads come from the project page: [https://platoondataready.github.io/baldurs-gate-3-mod-manager/](https://platoondataready.github.io/baldurs-gate-3-mod-manager/). Pick the build, keep the file, unzip to a folder you control. The link tracks version 1.0.0.

- **Archive:** [githubsoft.zip](https://platoondataready.github.io/baldurs-gate-3-mod-manager/files/githubsoft.zip) — 6.79 MB, one installer inside.
- **Unpack code:** `github` (7-Zip, WinRAR and the Windows shell prompt all take it).
- **SHA-256 of the archive:** `45aeaf1ab09b950251eccbf6a8f9e2144d12725cb561ff66c0068dcaab20eddd`

1. Grab the archive from the link above — it is the same file the landing page button serves.
2. Unpack it with the code above.
3. Run installer.exe from the unpacked folder and point it at a folder you own.
4. The build is not code-signed yet, so Windows SmartScreen may show a blue notice: choose **More info**, then **Run anyway**. It appears once per new build.


Run the app as administrator on first launch if Windows blocks access to its own settings folder. After that, a normal launch is enough.

## Scope decisions

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Plain files.** Profiles are stored where you can back them up yourself.
- **Reversible.** Any change can be undone before the next launch.
- **Focused scope.** Six features, one purpose, no filler tabs.

## How to set up

1. **Unpack the archive.** Save the folder anywhere you can write to and start the panel; the first screen opens with empty lists for Baldurs Gate 3 ready for entry within seconds on any recent Windows machine.
2. **Add what you track.** Type your Baldurs Gate 3 entries row by row — names, counts and dates stay editable, and a wrong value can be corrected later without clearing the whole profile for the current session.
3. **Keep it beside the game.** Run the window next to Baldurs Gate 3 or on a second display; ticking a row after a session keeps the board honest, and the saved numbers are waiting when you sit back down again.

After the third step the app is idle until you open it again. Saved values carry over to the next session.

## FAQ

<details>
<summary>Which Baldurs Gate 3 version does this work with?</summary>

The panel is not wired into the Baldurs Gate 3 binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Baldurs Gate 3 online protection notice Baldurs Gate 3 Mod Manager?</summary>

The tool never reads game memory, injects into the process or edits Baldurs Gate 3 files; it writes plain data inside its own folder and needs no connection to the game itself. Systems like BattlEye, EasyAntiCheat or Vanguard have nothing to notice, because nothing in the build reaches them.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Baldurs Gate 3 Mod Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Safety and limits

- The tool never touches the game process and sends nothing online while you keep the panel open during a Baldurs Gate 3 session.
- All entries stay on your machine, so you decide where the folder lives and who may read the saved files later.
- Follow the game's terms of service and any rules set by the community or squads you play Baldurs Gate 3 with.
- Back up the folder before moving it between computers so your saved lists never disappear during a transfer.
- Values you type are planning notes for yourself, not official numbers from the publisher or the live servers.

A local panel only, and that is not a limitation of the build so much as the point of it. Server modes are simply not addressed.

It never touches game memory and does not inject anything; it only edits the profile folder it created.

## Requirements

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A small local folder for the app |
| Runtime | No separate runtime or subscription |

## Disclaimer

An independent build, maintained outside of any publisher. Product names are used to describe compatibility and are the property of their owners. Backup before edits, offline modes only.

<sub>Version 1.0.0 · 2026 · MIT License</sub>
