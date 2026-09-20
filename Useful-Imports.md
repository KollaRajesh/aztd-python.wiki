# Useful Imports

Quick reference for commonly used modules.

## Collections

```python
from collections import defaultdict, Counter, namedtuple

# defaultdict - default values
d = defaultdict(list)
d['key'].append('value')

# Counter - count occurrences
counts = Counter(['a', 'b', 'a', 'c', 'b', 'a'])
counts['a']               # 3

# namedtuple - named fields
Point = namedtuple('Point', ['x', 'y'])
p = Point(1, 2)
p.x                       # 1
```

## Itertools

```python
from itertools import combinations, permutations, product

list(combinations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 3)]

list(permutations([1, 2, 3], 2))
# [(1, 2), (1, 3), (2, 1), (2, 3), (3, 1), (3, 2)]

list(product([1, 2], ['a', 'b']))
# [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
```

## Functools

```python
from functools import reduce, lru_cache

# Reduce
reduce(lambda x, y: x + y, [1, 2, 3, 4])  # 10

# Cache function results
@lru_cache(maxsize=128)
def fib(n):
    if n < 2:
        return n
    return fib(n-1) + fib(n-2)
```

## DateTime

```python
from datetime import datetime, timedelta, date

# Current time
now = datetime.now()
today = date.today()

# Parsing
dt = datetime.strptime("2024-01-15", "%Y-%m-%d")

# Formatting
now.strftime("%Y-%m-%d %H:%M:%S")

# Arithmetic
tomorrow = today + timedelta(days=1)
next_week = today + timedelta(weeks=1)
```

</details>

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Built-in Functions](Built-in-Functions)</span>
  <span>[Slicing →](Slicing)</span>
</div>
