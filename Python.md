This table contains the mapping of coding style elements vs. source code elements that this project currently examines for Python projects. Below the table are in-depth explanations about the methods of analysis and the official PEP 8 style guide recommendations for each element. Click on any of the x's in the table to jump to the corresponding section, or simply scroll down.

A general note: This analysis does not endeavor to cover every dark corner of Python style; rather, it focuses on main points. The documentation for each specific element will discuss exactly what is considered and what is not. Currently source code is only compared to the PEP 8 style guide, but compliance to the Google Python style guide will be analyzed in the near future.

|                 | Classes | Constants | Variables | Methods & Functions | Control Statements | Import Statements | Files |
| :-------------- | :-----: | :---------------: | :-------: | :-------: | :-----------------: | :----------------: | :---: |
| Naming          | [x](#classes) | [x](#constants) | [x](#variables) | [x](#methods--functions) | | [x](#import-statements)|
| Indentation     | [x](#classes-1) | | | [x](#methods--functions-1) | [x](#control-statements) | |
| Tabs vs. spaces | [x](#classes-constants-variables-methods--functions-and-control-statements) | [x](#classes-constants-variables-methods--functions-and-control-statements) | [x](#classes-constants-variables-methods--functions-and-control-statements) | [x](#classes-constants-variables-methods--functions-and-control-statements) | [x](#classes-constants-variables-methods--functions-and-control-statements) | |
| Line length     | [x](#classes-3) | | | | | [x](#import-statements-1) | |
| Blank lines     | [x](#classes-4) | | | [x](#methods--functions-3) | | |
| Imports         | | | | | | [x](#import-statements-2) | |
| File encoding   | | | | | | | [x](#files) |

Style Elements
==============
Naming
-------
### Classes
xxx sample text xxx

### Constants
xxx sample text xxx

### Variables
xxx sample text xxx

### Methods & Functions
xxx sample text xxx

### Import Statements
xxx sample text xxx

Indentation
-----------
### Classes
xxx sample text xxx

### Methods & Functions
xxx sample text xxx

### Control Statements
xxx sample text xxx

Tabs vs. Spaces
---------------
### Classes, Constants, Variables, Methods & Functions, and Control Statements
According to PEP 8, "Spaces are the preferred indentation method. Tabs should be used solely to remain consistent with code that is already indented with tabs." Because it is difficult to tell when tabs are included for backward compliance or for personal preference, this project considers the inclusion of any tabs non-compliant.

Line Length
-----------
### Classes, Constants, Variables, Methods & Functions, Control Statements, and Import Statements
For this analysis, all lines in a file (code and comments alike) must be 79 characters or fewer to comply with PEP 8. Although PEP 8 further specifies that docstrings or comments should be limited to 72 characters per line, this project allows them to be up to 79 characters.

Blank Lines
-----------
### Classes
xxx sample text xxx

### Methods & Functions
xxx sample text xxx

Imports
-------
### Import Statements
To be considered compliant with PEP 8, imports must be on separate lines, and all imports must be at the top of the file. Import ordering, grouping, type (absolute vs. explicit relative), and wildcards are not considered.

File Encoding
-------------
### Files
xxx sample text xxx