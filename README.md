# Practical No. 1 – Java Calculator

## Student Details
- **Name:** Ashwin Wankhade
- **Roll No.:** CO2465
- **Division:** D
- **Batch:** D3

## 1. Project Title
**Calculator for Arithmetic Operations Using Switch Case and Do-While Loop**

## 2. Objectives
- To develop a simple calculator using Java.
- To perform basic arithmetic operations: addition, subtraction, multiplication and division.
- To understand and use the `switch` statement.
- To understand and use a `do-while` loop for repeating the menu.
- To handle division by zero and invalid menu choices.

## 3. Technologies Used
- **Programming language:** Java
- **Input:** `Scanner` class
- **Concepts:** `switch` case, `do-while` loop, conditional statements
- **Development environment:** Java IDE

## 4. Implementation Details
1. Import the `Scanner` class to accept input from the user.
2. Declare variables for the two numbers and the user's menu choice.
3. Display a menu containing Addition, Subtraction, Multiplication, Division and Exit.
4. Read the user's choice.
5. If the user selects Exit (option 5), display an exit message and stop the calculator.
6. Otherwise, accept two numbers from the user.
7. Use a `switch` statement to perform the selected arithmetic operation.
8. Before division, check that the second number is not zero.
9. Display an error message for an invalid choice.
10. Repeat the menu using the `do-while` loop until the user selects Exit.
11. Close the `Scanner` object.

## 5. Operations Performed
| Choice | Operation |
|---|---|
| 1 | Addition |
| 2 | Subtraction |
| 3 | Multiplication |
| 4 | Division |
| 5 | Exit |

## 6. How to Run
1. Save the Java program in a file named `Calc.java`.
2. Open a terminal in the folder containing the file.
3. Compile the program:
   ```bash
   javac Calc.java
   ```
4. Run the program:
   ```bash
   java Calc
   ```
5. Enter a menu choice and the required two numbers.

## 7. Expected Result
The program displays a menu and performs the selected arithmetic operation. It continues displaying the menu until the user chooses Exit. It also displays a warning if the user attempts division by zero or enters an invalid choice.

## 8. Conclusion
This practical demonstrates how to create a menu-driven calculator in Java using a `switch` statement and a `do-while` loop. It provides practice with user input, arithmetic operations, decision-making and loop control.
