```bash
# 1) Create virtual env
python3 -m venv .venv

# 2) Activate it
source .venv/bin/activate

# 3) Install FastAPI + ASGI server + useful dev tools
pip install "fastapi[standard]" python-dotenv

# 4) Pin dependencies
pip freeze > requirements.txt


source .venv/bin/activate
fastapi dev app/main.py
uvicorn app.main:app --reload
http://127.0.0.1:8000/docs


git init
git add .
git commit -m "Inital commit"

git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```


Change to use UV for dependency management
```bash
pip freeze > requirements.txt

# exist current virtual environment
deactivate

# remove virtual environment
rm -rf venv

# initalize uv project and create pyproject.toml
uv init

# import your old dependencies
uv add -r requirements.txt

uv add httpx
uv add --dev pytest ruff

# verify
uv run uvicorn app.main:app --reload
uv run fastapi dev app/main.py

# cleanup
rm requirements.txt
```