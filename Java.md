Java is programmed in one main style: [the Google Style](https://google.github.io/styleguide/javaguide.html). Many programmers tend to adhere to this style loosely, but incorporate elements of other styles. For most of the style elements discussed, this program will check whether it adheres to Google Style or not. In the case of curly braces, there are a few other styles that will be checked for as well. It is important to note that this program works only for runnable Java code.

|                 | Classes | Constants | Variables | Methods | Control Statements | Import Statements | Files | Package declarations
| :-------------- | :-----: | :---------------: | :-------: | :-------: | :-----------------: | :----------------: | :---: | :---------: |
| Naming          | [x](#classes) | [x](#constants) | [x](#variables) | [x](#methods) | | | |[x](#package-declarations) |
| Indentation     | [x](#classes-1) | | | [x](#methods-1) | [x](#control-statements) | | |
| Tabs vs. spaces | [x](#classes-2) | [x](#constants-1) | [x](#variables-1) | [x](#methods-2) | [x](#control-statements-1) | ||
| Line length     | [x](#classes-3) | [x](constants-2) | [x](#variables-2)| [x](#methods-3) | [x](#control-statements-2) | | | |
| Blank lines     | [x](#classes-4) | | | | | | |
| Imports         | | | | | | [x](#import-statements) | | |
| File encoding   | | | | | | | [x](#files) | |
| Curly Braces    | | | | [x](#methods-4) | [x](#control-statements-3) | | | |

Style Elements
==============
Naming
-------
Naming will be evaluated on whether it is in accordance with Google style or not. Due to the fact that it is hard to distinguish between actual words in a name programmatically, if a class, local variable, or a method only contain alpha-numeric characters, they will be classified as Google style.
 
### Classes, Local Variables, and Methods
The Google style guide says that classes should be named `UpperCamelCase`, and local variables and methods should be named with `lowerCamelCase`. Due to the restriction mentioned above, class names will be considered compliant if they start with a capital letter and contain only alphanumeric characters. Local variables and methods will be considered compliant if they begin with a lowercase letter and only contain alphanumeric characters.

### Package Declarations
Google style says that package declarations should only contain lowercase letters and consecutive words should beaeen.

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
The Google style guide says that lines of code must be under 100 characters long. Import statements and package declarations have no length limit. The number of lines that are over 100 characters will be counted and reported.

Blank Lines
-----------
In the Google Style Guide, the usage of blank lines is less regulated and left for stylistic choice. Metrics collected for this section will focus on how often extra blank lines are used.

### Classes
The Google Style Guide says to have one blank line in between class members and methods. It is important to note that the absence of a blank line in between multiple fields is allowed and sometimes even encouraged. Therefore, the program will check for one blank line in between the last of the fields and the first method, and in between the methods.

Imports
-------
### Import Statements
The Google Style Guide does not allow for multiple import statements in one line, using the wildcard (*). Therefore, the program checks for the usage of wildcards.

File Encoding
-------------
### Files
The Google Style Guide says that all source files should be encoded in UTF-8. Therefore, the program check the encoding of the source files to ensure the proper encoding is used.

Curly Braces
------------
### Methods & Control Statements
In regards to curly braces, Google style often incorporates a lot of the general K & R (Kernighan & Ritchie) style that is applicable to C. However, there are some attributes exclusive to K & R, which will be identified as "EX_KR_style". Blocks inside of methods are grouped into two styles: "single" and "multiple". Single blocks denote blocks that are created by either a for loop, a while loop, or a do-while loop. They will not have an immediate block afterwards associated with it. Multiple blocks are `try/catch/finally` blocks and `if/else if/else` blocks. These types of blocks typically have one or more following blocks that correspond with the first block. In the case of the `if` block, even if there are no blocks following it, it is still considered a multiple block.

For "single" blocks, that don't have an immediate block after, there are 3 styles: 
* Exclusive K & R --
    * When there is one line in the block, and no braces before and after the line.
* Google --
    * when there is one line in the block, and braces before and after the line.
    * when there are multiple lines in the block, and opening brace is same-line, closing brace is on the line after the last statement in the block.
 * Allman --
    * No matter how many lines the block is, the opening brace is on a new line by itself, and the closing brace is on the line after the last statement in the block.
  
For "multiple" blocks, that have an immediate block after:
 * Exclusive K & R --
    * When each block is comprised of a single line, and does not use braces.
 * Google --
    * Despite whether each separate block is one or more lines, there are always braces--the opening brace is on the same line as the control statement, and the closing brace will be on the line after the last statement in the block.
    * A following block statement will not use a separating line break after the closing brace from the previous block.
 * Allman --
    * No matter how many lines the block is, the opening brace is on a new line by itself, and the closing brace is on the line after the last statement in the block.

Any style that does not match these patterns will be considered a "weird" style.

JSON Object Representation
==========================
```
{
   "file": {
      "import": true/false 
      "package": true/false
      "class": {
          "naming": {
              "google": # of classes named using google style
              "other": # classes named in other ways
          } 
          "blank_lines": true/false
          "constants": {
             "naming": {
                "google": # of constants named using google style
                "other": # constants named in other ways
             } 
          }
          "fields": {
             "naming": {
                "google": # of fields named using google style
                "lower_snake_case": # fields named using `lower_snake_case`
                "other": # fields named in other ways
             }
          }
          "methods": {
             "naming": {
                 "lower_snake_case": # of methods named this way
                 "google": # of methods named this way
                 "other": # of methods whose names don't follow either style listed above
             }
             "indents": {
                 "tabs": # of occurrences of tab characters (\t)
                 "spaces": # times spaces were used for indents
                 "min_indent": min_indent encountered. if not applicable, N/A
                 "max_indent": max_indent encountered. if not applicable, N/A
                 "avg_indent": the average number of spaces used for an indent. N/A if no spaces were used.
              }
              "line_length": # of lines exceeding the column limit
              "variables": {
                 "naming": {
                    "lower_snake_case": # of variables named this way
                    "google_style": # of variables named this way
                    "weird_style": # of variables whose names don't follow either style listed above
                  }
              }
              "curly_braces": {
                 "single": {
                    "google": # of occurrences
                    "allman": # of occurrences
                    "ex_kr": # of occurrences
                 }
                 "multiple": {
                    "google": # of occurrences
                    "allman": # of occurrences
                    "ex_kr": # of occurrences
                 }
              }
          }

       }

   }
}
```