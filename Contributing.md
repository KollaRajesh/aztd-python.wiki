# Contributing

# Contributing

## File Naming

```
NN-topic-name.ipynb

NN = sequence number (01, 02, ...)
topic-name = kebab-case (lowercase, hyphens)
```

Examples: `01-sqlalchemy.ipynb`, `13-fastapi.ipynb`

## Notebook Structure

1. **Header** (markdown) - Title + one-line objective
2. **Code cells** (3-5 focused examples)
3. **Guide** (markdown at end):
   - Setup (how to install)
   - How to Run (customization, examples)
   - Resources (2-3 official docs links)

## Code Guidelines

**Do:**
- Focus on one concept per cell
- Add comments only for non-obvious logic
- Show practical use cases
- Include print statements for output

**Don't:**
- Copy-paste large boilerplate code
- Over-comment obvious code
- Mix unrelated concepts in one cell
- Leave commented-out code (unless intentional)

## Setup Section Example

Show both pip and UV:

```markdown
## Setup

### pip
```bash
pip install package_name
```

### UV
```bash
uv pip install package_name
```
```

## Async Code in Jupyter

Always use `await`, never `asyncio.run()`:

```python
# ✅ Correct
result = await async_function()

# ❌ Wrong
result = asyncio.run(async_function())
```

## File Paths

Use cross-platform paths:

```python
import tempfile
db_path = tempfile.gettempdir()  # Works on Windows/macOS/Linux
full_path = os.path.join(db_path, 'data.db')
```

## Before Submitting

- [ ] Filename: `NN-topic-name.ipynb`
- [ ] All cells execute (Kernel → Restart & Run All)
- [ ] 3-5 code cells + guide sections at end
- [ ] Setup shows both pip and UV
- [ ] Resources: 2-3 links
- [ ] New dependencies added to `requirements.txt`
- [ ] File paths use `tempfile.gettempdir()`
- [ ] Async uses `await` not `asyncio.run()`

## Git Workflow

```bash
git checkout -b add/topic-name
# Edit notebook...
git add docs/advanced/modules/NN-topic.ipynb
git commit -m "docs: add topic-name"
git push origin add/topic-name
# Open Pull Request
```

## Questions?

Check existing notebooks for examples and style.

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Troubleshooting](Troubleshooting)</span>
  <span>[Data Types →](Data-Types)</span>
</div>
