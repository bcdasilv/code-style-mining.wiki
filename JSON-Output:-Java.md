Below is the outline of JSON object outputs for Java:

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