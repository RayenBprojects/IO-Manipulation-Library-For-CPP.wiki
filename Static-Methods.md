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
* Character: determines the character used to display the line, defaults to ' '.
* Boolean: determines if a newline is added after displaying the line, defaults to false.
### Usage Specifics
* Feeding a negative integer as an argument will result in nothing