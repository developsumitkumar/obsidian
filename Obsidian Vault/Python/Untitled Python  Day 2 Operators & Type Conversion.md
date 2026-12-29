''
1) Arithmetic Operators (Math Operations)

Definition: Used to perform mathematical calculations.

| Operator | Meaning                          | Example   | Output     |
| -------- | -------------------------------- | --------- | ---------- |
| `+`      | Addition                         | `10 + 5`  | `15`       |
| `-`      | Subtraction                      | `10 - 5`  | `5`        |
| `*`      | Multiplication                   | `10 * 5`  | `50`       |
| `/`      | Division (float)                 | `10 / 3`  | `3.333...` |
| `//`     | Floor Division (ignores decimal) | `10 // 3` | `3`        |
| `%`      | Modulus (remainder)              | `10 % 3`  | `1`        |
| `**`     | Exponent (power)                 | `2 ** 3`  | `8`        |

# Shopping example
apple_price = 20
qty = 3
total_cost = apple_price * qty
print("Total Cost =", total_cost)   # 60

# Salary example
monthly_salary = 50000
annual_salary = monthly_salary * 12
print("Annual Salary =", annual_salary)   # 600000

2) Comparison Operators (Decisions)

Definition: Used to compare two values. Always return True or False.

| Operator | Meaning          | Example    | Output  |
| -------- | ---------------- | ---------- | ------- |
| `==`     | Equal            | `10 == 5`  | `False` |
| `!=`     | Not equal        | `10 != 5`  | `True`  |
| `>`      | Greater than     | `10 > 5`   | `True`  |
| `<`      | Less than        | `10 < 5`   | `False` |
| `>=`     | Greater or equal | `10 >= 10` | `True`  |
| `<=`     | Less or equal    | `5 <= 10`  | `True`  |

# Age check
age = 18
print(age >= 18)   # True (eligible to vote)

# Password check
password = "admin"
print(password == "admin")   # True

3) Logical Operators (Conditions)

Definition: Used to combine multiple conditions.
| Operator | Meaning                      | Example              | Result |
| -------- | ---------------------------- | -------------------- | ------ |
| `and`    | True if both are True        | `(5 > 2 and 10 > 5)` | True   |
| `or`     | True if at least one is True | `(5 > 10 or 10 > 5)` | True   |
| `not`    | Reverses result              | `not (5 > 2)`        | False  |

# College admission example
marks = 75
age = 17
print(marks > 60 and age >= 17)   # True

# Movie ticket example
is_student = True
has_id_card = False
print(is_student or has_id_card)   # True

4) Type Conversion (Changing Data Types)

Definition: Converting one data type into another.
| Function  | Meaning            | Example        | Result |
| --------- | ------------------ | -------------- | ------ |
| `int()`   | Convert to integer | `int("10")`    | `10`   |
| `float()` | Convert to decimal | `float("3.5")` | `3.5`  |
| `str()`   | Convert to string  | `str(25)`      | `"25"` |

# Age example
age = input("Enter your age: ")   # input is string
age = int(age)   # convert to integer
print("Next year you will be", age + 1)

# Marks example
marks = 75.5
print("Marks in string:", str(marks))  # "75.5"

Practice Problems

BMI Calculator
weight = float(input("Enter weight (kg): "))
height = float(input("Enter height (m): "))

bmi = weight / (height ** 2)
print("Your BMI is", bmi)

Even / Odd Checker
num = int(input("Enter a number: "))

if num % 2 == 0:
    print("Even number")
else:
    print("Odd number")

Notes / Rules

Division / always gives float, even if numbers are integers.

Floor division // ignores decimals.

Modulus % is very useful for checking divisibility.

Input values are always string, must convert using int() / float() before math.

and requires both conditions True.

or requires at least one condition True.

✅ Do’s and Don’ts

Do’s
✔ Use int() or float() before arithmetic with inputs.
✔ Use % operator for checking even/odd or divisibility.
✔ Use parentheses () for clarity in complex conditions.

Don’ts
❌ Don’t add int and str directly → causes error.

print("Age = " + 25)   # ❌ Error
print("Age = " + str(25))  # ✅ Correct


❌ Don’t forget that / gives float. If you need only whole number → use //.
❌ Don’t compare strings and numbers → "10" == 10 is always False.

-----------------------------------------------------------------------------------------------------------------------------------------------
Easy Level (Direct Daily-Life Examples)

Q1. You bought 3 pens for ₹15 each and 2 notebooks for ₹40 each. What is the total cost? (Arithmetic)

pens = 3 * 15
notebooks = 2 * 40
total = pens + notebooks
print(total)   # 125


Q2. Your water bottle holds 2 liters. If you drink 250 ml at a time, how many full drinks can you take? (Floor Division)

bottle = 2000
drink = 250
print(bottle // drink)   # 8


Q3. You sleep at 11 PM and wake up at 7 AM. Did you sleep at least 8 hours? (Comparison)

sleep = 8
hours_slept = 7 - 23 + 24   # (wraps midnight)
print(hours_slept >= sleep)   # True


Q4. Your mobile data is 1.5 GB. Watching a video takes 300 MB. Can you watch 5 videos? (Logical + Arithmetic)

data = 1500
video = 300 * 5
print(video <= data)   # True


Q5. Convert your height from centimeters (string) to meters (float). (Type Conversion)

height_cm = "165"
height_m = float(height_cm) / 100
print(height_m)   # 1.65

## Medium Level (More Thinking Required)

Q6. A pizza is cut into 8 slices. If you and 2 friends eat 2 slices each, how many slices are left?

slices = 8
eaten = 3 * 2
remaining = slices - eaten
print(remaining)   # 2


Q7. You scored 72 marks in Math out of 100. Is your percentage above 70%?

marks = 72
percentage = (marks / 100) * 100
print(percentage > 70)   # True


Q8. A train ticket costs ₹45. You have ₹200. Can you buy at least 4 tickets?

ticket = 45
money = 200
print((ticket * 4) <= money)   # True


Q9. Your phone battery is at 47%. Will it last for 3 hours if it consumes 15% per hour?

battery = 47
usage = 3 * 15
print(battery >= usage)   # False


Q10. Two strings "25" and "30" are given. Convert them into integers and find their sum.

a = "25"
b = "30"
print(int(a) + int(b))   # 55

## Hard Level (Logic + Operators Combined)

Q11. A company gives bonus if (salary > 30,000 and experience > 2 years) OR (salary > 50,000). Will an employee with ₹32,000 salary and 1 year experience get a bonus?

salary = 32000
experience = 1
bonus = (salary > 30000 and experience > 2) or (salary > 50000)
print(bonus)   # False


Q12. A cinema hall has 120 seats. If each ticket is ₹150 and 85 seats are booked, what is the total income?

ticket_price = 150
booked = 85
income = booked * ticket_price
print(income)   # 12750


Q13. You got marks in 3 subjects: 70, 65, and 80. Did you pass if passing requires all subjects ≥ 40 and total ≥ 180?

m1, m2, m3 = 70, 65, 80
total = m1 + m2 + m3
passed = (m1 >= 40 and m2 >= 40 and m3 >= 40) and (total >= 180)
print(passed)   # True


Q14. A bike runs 40 km on 1 liter of petrol. If petrol is ₹100 per liter, how much will it cost to travel 180 km?

distance = 180
mileage = 40
liters = distance / mileage
cost = liters * 100
print(cost)   # 450.0


Q15. A number is entered by the user. Check if it is divisible by both 3 and 5.

num = int(input("Enter number: "))
print(num % 3 == 0 and num % 5 == 0)

## Challenge Questions (for engagement)

Q16. Your birthday is stored as string "2000". Add 25 years to it and print your age in 2025.

birth_year = "2000"
age_2025 = 2025 - int(birth_year)
print(age_2025)   # 25


Q17. A car travels 60 km/hr. How many hours will it take to cover 350 km?

speed = 60
distance = 350
time = distance / speed
print(time)   # 5.83 hours


Q18. A shopping bill is ₹2800. If discount is 12%, calculate final price.

bill = 2800
discount = bill * 0.12
final = bill - discount
print(final)   # 2464.0


Q19. Electricity bill: First 100 units free, next units charged at ₹5/unit. If usage = 135 units, find bill.

units = 135
bill = (units - 100) * 5 if units > 100 else 0
print(bill)   # 175


Q20. You have ₹5000 in your account. Withdraw ₹1200, then deposit ₹700. Check if final balance is more than ₹4500.

balance = 5000
balance = balance - 1200 + 700
print(balance > 4500)   # True