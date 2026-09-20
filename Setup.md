# Setup

# Setup

## 1. Install Python

**Windows:**
1. Download from [python.org](https://www.python.org/downloads/)
2. Run installer, check "Add Python to PATH"
3. Verify: `python --version`

**macOS:**
```bash
brew install python3
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3 python3-pip
```

## 2. Clone Repository

```bash
git clone https://github.com/KollaRajesh/aztd-python.git
cd aztd-python
```

## 3. Create Virtual Environment

**Option A: pip**
```bash
python -m venv .venv

# Activate
source .venv/bin/activate    # macOS/Linux
.venv\Scripts\activate       # Windows
```

**Option B: UV (faster)**
```bash
uv venv
# Activate: source .venv/bin/activate or .venv\Scripts\activate
```

## 4. Install Dependencies

**With pip:**
```bash
pip install -r requirements.txt
```

**With UV:**
```bash
uv pip install -r requirements.txt
```

## 5. Launch Jupyter

**With pip (venv must be activated):**
```bash
jupyter notebook
```

**With UV (no activation needed):**
```bash
uv run jupyter notebook
```

## Verify Installation

Open any notebook and check:
- Top-right should show `.venv (3.12...)` kernel
- Run in first cell: `import pandas, numpy, sqlalchemy, flask, fastapi`

If wrong kernel: Click kernel name → Select `.venv` → Restart

---

<div style="display: flex; justify-content: space-between; margin-top: 40px;">
  <span>[← Home](Home)</span>
  <span>[Troubleshooting →](Troubleshooting)</span>
</div>
