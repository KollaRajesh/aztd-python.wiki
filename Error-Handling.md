# Error Handling

Quick reference for exception handling.

## Try/Except

```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")

# Multiple exceptions
try:
    data = {"key": "value"}
    value = data["missing"]
except KeyError:
    print("Key not found")
except Exception as e:
    print(f"Error: {e}")

# Else clause
try:
    value = int(user_input)
except ValueError:
    print("Invalid input")
else:
    print(f"Got: {value}")

# Finally clause
try:
    file = open("data.txt")
except FileNotFoundError:
    print("File not found")
finally:
    file.close()  # Always runs

# Raise exceptions
if age < 0:
    raise ValueError("Age cannot be negative")
```

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `NameError` | Variable not defined | Define before use |
| `TypeError` | Wrong data type | Check type, convert if needed |
| `IndexError` | Index out of range | Check list length |
| `KeyError` | Dictionary key missing | Use `.get()` or check with `in` |
| `ValueError` | Invalid value | Validate input |
| `ZeroDivisionError` | Divide by zero | Check for zero |
| `AttributeError` | Object has no attribute | Check object type |
| `FileNotFoundError` | File doesn't exist | Check file path |
| `SyntaxError` | Code syntax wrong | Check for typos, colons, indentation |
| `IndentationError` | Wrong indentation | Use 4 spaces consistently |

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← File Operations](File-Operations)</span>
  <span>[Common Patterns →](Common-Patterns)</span>
</div>
