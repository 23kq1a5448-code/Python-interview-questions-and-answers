# Python Best Practices and Coding Standards

This README covers Python best practices, coding standards, and conventions for writing clean, maintainable code.

## 📚 Table of Contents

1. [PEP 8 Style Guide](#pep-8-style-guide)
2. [Code Organization](#code-organization)
3. [Error Handling](#error-handling)
4. [Documentation](#documentation)
5. [Performance Optimization](#performance-optimization)
6. [Security Best Practices](#security-best-practices)
7. [Testing](#testing)

## PEP 8 Style Guide

### Naming Conventions:

```python
# Variables and functions: snake_case
user_name = "Alice"
def calculate_total(): pass

# Classes: PascalCase
class UserProfile: pass

# Constants: UPPER_SNAKE_CASE
MAX_CONNECTIONS = 100
DEFAULT_TIMEOUT = 30

# Private attributes: single underscore
class MyClass:
    def __init__(self):
        self._internal_var = 0

# Private attributes (name mangling): double underscore
class MyClass:
    def __init__(self):
        self.__private_var = 0
```

### Indentation and Spacing:

```python
# Use 4 spaces per indentation level
def my_function():
    if condition:
        do_something()
    else:
        do_other_thing()

# Spaces around operators
x = 1 + 2
y = [1, 2, 3]
z = {'key': 'value'}

# No spaces for function calls
function(arg1, arg2)

# Spaces after commas
my_list = [1, 2, 3]
my_dict = {'a': 1, 'b': 2}
```

### Line Length:

```python
# Keep lines under 79 characters (PEP 8 recommendation)
# Use parentheses for implicit line continuation
long_variable_name = some_function(
    argument1, argument2, argument3,
    argument4, argument5
)

# Use backslash for explicit line continuation (rare)
result = (some_very_long_expression +
          another_long_expression +
          third_expression)
```

### Imports:

```python
# Import order: standard library, third-party, local
import os
import sys

import numpy as np
import pandas as pd

from my_module import my_function

# Avoid wildcard imports
# Bad: from module import *
# Good: from module import specific_function
```

## Code Organization

### Module Structure:

```python
"""Module docstring describing the module."""

# 1. Imports
import os
import sys
from typing import List, Optional

# 2. Constants
MAX_RETRIES = 3
DEFAULT_TIMEOUT = 30

# 3. Classes
class DataProcessor:
    """Class docstring."""
    def __init__(self):
        pass

# 4. Functions
def process_data(data: List[str]) -> Optional[str]:
    """Function docstring."""
    pass

# 5. Main execution
if __name__ == "__main__":
    # Code to run when script is executed directly
    pass
```

### Function Design:

```python
# Good: Single responsibility, clear name
def calculate_user_age(birth_year: int) -> int:
    """Calculate user's age based on birth year."""
    current_year = 2024
    return current_year - birth_year

# Bad: Multiple responsibilities, unclear name
def do_stuff(x, y):
    # Does multiple things
    result = x + y
    print(result)
    return result * 2
```

### Type Hints:

```python
from typing import List, Dict, Optional, Union

def process_items(
    items: List[int],
    multiplier: int = 2
) -> Dict[str, Union[int, str]]:
    """Process items with type hints."""
    return {
        "count": len(items),
        "result": sum(items) * multiplier,
        "status": "success"
    }

# Optional types
def find_user(user_id: int) -> Optional[dict]:
    """Find user by ID, returns None if not found."""
    pass
```

## Error Handling

### Specific Exception Handling:

```python
# Good: Catch specific exceptions
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
except ValueError as e:
    print(f"Invalid value: {e}")

# Bad: Catching all exceptions
try:
    result = 10 / 0
except:
    print("Something went wrong")
```

### Use Finally for Cleanup:

```python
def process_file(filename: str):
    file = None
    try:
        file = open(filename, 'r')
        content = file.read()
        return content
    except FileNotFoundError:
        print(f"File {filename} not found")
        return None
    finally:
        if file:
            file.close()
```

### Raise Meaningful Exceptions:

```python
def validate_age(age: int):
    """Validate age and raise appropriate exceptions."""
    if not isinstance(age, int):
        raise TypeError("Age must be an integer")
    if age < 0:
        raise ValueError("Age cannot be negative")
    if age > 120:
        raise ValueError("Age is unrealistic")
    return True
```

## Documentation

### Docstrings:

```python
def calculate_compound_interest(
    principal: float,
    rate: float,
    time: int,
    n: int = 1
) -> float:
    """
    Calculate compound interest.
    
    Args:
        principal: Initial investment amount
        rate: Annual interest rate (as decimal)
        time: Number of years
        n: Number of times interest is compounded per year
    
    Returns:
        Final amount after compound interest
    
    Raises:
        ValueError: If principal or rate is negative
    
    Example:
        >>> calculate_compound_interest(1000, 0.05, 5)
        1276.28
    """
    if principal < 0 or rate < 0:
        raise ValueError("Principal and rate must be positive")
    return principal * (1 + rate/n) ** (n*time)
```

### Comments:

```python
# Good comments explain "why", not "what"
# Check if user has admin privileges before allowing deletion
if user.is_admin:
    delete_file()

# Bad: Comments that repeat the code
# Increment counter by 1
counter += 1
```

## Performance Optimization

### Use Built-in Functions:

```python
# Good: Use built-in functions
numbers = [1, 2, 3, 4, 5]
total = sum(numbers)
maximum = max(numbers)

# Bad: Manual implementation
total = 0
for num in numbers:
    total += num
```

### List Comprehensions:

```python
# Good: List comprehension
squares = [x**2 for x in range(1000)]

# Bad: Manual loop
squares = []
for x in range(1000):
    squares.append(x**2)
```

### Generators for Large Data:

```python
# Good: Generator for memory efficiency
def process_large_file(filename):
    with open(filename) as f:
        for line in f:
            yield line.strip()

# Bad: Loading entire file into memory
def process_large_file(filename):
    with open(filename) as f:
        return [line.strip() for line in f]
```

### Use Sets for Membership Testing:

```python
# Good: O(1) lookup
valid_ids = {1, 2, 3, 4, 5}
if user_id in valid_ids:
    pass

# Bad: O(n) lookup
valid_ids = [1, 2, 3, 4, 5]
if user_id in valid_ids:
    pass
```

## Security Best Practices

### Input Validation:

```python
import re

def validate_email(email: str) -> bool:
    """Validate email format."""
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    return re.match(pattern, email) is not None

def sanitize_input(user_input: str) -> str:
    """Sanitize user input to prevent injection attacks."""
    # Remove potentially dangerous characters
    return re.sub(r'[<>"\']', '', user_input)
```

### Secure File Handling:

```python
import os

def secure_write(filename: str, data: str):
    """Write data to file securely."""
    # Use absolute paths to prevent directory traversal
    safe_path = os.path.abspath(filename)
    
    # Check if path is within allowed directory
    allowed_dir = "/safe/directory"
    if not safe_path.startswith(allowed_dir):
        raise ValueError("Invalid file path")
    
    with open(safe_path, 'w') as f:
        f.write(data)
```

### Environment Variables:

```python
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Use environment variables for sensitive data
api_key = os.getenv('API_KEY')
database_url = os.getenv('DATABASE_URL')

# Never hardcode sensitive information
# Bad: api_key = "sk-1234567890"
```

## Testing

### Unit Testing with pytest:

```python
import pytest

def calculate_total(prices: List[float]) -> float:
    """Calculate total price."""
    return sum(prices)

def test_calculate_total():
    """Test calculate_total function."""
    assert calculate_total([10.0, 20.0, 30.0]) == 60.0
    assert calculate_total([]) == 0.0
    assert calculate_total([5.5, 4.5]) == 10.0

def test_calculate_total_with_negative():
    """Test with negative values."""
    with pytest.raises(ValueError):
        calculate_total([-10, 20])  # Should raise error
```

### Test Coverage:

```python
# Write tests for edge cases
def test_edge_cases():
    assert calculate_total([0.0]) == 0.0
    assert calculate_total([0.0, 0.0, 0.0]) == 0.0
    
    # Test with very large numbers
    large_number = 1e10
    assert calculate_total([large_number]) == large_number
```

## Key Takeaways

- Follow PEP 8 for consistent code style
- Use meaningful names and proper organization
- Handle exceptions specifically and appropriately
- Document code with clear docstrings
- Optimize performance using built-in functions and appropriate data structures
- Practice secure coding with input validation and environment variables
- Write comprehensive tests for reliability

## Related Questions

- [Question 8: Exception handling in Python](questions/question8.md)
- [Question 6: List comprehensions and generator expressions](questions/question6.md)
- [Question 4: Memory management in Python](questions/question4.md)
