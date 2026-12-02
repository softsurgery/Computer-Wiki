A RAG application should not be evaluated only by asking whether the final answer sounds good.
Evaluate two separate stages.

### Retrieval Evaluation

Does the system retrieve the right information?

Useful metrics:
- Precision@K.
- Recall@K.
- Mean Reciprocal Rank (MRR).
- Normalized Discounted Cumulative Gain (NDCG).

### Generation Evaluation

Does the LLM produce a correct answer using the retrieved information?

Useful criteria:
- Faithfulness: Is the answer supported by the context?
- Answer relevance: Does it answer the question?
- Correctness: Is it factually correct?
- Citation accuracy: Do the cited sources support the claims?

Tools worth exploring include:

- Ragas.
- LangSmith.
- DeepEval.

Create a test dataset containing questions, expected answers, and relevant source documents before optimizing your system.