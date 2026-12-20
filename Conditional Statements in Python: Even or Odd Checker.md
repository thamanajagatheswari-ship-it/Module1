# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
number = int(input("Enter an integer: "))

if number % 2 == 0:
    print(f"{number} is even.")
    
else:
    print(f"{number} is odd.")


## Output

Enter an integer: 8

8 is even.

Enter an integer: 15

15 is odd.


## Result
When the number is divisible by 2 (number % 2 == 0): The program prints <number> is even. (for example, 4 gives remainder 0).

When the number is not divisible by 2 (number % 2 != 0): The program prints <number> is odd. (for example, 9 gives remainder 1).
