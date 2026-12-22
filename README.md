# Rookery

A desktop chess app for Windows. Play bots of any strength, play a friend on your network, practice
with suggested moves that say why they are good, take lessons, solve puzzles and go over your games, on
a 2D or 3D board. Online play is coming soon.

This repository holds the installers and the update feed. The app's source is private.

## Download

**[Download Rookery 0.4.0 for Windows](https://github.com/m17h/rookery-releases/releases/download/v0.4.0/Rookery-Setup-0.4.0-x64.exe)**
(129 MB)

All versions are under [Releases](https://github.com/m17h/rookery-releases/releases).

## Before you install

- **Windows 10 or 11, 64-bit.**
- **Not code-signed yet**, so Windows SmartScreen may warn the first time you run the installer.
  Choose **More info**, then **Run anyway**.

## Updates

Rookery looks here for a new version when it opens. Nothing is downloaded until you say so.
Settings > Updates has a button to check at any time.

## Stockfish

Rookery comes with [Stockfish 19](https://stockfishchess.org), a free chess engine that runs as a
separate program and is licensed under the GNU General Public License v3. Its source code is at
[official-stockfish/Stockfish](https://github.com/official-stockfish/Stockfish), and the WebAssembly
build Rookery uses is at [nmrugg/stockfish.js](https://github.com/nmrugg/stockfish.js). A copy of the
licence is installed with the app.
