## Cell.cs
* FontSize:- Used to set font size for the numbers.
* Padding:- Used to set padding for the cell.
* Width:- Sets width of the cell which is  sum of padding and font size.
* DefaultFont:- Sets font for the puzzle.
* UserFont:- Sets font for the user input.
* DefaultNumColor:- Sets color for default number.
* UserNumColor:- Sets color for user input.
* SelectedNumColor:- Sets color for number in selected cell.
* SelectedColor:- Sets color for selected cell.
* HoverColor:- Sets color for cell when hover.
* X:- Gets x coordinate.
* Y:- Gets y coordinate.
* Value:- get value.
* Cell():- Used to set coordinates and value for the cell.
* HasValue():- Checks whether the cell has a value or not.

## Grid.cs
* Size:- Used to set grid size.
* Grid():- Calls Reset().
* GetCell(int x, int y):- Get cells at particular index.
* SetValue(int x, int y, int value):- Set value for a particular cell.
* Reset():- Resets the cells.
* IsValidCell(int x, int y):- Checks whether a grid position occupies a cell.

## Program.cs
* Main():- Used to load fonts and puzzles, create, update and clear game screen.

## Puzzles.cs
* LoadPuzzles(string file):- Used to load puzzles.
* ClearPuzzles():- Used to clear puzzles.
* GetRandomPuzzle():- Gets a random puzzles.

## PuzzleData.cs
* PuzzleData(string puzzle, string solution):- Gets puzzles and their solutions.

## PuzzleData.cs
* PuzzleData(string puzzle, string solution):- Gets puzzles and their solutions.

## Sudoku.cs
* Sudoku(PuzzleData puzzleData, Point2D position):- Used to set position and call Setpuzzle(puzzleData).
* Update():- Used to update sudoku board.
* Draw(Window window):- Draws sudoku board to the window.
* SetPuzzle(PuzzleData puzzleData):- Used to set a specific puzzle.
* IsSolved():- Checks whether the puzzle is solved.
* Reset():- Resets the puzzle to its original state.
* SelectCell():- Selects a cell.
* DeselectCell():- Deselects a cell.
* IsSelected():- Checks if a cell is selected.
* IsDefaultCell():- Checks if initial value of the cell was provided.
* GetCurrentState():- Gets the current state of the puzzle.
* GetIndex():- Converts coordinates to an 1-dimensional index value.
* GetCellScreenPosition(Cell cell):- Gets a cell's screen position based on its dimensions.
* CellContainsPoint(Cell cell, Point2D pt):- Checks whether a point lies within a cell.
* Solve():- Solves the puzzle.
* RevealClue():- Reveals one clue.
* CellHasCorrectValue(Cell cell):- Checks whether a cell has correct value.

## TestCell.cs
* TestHasValidValue(int value):- Tests whether a cell has a valid value.
* TestHasInvalidValue(int value):- Tests whether a cell has an invalid value.

## TestGrid.cs
* TestGetValidCell(int x, int y):- Tests whether a grid has a valid cell.
* TestGetInvalidCell(int x, int y):- Tests whether a grid has an invalid cell.
* TestSetValue(int x, int y, int value)- Tests the value set to a cell.
* TestReset():- Tests reset for a grid.

## TestSudoku.cs
* TestIsSolvedWhenPuzzleIsComplete():- Tests the puzzle is solved when sudoku is complete.
* TestIsSolvedWhenNoPuzzle():- Tests the puzzle is solved when there is no puzzle.
* TestIsNotSolvedWhenPuzzleIsIncomplete():- Tests the puzzle is solved when sudoku is incomplete.
* TestSelectCellSelectsCell():- Tests whether the cells are selected.
* TestDeselectCellDeselectsCell():- Tests whether the cells are deselected.
* TestResetClearsGrid():- Tests whether the sudoku board gets reset to original.
* TestInvalidCellIsNotDefaultValue():- Tests whether the an invalid cell is not a default value.
* TestUserSetCellIsNotDefaultValue():- Tests whether the a cell set by user is not a default value.
* TestValidNonUserSetCellIsDefaultValue():- Tests whether a valid cell not set by user is a default value.
* TestIsSolve():- Tests whether the puzzle is solved.