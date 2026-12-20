# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 Aim
To write a Python program that demonstrates **operator overloading** by overloading the less than (`<`) operator using a custom class.

## 🧠 Algorithm
1. **Create Class `A`**:
   - Define `__init__(self, a)` to initialize the object with a value `a`.
2. **Overload the `<` Operator**:
   - Define `__lt__(self, other)` to compare `self.a < other.a` and return a descriptive string.
3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.
4. **Use `<` Operator**:
   - Print `ob1 < ob2` to trigger the overloaded `__lt__()` method.

## 💻 Program
```python
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, other):
        if self.a < other.a:
            return "ob1 is less than ob2"
        return "ob2 is less than ob1"


ob1 = A(2)
ob2 = A(3)

print(ob1 < ob2)
```

## Output
```text
ob1 is less than ob2
```

## Result
The Python program successfully overloads the less than (`<`) operator using the `__lt__()` special method.
