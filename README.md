# Grade.py
📘 Grade Validator — Python Conditionals
A simple decision‑making script that evaluates a student’s academic standing based on their final grade.
This project demonstrates user input handling, integer conversion, and conditional logic in Python.

🎯 Objective
Create a Python script (validator.py) that asks for a student’s grade (0–100) and prints their academic status using conditional statements.

🛠️ Step-by-Step Instructions
1. Input Logic
Create a new file named:

Code
validator.py
Inside the file:

Use input() to ask the user for the student’s final grade.

Convert the input from a string to an integer using int().

Example:

python
grade = int(input("Enter the student's final grade (0-100): "))
2. Conditional Logic
Use an if‑elif‑else structure to determine the student’s academic standing:

Condition	Output
Grade ≥ 90	"Status: Honors"
Grade 60–89	"Status: Passed"
Grade < 60	"Status: Failed - Please contact the advisor."

3. Verification
Run the script three separate times, each with a different grade value, to confirm that:

The Honors branch works

The Passed branch works

The Failed branch works

This ensures your logic is correct.