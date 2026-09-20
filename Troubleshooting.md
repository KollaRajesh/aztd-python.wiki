# Troubleshooting

# Troubleshooting

## ModuleNotFoundError: No module named 'X'

**Cause:** Package not installed or wrong Python environment

**Fix:**
```bash
# Install missing package
pip install sqlalchemy

# Or reinstall all
pip install -r requirements.txt

# Then restart kernel
```

## Wrong Kernel Selected

**Symptom:** ModuleNotFoundError even after installing

**Fix:**
1. Top-right corner should show `.venv (3.12...)`
2. If not: Click kernel name → Select Kernel → Choose `.venv`
3. Restart kernel

## Port Already in Use

**Error:** `Address already in use` when launching Jupyter

**Fix:**
```bash
# Use different port
jupyter notebook --port 8889

# Or kill existing process
# macOS/Linux
lsof -i :8888 | grep LISTEN | awk '{print $2}' | xargs kill -9

# Windows (PowerShell as admin)
Get-Process | Where-Object {$_.Port -eq 8888} | Stop-Process -Force
```

## RuntimeError: Cannot run async code

**Error:** `RuntimeError: cannot be called from a running event loop`

**Cause:** Using `asyncio.run()` in Jupyter (Jupyter has event loop)

**Fix:**
```python
# ❌ Wrong
import asyncio
result = asyncio.run(async_function())

# ✅ Correct
result = await async_function()
```

## Kernel Keeps Crashing

**Cause:** Missing or incompatible package

**Fix:**
```bash
# Reinstall all dependencies
pip install --force-reinstall -r requirements.txt

# Then restart kernel in Jupyter
```

## Fresh Install (if all else fails)

```bash
# Deactivate current venv
deactivate

# Delete and recreate
rm -rf .venv          # macOS/Linux
rmdir /s .venv        # Windows

# Create fresh venv
python -m venv .venv
source .venv/bin/activate

# Install
pip install -r requirements.txt
```

## Still Having Issues?

Check notebook's **Resources** section (at end) for topic-specific links and tutorials.

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Setup](Setup)</span>
  <span>[Contributing →](Contributing)</span>
</div>
