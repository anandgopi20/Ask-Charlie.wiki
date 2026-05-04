# Changelog — Ask Charlie

> All changes, fixes, and improvements across every version.
> Most recent first.

---

## April 28, 2026

### Name Gate
- Added a welcome screen before students can access Charlie
- Students see: *"Before you get to me — I need a name"*
- After entering their name, Charlie opens with a personalized greeting
  > *"Hey Anand, ask me anything about UNH 🎓"*
- Welcome title updates to: **"Hey Anand, I'm Charlie"**
- Sidebar displays: **"Chatting as Anand"**
- User initials appear in chat bubbles
- Bottom bar shows the active user's name

### Name Reset Logic
- **Problem:** Name was stored in `localStorage` — same student persisted after refresh (bad for demos)
- **Fix:** Switched to `sessionStorage`
- **Result:** Refreshing prompts for a name again — perfect for shared devices and campus demos

### Switch User Button
- Added **Switch User** button in the sidebar
- Clears saved name, session data, and memory
- Reloads Charlie fresh — ideal for open house events and demos

### Logging System
Charlie now auto-creates two log files on startup:

| File | What it tracks |
|---|---|
| `logs/charlie.log` | Startup, errors, requests, warnings — rotates at 10 MB |
| `logs/queries.jsonl` | One JSON line per question — name, question, intent, confidence, response time |

### New API Endpoints

| Endpoint | Purpose |
|---|---|
| `POST /register` | Saves student name when entered in name gate |
| `GET /hello` | Returns greeting or signals frontend to show name gate |
| `GET /ready` | Returns 503 until FAISS index is built — useful for loading screens |

### Bug Fixes

**JavaScript startup error**
- Problem: Input box and send button stopped working on some page loads
- Cause: Functions were called before they were defined
- Fix: Reordered frontend JavaScript so all declarations come first

**Ollama streaming error**
- Problem: Retry logic broke async stream responses
- Fix: Rebuilt streaming loop for stable token-by-token output

**Memory corruption risk**
- Problem: If Charlie crashed mid-write, `memory.json` could corrupt
- Fix: Implemented atomic writes — writes to `.tmp` first, then renames

---

## April 27, 2026 

### Smart Query Rewriting
- Charlie rewrites vague questions before searching
- Example: `"who runs ds"` → `"Who is the coordinator for the Data Science MS program at UNH?"`
- Result: Much more accurate answers from casual student questions

### Metadata Filtering
- Knowledge chunks are tagged by category: `professor` `dining` `it` `admissions` `building` `career` `course`
- Charlie only searches the relevant category per question
- Example: A dining question searches dining chunks only — faster and more precise

### Dynamic Prompting
Charlie changes response style based on detected intent:

| Intent | Response style |
|---|---|
| Professor | Profile card with name, dept, phone, email, office |
| Dining | Hours + locations + meal plan options |
| IT Support | Step-by-step instructions |
| Career | CDC info + Handshake guidance |

### Session Memory
- Charlie remembers context within a conversation
- Example: If a student asked about Data Science, follow-up questions stay in context
- Stored in: `data/memory.json`

### Confidence Scoring
- If Charlie has weak evidence, it hedges its response
- Example phrases: *"I believe…"* / *"You may want to confirm with…"*
- Prevents hallucinations when data is limited

---

## April 25, 2026 
### FAISS Semantic Search
- Replaced basic keyword search with vector search
- Example: *"who teaches AI"* finds the correct professor even without exact word matches
- 384-dimension embeddings via `all-MiniLM-L6-v2`

### CrossEncoder Reranking
- Added a second-pass reranker after vector search
- Reads question + each result together and scores more carefully
- Keeps top 4 most relevant results from the initial 8

### LRU Cache
- Repeated questions now answer instantly
- Caches the 200 most recent unique searches

### Thread Safety
- Added locks to shared memory and search data
- Prevents race conditions during simultaneous requests

### Smarter Guardrails
- Old filters incorrectly blocked valid academic terms like *cybersecurity* and *ethical hacking*
- Fixed: harmful intent is now blocked without affecting legitimate academic topics
- Added 3-tier system: UNH topics → student-helpful redirects → off-topic blocks

---

## April 20, 2026 

### Full Course Catalog
- Added curriculum data for 24 programs
- Data Science MS includes: core courses, electives, and capstone options

### All 143 Programs
- Charlie can now accurately answer: *"What programs does UNH offer?"*

### Auto-refresh Script
- Created `update_data.py` — re-scrapes professors and courses on demand
- Runs automatically every 7 days in the background

### Dining Knowledge Expanded
- Added: locations, hours, meal equivalency, allergen-free options, dietitian contact

---

## April 10, 2026 — Initial Launch

Ask Charlie launched publicly 🎉

**Stack**
| Layer | Technology |
|---|---|
| Frontend | HTML/CSS/JS hosted on Netlify |
| Backend | FastAPI on Railway |
| LLM | Gemini 2.5 Flash Lite via OpenRouter |

**Initial knowledge base**
- 2,302 faculty and staff records
- Admissions information
- Professor directory
- Dining options
- IT support
- Campus life

---
