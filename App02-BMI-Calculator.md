# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.
For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered
![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)
## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children
## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
![App02UML](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/328b28b5-aa5d-4df5-89e5-c3d8a2c6a268)

### UML Class Diagram (10 Marks)
### UML Class Diagram
*The student should add a full class diagram here*
![App02_ClassDiagram](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/f1b53ea6-4ea6-4e5f-964c-8199ed994a03)


## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    
*Please replace this example console screen shot*    
![BMI](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/97d731a3-9dd5-42d3-8eba-e087ce3327a3)

### Web Screen Shots 
*Please replace or remove these web example screen shots*    
   
    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------| 
| 01 | Min Underweight Imperial | stones = 7, pounds = 10, feet = 5, inches = 8 | BMI = 16.42 | BMI is 16.42, underweight | Test worked |
| 02 | Min Underweight Metric | Height = 1.625m , Weight = 45.5kg | BMI = 17.23 | BMI is 17.23, Underweight | Test worked |
| 03 | Max Underweight Imperial | stones = 9, pounds = 9, height = 6 feet, height = 0 inches | BMI = 18.31 | BMI is 18.31, Underweight | Test worked |
| 04 | Max Underweight Metric | Height = 1.625m , Weight = 48kg | BMI = 18.18 | BMI is 18.18, Underweight  |Test worked  |
| 05 | Min Normal Imperial | Height = 5 feet, height = 10 inches, Weight = 10 stones, weight = 5 pounds| BMI = 20.81 | BMI is 20.81, Normal |Test worked  |
| 06 | Min Normal Metric | Height = 1.625m , Weight = 50kg | BMI = 18.93 | BMI is 18.93, Normal | Test worked |
| 07 | Max Normal Imperial | Height = 5 feet, height = 3 inches, Weight = 10 stones, weight = 0 pounds | BMI = 24.80 | BMI is 24.80, Normal | Test worked |
| 08 | Max Normal Metric | Height = 1.75m , Weight = 60kg | BMI = 19.59 | BMI is 19.59, Normal | Test worked |
| 09 | Min Overweight Metric | Height = 1.625m, Weight = 65.9kg | BMI = 24.96 | BMI is 24.96, Overweight  | Test worked |
| 10 | Min Overweight Imperial | Height = 5 feet, Height = 3 inches, Weight = 10 stones, weight = 6pounds | BMI = 25.86 | BMI is 25.86, Overweight | Test worked |
| 11 | Max Overweight Imperial | Height = 5 feet, Height = 3 inches, Weight = 11 Stones, Weight = 2pounds| BMI = 27.63 | BMI is 27.63, Overweight | Test worked |
| 12 | Max Overweight Metric | Height = 1.625m , Weight = 77.3kg | BMI = 29.27 | BMI is 29.27, Overweight | Test worked |
| 13 | Min Obese Class1 Imperial | Height = 5 feet, Height = 3 Inches, Weight = 12 Stones, Weight = 3 Pounds| BMI = 30.29 | BMI is 30.29, Obese | Test Worked | 
| 14 | Min Obese Cl1 Metric | Height = 1.625m , Weight = 79.5kg | BMI = 30.11 | BMI is 30.11, Obese | Test Worked |
| 15 | Max Obese Cl1 Imperial | Height = 5 feet, height = 3 inches, weight = 13 stones, Weight = 1 pounds | BMI = 32.42 | BMI is 32.42, Obese |Test worked  |
| 16 | Max Obese Cl1 Metric | Height = 1.625m , Weight = 90.9kg | BMI = 34.42 | BMI is 34.42, Obese | Test worked|
| 17 | Min Obese Cl2 Imperial | Height = 5 feet, height=3 inches, weight = 14 stones, Weight = 11 pounds| BMI = 36.67 | BMI is 36.67, Obese | Test worked |
| 18 | Min Obese Cl2 Metric | Height = 1.625m , Weight = 93.2kg | BMI = 35.29 | BMI is 35.29, Obese | Test worked |
| 19 | Max Obese Cl2 Imperial | Height = 5 feet, Height = 3 inches, Weight = 15 stones, Weight = 6 pounds | BMI = 38.26 | BMI is 38.26, Obese  | Test worked |
| 20 | Max Obese Cl2  Metric | Height = 1.625m , Weight = 95.5kg | BMI = 36.17 | BMI is 36.17, Obese | Test worked |
| 21 | Max Obese Cl3 Imperial | Height = 5 feet, height = 0 inches, weight - 15.357 stones, Weight = 215 pounds | BMI = 83.98 | BMI is 83.98, Obese | Test worked |
| 22 | Min Obese Cl3 Metric | Height = 1.625m , Weight = 97.7kg | BMI = 37 | BMI is 37, Obese |Test worked |
| 23 | Min Obese Cl3 Imperial | Height = 5 feet, Height = 0 inches, Weight = 14 stones, Weight = 9 pounds| BMI = 40.04 | BMI is 40.04, Obese | Test worked |
| 24 | Max Obese Cl3 Metric | Height = 1.625m , Weight = 200kg | BMI = 75.74 | BMI is 75.74, Obese |Test worked  |

### Test Number 01
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/63124082-6a2a-4b66-9632-86228d5c10b6)


### Test Number 02
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/773bced9-68c8-4ed6-aab9-5dd9da778ca8)


### Test Number 03
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/36a28c41-1240-4d1f-9eb1-f4c31d6b0bcc)


### Test Number 04
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/d0ea7496-ed8d-4448-b0b8-8b9f7ce70bfb)



### Test Number 05
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/ef00db15-2c4e-4576-ba1c-b7d66a5c448e)


### Test Number 06
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/ccfa6b77-be6e-479d-8520-a349d47e3dc3)


### Test Number 07
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/c993e960-a67b-484e-ba02-57438c60828a)


### Test Number 08
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/a82c3b35-20da-454b-8d43-91644572b627)


### Test Number 09
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/d4de8db0-410b-4157-bc7a-9a0e7dc19c8f)


### Test Number 10 
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/4cacbd71-4831-4ed5-a97c-c8c88bf6ada8)


### Test Number 11
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/baccd98e-bf5e-4c35-907d-fb0677a774e2)


### Test Number 12
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/6d48e962-8436-4929-9a97-18781d036836)


### Test Number 13
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/89cda4b1-e222-4217-acb2-aa361460b556)


### Test Number 14
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/12cefa15-d80a-40af-b647-70f4410e89a8)


### Test Number 15
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/64ec676c-60a4-4302-8410-7987598b7cdf)


### Test Number 16
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/992ba300-5030-466b-97f1-d5060711e5ec)


### Test Number 17
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/5d216783-62a6-452e-8275-ef98fcec9ff6)


### Test Number 18
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/545ccf32-4659-4f4c-8438-00d6ff413a9b)


### Test Number 19
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/52faf9da-481b-4456-a2c3-df45db5a3f10)


### Test Number 20
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/4c8f78f4-5126-4c46-887a-e74df0ee34df)


### Test Number 21
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/9e1e018b-6540-473c-bd6e-3312837663e2)


### Test Number 22
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/4b49e95f-609e-4388-96fe-1ecc3da56aaa)


### Test Number 23
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/7788539e-e449-43d8-a4e3-6bd653cb6131)


### Test Number 24
![image](https://github.com/ismaeel7771/ConsoleApps15/assets/145754916/967d1448-a15f-4bca-8019-0e3aa90443ac)







## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Could be better if there was a graphical visualisation to help users track their progress.
2. I would of added goals which could of allowed users to enter their goals and then keep track of their goals.
3. Could of been better if there was user profiles for different users and a saving feature to save their measurements over time and track their performance.
4. could of been a option for users to define custom BMI categories to help meet their specific health guidelines and make the application more personalised.
5. the criteria that were initially set were met to a good standard