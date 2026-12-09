
# Day 1 – LLM Setup, Ollama and API Fundamentals

## 1. What is an LLM?

LLM stands for Large Language Model.

An LLM is a machine-learning model trained on a very large collection of text data. It learns patterns in language and uses those patterns to understand prompts and generate responses.

LLMs can perform tasks such as:

- Answering questions
- Generating text
- Summarizing documents
- Translating languages
- Writing and explaining code
- Extracting information from text

An LLM does not simply search a database for a ready-made answer. It generates responses based on patterns learned during training and the context provided in the current request.

## 2. What is Ollama?

Ollama is a tool that allows developers to download and run supported LLMs locally on their computers.

Instead of sending every prompt to an external cloud provider, we can experiment with a model running on our own machine.

### Why use Ollama?

- Run models locally.
- Experiment without depending entirely on cloud APIs.
- Learn how model inference works.
- Keep prompts and data on the local machine.
- Explore different open models.

### Important considerations

Running a model locally requires sufficient system resources.

Larger models generally need more RAM, memory bandwidth, and processing power.

## 3. What is an API?

API stands for Application Programming Interface.

An API allows two software applications to communicate with each other.

For example:

1. A user enters a question in a React application.
2. The application sends the question to a backend.
3. The backend sends a request to an LLM provider using its API.
4. The provider processes the request.
5. The model generates a response.
6. The backend returns the response to the frontend.

## 4. How does an LLM API work?

A typical API request contains:

- Model name
- User prompt or messages
- Optional generation settings
- Authentication details

The API provider processes the request and returns the generated response, commonly in a structured format such as JSON.

## 5. Local Models vs Cloud Models

| Local Models | Cloud Models |
|---|---|
| Run on your computer | Run on provider infrastructure |
| Need local system resources | Need internet connectivity |
| More control over local data | Data is sent to the provider |
| Model setup and maintenance are your responsibility | Provider manages infrastructure |
| No per-request provider API charge, but hardware has a cost | May involve API usage charges |

## Key Takeaways

- LLM means Large Language Model.
- Ollama helps run supported models locally.
- An API connects an application with an LLM provider.
- LLMs generate responses using learned patterns and supplied context.
- Local and cloud models have different advantages and limitations.
