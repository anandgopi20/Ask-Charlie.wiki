# Roadmap — Ask Charlie

> Planned features and future directions for Ask Charlie.
> Updated as the project evolves.

---

## As of now:

- RAG pipeline with FAISS vector search
- CrossEncoder reranking
- Intent detection (10 categories)
- Query rewriting via LLM
- Metadata filtering by chunk type
- Professor, course, dining, building knowledge base
- Name gate — personalized greeting
- Structured logging (`charlie.log` + `queries.jsonl`)
- Ollama retry with exponential backoff
- Atomic memory writes
- `/register` `/hello` `/ready` `/health` endpoints
- Thumbs up/down feedback logging
- Export conversation as `.txt`
- Dark mode toggle
- Sidebar search + collapsible Quick section
- Character counter + clear button on input
- Response time display per answer

---

## 🎯 Next up:

### Connect with official UNH college data:
> Pull live data directly from UNH systems instead of relying on scraped pages.

- Connect to the **UNH Course Catalog API** for real-time program and course data
- Pull live **faculty directory** from UNH's official directory endpoint
- Sync **academic calendar** events (add/drop dates, finals, breaks) automatically
- Replace static `professors.json` with a live-refreshed data source
- Replace static `courses.json` with catalog data that updates each semester

---

### MyCharger student account integration:
> Let students connect their own UNH account so Charlie can give personalized answers.

- Authenticate via **MyCharger portal** (UNH student login)
- Pull student's **enrolled courses** — Charlie knows what classes they're actually in
- Show **personal deadlines** — assignment due dates, registration windows
- Pull **financial aid status** and outstanding balance (read-only)
- Show **advisor name and contact** from the student's own record
- Personalize answers: *"Your next class DSCI 6003 meets Tuesday at 6pm in Bergami 110"*

---

### MyCatt Center integration:
> Connect to the MyCatt academic support center for real-time appointment and tutoring info.

- Show **live tutor availability** — who's available right now
- Let students **book a tutoring session** directly from the chat
- Pull **daily workshop schedule** from MyCatt
- Show **subject coverage** — which tutors cover which courses
- Remind students of upcoming appointments they've booked
- Example: *"There's a Data Science tutoring slot open today at 3pm — want me to book it?"*

---

## 💡 Planned:

### Voice input
- Mic button in the input bar
- Web Speech API for browser-native voice-to-text
- No extra setup needed — works in Chrome

### Dining real-time menu
- Scrape today's actual menu from Sodexo daily
- Charlie answers *"what's for lunch today"* with the real menu
- Push notification when a student's favorite dining hall opens

### Campus event feed
- Pull events from UNH's public events calendar
- Answer *"what's happening on campus this week"*
- Filter by category — academic, social, career, sports

### Multi-language support
- Detect non-English questions automatically
- Answer in the same language the student asked in
- Priority languages: Spanish, Hindi, Arabic, Mandarin

---

## 🔮 Stretch goals

### Mobile app
- React Native wrapper around the existing chat UI
- Push notifications for deadline reminders
- Offline mode with cached common answers

### Professor office hours booking
- Integration with UNH's scheduling system
- Book a professor's office hours slot from the chat
- Calendar invite sent automatically

### Analytics dashboard
- Visual dashboard from `queries.jsonl` data
- Most asked topics, peak usage times, low-confidence answers
- Helps the university understand what students struggle with most

### Proactive alerts
- Charlie messages the student (not the other way around)
- *"Registration opens for you in 2 days — here's your checklist"*
- *"Your F-1 visa OPT deadline is in 30 days — here's what you need to do"*

---