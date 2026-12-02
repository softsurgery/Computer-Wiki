Once you understand basic RAG, there are several techniques worth exploring.

### 8.1 Hybrid Search

Combines semantic search with keyword search.

Useful when exact terms matter, such as:

- Product IDs.
- Error codes.
- Technical identifiers.
- Names.
- Legal references.

### 8.2 Reranking

The initial retriever finds potentially relevant chunks.

A reranker evaluates these results more carefully and orders them by relevance.

Example:

```
Initial retrieval:
  Chunk A: 0.78
  Chunk B: 0.65
  Chunk C: 0.91

After reranking:
  Chunk C
  Chunk A
  Chunk B
```

### 8.3 Metadata Filtering

Documents can contain metadata such as:

```json
{
  "department": "HR",
  "year": 2026,
  "document_type": "policy"
}
```

A user can search only within a particular department or document type.
This improves relevance and helps enforce access restrictions when implemented correctly.

### 8.4 Query Rewriting

Sometimes users ask ambiguous or poorly structured questions.
A query rewriting component transforms the question into a better search query before retrieval.

Example:

Original: "How does it work?"
Rewritten: "How does the company's employee reimbursement process work?"

### 8.5 Multi-Query Retrieval

Instead of searching with one query, the system generates multiple variations and retrieves information for each.
This can improve recall when different terminology is used in the documents.
### 8.6 Agentic RAG

Agentic RAG introduces an agent that decides how to retrieve information.

For example, it may:
1. Analyze the question.
2. Decide which knowledge source to search.
3. Retrieve information.
4. Evaluate whether the information is sufficient.
5. Search again if necessary.
6. Generate the final answer.q

This is useful for complex applications involving multiple data sources and multi-step questions.
**However, it also introduces more complexity, latency, and cost.**
