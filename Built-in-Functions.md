# Built-in Functions

Quick reference for Python's useful functions.

## Type Conversion

```python
int("42")                 # 42
float("3.14")             # 3.14
str(42)                   # "42"
bool(1)                   # True
list("abc")               # ['a', 'b', 'c']
```

## Length and Size

```python
len([1, 2, 3])            # 3
len("hello")              # 5
```

## Min and Max

```python
min([3, 1, 4, 1, 5])      # 1
max([3, 1, 4, 1, 5])      # 5
```

## Sum and Average

```python
sum([1, 2, 3, 4])         # 10
sum([1, 2, 3, 4]) / 4     # 2.5
```

## Range

```python
list(range(5))            # [0, 1, 2, 3, 4]
list(range(2, 5))         # [2, 3, 4]
list(range(0, 10, 2))     # [0, 2, 4, 6, 8]
```

## Any and All

```python
any([False, True, False]) # True
all([True, True, True])   # True
```

## Sorted and Reversed

```python
sorted([3, 1, 4, 1, 5])   # [1, 1, 3, 4, 5]
list(reversed([1, 2, 3])) # [3, 2, 1]
```

## Enumerate

```python
list(enumerate(['a', 'b', 'c']))
# [(0, 'a'), (1, 'b'), (2, 'c')]
```

## Zip

```python
list(zip([1, 2], ['a', 'b']))
# [(1, 'a'), (2, 'b')]
```

## Map and Filter

```python
list(map(str, [1, 2, 3])) # ['1', '2', '3']
list(filter(lambda x: x % 2 == 0, [1, 2, 3, 4]))
# [2, 4]
```

## String Methods

```python
s = "Hello World"

# Case
s.upper()                 # "HELLO WORLD"
s.lower()                 # "hello world"
s.capitalize()            # "Hello world"
s.title()                 # "Hello World"

# Searching
s.find("World")           # 6 (index)
s.find("xyz")             # -1 (not found)
"World" in s              # True

# Replacing
s.replace("World", "Python")

# Splitting and joining
s.split()                 # ['Hello', 'World']
s.split(" ")              # ['Hello', 'World']
"-".join(['a', 'b', 'c']) # 'a-b-c'

# Stripping whitespace
"  hello  ".strip()       # 'hello'
"  hello  ".lstrip()      # 'hello  '
"  hello  ".rstrip()      # '  hello'

# Checking
s.startswith("Hello")     # True
s.endswith("World")       # True
s.isdigit()               # False
s.isalpha()               # False
s.isalnum()               # False
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Common Patterns](Common-Patterns)</span>
  <span>[Useful Imports →](Useful-Imports)</span>
</div>
