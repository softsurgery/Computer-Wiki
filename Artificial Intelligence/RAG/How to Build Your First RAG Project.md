A good beginner project is a PDF Question Answering application.

### Technology Stack

| Technology        | Purpose                   |
| ----------------- | ------------------------- |
| Python            | Main programming language |
| LangChain         | RAG orchestration         |
| OpenAI Embeddings | Text embeddings           |
| ChromaDB          | Vector storage            |
| OpenAI Chat Model | Answer generation         |
| Streamlit         | Optional user interface   |

### Step 1: Install Dependencies

```python
pip install langchain
pip install langchain-community
pip install langchain-openai
pip install langchain-chroma
pip install langchain-text-splitters
pip install pypdf
```

### Step 2: Configure Your API Key

Set your API key as an environment variable:

```
export OPENAI_API_KEY="your-api-key"
```

On Windows PowerShell:

```
$env:OPENAI_API_KEY="your-api-key"
```

Do not hardcode API keys in your source code or commit them to Git.

### Step 3: Create the RAG Application

Create a file named `rag.py`:

```python
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_chroma import Chroma

# 1. Load document
loader = PyPDFLoader("document.pdf")
documents = loader.load()

# 2. Split document
splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=100
)

chunks = splitter.split_documents(documents)

# 3. Generate embeddings
embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small"
)

# 4. Store embeddings
vector_store = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db"
)

# 5. Initialize LLM
llm = ChatOpenAI(
    model="gpt-4.1-mini",
    temperature=0
)

# 6. Ask a question
question = input("Ask a question: ")

# 7. Retrieve relevant chunks
results = vector_store.similarity_search(
    question,
    k=3
)

context = "\n\n".join(
    doc.page_content for doc in results
)

# 8. Generate answer
prompt = f"""
You are a document assistant.

Answer using only the provided context.
If the answer is unavailable, say so.

Context:
{context}

Question:
{question}
"""

response = llm.invoke(prompt)

print("\nAnswer:")
print(response.content)

print("\nSources:")
for doc in results:
    print(doc.metadata)
```

Run:

```sh
python rag.py
```

You now have a basic RAG application that can answer questions about a PDF.

Note: This is a minimal learning example. For a real application, separate indexing from querying so documents are not reprocessed on every run.