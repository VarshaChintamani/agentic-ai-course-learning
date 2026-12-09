
# Day 22 – Embeddings and Semantic Search

## 1. What are Embeddings?

Embeddings are numerical representations of data.

In LLM applications, text embeddings convert words, sentences, or documents into vectors of numbers.

These vectors represent semantic information, allowing applications to compare the meaning of different pieces of text.

## 2. Why Do We Need Embeddings?

Computers cannot directly compare the meaning of two sentences in the same way humans do.

Embeddings help represent text in a numerical form that can be compared mathematically.

Example:

Sentence 1:
"I want to learn JavaScript."

Sentence 2:
"I am interested in studying JavaScript."

The wording is different, but the meaning is similar.

An embedding model may generate vectors that are close to each other for these sentences.

## 3. What is a Vector?

A vector is an ordered collection of numerical values.

An embedding model converts text into a vector.

Example (illustrative values only):

Text: "I love programming"

Vector: [0.21, 0.45, 0.73, 0.12]

Actual embeddings generally contain many more dimensions.

Each embedding model produces vectors with its own characteristics and dimensions.

## 4. What is Semantic Search?

Semantic search finds information based on meaning rather than only matching exact keywords.

Example:

Stored text:
"Employees can request time off through the leave portal."

User query:
"How do I apply for leave?"

A keyword search may not find a strong match if the exact words are different.

Semantic search can identify the relationship between the meanings of these sentences.

## 5. How Does Semantic Search Work?

1. Convert documents into embeddings.
2. Store the embeddings.
3. Convert the user's query into an embedding using a compatible model.
4. Compare the query vector with stored vectors.
5. Retrieve the most similar results.

## 6. Similarity Search

Similarity search measures how close two vectors are according to a mathematical similarity or distance method.

Common methods include:

### Cosine Similarity

Measures the angle between two vectors.

A higher cosine similarity generally indicates greater directional similarity.

### Euclidean Distance

Measures the straight-line distance between two vectors.

A smaller distance indicates that two vectors are closer.

### Dot Product

Measures the product of corresponding vector values and their sum.

It is commonly used in vector similarity calculations.

The best method depends on the embedding model and how its vectors are intended to be compared.

## 7. Embedding Models

Embedding models are designed to convert text or other data into vector representations.

When selecting an embedding model, consider:

- Embedding quality.
- Supported languages.
- Vector dimensions.
- Processing speed.
- Cost.
- Maximum input length.
- Compatibility with the retrieval system.

## 8. Embeddings in RAG

Embeddings are essential for semantic retrieval in many RAG systems.

The document chunks and user questions are converted into vectors.

The retriever compares these vectors to find relevant document chunks.

## Key Takeaways

- Embeddings represent data as numerical vectors.
- Text embeddings capture semantic information.
- Semantic search finds content based on meaning.
- Cosine similarity, Euclidean distance, and dot product are common comparison methods.
- Embeddings help RAG applications retrieve relevant information.
