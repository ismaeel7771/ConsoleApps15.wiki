# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
5. Input a distance in feet and convert it to miles     
6. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

 7. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
 8. Prompt the user to select which unit to convert to (Miles, feet or Metres)
 9. Convert the from distance entered into the to distance using the selected units.
10. Output the distance in the to distance units.     
11. Output an error message when an invalid distance is entered
12. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

13. A Mobile Phone App version of the distance converter or
14. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram
using a different colour other than blue.*
![Activity Diagram for App01](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/7933e3e0-3932-4a09-ab86-3898630a8ac4)

### Class Diagram
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/5b4fa590-39a0-430d-8fab-bf9f8b671b9d)


## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![image1forApp1](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/78239e1c-166a-463b-b867-713b88e42886)

### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.

![screenshot2](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/405c106c-aae0-44eb-980f-fb0f726ec47b)


### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![screenshot3](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/3b30b7b4-0dfc-438e-998b-8185ebffd3f4)



### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![UnitTesting](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/08f85fbf-98ee-4588-be45-30a192187080)




### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | Test has worked|
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560 |Test has worked |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0 | Test has worked|
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | Test has worked|
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | Test has worked|
| 06 | Miles to Metres | miles = 2.0 | 3218.68 | 3218.68 | Test has worked|
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 |Test has worked |
| 08 | Metres to Miles| metres = 3218.69 | 2.0 | 2.0 |Test has worked |
| 09 | Metres to Feet | metres = 1.0 | 3.28 | 3.28 | Test has worked|
| 10 | Metres to Feet | metres = 2.0 | 6.56 | 6.56 |Test has worked |
| 11 | Feet to Metres | feet = 3.28 | 1.0 | 1.0 | Test has worked|
| 12 | Feet to Metres | feet = 6.56 | 2.0 | 2.0 |Test has worked |

### Test Number 01
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/dec2c3a7-6700-49e7-8573-9bd1e0aa4c6c)

### Test Number 02
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/1d82d263-8702-4ad5-9c7d-e29c3852e5fe)

### Test Number 03
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/7c75123b-b123-4a92-9e61-78da4fd8e8ef)

### Test Number 04
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/be86e757-2c1f-4e8e-afa6-c7dfe05d5d95)


### Test Number 05
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/7cb72deb-8341-4325-940a-87b8ca584b31)

### Test Number 06
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/146ca096-b16e-4741-96cd-60ef70935671)

### Test Number 07
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/5153e413-227e-44a3-9a1d-e35e3baf596e)

### Test Number 08
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/c718dcc6-9d27-453c-90e7-e5e06e325963)

### Test Number 09
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/bf369816-90d8-41aa-ac72-fea0beb8e76c)

### Test Number 10 
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/24901550-08ff-40ba-b974-1448de8c8e66)

### Test Number 11
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/3f5e0b52-9b7e-4193-b823-753395aa065b)

### Test Number 12
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/927f028c-adfc-4f7a-a492-f7bb19df7f4a)



### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Invalid entry & repeat | Test has worked |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Invalid entry & repeat | Test has worked |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Invalid choice! Please select a valid option. | Test has worked|

### Test 01
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/fd5d911b-fe2c-4b80-a732-736317d953da)

### Test 02
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/9ab19334-b8d8-4d80-9eec-b0d6ff79c2cd)

### Test 03
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/61728432-c947-46ca-b8e2-bb00443e6c79)


## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. There are only 3 units available. It could be better if there were more units.
2. There could be a conversion history for a better user experience.
3. There should be an option for users to enter their own unit conversions.
4. If users want to change the unit and then want to change the unit, they would need to restart the app because, on the app, you cannot go back to change the unit.
5. There should be a web version and user interface needs to be improved
