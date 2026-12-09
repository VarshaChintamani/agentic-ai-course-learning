
# Day 24 – LangChain, Chroma and FAISS

## 1. What is LangChain?

LangChain is a framework used to build applications powered by language models.

It provides reusable components for connecting LLMs with data sources, retrievers, tools, and other application components.

It is commonly used for:

- RAG applications.
- Chatbots.
- Document question answering.
- Tool-using assistants.
- LLM workflows.

## 2. Important LangChain Components

### Document Loaders

Load content from different sources such as PDFs, text files, websites, and other supported formats.

### Text Splitters

Divide large documents into smaller chunks.

### Embeddings

Convert text into vector representations.

### Vector Stores

Store embeddings and support similarity search.

### Retrievers

Find relevant documents based on a query.

### Language Models

Generate responses using the provided input and context.

## 3. What is Chroma?

Chroma is an open-source vector database designed for AI applications.

It allows developers to store embeddings and retrieve similar records.

Chroma can be used in RAG applications to:

- Store document embeddings.
- Search for relevant chunks.
- Store metadata.
- Retrieve relevant documents.

It is useful for prototyping and building vector-search applications.

## 4. What is FAISS?

FAISS stands for Facebook AI Similarity Search.

It is a library developed by Meta for efficient similarity search and clustering of dense vectors.

It is commonly used when applications need to search large collections of vectors.

FAISS provides indexing methods that help perform vector similarity searches efficiently.

Unlike a full database system, FAISS is primarily a vector-search library. Additional storage and application logic may be needed for metadata and persistence.

## 5. Chroma vs FAISS

| Chroma | FAISS |
|---|---|
| Vector database | Similarity-search library |
| Supports vector storage and metadata | Focuses on vector indexing and search |
| Provides database-style collection management | Provides different index types |
| Useful for RAG application storage | Useful for efficient vector search |
| Offers persistence features | Persistence and metadata handling require additional design |

## 6. How They Work Together in RAG

A typical RAG application may use:

1. LangChain to organize the workflow.
2. Document loaders to read files.
3. Text splitters to create chunks.
4. An embedding model to generate vectors.
5. Chroma or FAISS to store and search vectors.
6. A retriever to find relevant chunks.
7. An LLM to generate the final answer.

## 7. Choosing Between Chroma and FAISS

Choose based on the requirements.

Chroma may be suitable when:
- You need a vector database with collection management.
- You want metadata and persistence features.
- You are building a document-based RAG application.

FAISS may be suitable when:
- You need efficient similarity search.
- You want control over vector indexing.
- You are building a custom retrieval system.

Neither is automatically better for every application.

## Key Takeaways

- LangChain helps organize LLM application workflows.
- Chroma is a vector database.
- FAISS is a vector similarity-search library.
- Both can be used for retrieval in RAG applications.
- Chroma and FAISS have different storage and search responsibilities.
