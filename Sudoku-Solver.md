Sudoku Solver is a console app to solve sudoku (number place) problems.

### Setup
[Download the app](https://github.com/sakapon/Tools-2020/raw/master/SudokuSolver/SudokuSolver/zip/SudokuSolver-1.0.2.zip).

### Usage
The input is given as files.
- Create the `Input` folder on the folder of the `SudokuSolver.exe`.
- Create the problem file on the `Input` folder, that has the following format:

```
﻿2........
....5...7
9......6.
..7..43.5
........1
...2.....
...4...9.
...6...2.
..5..1...
```

- Run `SudokuSolver.exe`.

![](https://github.com/sakapon/Tools-2020/blob/master/Images/SudokuSolver/SudokuSolver-1.0.1.png)

The result will be written to the `Output` folder.

```
﻿271946853
846352917
953718462
627194385
389567241
514283679
762435198
138679524
495821736
```

### System Requirements
Any one of the following:
- .NET Framework 4.7
- .NET Core 2.1

### Release Notes
- **v1.0.2** Add .NET Core to target frameworks.
- **v1.0.1** The first release.
