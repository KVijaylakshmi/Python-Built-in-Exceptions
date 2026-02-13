# Python-Built-in-Exceptions
Built-in exceptions are predefined errors in Python that occur during program execution.
They help handle errors using try and except.

Common Python Built-in Exceptions 

1. ZeroDivisionError

Occurs when dividing by zero.

try:
    x = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")

2. ValueError

Occurs when a function gets the right type but wrong value.

try:
    num = int("abc")
except ValueError:
    print("Invalid value")

3. TypeError

Occurs when an operation is applied to the wrong type.

try:
    result = "5" + 5
except TypeError:
    print("Type mismatch")

4. IndexError

Occurs when accessing invalid list index.

try:
    nums = [1, 2, 3]
    print(nums[5])
except IndexError:
    print("Index out of range")

5. KeyError

Occurs when accessing a missing dictionary key.

try:
    data = {"name": "John"}
    print(data["age"])
except KeyError:
    print("Key not found")

6. FileNotFoundError

Occurs when file does not exist.

try:
    file = open("abc.txt", "r")
except FileNotFoundError:
    print("File not found")

7. AttributeError

Occurs when object has no attribute.

try:
    x = 10
    x.append(5)
except AttributeError:
    print("Attribute not found")

8. ImportError

Occurs when import fails.

try:
    import unknown_module
except ImportError:
    print("Module not found")

9. NameError

Occurs when variable is not defined.

try:
    print(a)
except NameError:
    print("Variable not defined")

10. IndentationError

Occurs due to incorrect indentation.

if True:
print("Hello")   # Incorrect indentation

General Exception Handling Structure
try:
    # risky code
    pass
except Exception as e:
    print("Error:", e)
finally:
    print("Done")
