Student question
      ↓
Intent detected (professor / course / dining / IT...)
      ↓
Query rewritten if vague
      ↓
Vector search — FAISS finds similar chunks
(filtered to matching type only)
      ↓
Top results reranked — CrossEncoder picks best 4
      ↓
Context assembled (professors + courses + pages)
      ↓
Language model generates answer
      ↓
Answer streams to student