# A simple code tutorial
> * If you want to skip this tutorial you can grab the file [here](https://github.com/Tiaansu/sudoku-game/releases/download/0.0.1/main.cpp)

## Includes
```c++
#include <iostream> // definitions of objects like cin, cout, cerr, etc.
#include <ctime> // declares a set of functions, macros and types to work with date and time
#include <stdlib.h> // includes functions involving memory allocation, process control, conversions and others.
#include <unistd.h> // defines miscellaneous symbolic constants and types, and declares miscellaneous functions.
using namespace std; // “std” is an abbreviation for standard. So that means we use all the things with in “std” namespace.
```

## Definitions
```c++
#define UNASSIGNED_VALUE    0 // Macro/definition for 0 or blank value for the game.
#define BOARD_SIZE          9 // Defines the size of the board. default: 9x9.
#define DUMMY_TAB           "    " // For better readability of code to avoid too many white spaces.
#define DUMMY_TAB_1         "  " // Same as DUMMY_TAB.
#define PLAYER_HEADER       "\n\tYour name here\n\tCOURSE - Branch - Section\n\n\tSudoku Puzzle\n" // It is optional, will remove soon.
```

## Early Declaration for Functions
> **Note**  
These are all early declarations for our functions to avoid compiling errors.

```C++
// Early declaration for function CanEnterNumber().
bool CanEnterNumber(int grid[BOARD_SIZE][BOARD_SIZE], int row, int col, int num);

// Early declaration for function PrintGrid().
void PrintGrid(int grid[BOARD_SIZE][BOARD_SIZE]);

// Early declaration for function EnterNumber().
void EnterNumber(int grid[BOARD_SIZE][BOARD_SIZE], int row, int col, int num);

// Early declaration for function StartGame()
void StartGame();
```

## Functions
### bool UsedInRow`(int grid[BOARD_SIZE][BOARD_SIZE], int row, int num)`
>* **Parameters:**
>    * `grid`: The entered board.
>    * `row`: The entered row.
>    * `num`: The entered number.
>
>* **Returns:**
>    * `true`: if `num` is already in used in the `row`.
>    * `false`: if `num` is available for `row`.
>
>```c++
> bool UsedInRow(int grid[BOARD_SIZE][BOARD_SIZE], int row, int num)
> {
>     for (int col = 0; col < BOARD_SIZE; col ++)
>     {
>         if (grid[row][col] == num)
>         {
>             return true;
>         }
>     }
>     return false;
> }
>```

### bool UsedInCol`(int grid[BOARD_SIZE][BOARD_SIZE], int col, int num)`
>* **Parameters:**
>    * `grid`: The entered board.
>    * `col`: The entered column.
>    * `num`: The entered number.
>
>* **Returns:**
>    * `true`: if `num` is already in used in the `col`.
>    * `false`: if `num` is available for `col`.
>
>```c++
> bool UsedInCol(int grid[BOARD_SIZE][BOARD_SIZE], int col, int num)
> {
>     for (int row = 0; row < BOARD_SIZE; row ++)
>     {
>         if (grid[row][col] == num)
>         {
>             return true;
>         }
>     }
>     return false;
> }
>```

### bool UsedInBox`(int grid[BOARD_SIZE][BOARD_SIZE], int boxStartRow, int boxStartCol, int num)`
>* **Parameters:**
>    * `grid`: The entered board.
>    * `boxStartRow`: The entered starting row for the box.
>    * `boxStartCol`: The entered starting column for the box.
>    * `num`: The entered number.
>
>* **Returns:**
>    * `true`: if `num` is already in used in the box.
>    * `false`: if `num` is available for the box.
>
>```c++
> bool UsedInBox(int grid[BOARD_SIZE][BOARD_SIZE], int boxStartRow, int boxStartCol, int num)
> {
>     for (int row = 0; row < 3; row ++)
>     {
>         for (int col = 0; col < 3; col ++)
>         {
>             if (grid[row + boxStartRow][col + boxStartCol] == num)
>             {
>                 return true;
>             }
>         }
>     }
>     return false;
> }
>```

### bool CanEnterNumber`(int grid[BOARD_SIZE][BOARD_SIZE], int row, int col, int num)`
>* **Parameters:**
>    * `grid`: The entered board.
>    * `row`: The entered row.
>    * `col`: The entered column.
>    * `num`: The entered number.
> 
>* **Returns:**
>    * `true`: If the `num` is available in `row`, `column`, `box`, and the `value of field is equals to 0`
>    * `false`: If the `num` is not available in `row`, `column`, `box`, and the `value of field is not equals to 0`
>
>```c++
> bool CanEnterNumber(int grid[BOARD_SIZE][BOARD_SIZE], int row, int col, int num)
> {
>     return !UsedInRow(grid, row, num) && !UsedInCol(grid, col, num) && !UsedInBox(grid, row - row % 3, col - col % 3, num) && grid[row][col] == UNASSIGNED_VALUE;
> }
>```

### int CountBlankSpaces`(int grid[BOARD_SIZE][BOARD_SIZE])`
>* **Parameters:**
>    * `grid`: The entered board.
>
>* **Returns:**
>    * Number of blank spaces.
>
>```c++
> int CountBlankSpaces(int grid[BOARD_SIZE][BOARD_SIZE])
> {
>     int count = 0;
>     
>     for (int row = 0; row < BOARD_SIZE; row ++)
>     {
>         for (int col = 0; col < BOARD_SIZE; col ++)
>         {
>             if (grid[row][col] == UNASSIGNED_VALUE)
>             {
>                 count ++;
>             }
>         }
>     }
>     return count;
> }
>```

### bool IsValidNumber`(int num)`
>* **Parameters:**
>    * `num`: The entered number.
>
>* **Returns:**
>    * `true`: If `num` is valid.
>    * `false`: If `num` is invalid.
>
>```c++
> bool IsValidNumber(int num)
> {
>     int validNumber[] = {1, 2, 3, 4, 5, 6, 7, 8, 9};
>     int validNumberLength = sizeof validNumber / sizeof validNumber[0];
> 
>     for (int i = 0; i < validNumberLength; i ++)
>     {
>         if (validNumber[i] == num)
>         {
>             return true;
>         }
>     }
>     return false;
> }
>```

### bool IsValidRow`(int row)`
>* **Parameters:**
>    * `row`: The entered row.
>
>* **Returns:**
>    * `true`: If `row` is valid.
>    * `false`: If `row` is invalid.
>
>```c++
> bool IsValidRow(int row)
> {
>     if (row < 0 || row > 8)
>     {
>         return false;
>     }
>     return true;
> }
>```

### bool IsValidCol`(int col)`
>* **Parameters:**
>    * `col`: The entered column.
>
>* **Returns:**
>    * `true`: If `col` is valid.
>    * `false`: If `col` is invalid.
>
>```c++
> bool IsValidCol(int col)
> {
>     if (col < 0 || col > 8)
>     {
>         return false;
>     }
>     return true;
> }
>```

### void EnterNumber`(int grid[BOARD_SIZE][BOARD_SIZE], int row, int col, int num)`
>* **Parameters:**
>    * `grid`: The entered board.
>    * `row`: The entered row.
>    * `col`: The entered column.
>    * `num`: The entered number.
>
>* **Returns:**
>    * none because it is a `void` function.
>
>```c++
> void EnterNumber(int grid[BOARD_SIZE][BOARD_SIZE], int row, int col, int num)
> {
>     if (CanEnterNumber(grid, row, col, num) && IsValidNumber(num) == true && IsValidRow(row) == true && IsValidCol(col) == true)
>     {
>         grid[row][col] = num;
>         PrintGrid(grid);
>     }
>     else
>     {
>         if (UsedInRow(grid, row, num) == true)
>         {
>             cout << "The number " << num << " is used in row " << row + 1;
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>         else if (UsedInCol(grid, col, num) == true)
>         {
>             cout << "The number " << num << " is used in column " << col + 1;
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>         else if (UsedInBox(grid, row - row % 3, col - col % 3, num) == true)
>         {
>             cout << "The number " << num << " is used in row " << (row - row % 3) + 1 << " and column " << (col - col % 3) + 1;
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>         else if (IsValidNumber(num) == false)
>         {
>             cout << "The number " << num << " is invalid";
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>         else if (IsValidRow(row) == false)
>         {
>             cout << "The row " << row << " is invalid";
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>         else if (IsValidCol(col) == false)
>         {
>             cout << "The column " << col << " is invalid";
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>         else
>         {
>             cout << "Unknown error.";
>             sleep(1.5);
>             PrintGrid(grid);
>         }
>     }
> }
>```

### void ClearConsole()
>* **Parameters:**
>    * none
>
>* **Returns:**
>    * none because it is a `void` function.
>
>```c++
> void ClearConsole()
> {
>     #ifdef __WIN32
>         system("cls");
>     #elif __WIN64
>         system("cls");
>     #elif __APPLE__ || __MACH__
>         system("clear");
>     #elif __linux__
>         system("clear");
>     #elif __FreeBSD__
>         system("clear");
>     #elif __unix || __unix__
>         system("clear");
>     #else
>         system("clear");
>     #endif
> }
>```

### void PrintGrid`(int grid[BOARD_SIZE][BOARD_SIZE])`
>* **Parameters:**
>    * `grid`: The entered board.
>
>* **Returns:**
>    * none because it is a `void` function.
>
>```c++
> void PrintGrid(int grid[BOARD_SIZE][BOARD_SIZE])
> {
>     ClearConsole();
> 
>     cout << PLAYER_HEADER << endl;
> 
>     cout << DUMMY_TAB << "         C   O   L   U   M   N      \n";
>     cout << DUMMY_TAB << "   1   2   3   4   5   6   7   8   9\n\n";
> 
>     int tab = 0;
>     
>     for (int row = 0; row < BOARD_SIZE; row ++)
>     {
>         tab ++;
>         if (tab == 2)
>         {
>             cout << "R " << tab << DUMMY_TAB_1 << "| ";
>             
>         }
>         else if (tab == 4)
>         {
>             cout << "O " << tab << DUMMY_TAB_1 << "| ";
>         }
>         else if (tab == 6)
>         {
>             cout << "W " << tab << DUMMY_TAB_1 << "| ";
>         }
>         else if (tab == 8)
>         {
>             cout << "S " << tab << DUMMY_TAB_1 << "| ";
>         }
>         else
>         {
>             cout << "  " << tab << DUMMY_TAB_1 << "| ";
>         }
> 
>         for (int col = 0; col < BOARD_SIZE; col ++)
>         {
>             if (grid[row][col] == UNASSIGNED_VALUE)
>             {
>                 cout << " ";
>             }
>             else
>             {
>                 cout << grid[row][col];
>             }
>             cout << " | ";
>         }
>         cout << endl;
>     }
> 
>     int row, col, num;
>     if (CountBlankSpaces(grid) != 0)
>     {
>         cout << "\nYou have " << CountBlankSpaces(grid) << " blank field left." << endl;
> 
>         cout << "Enter the row: ";
>         cin >> row;
> 
>         cout << "Enter the column: ";
>         cin >> col;
> 
>         cout << "Enter the number that you want to enter in specified row and column: ";
>         cin >> num;
>         EnterNumber(grid, row - 1, col - 1, num);
>     }
>     else
>     {
>         char Option;
> 
>         cout << "\n\nCongratulations! You completed the Sudoku puzzle.\nWant to continue? (Y - Yes | N - No): ";
>         cin >> Option;
> 
>         switch (Option)
>         {
>             case 'Y':
>             {
>                 StartGame();
>             }
>             break;
>             
>             case 'N':
>             {
>                 exit(0);
>             }
>             break;
>         }
>     }
> }
>```

### void FillRandom`(int grid[BOARD_SIZE][BOARD_SIZE])`
>* **Parameters:**
>    * `grid`: The entered board.
>
>* **Returns:**
>    * none because it is a `void` function.
>
>```c++
> void FillRandom(int grid[BOARD_SIZE][BOARD_SIZE])
> {
>     for (int row = 0; row < BOARD_SIZE; row ++)
>     {
>         for (int col = 0; col < BOARD_SIZE; col ++)
>         {
>             int num = (rand() % 9) + 0;
> 
>             if (CanEnterNumber(grid, row, col, num))
>             {
>                 grid[row][col] = num;
>             }
>             else
>             {
>                 grid[row][col] = UNASSIGNED_VALUE;
>             }
>         }
>     }
> }
>```

### void StartGame()
>* **Parameters:**
>    * none
>
>* **Returns:**
>    * none because it is a `void` function.
>
>```c++
> void StartGame()
> {
>     int grid[BOARD_SIZE][BOARD_SIZE];
>     
>     FillRandom(grid);
> 
>     cout << PLAYER_HEADER << endl;
> 
>     cout << "Preparing game, please wait..." << endl;
> 
>     sleep(1);
> 
>     PrintGrid(grid);
> }
>```

### int main()
>```c++
> int main()
> {
>     srand(time(NULL));
> 
>     StartGame();
> 
>     return 0;
> }
>```