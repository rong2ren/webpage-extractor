```bash
# 1) Create virtual env
python3 -m venv .venv

# 2) Activate it
source .venv/bin/activate

# 3) Upgrade packaging tools
python -m pip install --upgrade pip

# 4) Install FastAPI + ASGI server + useful dev tools
pip install "fastapi[standard]" python-dotenv

# 5) Pin dependencies
pip freeze > requirements.txt

fastapi dev app/main.py
```