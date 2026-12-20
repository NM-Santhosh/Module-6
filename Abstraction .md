# Python OOP: Abstract Class & Method Example

## 🎯 Aim
To create an abstract class named `Shape` with an abstract method `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

## 🧠 Algorithm
1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.
2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.
3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.
4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.
5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

## 💻 Program
```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass


class Rectangle(Shape):
    def __init__(self, length=5, breadth=4):
        self.length = length
        self.breadth = breadth

    def calculate_area(self):
        return self.length * self.breadth


class Circle(Shape):
    def __init__(self, radius=3):
        self.radius = radius

    def calculate_area(self):
        return math.pi * (self.radius ** 2)


rect = Rectangle()
circle = Circle()

print("Rectangle area:", rect.calculate_area())
print(f"Circle area: {circle.calculate_area():.2f}")
```

## Output
```text
Rectangle area: 20
Circle area: 28.27
```

## Result
The Python program successfully defines the abstract class `Shape` with `calculate_area()` and implements it in both `Rectangle` and `Circle`.
