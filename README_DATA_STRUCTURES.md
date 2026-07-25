# Python Data Structures and Algorithms

This README covers Python's built-in data structures and common algorithms.

## 📚 Table of Contents

1. [Lists](#lists)
2. [Tuples](#tuples)
3. [Dictionaries](#dictionaries)
4. [Sets](#sets)
5. [Strings](#strings)
6. [Common Algorithms](#common-algorithms)

## Lists

### Basic Operations:

```python
# Creating lists
numbers = [1, 2, 3, 4, 5]
empty_list = []
mixed = [1, "hello", 3.14, True]

# Accessing elements
print(numbers[0])    # 1
print(numbers[-1])   # 5
print(numbers[1:4])  # [2, 3, 4]

# Modifying lists
numbers.append(6)           # [1, 2, 3, 4, 5, 6]
numbers.insert(0, 0)       # [0, 1, 2, 3, 4, 5, 6]
numbers.remove(3)           # [0, 1, 2, 4, 5, 6]
numbers.pop()               # [0, 1, 2, 4, 5]
numbers.pop(0)              # [1, 2, 4, 5]
numbers.extend([7, 8])      # [1, 2, 4, 5, 7, 8]
```

### List Comprehensions:

```python
# Basic comprehension
squares = [x**2 for x in range(10)]
# [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

# With condition
even_squares = [x**2 for x in range(10) if x % 2 == 0]
# [0, 4, 16, 36, 64]

# Nested comprehension
matrix = [[i*j for j in range(3)] for i in range(3)]
# [[0, 0, 0], [0, 1, 2], [0, 2, 4]]
```

### Common List Methods:

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

numbers.sort()              # [1, 1, 2, 3, 4, 5, 6, 9]
numbers.reverse()           # [9, 6, 5, 4, 3, 2, 1, 1]
numbers.count(1)            # 2
numbers.index(5)            # 2
numbers.copy()              # [9, 6, 5, 4, 3, 2, 1, 1]
numbers.clear()             # []
```

## Tuples

### Basic Operations:

```python
# Creating tuples
coordinates = (3, 4)
single = (1,)  # Note the comma
empty = ()

# Accessing elements
print(coordinates[0])  # 3
print(coordinates[1])  # 4

# Tuple unpacking
x, y = coordinates
print(x, y)  # 3 4

# Tuple methods
numbers = (1, 2, 3, 2, 4)
print(numbers.count(2))  # 2
print(numbers.index(3))  # 2
```

### Named Tuples:

```python
from collections import namedtuple

Point = namedtuple('Point', ['x', 'y'])
p = Point(3, 4)
print(p.x, p.y)  # 3 4
print(p[0], p[1])  # 3 4
```

## Dictionaries

### Basic Operations:

```python
# Creating dictionaries
person = {"name": "Alice", "age": 30, "city": "NYC"}
empty_dict = {}

# Accessing values
print(person["name"])        # Alice
print(person.get("age"))     # 30
print(person.get("job", "N/A"))  # N/A (default)

# Modifying dictionaries
person["age"] = 31           # Update
person["job"] = "Engineer"   # Add new key
person.update({"city": "LA", "country": "USA"})  # Multiple updates

# Removing items
del person["country"]
age = person.pop("age")
last_item = person.popitem()
```

### Dictionary Comprehensions:

```python
# Basic comprehension
squares = {x: x**2 for x in range(5)}
# {0: 0, 1: 1, 2: 4, 3: 9, 4: 16}

# With condition
even_squares = {x: x**2 for x in range(10) if x % 2 == 0}
# {0: 0, 2: 4, 4: 16, 6: 36, 8: 64}

# Transforming existing dictionary
original = {"a": 1, "b": 2, "c": 3}
uppercased = {k.upper(): v*2 for k, v in original.items()}
# {'A': 2, 'B': 4, 'C': 6}
```

### Dictionary Methods:

```python
person = {"name": "Alice", "age": 30, "city": "NYC"}

person.keys()    # dict_keys(['name', 'age', 'city'])
person.values()  # dict_values(['Alice', 30, 'NYC'])
person.items()   # dict_items([('name', 'Alice'), ('age', 30), ('city', 'NYC')])
person.get("name")  # Alice
person.setdefault("country", "USA")  # Adds if not exists
```

### Default Dictionary:

```python
from collections import defaultdict

# Regular dictionary would raise KeyError
# d = {}
# d["key"] += 1  # KeyError

# defaultdict provides default value
d = defaultdict(int)
d["key"] += 1  # Works, default is 0
print(d["key"])  # 1
```

## Sets

### Basic Operations:

```python
# Creating sets
numbers = {1, 2, 3, 4, 5}
empty_set = set()
from_list = set([1, 2, 2, 3])  # {1, 2, 3} (duplicates removed)

# Adding and removing
numbers.add(6)
numbers.remove(3)
numbers.discard(10)  # No error if not exists
numbers.pop()  # Removes arbitrary element
```

### Set Operations:

```python
set1 = {1, 2, 3, 4, 5}
set2 = {4, 5, 6, 7, 8}

# Union
print(set1 | set2)  # {1, 2, 3, 4, 5, 6, 7, 8}
print(set1.union(set2))

# Intersection
print(set1 & set2)  # {4, 5}
print(set1.intersection(set2))

# Difference
print(set1 - set2)  # {1, 2, 3}
print(set1.difference(set2))

# Symmetric Difference
print(set1 ^ set2)  # {1, 2, 3, 6, 7, 8}
print(set1.symmetric_difference(set2))
```

### Set Comprehensions:

```python
squares = {x**2 for x in range(5)}
# {0, 1, 4, 9, 16}

even_squares = {x**2 for x in range(10) if x % 2 == 0}
# {0, 4, 16, 36, 64}
```

## Strings

### Basic Operations:

```python
text = "Hello, World!"

# Accessing
print(text[0])     # H
print(text[-1])    # !
print(text[0:5])   # Hello

# String methods
text.lower()       # "hello, world!"
text.upper()       # "HELLO, WORLD!"
text.title()       # "Hello, World!"
text.strip()       # Remove whitespace
text.split(",")    # ["Hello", " World!"]
" ".join(["Hello", "World"])  # "Hello World"
text.replace("World", "Python")  # "Hello, Python!"
```

### String Formatting:

```python
name = "Alice"
age = 30

# f-strings (Python 3.6+)
print(f"Name: {name}, Age: {age}")

# format() method
print("Name: {}, Age: {}".format(name, age))

# % formatting
print("Name: %s, Age: %d" % (name, age))
```

## Common Algorithms

### Sorting:

```python
numbers = [3, 1, 4, 1, 5, 9, 2, 6]

# Built-in sort
numbers.sort()  # In-place
sorted_numbers = sorted(numbers)  # Returns new list

# Custom sorting
students = [("Alice", 25), ("Bob", 20), ("Charlie", 30)]
students.sort(key=lambda x: x[1])  # Sort by age
# [("Bob", 20), ("Alice", 25), ("Charlie", 30)]
```

### Searching:

```python
# Linear search
def linear_search(arr, target):
    for i, item in enumerate(arr):
        if item == target:
            return i
    return -1

# Binary search (requires sorted list)
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

### Common Patterns:

```python
# Two pointers
def reverse_string(s):
    s = list(s)
    left, right = 0, len(s) - 1
    while left < right:
        s[left], s[right] = s[right], s[left]
        left += 1
        right -= 1
    return "".join(s)

# Sliding window
def max_sum_subarray(arr, k):
    if len(arr) < k:
        return None
    max_sum = current_sum = sum(arr[:k])
    for i in range(k, len(arr)):
        current_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, current_sum)
    return max_sum
```

## Key Takeaways

- Lists are mutable, ordered sequences
- Tuples are immutable, ordered sequences
- Dictionaries store key-value pairs
- Sets store unique elements with fast membership testing
- Strings are immutable sequences of characters
- Choose the right data structure based on your use case

## Related Questions

- [Question 2: Difference between lists and tuples](questions/question2.md)
- [Question 6: List comprehensions and generator expressions](questions/question6.md)
- [Question 9: Difference between is and ==](questions/question9.md)
