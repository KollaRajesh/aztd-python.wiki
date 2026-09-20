# Common Patterns

Useful patterns for everyday coding.

## Checking Existence

```python
# Dictionary
if "key" in d:
    value = d["key"]

# List
if item in lst:
    index = lst.index(item)

# String
if substring in string:
    pass

# Safe dictionary access
value = d.get("key", "default")
```

## Looping with Index

```python
# Old way
for i in range(len(lst)):
    print(i, lst[i])

# Better way
for i, item in enumerate(lst):
    print(i, item)
```

## Zipping Lists

```python
names = ["Alice", "Bob", "Charlie"]
ages = [30, 25, 35]

for name, age in zip(names, ages):
    print(f"{name} is {age}")
```

## Sorting

```python
# Numbers
numbers = [3, 1, 4, 1, 5, 9]
sorted(numbers)           # [1, 1, 3, 4, 5, 9]

# Reverse
sorted(numbers, reverse=True)

# Custom key
data = [(2, "b"), (1, "a"), (3, "c")]
sorted(data, key=lambda x: x[0])
sorted(data, key=lambda x: x[1])

# Strings
names = ["Charlie", "Alice", "Bob"]
sorted(names)             # Alphabetical

# Case-insensitive
sorted(names, key=str.lower)
```

## Performance Tips

```python
# ✅ Fast: List comprehension
[x**2 for x in range(1000)]

# ❌ Slow: Loop and append
result = []
for x in range(1000):
    result.append(x**2)

# ✅ Fast: Set membership
if x in {1, 2, 3}:
    pass

# ❌ Slow: List membership
if x in [1, 2, 3]:
    pass

# ✅ Fast: Join strings
"-".join(["a", "b", "c"])

# ❌ Slow: Concatenate strings
result = ""
for s in ["a", "b", "c"]:
    result += s
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Error Handling](Error-Handling)</span>
  <span>[Built-in Functions →](Built-in-Functions)</span>
</div>
