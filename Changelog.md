## v5.0 — 2025-04-28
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