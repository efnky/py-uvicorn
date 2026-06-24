# py-uvicorn

FastAPI started directly with **`uvicorn main:app --port 8000`** (literal port
in the Procfile).

## Expected on deploy
**Port regex catches 8000.** The platform has a uvicorn `... port=N` regex, so
the explicit `--port 8000` should be picked up as the service port (matching
FastAPI's default). Should build and serve on 8000.

## Run
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000
```
