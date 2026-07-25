# Advanced Python Topics

This README covers advanced Python concepts for experienced developers.

## 📚 Table of Contents

1. [Decorators](#decorators)
2. [Generators and Iterators](#generators-and-iterators)
3. [Context Managers](#context-managers)
4. [Metaclasses](#metaclasses)
5. [Descriptors](#descriptors)
6. [Coroutines and Async/Await](#coroutines-and-asyncawait)

## Decorators

Decorators allow you to modify the behavior of functions or classes without changing their source code.

### Function Decorators:

```python
def timing_decorator(func):
    import time
    def wrapper(*args, **kwargs):
        start = time.time()
        result = func(*args, **kwargs)
        end = time.time()
        print(f"{func.__name__} took {end - start:.4f} seconds")
        return result
    return wrapper

@timing_decorator
def slow_function():
    import time
    time.sleep(1)
    return "Done"

result = slow_function()
```

### Class Decorators:

```python
class CountCalls:
    def __init__(self, func):
        self.func = func
        self.count = 0
    
    def __call__(self, *args, **kwargs):
        self.count += 1
        print(f"Call {self.count} of {self.func.__name__}")
        return self.func(*args, **kwargs)

@CountCalls
def say_hello():
    print("Hello!")

say_hello()
say_hello()
```

### Decorator with Arguments:

```python
def repeat(times):
    def decorator(func):
        def wrapper(*args, **kwargs):
            for _ in range(times):
                result = func(*args, **kwargs)
            return result
        return wrapper
    return decorator

@repeat(3)
def greet(name):
    print(f"Hello, {name}!")

greet("Alice")  # Prints 3 times
```

## Generators and Iterators

### Generators:

```python
def fibonacci_generator(n):
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# Using generator
for num in fibonacci_generator(10):
    print(num)

# Generator expressions
squares = (x**2 for x in range(10))
print(sum(squares))
```

### Custom Iterators:

```python
class Countdown:
    def __init__(self, start):
        self.start = start
    
    def __iter__(self):
        return self
    
    def __next__(self):
        if self.start <= 0:
            raise StopIteration
        self.start -= 1
        return self.start + 1

for i in Countdown(5):
    print(i)  # 5, 4, 3, 2, 1
```

## Context Managers

### Using `with` statement:

```python
# Built-in context manager
with open("file.txt", "r") as f:
    content = f.read()
# File automatically closed
```

### Custom Context Manager:

```python
class Timer:
    import time
    def __enter__(self):
        self.start = time.time()
        return self
    
    def __exit__(self, exc_type, exc_val, exc_tb):
        self.end = time.time()
        print(f"Elapsed time: {self.end - self.start:.4f}s")

with Timer():
    # Some operation
    import time
    time.sleep(1)
```

### Context Manager Decorator:

```python
from contextlib import contextmanager

@contextmanager
def timer():
    import time
    start = time.time()
    yield
    end = time.time()
    print(f"Elapsed: {end - start:.4f}s")

with timer():
    time.sleep(0.5)
```

## Metaclasses

Metaclasses allow you to customize class creation.

```python
class SingletonMeta(type):
    _instances = {}
    
    def __call__(cls, *args, **kwargs):
        if cls not in cls._instances:
            cls._instances[cls] = super().__call__(*args, **kwargs)
        return cls._instances[cls]

class Singleton(metaclass=SingletonMeta):
    def __init__(self):
        self.value = 0

# Both instances are the same
s1 = Singleton()
s2 = Singleton()
print(s1 is s2)  # True
```

## Descriptors

Descriptors allow you to customize attribute access.

```python
class Validator:
    def __init__(self, name):
        self.name = name
    
    def __get__(self, obj, objtype):
        return obj.__dict__[self.name]
    
    def __set__(self, obj, value):
        if not isinstance(value, (int, float)):
            raise ValueError("Must be a number")
        if value < 0:
            raise ValueError("Must be positive")
        obj.__dict__[self.name] = value

class Person:
    age = Validator("age")
    
    def __init__(self, age):
        self.age = age

person = Person(25)
# person.age = "twenty-five"  # Raises ValueError
```

## Coroutines and Async/Await

### Basic Async Function:

```python
import asyncio

async def fetch_data():
    print("Start fetching")
    await asyncio.sleep(2)  # Simulate I/O operation
    print("Done fetching")
    return "Data"

async def main():
    result = await fetch_data()
    print(result)

asyncio.run(main())
```

### Running Multiple Coroutines:

```python
import asyncio

async def task(name, duration):
    print(f"Task {name} started")
    await asyncio.sleep(duration)
    print(f"Task {name} completed")
    return f"Result {name}"

async def main():
    # Run tasks concurrently
    results = await asyncio.gather(
        task("A", 2),
        task("B", 1),
        task("C", 3)
    )
    print(results)

asyncio.run(main())
```

### Async Context Manager:

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def async_timer():
    import time
    start = time.time()
    yield
    end = time.time()
    print(f"Async elapsed: {end - start:.4f}s")

async def main():
    async with async_timer():
        await asyncio.sleep(1)

asyncio.run(main())
```

## Key Takeaways

- Decorators modify function/class behavior without changing source code
- Generators provide memory-efficient iteration
- Context managers ensure proper resource cleanup
- Metaclasses customize class creation
- Descriptors control attribute access
- Async/await enables concurrent I/O operations

## Related Questions

- [Question 3: What are decorators in Python?](questions/question3.md)
- [Question 6: List comprehensions and generator expressions](questions/question6.md)
- [Question 5: What is the GIL?](questions/question5.md)
