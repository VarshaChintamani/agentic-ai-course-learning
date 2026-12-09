
# Day 3 – Base, Chat and Reasoning Models

Not all language models are trained or designed for the same purpose.

Some models are designed to continue text, while others are adapted to follow instructions or solve complex problems.

## 1. Base Models

A base model is a language model trained on large amounts of data.

It learns language patterns and commonly predicts the next token based on the previous tokens.

Example:

Input:
"The capital city of India is"

The model may continue with:
"New Delhi."

Base models are useful as foundations for further training and adaptation.

However, they may not always follow user instructions in the conversational way expected from an assistant.

## 2. Chat Models

Chat models are adapted to understand and respond to user instructions and conversations.

They are generally trained further using instruction-following and conversational examples.

Example:

User:
"Explain what JavaScript is."

Assistant:
"JavaScript is a programming language used to make websites interactive."

Chat models are commonly used for:

- Chatbots
- Customer support assistants
- AI applications
- Question-answering systems
- Coding assistants

## 3. Reasoning Models

Reasoning models are designed or trained to perform better on tasks that require multiple steps of problem-solving.

Examples of tasks include:

- Complex mathematical problems
- Logical reasoning
- Planning
- Multi-step analysis
- Complex coding problems

These models may take more time or computational resources for certain tasks.

## 4. Difference Between the Three

| Feature | Base Model | Chat Model | Reasoning Model |
|---|---|---|---|
| Main purpose | Learn language patterns | Follow instructions | Solve complex problems |
| Interaction | Text continuation | Conversational | Multi-step problem-solving |
| Training | Pretraining | Pretraining + adaptation | Reasoning-focused training or adaptation |
| Common use | Foundation for further training | Chatbots and assistants | Complex analysis and planning |

## 5. When Should We Use Each Model?

### Base Model

Use it when experimenting with model training or adapting a model for a specific task.

### Chat Model

Use it when building conversational applications or instruction-based systems.

### Reasoning Model

Use it when the task requires complex analysis, logical steps, or planning.

The best model depends on the actual use case. A reasoning model is not necessary for every simple application.

## Key Takeaways

- Base models learn general language patterns.
- Chat models are adapted to follow instructions.
- Reasoning models target more complex problem-solving.
- Model selection should depend on the application requirement.
