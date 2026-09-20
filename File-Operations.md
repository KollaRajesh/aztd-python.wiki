# File Operations

Quick reference for working with files.

## Reading Files

```python
# Read entire file
with open("file.txt") as f:
    content = f.read()

# Read lines
with open("file.txt") as f:
    lines = f.readlines()

# Read line by line
with open("file.txt") as f:
    for line in f:
        print(line.strip())
```

## Writing Files

```python
# Write (overwrites)
with open("file.txt", "w") as f:
    f.write("Hello")

# Append
with open("file.txt", "a") as f:
    f.write("\nWorld")

# Multiple writes
with open("file.txt", "w") as f:
    f.writelines(["Line 1\n", "Line 2\n"])
```

## Working with JSON

```python
import json

# Read JSON
with open("data.json") as f:
    data = json.load(f)

# Write JSON
with open("data.json", "w") as f:
    json.dump(data, f, indent=2)

# Parse JSON string
data = json.loads('{"name": "Alice"}')

# Convert to JSON string
json_str = json.dumps(data)
```

## CSV Files

```python
import csv

# Read CSV
with open("data.csv") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)

# Read as dictionaries
with open("data.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row)

# Write CSV
with open("data.csv", "w", newline="") as f:
    writer = csv.writer(f)
    writer.writerow(["Name", "Age"])
    writer.writerow(["Alice", 30])
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Classes and OOP](Classes-and-OOP)</span>
  <span>[Error Handling →](Error-Handling)</span>
</div>
