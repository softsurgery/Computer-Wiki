Consider a company that has thousands of documents containing:

- Internal policies.
- Technical documentation.
- Employee handbooks.
- Product specifications.
- Customer support documentation.
- Business reports.

An employee asks: "What is our company's vacation policy?" A normal LLM might generate a generic answer based on publicly available knowledge. It cannot reliably know the company's actual policy.

With RAG, the application:
1. Searches the company's documents.
2. Finds the vacation policy section.
3. Extracts the relevant information.
4. Sends that information to the LLM.
5. Generates an answer based on the retrieved content.

This makes it possible to build AI applications that answer questions using your own knowledge.

### Problems RAG Helps Solve

| Problem                       | How RAG Helps                                |
| ----------------------------- | -------------------------------------------- |
| LLM doesn't know private data | Retrieves information from private sources   |
| Knowledge changes frequently  | Uses updated external documents              |
| Hallucinations                | Grounds answers in retrieved context         |
| Large document collections    | Searches only relevant information           |
| No source references          | Can provide citations to retrieved documents |
| Domain-specific questions     | Uses specialized knowledge bases             |

Note that RAG reduces hallucinations but does not eliminate them. The quality of the answer still depends on retrieval quality and LLM behavior.