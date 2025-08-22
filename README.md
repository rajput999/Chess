## CheckMate — C++ Console Chess (OOP)

A fully featured console chess game written in modern C++ with a clean OOP design. Supports one- and two-player modes, save/load, undo, listing legal moves, and advanced chess rules. A simple but capable AI opponent is included with three difficulty levels.

### Features
**Game modes**: 1P (Player vs Computer) and 2P (Player vs Player)
**AI**: Minimax-style evaluation with Easy/Medium/Hard difficulty
**Advanced rules**: Castling, en passant, double pawn move, pawn promotion
**QoL**: Undo last move, list all legal moves, save/load games
**Console UI**: Clear board rendering and move history

### Requirements
A C++ compiler (g++/clang++/MSVC)
Make (optional, for CLI builds)
Windows users can also open the provided Visual Studio project

### Build and Run

#### Build and Run with Make (produces bin/main.exe)
Prerequisites:
Windows: use Git Bash or MSYS2/MinGW shell with make and g++ available
Linux/macOS: make and g++ (or clang++) installed

Steps (from the project root):
1) Build:
bash
make        # cleans and builds into bin/main.exe
2) Run:
Git Bash/MSYS2/Linux/macOS:
bash
./bin/main.exe
Windows PowerShell/CMD:
bat
.\bin\main.exe

Common tasks:
Clean artifacts:
bash
make clean   # removes obj/* and bin/main.exe
Build without cleaning:
bash
make build

Notes:
The Makefile uses rm in the clean target. If you're in PowerShell/CMD, use Git Bash/MSYS2 for make, or delete obj/* and bin/main.exe manually.


### How to Play
1. Launch the game (see Build and Run above).
2. At startup:
   - Enter the number of players: 1 or 2.
   - If 1, choose difficulty: (E)asy, (M)edium, (H)ard.
3. On each turn, choose an action when prompted:
   - N: New game
   - L: Load saved game
   - S: Save current game
   - M: Make a move
   - U: Undo last move
   - Q: Quit
   - A: List all legal moves for the current player
   - H: Show help/instructions

#### Input format
Squares use algebraic notation: letter then number (e.g., a2, e4).
When moving (M), you will be prompted for two squares: the piece to move and the destination.

#### Special rules implemented
Castling (king/rook have not moved, not through check, etc.)
En passant
Double pawn advance and subsequent en passant availability
Pawn promotion (to Q/R/B/N when reaching the last rank)

### Save/Load
Saves are written to .dat files in the current working directory.
When loading, enter the filename without extension when prompted.
Sample save files are available in Load games/:
  - TwoPlayerBlackCheckMateWithQueen.dat
  - TwoPlayerWhiteCheckWithQueen.dat
  - TwoPlayerWhiteEnPassant.dat
  - TwoPlayerWhiteKingSideCastle.dat
  - TwoPlayerWhitePawnPromotion.dat

### Project Structure
CheckMate/
  Code/           # Source (.cpp/.h) and Visual Studio project
  bin/            # Built executable (main.exe)
  obj/            # Object files
  Load games/     # Sample save files (.dat)
  Makefile        # Cross-platform build (MSYS/MinGW, Linux, macOS)
  README.md       # This file
  p1.png, p2.png  # Screenshots

### Troubleshooting
If make is not found (Windows), install MSYS2/MinGW or use Visual Studio.
If rm is not recognized on Windows PowerShell/CMD, run make from Git Bash/MSYS, or delete obj/* and bin/main.exe manually.
If board output appears misaligned, ensure your terminal uses a monospace font.

### Screenshots
![screenshot](p1.png)

![screenshot](p2.png)

### Acknowledgements
This project’s codebase includes work attributed in the source headers to Christopher Robert Kitching. Thanks for the inspiration and foundational implementation.