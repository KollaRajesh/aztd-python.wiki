# Topics

# Topics

## Fundamentals (docs/fundamentals/)

Core Python concepts. Start here if new to Python.

| # | Topic | Key Concepts |
|---|-------|--------------|
| 01 | Variables & Types | int, str, list, dict, type conversion |
| 02 | Control Flow | if/else, loops, break, continue |
| 03 | Functions & Scope | def, return, *args, **kwargs, closures |
| 04 | OOP Classes | class, __init__, methods, self |
| 05 | Inheritance | super(), polymorphism, MRO |
| 06 | Data Structures | list, dict, set, tuple operations |
| 07 | Modules & Packages | import, __name__, packages, sys.path |
| 08 | Decorators | @decorator, functools, custom decorators |
| 09 | Generators | yield, generator expressions |
| 10 | Testing | unittest, pytest, fixtures |

## Advanced (docs/advanced/modules/)

Specialized libraries. Pick by interest.

| Category | Topics |
|----------|--------|
| **Web Frameworks** | Flask, FastAPI, Django, REST APIs |
| **Databases** | SQLAlchemy, Pydantic |
| **Web Scraping** | BeautifulSoup4, Requests, aiohttp |
| **Data Science** | NumPy, Pandas, Matplotlib |
| **Testing** | pytest |
| **Concurrency** | Threading, asyncio, concurrent.futures |
| **AI/Agents** | LangChain, LangGraph |

## Learning Paths

### Web Developer
1. Fundamentals (01-10)
2. Flask, FastAPI, Django
3. SQLAlchemy, Pydantic
4. asyncio, pytest

### Data Scientist
1. Fundamentals (01-10)
2. NumPy, Pandas, Matplotlib
3. Requests, BeautifulSoup4
4. pytest

### AI Engineer
1. Fundamentals (01-10)
2. LangChain, LangGraph
3. FastAPI
4. asyncio, Pandas

### Systems Programmer
1. Fundamentals (01-10)
2. Threading, asyncio
3. Sockets, networking
4. Performance profiling

## Repository Structure

```
docs/
├── fundamentals/     # 01-*.ipynb (Core Python)
├── advanced/
│   ├── modules/      # 02-*.ipynb (Libraries, frameworks)
│   └── web-apis/     # REST API examples
samples/             # Python scripts (standalone)
```

## How to Use

1. **By topic:** Go to `docs/fundamentals/` or `docs/advanced/modules/`
2. **By goal:** Pick a learning path above
3. **By error:** Check [Troubleshooting](Troubleshooting) page

Each notebook:
- 3-5 executable code cells
- Markdown guide at end (Setup, How to Run, Resources)
