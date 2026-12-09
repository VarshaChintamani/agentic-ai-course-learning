
# Day 21 – RAG Architecture and Fundamentals

## 1. What is RAG?

RAG stands for Retrieval-Augmented Generation.

It is an approach that combines information retrieval with Large Language Model (LLM) generation.

Instead of depending only on the knowledge learned during training, an LLM application can retrieve relevant information from an external knowledge source and use it to generate an answer.

For example, imagine uploading a company policy document and asking:

"What is the leave policy?"

A normal LLM may not know the contents of that private document.

A RAG application retrieves the relevant information from the uploaded document and provides it to the LLM.

## 2. Why Do We Need RAG?

LLMs have limitations:

- They may not know recent information.
- They may not have access to private documents.
- Their training knowledge may not contain company-specific information.
- They can generate incorrect information.
- Updating their internal knowledge through retraining can be expensive.

RAG helps address these problems by providing relevant external information at response time.

## 3. Main Components of RAG

### 1. Data Source

The original information used by the application.

Examples:

- PDF documents.
- Word documents.
- Text files.
- Websites.
- Company knowledge bases.
- Database records.

### 2. Document Loader

A document loader reads information from different data sources and converts it into a format that the application can process.

### 3. Text Splitter

Large documents are divided into smaller pieces called chunks.

This makes retrieval more manageable.

### 4. Embedding Model

An embedding model converts text into numerical vector representations.

These vectors capture semantic information about the text.

### 5. Vector Database

A vector database stores embeddings and related information so that relevant content can be searched efficiently.

### 6. Retriever

The retriever searches the stored information and returns chunks relevant to the user's question.

### 7. LLM

The LLM receives the user's question along with the retrieved context and generates a response.

## 4. How Does RAG Work?

RAG generally has two major stages.

### Stage 1: Indexing

This stage prepares the documents before users ask questions.

1. Collect documents.
2. Load document content.
3. Split content into chunks.
4. Generate embeddings for each chunk.
5. Store embeddings and metadata in a vector database.

### Stage 2: Retrieval and Generation

This stage happens when a user asks a question.

1. Receive the user's question.
2. Convert the question into an embedding.
3. Search the vector database.
4. Retrieve relevant document chunks.
5. Add retrieved information to the prompt.
6. Send the prompt to the LLM.
7. Generate an answer based on the retrieved context.

## 5. Basic RAG Architecture

Document Sources
       ↓
Document Loader
       ↓
Text Chunking
       ↓
Embedding Model
       ↓
Vector Database

User Question
       ↓
Question Embedding
       ↓
Retriever
       ↓
Relevant Document Chunks
       ↓
LLM + Retrieved Context
       ↓
Generated Answer

## 6. RAG vs Traditional LLM

| Traditional LLM | RAG |
|---|---|
| Uses knowledge learned during training and supplied context | Retrieves external information before generating |
| May not know private documents | Can use private document content |
| Updating knowledge may require other mechanisms | Knowledge sources can be updated independently |
| May answer without supporting evidence | Can provide answers grounded in retrieved content |

RAG does not guarantee correct answers. The retrieved information and generated response still need evaluation.

## 7. Real-World Applications

- Document question-answering systems.
- Customer support assistants.
- Internal company knowledge assistants.
- Legal document search.
- Research assistants.
- Product information chatbots.
- Technical documentation assistants.

## Key Takeaways

- RAG combines retrieval with LLM generation.
- It allows applications to use external knowledge.
- Indexing prepares documents for searching.
- Retrieval finds relevant information for a question.
- The LLM uses retrieved context to generate an answer.
- RAG can reduce unsupported answers, but does not eliminate errors.
