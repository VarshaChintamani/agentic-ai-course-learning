
# Day 8 – Chat Applications, Prompting and Introduction to RAG

## 1. What is a Chat Application?

A chat application allows users to interact with an AI model through messages.

Unlike a basic text-generation application, a chat application can maintain conversation history.

Example:

User: What is React?

Assistant: React is a JavaScript library for building user interfaces.

User: What are hooks?

Assistant: Hooks are functions that allow React components to use features such as state and effects.

The second question depends on the previous conversation for context.

## 2. What is Prompting?

Prompting is the process of giving instructions or information to an LLM to get the required output.

The quality and clarity of a prompt can influence the response.

### Example of a Basic Prompt

"Explain databases."

This prompt is broad and does not specify the expected level of detail.

### Example of a Better Prompt

"Explain relational databases in simple language. Include one practical example and compare them with non-relational databases."

The second prompt provides more specific instructions.

## 3. Important Prompting Techniques

### Clear Instructions

Tell the model exactly what you want it to do.

### Provide Context

Give relevant background information before asking the question.

### Specify the Output Format

Ask for a table, bullet points, JSON, or a step-by-step explanation when required.

### Add Constraints

Specify limitations such as word count, language, tone, or technical level.

### Give Examples

Providing examples can help the model understand the expected output.

## 4. What is RAG?

RAG stands for Retrieval-Augmented Generation.

RAG is a technique that combines information retrieval with language generation.

It allows an LLM application to retrieve relevant information from external data sources and use that information when generating an answer.

This is useful when an application needs to answer questions using specific documents or knowledge that may not be available in the model's training data.

## 5. Why Do We Need RAG?

An LLM may not know:

- Information from newly created documents.
- Private company information.
- Internal project documentation.
- Recently updated product information.
- Content from a user's uploaded files.

RAG helps applications provide relevant external information to the model.

## 6. Basic RAG Workflow

1. Collect documents or other source data.
2. Split the documents into smaller chunks.
3. Convert the chunks into embeddings.
4. Store the embeddings in a searchable database.
5. Receive a user question.
6. Convert the question into an embedding.
7. Retrieve relevant document chunks.
8. Provide the retrieved information to the LLM.
9. Generate an answer using the retrieved context.

## 7. Prompting vs RAG

| Prompting | RAG |
|---|---|
| Provides instructions and context directly in a prompt | Retrieves relevant external information |
| Helps guide model behaviour | Helps provide relevant knowledge |
| Can work without a retrieval system | Requires a retrieval process and knowledge source |
| Useful for many general tasks | Useful for document-based question answering |

Prompting and RAG can also be used together.

## Key Takeaways

- Chat applications maintain conversations using message history.
- Prompting means providing instructions to an LLM.
- Clear prompts generally produce more useful responses.
- RAG combines retrieval with generation.
- RAG helps LLM applications use external or private information.
