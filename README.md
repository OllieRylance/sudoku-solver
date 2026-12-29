# sudoku-solver

Solves a sudoku by working out which numbers each square can still be.

**Status:** finished with. It solves the newspaper "hard" puzzle it's set to. I wrote it around 2021.

## What it does

It goes round the grid again and again, filling in any square that can only be one number. That's either because every other number is ruled out, or because nowhere else in the row, column or box can take it. It prints the grid after each round, then the answer.

## How it's built

One Python file, `soduko-solver.py`, with nothing to install. The puzzle is a list of nine rows near the top, with `0` for an empty square.

## How to run it

```
python soduko-solver.py
```

To solve a different one, change the numbers in `table`. There are more puzzles near the top, inside `'''` marks, ready to swap in.

## Notes to self

- It never guesses, so it can't finish every puzzle. It gives up after 11 rounds and prints what it has.
- The part at the bottom inside `'''` was the start of spotting pairs, for harder puzzles. It isn't finished.
- Yes, the file name is spelt wrong.
