|                 | Classes | Constants | Variables | Methods | Control Statements | Import Statements | Files | Package declarations
| :-------------- | :-----: | :---------------: | :-------: | :-------: | :-----------------: | :----------------: | :---: | :---------: |
| Naming          | [x](#classes) | [x](#constants) | [x](#variables) | [x](#methods) | | | |[x](#package-declarations) |
| Indentation     | [x](#classes-1) | | | [x](#methods-1) | [x](#control-statements) | | |
| Tabs vs. spaces | [x](#classes-2) | [x](#constants-1) | [x](#variables-1) | [x](#methods-2) | [x](#control-statements-1) | ||
| Line length     | [x](#classes-3) | | | | | | | |
| Blank lines     | [x](#classes-4) | | | [x](#methods-3) | | | |
| Imports         | | | | | | [x](#import-statements) | | |
| File encoding   | | | | | | | [x](#files) | |
| Curly Braces    | | | | [x](#methods-4) | [x](#control-statements-2) | | | |

Style Elements
==============
Naming
-------
Naming will be evaluated on whether it is in accordance with Google style or not. Due to the fact that it is hard to distinguish between actual words in a name programmatically, if a class, local variable, or a method only contain alpha-numeric characters, they will be classified as Google style.
 
### Classes, Local Variables, and Methods
The Google style guide says that classes should be named `UpperCamelCase`, and local variables and methods should be named with `lowerCamelCase`. Due to the restriction mentioned above, class names will be considered compliant if they start with a capital letter and contain only alphanumeric characters. Local variables and methods will be considered compliant if they begin with a lowercase letter and only contain alphanumeric characters.

### Constants
Constants have the modifiers `static final`. Google style says to name them with `CAPITAL_SNAKE_CASE`. Constants will be considered compliant if they only contain uppercase letters. Because there are instances where a constant name has only one word, the presence of underscores will not be taken into account.

Indentation
-----------
### Classes, Methods, Control Statements
Indentation will also be evaluated on whether it is compliant with the Google Style Guide or not. Google says that an indent is 2 spaces, and does not allow for the usage of tab characters.

Tabs vs. Spaces
---------------
### Classes, Methods, Constants, Variables, Control Statements
Many programmers prefer to use tab characters instead of spaces to be more efficient and reduce file sizes, and some use both. Each line of code that is not an import or a package declaration will be parsed to see whether the file uses spaces for indents, tab characters, or both.

Line Length
-----------
### Classes, Methods, Constants, Variables, Control Statements
The Google style guide says that lines of code except for import statements or package declarations must be under 100 characters long. The number of lines that are over 100 characters will be counted and reported.

Blank Lines
-----------
In the Google Style Guide, the usage of blank lines is less regulated and left for stylistic choice. Metrics collected for this section will focus on how often extra blank lines are used.

### Classes
The Google Style Guide says to have one blank line in between class members and methods. It is important to note that the absence of a blank line in between multiple fields is allowed and sometimes even encouraged. Therefore, the program will check for one blank line in between the last of the fields and the first method, and in between the methods.

### Methods
The Google Style Guide recommends extra blank lines for readability, but there are many ways this could be implemented. Therefore, this program simply checks for extra blank lines after a new control statement is opened.

Imports
-------
### Import Statements
The Google Style Guide does not allow for multiple import statements in one line, using the wildcard (*). Therefore, the program checks for the usage of wildcards.

File Encoding
-------------
### Files
The Google Style Guide says that all source files should be encoded in UTF-8. Therefore, the program check the encoding of the source files to ensure the proper encoding is used.