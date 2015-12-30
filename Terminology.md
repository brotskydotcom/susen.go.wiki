I haven't been able to find a standard terminology for talking about Sudoku puzzle solving, so I've developed one of my own which I use throughout this wiki (and the code for Sūsen).  Here goes:

* **Puzzles, Squares, and Geometries**.  A _puzzle_ is a grid of fillable value spaces called _squares_ (or sometimes _cells_).  The shape of the grid (usually but not always a square) is determined by the _geometry_ of the puzzle, which also determines the puzzle's _value constraints_: rules about allowed values and their placement in a solution.  For example, the standard Sudoku geometry requires that a puzzle grid be an _n_ by _n_ square whose side length _n_ is itself a perfect square (say _m_ times _m_), and its value constraints are:

    * Squares can contain only the values 1 through _n_.
    * Each row must contain each allowed value exactly once.
    * Each column must contain each allowed value exactly once.
    * Each of the _n_ non-overlapping _m_ by _m_ sub-regions of the grid must contain each allowed value exactly once.

* **Solvability and Solutions**. If all of a puzzle's squares are filled and all its geometric value constraints are met, the puzzle is said to be _solved_, and the filled-in values are called a _solution_ for the puzzle.  (A puzzle with empty squares is said to be _unsolved_.)  If an unsolved puzzle has one or more solutions consistent with its current values, each of those solutions is called a _possible solution_ for the puzzle, and the puzzle is said to be _solvable_, otherwise it is said to be _unsolvable_.  If a solvable puzzle has only one possible solution, the puzzle is said to be _fully specified_ (aka _well formed_), otherwise it is _under-specified_.
