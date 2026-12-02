A production RAG system generally contains these components:

| Component       | Responsibility                          |
| --------------- | --------------------------------------- |
| Document Loader | Reads external information              |
| Parser          | Extracts text and structure             |
| Chunker         | Splits documents into manageable pieces |
| Embedding Model | Converts text into vectors              |
| Vector Database | Stores and indexes embeddings           |
| Retriever       | Finds relevant information              |
| Reranker        | Reorders retrieved results by relevance |
| Prompt Builder  | Combines question and retrieved context |
| LLM             | Generates the final response            |
| Evaluation      | Measures retrieval and answer quality   |

### Architecture Diagram

```
  PDFs / DOCX / HTML / DATABASES / APIs
                    |
                    v
              Document Parser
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
                    |
                    v
                 RETRIEVAL

                 User Query
                    |
                    v
              Query Embedding
                    |
                    v
              Vector Search
                    |
                    v
                Reranking
                    |
                    v
              Relevant Context
                    |
                    v
              Prompt Construction
                    |
                    v
                   LLM
                    |
                    v
                Final Answer
                    |
                    v
             Source Citations
```
