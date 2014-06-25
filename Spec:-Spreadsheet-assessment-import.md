
This document should define the requirements, basic elements and expectations of the import feature. It should be kept up to date and include 

This feature allows users to design assessments with spreadsheet program and import them for use in Tangerine.

## Todo

For this document

* Define fields that will map to json properties
* define which formatting errors to try to catch
* What kind of preview/sanity check should we show?

## Specification

1. the import screen should have the following elements
    * text area for pasting
    * import button
    * space for error/warning/summary messages
2. show error message for invalid formatting
    * no value for cell
3. show warning message for other values not understood
    * unrecognized varaible name in spreadsheet cell
4. warning / error messages should display errant cell's coordinates e.g. A14
5. When user pastes spreadsheet, a summary should display what is ready to be imported
    * show sanity check
6. import button should save documents

# resources

[Spreadsheet Example](https://docs.google.com/spreadsheets/d/1xMJlSNpagKDs2lk-c01bDJXgvX5CNIofL9bLYelhbrU/edit?usp=sharing)
