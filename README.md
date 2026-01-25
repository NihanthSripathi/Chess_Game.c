# Chess Game in C

A terminal-based chess game implementation written in C. This project provides a fully functional chess game with piece movement validation, check detection, and pawn promotion.

![Chess Game](https://img.shields.io/badge/Version-2.1-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Language](https://img.shields.io/badge/Language-C-yellow.svg)

## Table of Contents

- [Features](#features)
- [Installation](#installation)
- [How to Play](#how-to-play)
- [Controls](#controls)
- [Piece Notation](#piece-notation)
- [Game Rules](#game-rules)
- [Project Structure](#project-structure)
- [Building from Source](#building-from-source)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

## Features

### Implemented Features
- ✅ **Complete piece movement** - All standard chess pieces (Pawn, Rook, Knight, Bishop, Queen, King)
- ✅ **Movement validation** - Each piece follows its unique movement rules
- ✅ **Path checking** - Sliding pieces (Rook, Bishop, Queen) cannot jump over other pieces
- ✅ **Capture mechanics** - Capture opponent pieces following chess rules
- ✅ **Pawn promotion** - When a pawn reaches the opposite end, choose to promote to Queen, Rook, Bishop, or Knight
- ✅ **Check detection** - Announces when a king is under attack
- ✅ **Turn-based gameplay** - Alternating turns between White and Black
- ✅ **Visual board display** - Clean terminal display with row/column numbers
- ✅ **Piece notation** - Clear visual representation of all pieces

### Supported Operations
- Basic chess piece movements
- Path validation for sliding pieces
- Capturing opponent pieces
- Pawn promotion with user selection
- Check detection and announcement

## Installation

### Prerequisites
- GCC compiler (or any C compiler)
- Terminal/Command Prompt
- Make (optional, for using Makefile)

### Quick Start

1. **Clone or download the repository:**
```bash
git clone <repository-url>
cd b725/Games/under_testing
```

2. **Compile the game:**
```bash
# Using gcc directly
gcc chess_2_1_test.c -o chess_2_1_test

# Or using the pre-compiled executable
./chess_2_1_test.exe  # On Windows
./chess_2_1_test      # On Linux/Mac
```

3. **Run the game:**
```bash
./chess_2_1_test
```

## How to Play

1. The game starts with the standard chess board setup
2. **White moves first** (odd turns), followed by **Black** (even turns)
3. Enter your move as four numbers: `current_row current_col target_row target_col`
4. The game validates your move and updates the board
5. If a move is invalid, you'll see an error message and can try again
6. The game continues until a king is captured (game over)

## Controls

### Input Format
```
row col row col
```

All coordinates are **1-based** (1-8), not 0-based.

### Example Moves

| Move Description | Input | Explanation |
|------------------|-------|-------------|
| Move pawn from e2 to e4 | `2 5 4 5` | Row 2, Col 5 → Row 4, Col 5 |
| Knight from g1 to f3 | `7 6 6 4` | Row 7, Col 6 → Row 6, Col 4 |
| Capture with bishop | `1 6 3 4` | Row 1, Col 6 → Row 3, Col 4 |

### Board Coordinates
```
     1      2      3      4      5      6      7      8
  
1  [a1]   [b1]   [c1]   [d1]   [e1]   [f1]   [g1]   [h1]
2  [a2]   [b2]   [c2]   [d2]   [e2]   [f2]   [g2]   [h2]
3  [a3]   [b3]   [c3]   [d3]   [e3]   [f3]   [g3]   [h3]
4  [a4]   [b4]   [c4]   [d4]   [e4]   [f4]   [g4]   [h4]
5  [a5]   [b5]   [c5]   [d5]   [e5]   [f5]   [g5]   [h5]
6  [a6]   [b6]   [c6]   [d6]   [e6]   [f6]   [g6]   [h6]
7  [a7]   [b7]   [c7]   [d7]   [e7]   [f7]   [g7]   [h7]
8  [a8]   [b8]   [c8]   [d8]   [e8]   [f8]   [g8]   [h8]
```

## Piece Notation

### Display Format
Each piece is displayed with a 5-character code:
```
[W/B]_[Type]-[Number]
```

### Piece Types
| Code | Piece | Description |
|------|-------|-------------|
| `R` | Rook | Moves horizontally/vertically |
| `H` | Knight | L-shaped jumps (Horse) |
| `B` | Bishop | Diagonal movement |
| `Q` | Queen | Combined Rook + Bishop |
| `K` | King | One square any direction |
| `S` | Pawn | Soldier (moves forward) |

### Examples
- `W_R-1` = White Rook 1
- `W_H-1` = White Knight 1 (Horse)
- `W_B-1` = White Bishop 1
- `W_Q` = White Queen
- `W_K` = White King
- `W_S` = White Pawn (Soldier)
- `B_R-1` = Black Rook 1
- `B_H-1` = Black Knight 1
- `B_S` = Black Pawn (Soldier)

## Game Rules

### Movement Rules

#### Pawn (Soldier)
- **Forward**: 1 square forward (must be empty)
- **Double Move**: 2 squares forward from starting position (must be empty)
- **Capture**: 1 square diagonally forward (must contain opponent piece)
- **Promotion**: When reaching the opposite end, can become Queen, Rook, Bishop, or Knight

#### Rook
- Moves any number of squares horizontally or vertically
- Cannot jump over other pieces
- Can capture opponent pieces

#### Knight (Horse)
- Moves in L-shape: 2 squares in one direction, 1 square perpendicular
- **Can jump over** other pieces
- Can capture opponent pieces

#### Bishop
- Moves any number of squares diagonally
- Cannot jump over other pieces
- Can capture opponent pieces

#### Queen
- Combines Rook and Bishop movements
- Moves any number of squares horizontally, vertically, or diagonally
- Cannot jump over other pieces
- Can capture opponent pieces

#### King
- Moves 1 square in any direction
- Cannot move into check
- Can capture opponent pieces

### Win Condition
- **Capture the opponent's king** to win the game
- The game announces "Check" when a king is under attack
- Game ends when a king is captured

### Invalid Moves
- Moving a piece that doesn't belong to you
- Moving a piece in an invalid pattern
- Moving through occupied squares (for sliding pieces)
- Moving onto your own pieces
- Moving into check (not implemented)

## Project Structure

```
b725/Games/under_testing/
├── chess_2_1_test.c      # Main source code
├── chess_2_1_test.exe    # Pre-compiled Windows executable
├── README.md             # This file
├── TODO.md               # Development tasks and progress
└── OLD/                  # Archived/old versions
```

## Building from Source

### Using GCC (Linux/Mac/WSL)
```bash
# Navigate to the directory
cd b725/Games/under_testing

# Compile
gcc chess_2_1_test.c -o chess_2_1_test

# Run
./chess_2_1_test
```

### Using MinGW (Windows)
```cmd
cd b725\Games\under_testing
gcc chess_2_1_test.c -o chess_2_1_test.exe
chess_2_1_test.exe
```

### Using Make (if Makefile exists)
```bash
make
./chess_2_1_test
```

## Known Limitations

This is a learning/demonstration project with the following limitations:

1. **No castling** - King cannot castle with rook
2. **No en passant** - Pawn cannot capture en passant
3. **No stalemate detection** - Game doesn't detect stalemate positions
4. **King capture wins** - Uses king capture instead of checkmate
5. **No move history** - Cannot undo moves
6. **No draw detection** - No draw by repetition or 50-move rule
7. **No piece highlighting** - Selected piece not visually highlighted
8. **Limited error messages** - Basic error reporting

## Future Improvements

- [ ] Implement castling move
- [ ] Implement en passant capture
- [ ] Add stalemate detection
- [ ] Implement proper checkmate detection
- [ ] Add move history with undo functionality
- [ ] Add draw detection (repetition, 50-move rule)
- [ ] Improve user interface with colors
- [ ] Add algebraic notation support (e.g., "Nf3", "e4")
- [ ] Add game save/load functionality
- [ ] Implement AI opponent
- [ ] Add time control/chess clock
- [ ] Support different board themes

## Contributing

This is a personal learning project, but suggestions and improvements are welcome!

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Areas for Improvement
- Code refactoring and optimization
- Adding unit tests
- Improving documentation
- Implementing missing chess rules
- Enhancing user experience

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- Inspired by classic chess implementations
- Built as a learning exercise in C programming
- Special thanks to the open-source community for inspiration

---

**Author:** nihanthsripathi  
**Version:** 2.1  
**Last Updated:** 2024

---

*Happy Chess Playing! ♟️*

