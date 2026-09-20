# Control Flow

Quick reference for conditions and loops.

## If/Elif/Else

```python
if x > 10:
    print("Large")
elif x > 5:
    print("Medium")
else:
    print("Small")

# One-liner
result = "yes" if x > 5 else "no"
```

## Loops

```python
# For loop
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for item in [1, 2, 3]:
    print(item)

for key, value in {"a": 1, "b": 2}.items():
    print(key, value)

# While loop
while x > 0:
    print(x)
    x -= 1

# Break and continue
for i in range(10):
    if i == 5:
        break             # Exit loop
    if i == 2:
        continue          # Skip iteration
    print(i)

# Else clause
for i in range(5):
    if i == 10:
        break
else:
    print("Completed without break")
```

## Comparisons

```python
x == y                    # Equal
x != y                    # Not equal
x > y                     # Greater than
x < y                     # Less than
x >= y                    # Greater or equal
x <= y                    # Less or equal

# Boolean operators
x > 5 and x < 10          # Both true
x > 5 or x < 2            # At least one true
not x                     # Negation

# Membership
x in [1, 2, 3]            # True if x is 1, 2, or 3
x not in [1, 2, 3]        # Opposite
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Data Types](Data-Types)</span>
  <span>[Functions →](Functions)</span>
</div>
