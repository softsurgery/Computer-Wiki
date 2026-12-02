
RAG is one of the most useful architectures for building applications powered by Large Language Models.
It allows an LLM to use external knowledge without requiring the model to be retrained whenever information changes.
The core workflow is:

```
Documents
   |
   v
Chunking
   |
   v
Embeddings
   |
   v
Vector Database
   |
   v
Retrieval
   |
   v
Context + User Question
   |
   v
LLM
   |
   v
Grounded Answer
```

The most important thing to understand is that **RAG is not a model; it is an architecture that connects an LLM to an external knowledge retrieval system.**
Start with a simple PDF question-answering application. Once that works, improve it with hybrid search, reranking, metadata filtering, evaluation, and security.
The objective is not simply to connect a vector database to an LLM. It is to retrieve the right information and generate accurate, relevant, and verifiable answers.
