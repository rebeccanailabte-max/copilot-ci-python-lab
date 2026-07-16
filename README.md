# Copilot CI Python Lab

A simple Python project with:
- `add(a, b)` in `src/math_utils.py`
- A pytest test in `tests/test_math_utils.py`
- A GitHub Actions CI workflow that runs flake8 and pytest

## Run locally

### Windows PowerShell

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
flake8 src tests
pytest -v
```

### Ubuntu/Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
flake8 src tests
pytest -v
```
