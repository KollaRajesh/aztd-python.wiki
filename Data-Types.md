# Data Types

Quick reference for Python data types.

## Numbers

```python
# Integers
x = 5
y = -10
z = 0

# Floats
pi = 3.14
temp = -15.5

# Operations
2 + 3          # 5
2 - 3          # -1
2 * 3          # 6
2 / 3          # 0.666...
2 ** 3         # 8 (power)
2 % 3          # 2 (modulo)
2 // 3         # 0 (floor division)
```

## Strings

```python
# Creation
s = "hello"
s = 'hello'
s = """multi
line"""

# Operations
s + " world"              # Concatenation
s * 3                     # Repetition
len(s)                    # Length
s[0]                      # Character access
s[1:4]                    # Slicing
s.upper()                 # Methods
s.lower()
s.split()
s.replace("o", "a")
s.startswith("he")
s.endswith("lo")

# F-strings (formatted)
name = "Alice"
age = 30
f"Name: {name}, Age: {age}"
f"Double: {age * 2}"
```

## Lists

```python
# Creation
lst = [1, 2, 3]
lst = list()              # Empty list
lst = list(range(5))      # [0, 1, 2, 3, 4]

# Operations
lst[0]                    # Access
lst[-1]                   # Last element
lst[1:3]                  # Slice [2, 3]
len(lst)                  # Length
lst.append(4)             # Add element
lst.extend([5, 6])        # Add multiple
lst.insert(0, 0)          # Insert at index
lst.remove(2)             # Remove value
lst.pop()                 # Remove last
lst.pop(0)                # Remove at index
lst.clear()               # Empty list
lst.sort()                # Sort in-place
sorted(lst)               # Sort (new list)
lst.reverse()             # Reverse
lst.index(2)              # Find index
lst.count(2)              # Count occurrences

# Iteration
for item in lst:
    print(item)

# List comprehension
squares = [x**2 for x in lst]
evens = [x for x in lst if x % 2 == 0]
```

## Tuples (Immutable Lists)

```python
# Creation
t = (1, 2, 3)
t = tuple([1, 2, 3])
t = 1, 2, 3               # Parentheses optional

# Operations (same as list, but can't modify)
t[0]                      # Access
len(t)                    # Length
t.count(1)                # Count
t.index(2)                # Find index

# Unpacking
a, b, c = (1, 2, 3)
a, *rest = [1, 2, 3, 4]  # a=1, rest=[2,3,4]
```

## Dictionaries

```python
# Creation
d = {"name": "Alice", "age": 30}
d = dict()                # Empty
d = dict(name="Bob", age=25)

# Operations
d["name"]                 # Access
d.get("name")             # Safe access
d.get("missing", "N/A")   # With default
d["city"] = "NYC"         # Add/update
d.pop("age")              # Remove and return
del d["city"]             # Delete
"name" in d               # Check existence
d.keys()                  # Get keys
d.values()                # Get values
d.items()                 # Get key-value pairs
d.clear()                 # Empty dictionary

# Iteration
for key in d:
    print(key, d[key])

for key, value in d.items():
    print(key, value)

# Dict comprehension
squares = {x: x**2 for x in range(5)}
```

## Sets

```python
# Creation
s = {1, 2, 3}
s = set()                 # Empty set
s = set([1, 2, 3])

# Operations
len(s)                    # Size
s.add(4)                  # Add
s.remove(2)               # Remove (error if missing)
s.discard(2)              # Remove (no error)
s.pop()                   # Remove and return
s.clear()                 # Empty

# Set operations
s1 = {1, 2, 3}
s2 = {2, 3, 4}
s1 & s2                   # Intersection {2, 3}
s1 | s2                   # Union {1, 2, 3, 4}
s1 - s2                   # Difference {1}
s1 ^ s2                   # Symmetric diff {1, 4}

# Membership
1 in s                    # True
5 not in s                # True

# Iteration
for item in s:
    print(item)
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Contributing](Contributing)</span>
  <span>[Control Flow →](Control-Flow)</span>
</div>
