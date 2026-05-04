# Architecture — How Ask Charlie Works

> Charlie is a RAG-based AI assistant. Instead of relying on general AI knowledge,
> it searches a real UNH database first, then uses that data to generate accurate answers.

---

## The 8-Step Pipeline

### Step 1 — Student asks a question
A student types something like *"who runs the data science program"* into the chat.

### Step 2 — Intent detection
Charlie figures out the category: `professor` `course` `dining` `it_support` `career` `campus` `general`  
In this case → **professor**

### Step 3 — Query rewriting
Short or vague questions get rewritten before searching.  
`"who runs ds"` → `"Who is the coordinator for the Data Science MS program at UNH?"`  
This makes the search significantly more accurate.

### Step 4 — Metadata filtering
Because the intent is `professor`, Charlie only searches professor chunks.  
Dining, IT, and course chunks are skipped entirely — faster and more precise.

### Step 5 — Vector search (FAISS)
The rewritten question is converted into a **384-number vector** representing its meaning.  
FAISS compares this against all 235 knowledge chunks and returns the 8 closest matches —  
even if the exact words don't match.

### Step 6 — Reranking (CrossEncoder)
The top 8 results pass through a **CrossEncoder reranker**.  
This model reads the question + each result together and scores them carefully.  
The top 4 most relevant results are kept.

### Step 7 — Context assembly
Charlie combines everything found — professor records, course catalog, building info,
web page content — into one context block injected into the language model prompt.

### Step 8 — Answer generation
The language model reads the question + all context and writes a natural answer.  
The answer streams word-by-word back to the student.

| Environment | Model |
|---|---|
| Local | Qwen2.5 14B via Ollama |
| Production | Gemini 2.5 Flash Lite |

---
---

## Why RAG matters

| Without RAG | With RAG |
|---|---|
| AI makes things up | Answers only from verified UNH data |
| Wrong phone numbers, invented titles | Real directory records |
| Describes programs that don't exist | Actual course catalog data |
| No fallback | Points to the right office if unsure |

---

## The Knowledge Base

Charlie's database has three layers loaded on startup:

**Static files (from disk)**
| File | Contents |
|---|---|
| `professors.json` | 2,302 faculty & staff records |
| `buildings.csv` | 34 campus buildings |
| `cdc.md` | Career Development Center info |
| `courses.json` | Curriculum data for 24 programs |

**Live web pages (crawled on startup)**  
22 UNH pages covering admissions, financial aid, IT support, dining,
international students, career services, and academic programs.
Fetched fresh every time Charlie starts.

**Auto-refresh (weekly)**  
A background thread runs every 7 days, re-scrapes the UNH directory
for new/updated faculty records, and rebuilds the FAISS vector index.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Web framework | FastAPI |
| Vector search | FAISS |
| Embeddings | all-MiniLM-L6-v2 (sentence-transformers) |
| Reranker | CrossEncoder ms-marco-MiniLM-L-6-v2 |
| Local LLM | Qwen2.5 14B via Ollama |
| Production LLM | Gemini 2.5 Flash Lite |
| Frontend | Vanilla HTML/CSS/JS |
| Memory | JSON file (data/memory.json) |
| Logging | Python RotatingFileHandler + JSONL |