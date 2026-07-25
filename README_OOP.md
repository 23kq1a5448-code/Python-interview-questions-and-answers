# Object-Oriented Programming in Python

This README covers OOP concepts in Python including classes, inheritance, polymorphism, and encapsulation.

## 📚 Table of Contents

1. [Classes and Objects](#classes-and-objects)
2. [Inheritance](#inheritance)
3. [Polymorphism](#polymorphism)
4. [Encapsulation](#encapsulation)
5. [Special Methods (Magic Methods)](#special-methods-magic-methods)
6. [Abstract Base Classes](#abstract-base-classes)

## Classes and Objects

### Basic Class Definition:

```python
class Dog:
    # Class attribute
    species = "Canis familiaris"
    
    def __init__(self, name, age):
        # Instance attributes
        self.name = name
        self.age = age
    
    def bark(self):
        return f"{self.name} says Woof!"
    
    def introduce(self):
        return f"I'm {self.name}, {self.age} years old"

# Creating objects
dog1 = Dog("Buddy", 3)
dog2 = Dog("Max", 5)

print(dog1.bark())        # Buddy says Woof!
print(dog2.introduce())   # I'm Max, 5 years old
print(dog1.species)       # Canis familiaris
```

### Class Methods and Static Methods:

```python
class MathOperations:
    @classmethod
    def add(cls, a, b):
        return a + b
    
    @staticmethod
    def multiply(a, b):
        return a * b
    
    @staticmethod
    def divide(a, b):
        if b == 0:
            raise ValueError("Cannot divide by zero")
        return a / b

print(MathOperations.add(5, 3))      # 8
print(MathOperations.multiply(4, 3)) # 12
```

## Inheritance

### Single Inheritance:

```python
class Animal:
    def __init__(self, name):
        self.name = name
    
    def speak(self):
        pass

class Dog(Animal):
    def speak(self):
        return f"{self.name} says Woof!"

class Cat(Animal):
    def speak(self):
        return f"{self.name} says Meow!"

dog = Dog("Buddy")
cat = Cat("Whiskers")

print(dog.speak())  # Buddy says Woof!
print(cat.speak())  # Whiskers says Meow!
```

### Multiple Inheritance:

```python
class Flyable:
    def fly(self):
        return "Flying"

class Swimmable:
    def swim(self):
        return "Swimming"

class Duck(Flyable, Swimmable):
    def __init__(self, name):
        self.name = name
    
    def introduce(self):
        return f"I'm {self.name}"

duck = Duck("Donald")
print(duck.fly())       # Flying
print(duck.swim())      # Swimming
print(duck.introduce()) # I'm Donald
```

### Method Resolution Order (MRO):

```python
class A:
    def method(self):
        print("A")

class B(A):
    def method(self):
        print("B")

class C(A):
    def method(self):
        print("C")

class D(B, C):
    pass

d = D()
d.method()  # B (follows MRO)
print(D.__mro__)  # (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
```

## Polymorphism

### Method Overriding:

```python
class Shape:
    def area(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height

class Circle(Shape):
    def __init__(self, radius):
        self.radius = radius
    
    def area(self):
        return 3.14 * self.radius ** 2

shapes = [Rectangle(5, 3), Circle(4)]
for shape in shapes:
    print(f"Area: {shape.area()}")
```

### Operator Overloading:

```python
class Vector:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
    
    def __str__(self):
        return f"Vector({self.x}, {self.y})"

v1 = Vector(2, 3)
v2 = Vector(1, 4)
v3 = v1 + v2
print(v3)  # Vector(3, 7)
```

## Encapsulation

### Public, Protected, and Private Attributes:

```python
class BankAccount:
    def __init__(self, account_number, balance):
        self.account_number = account_number  # Public
        self._balance = balance               # Protected (convention)
        self.__pin = "1234"                   # Private (name mangling)
    
    def deposit(self, amount):
        if amount > 0:
            self._balance += amount
    
    def get_balance(self):
        return self._balance
    
    def _internal_method(self):
        return "Internal use only"

account = BankAccount("123456", 1000)
account.deposit(500)
print(account.get_balance())  # 1500
# print(account.__pin)        # AttributeError
# print(account._BankAccount__pin)  # 1234 (name mangling)
```

### Properties:

```python
class Temperature:
    def __init__(self, celsius):
        self._celsius = celsius
    
    @property
    def celsius(self):
        return self._celsius
    
    @celsius.setter
    def celsius(self, value):
        if value < -273.15:
            raise ValueError("Temperature below absolute zero")
        self._celsius = value
    
    @property
    def fahrenheit(self):
        return (self._celsius * 9/5) + 32
    
    @fahrenheit.setter
    def fahrenheit(self, value):
        self.celsius = (value - 32) * 5/9

temp = Temperature(25)
print(temp.celsius)      # 25
print(temp.fahrenheit)   # 77.0
temp.fahrenheit = 100
print(temp.celsius)      # 37.777...
```

## Special Methods (Magic Methods)

### Common Magic Methods:

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    
    def __str__(self):
        return f"Point({self.x}, {self.y})"
    
    def __repr__(self):
        return f"Point(x={self.x}, y={self.y})"
    
    def __eq__(self, other):
        return self.x == other.x and self.y == other.y
    
    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)
    
    def __len__(self):
        return int((self.x**2 + self.y**2)**0.5)

p1 = Point(3, 4)
p2 = Point(3, 4)
p3 = Point(1, 2)

print(p1)           # Point(3, 4)
print(repr(p1))     # Point(x=3, y=4)
print(p1 == p2)     # True
print(p1 + p3)      # Point(4, 6)
print(len(p1))      # 5
```

## Abstract Base Classes

### Using ABC:

```python
from abc import ABC, abstractmethod

class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
    
    @abstractmethod
    def perimeter(self):
        pass

class Rectangle(Shape):
    def __init__(self, width, height):
        self.width = width
        self.height = height
    
    def area(self):
        return self.width * self.height
    
    def perimeter(self):
        return 2 * (self.width + self.height)

# Cannot instantiate abstract class
# shape = Shape()  # TypeError

rectangle = Rectangle(5, 3)
print(rectangle.area())       # 15
print(rectangle.perimeter())  # 16
```

## Key Takeaways

- Classes define blueprints for objects with attributes and methods
- Inheritance allows code reuse and hierarchical relationships
- Polymorphism enables objects of different types to be treated uniformly
- Encapsulation hides internal implementation details
- Magic methods enable operator overloading and custom behavior
- Abstract base classes define interfaces for subclasses

## Related Questions

- [Question 2: Difference between lists and tuples](questions/question2.md)
- [Question 7: What are *args and **kwargs?](questions/question7.md)
- [Question 10: Duck typing in Python](questions/question10.md)
