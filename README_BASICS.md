# Python Basics - Fundamental Concepts

This README covers essential Python fundamentals that every developer should know.

## 📚 Table of Contents

1. [Variables and Data Types](#variables-and-data-types)
2. [Operators](#operators)
3. [Control Flow](#control-flow)
4. [Functions](#functions)
5. [Basic I/O Operations](#basic-io-operations)

## Variables and Data Types

### Basic Data Types:

```python
# Integer
age = 25
print(type(age))  # <class 'int'>

# Float
price = 19.99
print(type(price))  # <class 'float'>

# String
name = "Python"
print(type(name))  # <class 'str'>

# Boolean
is_valid = True
print(type(is_valid))  # <class 'bool'>

# None
result = None
print(type(result))  # <class 'NoneType'>
```

### Type Conversion:

```python
# String to integer
num_str = "42"
num = int(num_str)  # 42

# Integer to string
age = 25
age_str = str(age)  # "25"

# Float to integer
price = 19.99
price_int = int(price)  # 19
```

## Operators

### Arithmetic Operators:

```python
a, b = 10, 3

print(a + b)  # Addition: 13
print(a - b)  # Subtraction: 7
print(a * b)  # Multiplication: 30
print(a / b)  # Division: 3.333...
print(a // b) # Floor division: 3
print(a % b)  # Modulus: 1
print(a ** b) # Exponentiation: 1000
```

### Comparison Operators:

```python
x, y = 5, 10

print(x == y)  # False
print(x != y)  # True
print(x < y)   # True
print(x > y)   # False
print(x <= y)  # True
print(x >= y)  # False
```

### Logical Operators:

```python
a, b = True, False

print(a and b)  # False
print(a or b)   # True
print(not a)    # False
```

## Control Flow

### If-Else Statements:

```python
age = 18

if age >= 18:
    print("You are an adult")
elif age >= 13:
    print("You are a teenager")
else:
    print("You are a child")
```

### For Loops:

```python
# Range loop
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

# Iterate over list
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)

# Enumerate
for index, fruit in enumerate(fruits):
    print(f"{index}: {fruit}")
```

### While Loops:

```python
count = 0
while count < 5:
    print(count)
    count += 1
```

### Break and Continue:

```python
# Break
for i in range(10):
    if i == 5:
        break
    print(i)  # 0, 1, 2, 3, 4

# Continue
for i in range(5):
    if i == 2:
        continue
    print(i)  # 0, 1, 3, 4
```

## Functions

### Basic Function:

```python
def greet(name):
    return f"Hello, {name}!"

message = greet("World")
print(message)  # Hello, World!
```

### Default Parameters:

```python
def greet(name, greeting="Hello"):
    return f"{greeting}, {name}!"

print(greet("Alice"))              # Hello, Alice!
print(greet("Bob", "Hi"))          # Hi, Bob!
```

### Return Multiple Values:

```python
def get_coordinates():
    return 10, 20

x, y = get_coordinates()
print(x, y)  # 10 20
```

### Lambda Functions:

```python
# Simple lambda
square = lambda x: x ** 2
print(square(5))  # 25

# Lambda with built-in functions
numbers = [1, 2, 3, 4, 5]
squared = list(map(lambda x: x ** 2, numbers))
print(squared)  # [1, 4, 9, 16, 25]
```

## Basic I/O Operations

### Input:

```python
name = input("Enter your name: ")
print(f"Hello, {name}!")
```

### Output Formatting:

```python
name = "Alice"
age = 30

# f-strings (Python 3.6+)
print(f"Name: {name}, Age: {age}")

# format() method
print("Name: {}, Age: {}".format(name, age))

# % formatting (older)
print("Name: %s, Age: %d" % (name, age))
```

### File Operations:

```python
# Writing to a file
with open("example.txt", "w") as f:
    f.write("Hello, World!")

# Reading from a file
with open("example.txt", "r") as f:
    content = f.read()
    print(content)

# Reading line by line
with open("example.txt", "r") as f:
    for line in f:
        print(line.strip())
```

## Key Takeaways

- Python is dynamically typed - no need to declare variable types
- Use meaningful variable names for better code readability
- Indentation is significant in Python (use 4 spaces)
- `with` statement is recommended for file operations (automatic cleanup)
- f-strings are the modern way to format strings in Python 3.6+

## Related Questions

- [Question 1: What is Python and its key features?](questions/question1.md)
- [Question 7: What are *args and **kwargs?](questions/question7.md)
