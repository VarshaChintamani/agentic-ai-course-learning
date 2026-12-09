
# Day 23 – Document Chunking and Vector Databases

## 1. What is Document Chunking?

Document chunking is the process of dividing a large document into smaller pieces of text.

Each smaller piece is called a chunk.

Chunking is important in RAG because retrieving an entire large document for every question may be inefficient and may provide too much irrelevant information.

## 2. Why is Chunking Needed?

Large documents may contain information about multiple topics.

If the entire document is treated as one unit, retrieving relevant information becomes difficult.

Chunking helps:

- Improve retrieval relevance.
- Reduce unnecessary context.
- Manage token limits.
- Make document search more efficient.
- Provide focused information to the LLM.

## 3. Common Chunking Strategies

### Fixed-Size Chunking

Divides documents into chunks based on a fixed number of characters or tokens.

Example:

A document containing 3,000 tokens may be divided into six chunks of approximately 500 tokens each.

Advantages:
- Simple to implement.
- Predictable chunk sizes.

Limitation:
- May split sentences or related ideas.

### Recursive Chunking

Attempts to split text using logical separators such as:

- Paragraphs.
- New lines.
- Sentences.
- Words.
- Characters.

It tries to preserve meaningful text boundaries while respecting the target chunk size.

### Semantic Chunking

Divides text based on changes in meaning or topic.

Related sentences are kept together when possible.

It can help preserve context but may require additional processing.

## 4. What is Chunk Overlap?

Chunk overlap means repeating a small portion of text between consecutive chunks.

Example:

Chunk 1:
"RAG combines retrieval with language generation. It uses external knowledge sources."

Chunk 2:
"It uses external knowledge sources to provide context to the language model."

The repeated sentence helps preserve context across chunk boundaries.

However, too much overlap increases storage and processing requirements.

## 5. What is a Vector Database?

A vector database is a database designed to store and search vector representations efficiently.

In RAG applications, it stores embeddings along with associated information such as:

- Original text chunks.
- Document identifiers.
- Source information.
- Metadata.

It allows applications to retrieve vectors that are similar to a query vector.

## 6. Why Use a Vector Database?

Vector databases help with:

- Semantic search.
- Similarity search.
- Large-scale retrieval.
- Metadata filtering.
- Efficient vector storage.
- Retrieval for RAG applications.

## 7. Important Vector Database Concepts

### Collection

A collection is a logical group of stored records or vectors.

### Embedding

The numerical vector representation of the content.

### Metadata

Additional information associated with a stored chunk.

Examples:
- Document name.
- Page number.
- Category.
- Upload date.
- Source URL.

### Similarity Search

Finds vectors that are close to the query vector according to a selected similarity method.

## 8. Chunk Size and Retrieval Quality

Chunk size affects how information is retrieved.

### Very Small Chunks

- May contain insufficient context.
- Can separate related information.

### Very Large Chunks

- May include irrelevant information.
- Can use more context-window capacity.
- May reduce retrieval precision.

The ideal chunk size depends on document structure, retrieval method, and application requirements.

## Key Takeaways

- Chunking divides large documents into smaller pieces.
- Fixed-size, recursive, and semantic chunking are common approaches.
- Overlap helps preserve context across chunks.
- Vector databases store embeddings and associated information.
- Metadata helps organize and filter retrieved information.
- Chunk size has an impact on retrieval quality.
