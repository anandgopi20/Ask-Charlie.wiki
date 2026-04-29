## April 28, 2026
Name Gate:Added a welcome screen that asks for the student's name before they can use Charlie. The screen says "Before you get to me — I need a name." Once they enter it, the chat opens and greets them personally — "Hey Anand, ask me anything about UNH." The name is saved so they never see the screen again unless they switch users.
Personalization:The chat now knows who you are throughout the session. Your initials appear on your message bubbles, the sidebar shows "Chatting as Anand," and the bottom bar displays your name. The welcome heading updates to say "Hey Anand, I'm Charlie" instead of the generic version.
Switch User:Added a Switch User button that clears everything — localStorage, chat history, session ID — and starts fresh. Useful for demos where multiple people want to try Charlie one after another.
Logging:Charlie now writes two log files automatically. logs/charlie.log records everything the server does and rolls over at 10MB so it never fills the disk. logs/queries.jsonl writes one line per question with the user's name, intent, confidence level, and response time — useful for understanding what students actually ask and where Charlie needs improvement.
Bug fixes:Fixed a JavaScript ordering issue where functions were being called before they were defined, causing the chat input to silently stop working on some page loads. Also fixed a race condition in the Ollama streaming code where a retry loop was breaking the async generator. Memory writes are now atomic so the file never gets corrupted if the app crashes mid-write.
New endpoints

POST /register — saves the user's name to memory.json when they first enter it
GET /hello — returns the personalized greeting, or tells the frontend to show the name gate
GET /ready — returns 503 until the FAISS index is fully built so the frontend can show a loading state


## April 27, 2026
Query rewriting
Charlie now rewrites vague questions before searching. "who runs ds" becomes "Who is the coordinator for the Data Science MS program at UNH?" This makes a big difference for short or casual questions that would otherwise return weak results.
Metadata filtering
Every piece of knowledge is now tagged by type — professor, course, dining, IT, building, career, admission. When you ask a dining question, Charlie only searches dining chunks. When you ask about a professor, it only searches professor records. Faster and more accurate than searching everything every time.
Dynamic prompts
Charlie uses a different system prompt depending on what you're asking. Professor questions get a structured card format. Dining questions get hours and payment info. IT questions get step-by-step guidance. Career questions point to Handshake and the CDC. The response style now matches the topic.
User memory
Charlie remembers what program you asked about and what topics you've covered across a session. If you asked about Data Science earlier, it keeps that context in mind for follow-up questions. Memory is saved to data/memory.json.
Confidence scoring
Charlie now checks how much relevant context it found before answering. If it found a lot, it answers directly. If it found very little, it hedges naturally — "I believe..." or "you'd want to confirm this with..." instead of making something up.

## April 25, 2026
Vector search
Replaced keyword matching with semantic vector search using FAISS and sentence-transformers. Charlie now understands meaning, not just words. Searching "who teaches AI" now finds Behzadan even if his profile doesn't contain the exact word "AI."
Reranking
Added a CrossEncoder reranker that re-scores search results after the initial FAISS retrieval. This picks the most relevant chunks from the top results rather than just taking whatever scored highest in the vector search.
LRU caching
Repeated questions now return instantly. The context for the 200 most recent unique questions is cached in memory so Charlie doesn't rebuild it from scratch every time.
Thread safety
Fixed race conditions in the knowledge base. All reads and writes to shared data now use a Lock so background page fetching and live chat requests can't collide.
Smarter guardrails
The old regex blocked legitimate questions like "cybersecurity course" or "ethical hacking program." The new guardrails use targeted patterns that block actual harmful intent without touching academic topics.

## April 20, 2026
Full course catalog
Added data/courses.json with complete curriculum data for 24 UNH programs. Data Science MS has the full list — DSCI 6001 through DSCI 6612, all electives, special topics, and the capstone options. Other programs have coordinator contacts and catalog links.
All 143 programs
Added the complete list of every UNH program to the knowledge base so Charlie can answer "what programs does UNH offer?" with an accurate full list.
update_data.py
Added a standalone script that refreshes both professors and courses in one command. Runs automatically every 7 days in the background. Can also be triggered manually with python3 update_data.py.
Dining detail
Added detailed dining info to the system prompt — all 7 locations, hours, payment methods, meal equivalency rules, allergen-free options, and the campus dietitian contact.

## April 10, 2026
Initial release:Ask Charlie goes live at askcharlie.netlify.app. The backend runs on Railway using FastAPI. The frontend is on Netlify. The AI uses OpenRouter routing to Gemini 2.5 Flash Lite.
Charlie knows 2,302 UNH faculty and staff, has basic program information, and answers questions about professors, dining, IT support, admissions, and campus life. Professor data is scraped from the UNH directory using a 3-script pipeline that gets names, departments, titles, emails, phones, and offices. The weekly auto-update thread keeps everything fresh without manual work.
