RAG is not necessary for every AI application.

| Situation                                  | Recommended Approach     |
| ------------------------------------------ | ------------------------ |
| General knowledge questions                | Direct LLM               |
| Text generation                            | Direct LLM               |
| Summarizing a short user-provided text     | Direct LLM               |
| Private document question answering        | RAG                      |
| Frequently updated knowledge               | RAG                      |
| Large document collections                 | RAG                      |
| Complex numerical calculations             | SQL or calculation tools |
| Structured business data                   | SQL + LLM                |
| Specialized model behavior or output style | Fine-tuning              |

### RAG vs Fine-Tuning

These two approaches solve different problems.

**RAG** gives an LLM access to external knowledge.

**Fine-tuning** modifies model behavior through additional training.

For example:
- If you want an LLM to know your company's internal policies, use RAG.
- If you want a model to consistently follow a particular output style, consider fine-tuning.
- If you need both specialized behavior and private knowledge, you can combine them.
