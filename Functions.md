# Functions

Quick reference for defining and using functions.

## Definition

```python
# Basic
def greet():
    print("Hello")

# With parameters
def greet(name):
    print(f"Hello {name}")

# With return
def add(a, b):
    return a + b

# With defaults
def greet(name="Friend"):
    print(f"Hello {name}")

# Multiple returns
def get_min_max(lst):
    return min(lst), max(lst)

# Variable arguments
def sum_all(*args):
    return sum(args)

sum_all(1, 2, 3, 4)       # 10

# Keyword arguments
def create_user(name, age=18, active=True):
    pass

# Dictionary unpacking
def func(a, b, c):
    pass

params = {"a": 1, "b": 2, "c": 3}
func(**params)

# Type hints
def add(a: int, b: int) -> int:
    return a + b
```

## Lambda Functions

```python
# Simple function
double = lambda x: x * 2
double(5)                 # 10

# With map
numbers = [1, 2, 3, 4]
doubled = list(map(lambda x: x * 2, numbers))

# With filter
evens = list(filter(lambda x: x % 2 == 0, numbers))

# With sort
data = [(2, 'b'), (1, 'a'), (3, 'c')]
sorted(data, key=lambda x: x[0])
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Control Flow](Control-Flow)</span>
  <span>[Classes and OOP →](Classes-and-OOP)</span>
</div>
