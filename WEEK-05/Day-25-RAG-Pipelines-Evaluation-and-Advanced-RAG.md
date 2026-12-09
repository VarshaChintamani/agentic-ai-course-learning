
# Day 25 – RAG Pipelines, Evaluation and Advanced RAG

## 1. What is a RAG Pipeline?

A RAG pipeline is the complete workflow that connects document processing, retrieval, and LLM generation.

It allows an application to answer questions using information retrieved from an external knowledge source.

## 2. Main Stages of a RAG Pipeline

### Stage 1: Document Ingestion

Collect documents from supported sources.

Examples:
- PDFs.
- Word documents.
- Text files.
- Websites.
- Databases.

### Stage 2: Document Processing

Extract text and prepare it for retrieval.

This may include:
- Cleaning unnecessary content.
- Removing unwanted formatting.
- Splitting documents into chunks.
- Adding metadata.

### Stage 3: Embedding Generation

Convert each chunk into a vector using an embedding model.

### Stage 4: Vector Storage

Store the embeddings and related information in a vector database or search index.

### Stage 5: Query Processing

Receive the user's question and prepare it for retrieval.

### Stage 6: Retrieval

Search for relevant document chunks using the query.

### Stage 7: Context Construction

Combine the retrieved chunks with the user's question to prepare the LLM input.

### Stage 8: Response Generation

The LLM generates an answer using the supplied context.

## 3. What is RAG Evaluation?

RAG evaluation measures how well the retrieval and generation components perform.

A RAG application can fail even when the LLM itself is capable.

For example:
- The retriever may return irrelevant chunks.
- Important information may not be retrieved.
- The generated answer may ignore the supplied context.
- The answer may contain unsupported information.

Therefore, both retrieval and generation need evaluation.

## 4. Important RAG Evaluation Metrics

### Context Precision

Measures whether the retrieved information is relevant to the user's question.

### Context Recall

Measures whether the retrieval process finds the important information needed to answer the question.

### Faithfulness

Measures whether the generated answer is supported by the retrieved context.

### Answer Relevancy

Measures whether the generated response actually addresses the user's question.

These metrics are often used in RAG evaluation frameworks. Their exact definitions and calculation methods can vary.

## 5. What is Advanced RAG?

Advanced RAG refers to techniques that improve retrieval quality, context preparation, and answer generation beyond a basic RAG pipeline.

The goal is to make retrieval more accurate and responses more useful.

## 6. Common Advanced RAG Techniques

### Query Rewriting

Reformulates the user's question to improve retrieval.

Example:

Original:
"How much leave can I take?"

Rewritten:
"What is the maximum annual leave entitlement according to the leave policy?"

### Query Expansion

Creates additional related search terms or queries to improve the chance of finding relevant information.

### Hybrid Search

Combines keyword-based search with semantic vector search.

Keyword search helps find exact terms, while vector search helps identify semantic similarity.

### Reranking

Reorders retrieved results using a more detailed relevance model.

This helps move the most useful chunks closer to the top.

### Metadata Filtering

Filters results using document information such as category, date, source, or document type.

### Contextual Compression

Reduces retrieved content to the information most relevant to the question.

## 7. Basic RAG vs Advanced RAG

| Basic RAG | Advanced RAG |
|---|---|
| Uses a straightforward retrieval process | Uses additional retrieval improvements |
| Often uses vector similarity search | May combine multiple search methods |
| Passes retrieved chunks to the LLM | May filter, rewrite, or rerank retrieved content |
| Simpler architecture | More complex architecture |
| Useful for initial implementations | Useful when retrieval quality needs improvement |

## 8. Common RAG Challenges

- Poor document extraction.
- Incorrect chunk sizes.
- Low-quality embeddings.
- Irrelevant retrieval results.
- Missing information.
- Large amounts of retrieved context.
- Incorrect or unsupported generated answers.
- Increased response time.

## 9. Improving a RAG Application

A practical improvement process:

1. Check the quality of extracted documents.
2. Review chunk size and overlap.
3. Evaluate the embedding model.
4. Inspect retrieved results.
5. Improve query processing.
6. Add hybrid search or reranking when useful.
7. Evaluate answer faithfulness.
8. Test using realistic user questions.

## Key Takeaways

- A RAG pipeline connects ingestion, processing, retrieval, and generation.
- Retrieval quality directly affects answer quality.
- Context precision and recall evaluate retrieval.
- Faithfulness and answer relevancy evaluate generated responses.
- Advanced RAG techniques improve retrieval and context quality.
- RAG applications should be evaluated continuously.
