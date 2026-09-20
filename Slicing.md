# Slicing Cheat Sheet

Quick reference for slicing lists, strings, and sequences.

```python
lst = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

lst[2:5]                  # [2, 3, 4]
lst[:3]                   # [0, 1, 2]
lst[5:]                   # [5, 6, 7, 8, 9]
lst[-2:]                  # [8, 9]
lst[:-2]                  # [0, 1, 2, 3, 4, 5, 6, 7]
lst[::2]                  # [0, 2, 4, 6, 8] (every 2nd)
lst[1::2]                 # [1, 3, 5, 7, 9] (every 2nd, start at 1)
lst[::-1]                 # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] (reversed)
```

## Breakdown

| Syntax | Meaning |
|--------|---------|
| `lst[start:end]` | Elements from `start` to `end-1` |
| `lst[:end]` | Elements from beginning to `end-1` |
| `lst[start:]` | Elements from `start` to end |
| `lst[:]` | Copy of entire list |
| `lst[start:end:step]` | Every `step`th element |
| `lst[::-1]` | Reversed |
| `lst[-n:]` | Last `n` elements |
| `lst[:-n]` | All except last `n` elements |

## Examples

```python
s = "hello world"

s[0]                      # 'h'
s[0:5]                    # 'hello'
s[6:]                     # 'world'
s[-5:]                    # 'world'
s[::-1]                   # 'dlrow olleh'
```

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Useful Imports](Useful-Imports)</span>
  <span>[Home →](Home)</span>
</div>
