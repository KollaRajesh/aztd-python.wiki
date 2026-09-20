# AZTD Python Wiki

Comprehensive Python learning hub with 25+ executable Jupyter notebooks.

## Quick Start

```bash
git clone https://github.com/KollaRajesh/aztd-python.git
cd aztd-python
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

## What's Inside

**Fundamentals** (1.1-1.15)
- Variables, control flow, functions, OOP
- Data structures, modules, decorators, generators
- Testing with unittest and pytest

**Advanced** (2.1-2.43)
- Web frameworks: Flask, FastAPI, Django
- Databases: SQLAlchemy, Pydantic
- Data science: NumPy, Pandas, Matplotlib
- Concurrency: Threading, asyncio
- AI/Agents: LangChain, LangGraph
- Networking: Requests, sockets, HTTP

All code is **100% executable** in Jupyter.

## Wiki Pages

- **[Setup](Setup)** - Installation and configuration
- **[Troubleshooting](Troubleshooting)** - Common errors and fixes
- **[Contributing](Contributing)** - How to add notebooks
- **[Topics](Topics)** - Notebook directory and learning paths

## Package Manager: pip vs UV

| Feature | pip | UV |
|---------|-----|-----|
| Speed | Slow | ⚡ 10-100x faster |
| Installation | `pip install xyz` | `uv pip install xyz` |
| From file | `pip install -r req.txt` | `uv pip install -r req.txt` |
| List packages | `pip list` | `uv pip list` |
| Recommendation | Basic use | **Large projects** |

Both are compatible. UV is written in Rust and faster.

## Repository

- GitHub: https://github.com/KollaRajesh/aztd-python
- License: MIT
- Status: All 25+ notebooks tested and working

---

## Navigation

**Getting Started**
- [Setup](Setup) → Next: [Troubleshooting](Troubleshooting)

**Python Cheat Sheets**
- [Data Types](Data-Types) → [Control Flow](Control-Flow) → [Functions](Functions) → [Classes and OOP](Classes-and-OOP) → [File Operations](File-Operations) → [Error Handling](Error-Handling) → [Common Patterns](Common-Patterns) → [Built-in Functions](Built-in-Functions) → [Useful Imports](Useful-Imports) → [Slicing](Slicing)
