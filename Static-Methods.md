This library contains a set of static methods to make work on command prompt easier.

# upLine(int = 1)
### Purpose
Moves the cursor up and to the beginning of the line in command prompt.
### Arguments
* Integer: determines the number of lines to go upwards, defaults to 1 if not specified.
### Usage Specifics
* Moving the cursor to a populated line alone will conserve the displayed information, printing over it however will not.
* Feeding the function a negative integer will not move the cursor down but will result in nothing. See downLine() for moving the cursor down.

# downLine(int = 1)
### Purpose
Moves the cursor down and to the beginning of the line in command prompt.
### Arguments
* Integer: determines the number of lines to go downwards, defaults to 1 if not specified.
### Usage Specifics
* Moving the cursor to a populated line alone will conserve the displayed information, printing over it however will not.
* Feeding the function a negative integer will not move the cursor up but will result in nothing. See upLine() for moving the cursor down.

# clearLine()
### Purpose
Clears text from the line on which the cursor is sitting.
### Arguments
* None

# lineTool(int, char = '-', bool = false)
### Purpose
Displays a continuous line of a specified character at a specified length.
### Arguments
* Integer: determines the length of the line in number of characters.
* Character: determines the character used to display the line, defaults to '-'.
* Boolean: determines if a newline is added after displaying the line, defaults to false.
### Usage Specifics
* Feeding a negative integer as an argument will result in nothing

# barTool(float = 0, float = 1, int = 100, bool = true, bool = true)
### Purpose
Displays a fill/progress bar, useful for statistics.
### Arguments
* Floating number: the nominator, will determine the bar's fill level with regard to a set denominator, defaults to 0. See next bullet point for more on the denominator.
* Floating number: the denominator, will determine the bar's fill level with regard to a set nominator, defaults to 1. See previous bullet point for more on the nominator.
* Integer: determines the bar's total length in number of characters, defaults to 100.
* Boolean: determines whether a percentage is to be displayed to the right of the bar, defaults to true.
* Boolean: determines if a newline is added after displaying the line, defaults to true.
### Usage Specifics
* As is the case in regular math operations, using 0 as an argument for the denominator will result in a crash. Protection measures to prevent this are to be added in future updates.
* Entering a positive nominator and a negative denominator or vice versa will result in unexpected behavior.
* Entering a negative nominator and a negative denominator will result in the method working as if they were positive, however this is not recommended.