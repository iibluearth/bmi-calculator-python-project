# 🧮 BMI Calculator Project

## 📘 Project Overview
This project demonstrates a simple Body Mass Index (BMI) Calculator built in Python using Jupyter Notebook. It walks through debugging input errors, applying correct data types, implementing conditional logic, and personalizing results with a user’s name.

---

## 📌 BMI Formula
BMI = weight in pounds × 703 / (height in inches)^2

---
​
## 🚨 Common Error Encountered

When taking user input as a string:

```
weight = input("Enter your weight in pounds:")
height = input("Enter your height in inches:")
BMI = (weight * 703) / (height * height)
```

### Example run:

```
Enter your weight in pounds: 100  
Enter your height in inches: 60  
Can't multiply sequence by non-int of type 'str'
```

**Reason:** Inputs are stored as strings by default, and strings cannot be multiplied by floats/ints.

---

## ✅ Corrected Code

By converting input values into integers:

```
weight = int(input("Enter your weight in pounds:"))
height = int(input("Enter your height in inches:"))
BMI = (weight * 703) / (height * height)
print(BMI)
```

### Example run:

```
Enter your weight in pounds: 100  
Enter your height in inches: 60  
19.52777777777778
```

## 📊 BMI Categories

```
| BMI Range | Category       | Health Risk    |
| --------- | -------------- | -------------- |
| < 18.5    | Underweight    | Minimal        |
| 18.5–24.9 | Normal Weight  | Minimal        |
| 25–29.9   | Overweight     | Increased      |
| 30–34.9   | Obese          | High           |
| 35–39.9   | Severely Obese | Very High      |
| ≥ 40      | Morbidly Obese | Extremely High |
```

## 🧑‍💻 Adding Conditional Logic

```
if BMI > 0:
    if (BMI < 18.5):
        print("You are underweight.")
    elif (BMI <= 24.9):
        print("You are normal weight.")
    elif (BMI <= 29.9):
        print("You are overweight.")
    elif (BMI <= 34.9):
        print("You are obese.")
    elif (BMI <= 39.9):
        print("You are severely obese.")
    else: 
        print("You are morbidly obese.")
else:
    print("Enter valid input")
```

### Example run:

```
Enter your weight in pounds: 100  
Enter your height in inches: 60  
19.52  
You are normal weight.
```

## 🙋 Personalization

The calculator can be customized to include the user’s name in the results:

```
name = input("Enter your name:")
weight = int(input("Enter your weight in pounds:"))
height = int(input("Enter your height in inches:"))

BMI = (weight * 703) / (height * height)
print(BMI)

if BMI > 0:
    if (BMI < 18.5):
        print(name + ", you are underweight.")
    elif (BMI <= 24.9):
        print(name + ", you are normal weight.")
    elif (BMI <= 29.9):
        print(name + ", you are overweight.")
    elif (BMI <= 34.9):
        print(name + ", you are obese.")
    elif (BMI <= 39.9):
        print(name + ", you are severely obese.")
    else: 
        print(name + ", you are morbidly obese.")
else:
    print("Enter valid input")
```

### Example run:

```
Enter your name: Kayla  
Enter your weight in pounds: 100  
Enter your height in inches: 60  
19.52  
Kayla, you are normal weight.
```

## 🚀 Key Learnings

- Always convert user input into the correct data type before performing calculations.
- Use conditional logic to categorize numerical values into meaningful results.
- Enhance usability by customizing output for the end user.
