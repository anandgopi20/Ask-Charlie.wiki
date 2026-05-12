# Ask Charlie — Project Wiki



> AI-powered campus guide for University of New Haven, running locally on Ollama.

## Pages

- [[Poster]]
- [[Changelog]] — version history of every change
- [[Architecture]] — how the RAG pipeline works
- [[API-Reference]] — all endpoints documented
- [[Setup-Guide]] — how to install and run locally
- [[Roadmap]] — planned features
- [[Feedback]] - Feedback Collected
## Project Info

| Field | Detail |
|-------|--------|
| Model | qwen2.5:14b via Ollama |
| Stack | FastAPI · FAISS · CrossEncoder · sentence-transformers |

## Quick Summary
Ask Charlie is a RAG-based AI assistant built for UNH students.
It answers questions about professors, courses, dining, campus, IT, and more —
all running locally with no cloud dependency.

Built as a graduate research project at the University of New Haven's
ECECS department, Ask Charlie was designed to solve a real problem —
students often struggle to find accurate, fast answers about campus life,
programs, and administrative processes.

Unlike a general AI, Charlie only answers from verified UNH data —
real faculty records, the official course catalog, live web pages, and
campus resources. If it doesn't know, it says so and points you to the
right office instead of guessing.
