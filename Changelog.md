## 2025-04-28/7:28pm #main.py Update
### Added
- Name gate screen on first visit ("Before you get to me — I need a name")
- Personalized greeting: "Hey Anand — ask me anything about UNH"
- POST /register — saves name to memory.json per session
- GET /hello — returns greeting for frontend
- GET /ready — returns 503 until vector index is built
- logs/charlie.log — rotating file handler (10 MB × 5 backups)
- logs/queries.jsonl — one JSON line per question (name, intent, response time)
- Atomic memory writes — no corruption if app crashes
- Ollama retry — 3 attempts with exponential backoff

## 2025-04-28/7:40 #Index.html Update
### Added
- Name gate overlay on first visit — navy/gold UNH theme
- "Before you get to me — I need a name" prompt
- Name persists in localStorage — never asked twice
- Welcome heading personalised: "Hey Anand, I'm Charlie"


## 2025-04-28/7:%* #Errors

Added a name gate so users must enter their name before accessing the chatbot. The greeting is now personalized (e.g., “Hey Anand — ask me anything about UNH”).

Fixed issues where input wasn’t working due to JS running before elements loaded and variables (busy, history) being used before initialization. Also corrected function order so nothing is called before it’s defined.

Added a Switch User button to reset localStorage, clear chat, and start a new session. This allows multiple users to test easily, with each session logged separately in memory.json and queries.jsonl.
- User message avatars show initials (AN)
- Sidebar shows "Chatting as Anand"
- Bottom hint bar shows current user name
