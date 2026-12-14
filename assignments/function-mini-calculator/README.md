# 📘 Assignment: Function Mini-Calculator

## 🎯 Objective

Practice defining and using Python functions by building a mini-calculator that performs basic arithmetic operations.

## 📝 Tasks

### 🛠️ Create Arithmetic Functions

#### Description
Create separate functions for adding, subtracting, multiplying, and dividing two numbers.

#### Requirements
Completed program should:

- Define `add(number1, number2)`, `subtract(number1, number2)`, `multiply(number1, number2)`, and `divide(number1, number2)` functions.
- Return the result from each function.
- Return `None` when attempting to divide by zero.

Example:

```python
print(add(8, 2))       # 10
print(divide(8, 2))    # 4.0
print(divide(8, 0))    # None
```

### 🛠️ Choose an Operation

#### Description
Create a function that chooses and calls the appropriate arithmetic function.

#### Requirements
Completed program should:

- Define `calculate(number1, operator, number2)`.
- Support `+`, `-`, `*`, and `/` operators.
- Call the matching arithmetic function and return its result.
- Return `None` for an unsupported operator.

Example:

```python
print(calculate(12, "-", 5))  # 7
print(calculate(12, "%", 5))  # None
```

### 🛠️ Build the Calculator Flow

#### Description
Use your functions to collect two numbers and an operator from the user.

#### Requirements
Completed program should:

- Ask the user for the first number, an operator, and the second number.
- Convert the numbers to `float` values.
- Call `calculate()` with the entered values.
- Print the result.
- Display a clear message when the operator is unsupported or division by zero is requested.

Example:

```text
First number: 10
Operator (+, -, *, /): /
Second number: 2
Result: 5.0
```
