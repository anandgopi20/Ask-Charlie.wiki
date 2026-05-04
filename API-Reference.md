# API Reference

> Base URL (local): `http://localhost:8000`  
> All endpoints accept and return JSON unless noted.

---

## Chat

### `POST /chat`
Send a message and receive a streaming response.

**Request body**
```json
{
  "message": "Who teaches Data Science?",
  "history": [],
  "session_id": "s_abc123"
}
```

**Response** — Server-Sent Events (SSE) stream

data: {"text": "Professor ", "intent": "professor"}
data: {"text": "Pithadia ", "intent": "professor"}
data: [DONE]

| Field | Type | Description |
|---|---|---|
| `message` | string | The student's question |
| `history` | array | Last 6 turns of conversation |
| `session_id` | string | Unique session ID from frontend |

---

## Users

### `POST /register`
Called once when the user enters their name in the name gate.

**Request body**
```json
{
  "session_id": "s_abc123",
  "name": "Anand"
}
```

**Response**
```json
{
  "name": "Anand",
  "message": "Hey Anand, ask me anything!"
}
```

---

### `GET /hello`
Returns a personalized greeting for the frontend to display on load.

**Query params**
| Param | Example |
|---|---|
| `session_id` | `s_abc123` |

**Response**
```json
{
  "name": "Anand",
  "greeting": "Hey Anand — ask me anything about UNH. I'm Charlie.",
  "needs_name": false
}
```

If `needs_name` is `true` → frontend should show the name gate.

---

## Memory

### `GET /memory/{session_id}`
Returns the stored memory for a session.

**Response**
```json
{
  "name": "Anand",
  "topics_asked": ["professor", "dining"],
  "program": "data science",
  "question_count": 7,
  "first_seen": "2025-04-28T19:32:11",
  "last_seen": "2025-04-28T20:01:44"
}
```

---

### `DELETE /memory/{session_id}`
Clears memory for a session.

**Response**
```json
{ "cleared": "s_abc123" }
```

---

## System

### `GET /health`
Full system status — model, vector index, chunk counts.

**Response**
```json
{
  "status": "ok",
  "version": "5.0",
  "model": "qwen2.5:14b",
  "vector_search": true,
  "reranker": true,
  "professors": 2302,
  "buildings": 34,
  "total_chunks": 235,
  "chunks_by_type": {
    "professor": 45,
    "course": 60,
    "dining": 20,
    "building": 38,
    "career": 30,
    "it": 15,
    "admission": 20,
    "page": 7
  },
  "programs": 24,
  "memory_sessions": 4,
  "ready": true
}
```

---

### `GET /ready`
Lightweight readiness check. Returns `503` until the vector index is fully built.

**Response (ready)**
```json
{ "status": "ready", "model": "qwen2.5:14b" }
```

**Response (not ready)** — HTTP 503
```json
{ "detail": "Still loading knowledge base, please wait..." }
```

---

### `POST /feedback`
Logs thumbs up/down feedback from the UI to `queries.jsonl`.

**Request body**
```json
{
  "session_id": "s_abc123",
  "name": "Anand",
  "rating": "up"
}
```

**Response**
```json
{ "logged": true }
```

---

### `GET /`
Root — quick check that the server is running.

**Response**
```json
{
  "message": "Ask Charlie v5 — Name gate + Logging + Retry",
  "model": "qwen2.5:14b",
  "ready": true
}
```

---

## Error responses

| Code | Meaning |
|---|---|
| `200` | OK |
| `422` | Validation error — missing or wrong field in request body |
| `503` | Server not ready yet — vector index still loading |
| `500` | Unexpected server error — check `logs/charlie.log` |

---

## Log files written by the API

| File | What's in it |
|---|---|
| `logs/charlie.log` | All events — startup, requests, errors (rotating 10 MB × 5) |
| `logs/queries.jsonl` | One JSON line per question — name, intent, confidence, response time |