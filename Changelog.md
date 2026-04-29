##April 28, 2026
Name Gate + Personal Welcome

Added a new welcome screen before students can access Charlie
Students see the prompt: "Before you get to me — I need a name."
After entering their first name, Charlie opens with a personalized greeting:

"Hey Anand, ask me anything about UNH 🎓"

Welcome title updates to: "Hey Anand, I'm Charlie"
Sidebar displays: "Chatting as Anand"
User initials appear in chat bubbles
Bottom bar shows the active user's name

Name Reset Logic (Updated)

Problem: Name was stored in localStorage, so the same student persisted after a page refresh — bad for demos or shared devices
Fix: Switched storage to sessionStorage
Result:

Refreshing the page prompts for a name again
A new student can use Charlie instantly
No permanent name is saved

Switch User Button

Added a Switch User button in the sidebar
What it does:

Clears the saved name
Clears session data
Resets memory
Reloads Charlie fresh

Ideal for campus demos and open house events

Logging System
Charlie now automatically creates two log files:

logs/charlie.log — Tracks:

Server startup
Errors
Requests
Warnings
Auto-rotates at 10MB


logs/queries.jsonl — Stores one line per question:

Student name
Question asked
Intent detected
Confidence score
Response speed
Useful for improving Charlie over time

Bug Fixes
JavaScript Startup Error

Problem: Some page loads caused the input box / send button to stop working
Cause: Functions were called before they were defined
Fix: Reordered frontend JavaScript safely

Ollama Streaming Error

Problem: Retry logic broke async stream responses
Fix: Rebuilt the streaming loop for stable token output

Memory Corruption Risk

Problem: If Charlie crashed during a write, the memory file could corrupt
Fix: Implemented atomic memory writes


New API Endpoints

POST /register — Saves student name when entered
GET /hello — Returns a greeting or tells the frontend to show the name gate
GET /ready — Returns loading status until the FAISS index is ready; useful for startup loading screens


##April 27, 2026
Smart Query Rewriting

Charlie now rewrites vague questions for better accuracy
Example: "who runs ds" → "Who is the coordinator for the Data Science MS program at UNH?"
Result: Much better answers from casual student questions

Metadata Filtering

Knowledge is tagged by category:

Professor, Dining, IT, Admissions, Buildings, Career, Courses

Charlie only searches the relevant category
Example: A dining question searches dining data only — faster and more accurate

Dynamic Prompting

Charlie changes response style based on topic:

Professors → Profile cards
Dining → Hours + meal plans
IT → Step-by-step help
Career → CDC + Handshake guidance

Session Memory
Charlie remembers context during a conversation
Example: If a student asked about Data Science earlier, follow-up questions stay in context
Saved in: data/memory.json

Confidence Scoring
If Charlie has weak evidence, it responds carefully
Example phrases: "I believe…" / "You may want to confirm with…"
Prevents hallucinations

##April 25, 2026
FAISS Semantic Search

Replaced keyword search with vector search
Example: "who teaches AI" can find the correct professor even without exact wording

Reranking
Added a CrossEncoder reranker
Improves the quality of top search results
LRU Cache
Repeated questions now answer instantly
Caches the most recent 200 unique searches
Thread Safety
Added locks to shared memory and search data
Prevents collisions during live chat
Smarter Guardrails
Old filters incorrectly blocked valid academic terms like cybersecurity and ethical hacking
Now harmful intent is blocked without affecting legitimate academic topics


##April 20, 2026
Full Course Catalog Added
Added curriculum data for 24 programs
Data Science MS includes: core courses, electives, and capstone options
All 143 Programs Added
Charlie can now accurately answer: "What programs does UNH offer?"
update_data.py
Created an auto-refresh script for professors and courses
Runs weekly or on demand
Dining Knowledge Expanded
Added: locations, hours, meal equivalency, allergen-free options, and dietitian contact info

##April 10, 2026
Initial Launch:Ask Charlie launched publicly

###Stack:
Frontend: Netlify
Backend: Railway
FastAPI, OpenRouter, Gemini 2.5 Flash Lite
###Initial Knowledge Base:
2,302 faculty/staff
Admissions
Professors
Dining
IT support
Campus life