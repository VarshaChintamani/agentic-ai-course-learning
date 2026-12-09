
# Day 9 – Tool Calling and Assistants

## 1. What is Tool Calling?

Tool calling is a capability that allows an LLM to request the execution of an external function or tool.

Instead of only generating text, the model can identify when an external operation is needed.

For example, if a user asks:

"What is the weather in Hyderabad?"

A model with access to a weather tool can request the application to call a weather API.

The application executes the tool and provides the result back to the model.

## 2. Why is Tool Calling Needed?

An LLM cannot automatically access every external service or perform every real-world operation.

Tools help extend its capabilities.

Examples:

- Fetching weather information.
- Searching the web.
- Performing calculations.
- Querying a database.
- Retrieving application records.
- Sending notifications through an authorized service.

## 3. How Tool Calling Works

A typical tool-calling workflow:

1. User sends a request.
2. Application sends the request and available tool definitions to the LLM.
3. The model determines whether a tool is needed.
4. The model returns a tool call with the required arguments.
5. The application validates the request.
6. The application executes the corresponding function.
7. The tool result is sent back to the model.
8. The model generates a response using the result.

Important: The model generally requests a tool call. The application is responsible for executing it.

## 4. What is a Tool Definition?

A tool definition describes what a tool does and what information it needs.

It commonly includes:

- Tool name.
- Tool description.
- Input parameter names.
- Parameter types.
- Required parameters.

Clear tool descriptions help the model select the appropriate tool.

## 5. What are AI Assistants?

An AI assistant is an application or system designed to help users complete tasks through natural-language interaction.

An assistant may use:

- An LLM.
- Instructions.
- Conversation history.
- External tools.
- Retrieved information.
- Structured outputs.

For example, a travel assistant might help users search destinations, compare options, and organize an itinerary using external services.

## 6. Tool Calling vs Normal Text Generation

| Normal Text Generation | Tool Calling |
|---|---|
| Model generates a text response | Model can request an external function |
| Works with the information in its context | Can use external application capabilities |
| Does not automatically execute functions | Application executes requested tools |
| Useful for explanations and summaries | Useful for actions and external data |

## 7. Important Security Considerations

Tool calling introduces additional responsibilities.

Applications should:

- Validate tool arguments.
- Check user permissions.
- Restrict access to sensitive operations.
- Avoid executing untrusted instructions.
- Handle tool errors.
- Require confirmation for important actions when appropriate.

Never assume that a tool request from an LLM is automatically safe.

## Key Takeaways

- Tool calling connects LLMs with external functions.
- The model can request a tool based on the user's question.
- The application executes the requested function.
- Tool results can be sent back to the model.
- AI assistants combine models, instructions, context, and tools.
- Tool execution must include validation and security checks.
