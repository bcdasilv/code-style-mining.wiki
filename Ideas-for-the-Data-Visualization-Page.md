One of the project goals is to provide a webpage to let the software engineering community of professionals, researchers, students, and educators to visualize and analyze the coding style data that we have mined and processed.

Here, we have compiled some ideas that are very likely to undergo changes over time.

## Landing Page:
* General numbers: #LOC, #projects, #files, #fields, #functions/methods analyzed.
* Analysis Options: analyze by language -- Link for Java and Python statistics/charts OR analyze by project OR analyze by coding style element.
* Disclaimer.
* About/Contact info/How to contribute.

## Charts

### Java/Python Naming - Per Project
—  Oracle or PEP/Google Style vs. Other Styles
* Pie chart (% in compliance, % not in compliance)
    * Naming - Classes 
    * Naming - Constants
    * Naming - Variables
    * Naming - Methods
    * Naming - Package declarations

List a sample of project files processed.
Search for a file name or click on a file and show the style analysis for the file.

### Java/Python Naming - Entire Language Dataset
—  Oracle or PEP/Google Style vs. Other Styles
* Pie chart (% in compliance, % not in compliance)
Considering all the java/python files from all projects analyzed in the same bucket (separate charts and pages by language). 
    * Naming - Classes 
    * Naming - Constants
    * Naming - Variables
    * Naming - Methods
    * Naming - Package declarations

### Indentation - Per Project
— Java: Oracle/Google Style (Multiple of 2 spaces) vs. (Multiple of 1 space)

— Python: PEP/Google Style (Multiple of 4 spaces) vs. (Multiple of 1)

* Pie chart

### Indentation - Entire Language Dataset
* Pie chart (same kind as described above)
Considering all the java/python files from all projects analyzed in the same bucket (separate charts and pages by language). 

### Tabs vs. Spaces - Per Project
* Pie chart (# of lines indented with tabs vs. # of lines indented with spaces)

— Tabs vs. Spaces - General (# of lines indented with tabs vs. # of lines indented with spaces considering all lines of code from the project in the same bucket)

— Tabs vs. Spaces - per Project File (# of lines indented with tabs vs. # of lines indented with spaces)
    
### Tabs vs. Spaces - Entire Language Dataset
* Pie chart (# of lines indented with tabs vs. # of lines indented with spaces)

Considering all the java/python files from all projects analyzed in the same bucket (separate charts and pages by language). 

### Line Length - Per Project
Pie chart or Bar chart (#files <= 79/80 columns vs. #files > 79/80 columns)
Considering all the project files together.
Then, allow filtering by file and showing the line length analysis for the file.

### Line Length - Entire Language Dataset
Pie chart or Bar chart (#files of all projects <= 79/80 columns vs. #files of all projects > 79/80 columns)
Considering all the project files together and all the projects in the Java/Python dataset.
Then, allow filtering by project and showing the line length analysis for the project (see section above).

### Blank Lines - Per Project

### Blank Lines - Entire Language Dataset

### Imports - Per Project

### Imports - Entire Language Dataset

### Curly Braces (Java only) - Per Project

### Curly Braces (Java only) - Entire Dataset
