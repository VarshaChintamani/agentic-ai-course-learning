
# Day 13 – Tokenizers and Neural Network Fundamentals

## 1. What is a Tokenizer?

A tokenizer converts input text into smaller units called tokens.

Language models process token IDs rather than directly processing normal human-readable text.

A tokenizer is responsible for converting text into a representation that the model can understand.

## 2. How Does Tokenization Work?

A typical tokenization process:

1. Accepts text as input.
2. Splits the text into tokens based on its vocabulary and tokenization rules.
3. Converts each token into a numerical ID.
4. Passes the token IDs to the model.

For example:

Input:
"Learning artificial intelligence"

The tokenizer may divide this text into multiple tokens and convert them into numerical IDs.

The exact tokenization depends on the tokenizer used by the model.

## 3. Why Are Tokenizers Important?

Tokenizers are important because they affect:

- How text is represented.
- How many tokens a prompt uses.
- Context-window usage.
- Input and output processing.
- Model compatibility.

A model generally needs the tokenizer associated with its architecture or training setup.

## 4. What is a Neural Network?

A neural network is a machine-learning model inspired by the way biological neurons are connected.

It consists of interconnected units called neurons that process information.

Neural networks learn patterns from training data by adjusting numerical parameters.

## 5. Basic Components of a Neural Network

### Input Layer

Receives the input data.

### Hidden Layers

Process the input and learn patterns through mathematical operations.

### Output Layer

Produces the final prediction or result.

## 6. What are Weights and Biases?

Weights and biases are learnable parameters in a neural network.

### Weights

Weights determine how strongly different inputs influence a neuron's output.

### Biases

Biases provide an additional adjustable value that helps the network learn more flexible patterns.

During training, weights and biases are updated to improve predictions.

## 7. How Does a Neural Network Learn?

A simplified training process:

1. Provide training data.
2. The network produces a prediction.
3. Calculate the error using a loss function.
4. Use backpropagation to calculate gradients.
5. Update weights and biases using an optimization algorithm.
6. Repeat the process over training data.

## 8. Relationship Between Neural Networks and LLMs

LLMs are built using neural-network architectures.

Modern LLMs commonly use Transformer architectures, which include attention mechanisms and other neural-network components.

Understanding basic neural-network concepts helps explain how language models learn and generate responses.

## Key Takeaways

- Tokenizers convert text into tokens and numerical IDs.
- Different models may use different tokenizers.
- Neural networks learn patterns from data.
- Weights and biases are learnable parameters.
- Training uses loss, backpropagation, and optimization to update parameters.
- Transformer-based LLMs are built using neural-network components.
