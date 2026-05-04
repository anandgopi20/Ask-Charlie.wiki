# Setup Guide — Run Ask Charlie Locally

> Everything you need to go from zero to a running local chatbot.
> Estimated time: 15–20 minutes on first setup, 2 minutes after that.

---

## What you need

| Requirement | Version | Check |
|---|---|---|
| Python | 3.10+ | `python3 --version` |
| Ollama | Latest | `ollama --version` |
| Git | Any | `git --version` |
| Mac / Linux | — | Windows works via WSL |

---

## Step 1 — Clone the repo

```bash
git clone https://github.com/anandgopi20/Ask-Charlie.git
cd Ask-Charlie
```

---

## Step 2 — Install Python dependencies

```bash
pip install fastapi uvicorn httpx requests beautifulsoup4 lxml \
            sentence-transformers faiss-cpu numpy python-dotenv \
            pydantic
```

Or if you have a `requirements.txt`:
```bash
pip install -r requirements.txt
```

---

## Step 3 — Install and start Ollama

**Install Ollama** (if you haven't already)
```bash
# Mac
brew install ollama

# Or download directly
# https://ollama.com/download
```

**Pull the model**
```bash
ollama pull qwen2.5:14b
```
> This is a ~9 GB download — do this on a good connection.  
> Only needed once. Takes 5–10 minutes.

**Start Ollama** (keep this terminal open)
```bash
ollama serve
```

---

## Step 4 — Set up data files

Make sure these files exist in the `data/` folder:
data/
├── professors.json     ← 2,302 faculty records
├── buildings.csv       ← 34 campus buildings
├── cdc.md              ← Career Development Center info
└── courses.json        ← 24 program curricula

> These files are already in the repo.  
> If any are missing, run the scraper: `python3 scraper1/scraper.py`

---

## Step 5 — Run the backend

Open a **new terminal** (keep Ollama running in the first one):

```bash
cd Ask-Charlie
python3 main_local.py
```

You should see:
2025-04-28 19:32:01 | INFO | [INIT] buildings=34 professors=2302 programs=24
2025-04-28 19:32:01 | INFO | [INIT] model=qwen2.5:14b reranker=ready embeddings=ready
2025-04-28 19:32:01 | INFO | [INIT] status=ready

The server runs at `http://localhost:8000`

---

## Step 6 — Open the frontend

Open this file directly in your browser:
Ask-Charlie/index_local.html

Or drag it into Chrome/Safari.

**First thing you'll see:**
> "Before you get to me — I need a name"

Type your name (or `user1`, `user2` for testing) → click **Let's go** → start chatting.

---

## Step 7 — Verify everything works

Open `http://localhost:8000/health` in your browser.  
You should see:
```json
{
  "status": "ok",
  "version": "5.0",
  "ready": true,
  "total_chunks": 235
}
```

If `ready` is `false` — wait 30 seconds for the scraper to finish, then refresh.

---

## Folder structure
Ask-Charlie/
├── data/
│   ├── professors.json
│   ├── buildings.csv
│   ├── cdc.md
│   └── courses.json
├── logs/                    ← auto-created on first run
│   ├── charlie.log
│   └── queries.jsonl
├── scraper1/
├── main_local.py            ← local backend (Ollama)
├── main.py                  ← production backend (Railway)
├── index_local.html         ← local frontend
├── index.html               ← production frontend
├── requirements.txt
├── railway.toml
└── Procfile

---

## Daily use (after first setup)

Every time you want to run Ask Charlie:

```bash
# Terminal 1 — keep open
ollama serve

# Terminal 2
cd Ask-Charlie
python3 main_local.py

# Browser
open index_local.html
```

---

## Switching models

To use a different Ollama model:

```bash
# Pull a lighter model (faster, less RAM)
ollama pull qwen2.5:7b

# Run with that model
MODEL=qwen2.5:7b python3 main_local.py
```

| Model | RAM needed | Speed |
|---|---|---|
| `qwen2.5:14b` | ~10 GB | Best quality |
| `qwen2.5:7b` | ~5 GB | Faster |
| `llama3.2:3b` | ~3 GB | Fastest |

---

## View logs

```bash
# Live log stream
tail -f logs/charlie.log

# See all questions asked
cat logs/queries.jsonl

# Pretty print queries
cat logs/queries.jsonl | python3 -m json.tool
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `Cannot reach Ollama` | Run `ollama serve` in a terminal |
| `ModuleNotFoundError` | Run `pip install -r requirements.txt` |
| Name gate shows on every refresh | Expected — uses sessionStorage for testing |
| Slow responses | Normal for 14B model — try `qwen2.5:7b` |
| `503 Still loading` | Wait 30s for scraper to finish, refresh `/health` |
| Port 8000 already in use | `lsof -i :8000` then `kill -9 <PID>` |

---

## Reset everything

```bash
# Clear memory (forget all users)
rm data/memory.json

# Clear logs
rm logs/charlie.log logs/queries.jsonl

# Restart
python3 main_local.py
```