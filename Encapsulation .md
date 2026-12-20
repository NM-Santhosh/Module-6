# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 Aim
To implement **Encapsulation** in Python by defining a class `Rectangle` with private member variables `__length` and `__breadth`.

## 🧠 Algorithm
1. **Define the Class**: Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.
2. **Initialize Variables**: Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.
3. **Print Values**: Display the private variables from within the class to demonstrate access.
4. **Instantiate the Object**: Create an object of the `Rectangle` class to trigger the constructor.

## 💻 Program
```python
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display_dimensions(self):
        print(f"Length: {self.__length}")
        print(f"Breadth: {self.__breadth}")

    def area(self):
        return self.__length * self.__breadth


rect = Rectangle(10, 5)
rect.display_dimensions()
print("Area:", rect.area())

# Direct access raises AttributeError due to name mangling:
# print(rect.__length)

# Accessing via name mangling (for demonstration only):
print("Accessed via name mangling:", rect._Rectangle__length, rect._Rectangle__breadth)
```

## Output
```text
Length: 10
Breadth: 5
Area: 50
Accessed via name mangling: 10 5
```

## Result
The Python program successfully demonstrates encapsulation using private attributes (`__length` and `__breadth`) inside the `Rectangle` class.
