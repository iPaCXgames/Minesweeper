# Minesweeper (C# Console Logic)

A console-based Minesweeper implementation in C# (`namespace Minesweeper`) featuring configurable grid dimensions and bomb counts, first-move bomb protection, and recursive flood-fill uncovering.

## Features

- **Configurable Grid & Bombs:** Defaults to a `10x10` grid with `5` bombs (`MaxGridSize = 26`, corresponding to columns `A`–`Z`). Automatically caps `GridSize` at `26` and `BombCount` at `GridSize * GridSize - 1`.
- **Safe First Move:** Bombs and adjacent `ContactCount` numbers are generated in `GenerateGrid()` after the first valid input (`CurrentTurn <= 1`), keeping the initial `safeTile` free of bombs.
- **Recursive Uncovering:** Uncovering a non-bomb tile with `ContactCount == 0` recursively reveals neighboring non-bomb tiles across all 8 directions, while revealing adjacent numbered edge tiles without recursing further into them.
- **Win & Loss Detection:**
  - **Win:** Triggered when `CoveredTiles == BombCount`, displaying the full board followed by `You win!`.
  - **Loss:** Triggered when uncovering a tile with `IsBomb == true`, displaying the full board followed by `YOU DEAD!`.
- **Optional Console Clearing:** Supports toggling `ClearScreenOnDisplay` when constructing `GameLogic`.

## Controls & Coordinate Format

Enter tile coordinates in `<ColumnLetter><RowNumber>` format (case-insensitive, with leading/trailing whitespace trimmed):

- **Column (`x`):** A single letter mapped via `LetterToNumber` (`A` = column 1, `B` = column 2, up to `Z` = column 26).
- **Row (`y`):** A 1-based integer (`1` through `GridSize`).

**Examples:** `A1`, `c5`, `J10`

Inputs that do not match a non-digit letter followed by digits—or fall outside `1..GridSize`—are rejected in `AwaitPlayerInput()` until a valid coordinate is entered.

## Board Display Legend

| Symbol | Meaning |
| :--- | :--- |
| `.` | Covered tile |
| `*` | Bomb (shown when `displayAll` is `true` at game end) |
| `0`–`8` | Uncovered safe tile showing `ContactCount` (number of adjacent bombs) |

## Usage Example

```csharp
using Minesweeper;

var game = new GameLogic(gridSize: 10, bombCount: 5, clearScreenOnDisplay: false);
game.StartGame();