
# Day 2 – LLM Building Blocks and Model Providers

## 1. Building Blocks of an LLM Application

An LLM application consists of multiple components that work together to process user requests and generate responses.

Important building blocks include:

### 1. Model

The model is the trained system responsible for generating responses based on the provided input.

### 2. Prompt

A prompt is the instruction or input given to the model.

Example:

"Explain React hooks with a simple example."

The model processes the prompt and generates a response.

### 3. Tokenizer

A tokenizer converts text into smaller units called tokens.

These tokens are the units that an LLM processes.

### 4. Inference

Inference is the process of using a trained model to generate an output.

For example, when we ask a chatbot a question and it generates an answer, the model is performing inference.

### 5. API Client

An API client is the part of an application that communicates with an external LLM provider.

It sends requests and receives responses.

### 6. Response Handling

After receiving the model response, the application processes it and displays the result to the user.

## 2. What are LLM Providers?

LLM providers offer access to language models through APIs or other interfaces.

Different providers offer different models, capabilities, pricing, context limits, and features.

Examples:

### OpenAI

Provides models that can be used for:

- Text generation
- Reasoning
- Summarization
- Coding assistance
- Multimodal applications

### Google Gemini

Provides models that support tasks such as:

- Text generation
- Document understanding
- Image understanding
- Coding
- Multimodal processing

### Anthropic

Provides Claude models that are commonly used for:

- Complex reasoning
- Document analysis
- Coding
- Long-context tasks

### Ollama

Allows developers to run supported open models locally.

It is useful for local experimentation and development.

## 3. How to Choose an LLM Provider?

Before choosing a provider, consider:

- Model quality
- API pricing
- Response speed
- Context window size
- Supported capabilities
- Privacy requirements
- Reliability
- Ease of integration

The most popular provider is not necessarily the best choice for every application.

## 4. Basic LLM Application Architecture

A typical application follows this flow:

User
  ↓
Frontend
  ↓
Backend
  ↓
LLM API
  ↓
LLM Model
  ↓
Generated Response
  ↓
Backend
  ↓
Frontend
  ↓
User

## Key Takeaways

- An LLM application has multiple building blocks.
- A prompt provides instructions to the model.
- A tokenizer converts text into tokens.
- Inference means generating output using a trained model.
- Providers offer access to different LLMs.
- Provider selection depends on application requirements.
