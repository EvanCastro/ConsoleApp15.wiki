# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

The Application does:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.     

## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
<img src ="https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App01/APP1.JPG"/>

## Console Testing: Screen Shots (16 Marks)
<img src ="https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App01/APP1%20TESTING.JPG?raw=true"/>

## Unit Testing: (24 Marks)
<img src ="https://github.com/EvanCastro/ConsoleApp15/blob/master/ConsoleAppProject/App01/APP01%20Unit%20test.jpg"/>

</p>


## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | Done |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 | Done |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0 | Done|
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | Done |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | Done |
| 06 | Miles to Metres | miles = 1.0 | 3218.69 | 1609.34 | Calculated correctly, expected result incorrect |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | Done |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 75179966.5646 | Converting miles > metres NOT metres > miles. The result of converting 3218.69 MILES is correct |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | Done |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | Done |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 1.0 | Done |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | Done |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | Error Message | Error Message: "INVALID NUMBER" |
| 02 | Invalid unit | choice = 55 | Error Message | Error Message | Error Message: "Number must be between 1-3" |
| 03 | Invalid number | choice = "miles" | Error Message | Error Message | Error Message: "INVALID NUMBER" |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Extension: Prompts the user if they would like to execute another calculation
2. Extension: Validates the "yes or no" answer at the end of each calculation. If user entered "pajsdop" an "Error" message will appear.
3. Improvement: Formatting the yes or no (Repeat Calculation) Question correctly
4. Improvement: Would be even better if there was a web interface.
6. Limitation: Unable to convert the same unit eg. "Miles to Miles".