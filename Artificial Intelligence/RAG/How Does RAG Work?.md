
A typical RAG system has two main phases:
1. Indexing phase (preparing your knowledge).
2. Query phase (answering user questions).

### 3.1 High-Level Architecture

```
              DOCUMENTS
                  |
                  v
          Document Loader
                  |
                  v
           Text Extraction
                  |
                  v
           Text Chunking
                  |
                  v
          Embedding Model
                  |
                  v
           Vector Database
                  |
                  |
             USER QUESTION
                  |
                  v
          Query Embedding
                  |
                  v
          Similarity Search
                  |
                  v
          Relevant Chunks
                  |
                  v
          Context + Question
                  |
                  v
              LLM
                  |
                  v
          Generated Answer
```

### 3.2 Step 1: Document Loading

First, collect the information you want your AI application to understand.

Possible sources include:
- PDF files.
- Word documents.
- Markdown files.
- HTML pages.
- Websites.
- Databases.
- APIs.
- Internal company systems.

Example:

```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader("company_policy.pdf")

documents = loader.load()
```

The loader extracts text and document metadata.

### 3.3 Step 2: Text Chunking

You usually cannot send an entire collection of documents to an LLM for every question.
Instead, divide documents into smaller pieces called **chunks**.
For example: A document containing 10,000 words might be divided into chunks of approximately 500 words.

**Why?**
- Easier retrieval.
- More precise search results.
- Less unnecessary context.
- Lower token consumption.
- Better relevance.

Example:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=100
)

chunks = splitter.split_documents(documents)

print(f"Number of chunks: {len(chunks)}")
```

**Chunk overlap** means that adjacent chunks share some text.

For example:

```
Chunk 1: Words 1 - 500
Chunk 2: Words 401 - 900
Chunk 3: Words 801 - 1300
```

This helps preserve context between chunks.
Chunk size and overlap should be tuned according to your document structure and retrieval requirements.

### 3.4 Step 3: Embeddings

Embeddings are numerical representations of text.
An embedding model transforms text into a vector (a list of numbers) that captures semantic information.
For example:

```
"How can I reset my password?"
```

And:

```
"Steps to recover an account password"
```

These sentences use different words but have similar meanings.
An embedding model can represent them as vectors that are close to each other in vector space.

Example:

```python
from langchain_openai import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small"
)

vector = embeddings.embed_query(
    "How can I reset my password?"
)

print(vector)
```

An embedding might look conceptually like:

```
[0.12, -0.45, 0.78, 0.23, ...]
```

The actual vector contains many dimensions.

### 3.5 Step 4: Store Embeddings in a Vector Database

Once documents have been converted into embeddings, store them in a vector database.
A vector database allows you to search for information based on semantic similarity.

Popular choices include:
- **Chroma:** Simple and useful for local development.
- **FAISS:** Efficient similarity search library.
- **Pinecone:** Managed vector database.
- **Qdrant:** Open-source and cloud vector database.
- **Weaviate:** Vector database with hybrid search capabilities.
- **PostgreSQL + pgvector:** Useful when you already use PostgreSQL.

Example using Chroma:

```python
from langchain_chroma import Chroma

vector_store = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db"
)
```

The vector database stores:

- Text chunks.
- Embeddings.
- Metadata.
- Document identifiers.

### 3.6 Step 5: Retrieval

When a user asks a question, the application converts the question into an embedding.
It then searches for chunks with similar vectors.

Example:

```python
question = "What is the vacation policy?"

results = vector_store.similarity_search(
    question,
    k=3
)

for result in results:
    print(result.page_content)
```

The parameter `k=3` means that the application retrieves the three most relevant chunks.
The retrieved chunks become the context for the LLM.

### 3.7 Step 6: Augmentation and Generation

Now combine the original question with the retrieved context.

Example:

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="gpt-4.1-mini",
    temperature=0
)

context = "\n\n".join(
    result.page_content for result in results
)

prompt = f"""
Answer the question using only the provided context.

If the answer is not in the context,
say that you do not have enough information.

Context:
{context}

Question:
{question}

Answer:
"""

response = llm.invoke(prompt)

print(response.content)
```

The LLM generates an answer based on the retrieved documents.