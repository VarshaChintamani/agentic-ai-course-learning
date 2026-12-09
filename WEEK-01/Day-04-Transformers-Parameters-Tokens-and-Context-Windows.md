
# Day 4 – Transformers, Parameters, Tokens and Context Windows

## 1. What is a Transformer?

A Transformer is a neural-network architecture used by many modern language models.

It uses an attention mechanism to understand relationships between different tokens in a sequence.

This helps the model use surrounding context while generating the next token.

Transformers are an important foundation of modern LLMs.

## 2. What are Parameters?

Parameters are numerical values learned by a model during training.

They help the model represent patterns and relationships found in the training data.

During training, these values are adjusted to improve the model's predictions.

A model with more parameters is not automatically better for every task.

Model architecture, training data, training methods, and evaluation also matter.

## 3. What are Tokens?

Tokens are the smaller units of text that an LLM processes.

A token can represent:

- A complete word
- Part of a word
- Punctuation
- A number
- A symbol

Example:

Sentence:
"Artificial Intelligence is interesting."

The tokenizer converts the sentence into tokens.

Tokenization does not always split text based on spaces. Different models can use different tokenization methods.

## 4. What is a Context Window?

A context window is the amount of tokenized information a model can process in a request.

It can include:

- System instructions
- User messages
- Previous conversation messages
- Retrieved documents
- Other supplied context
- Generated output within the model's limits

A larger context window allows the model to receive more information.

However, a larger context window does not guarantee that the model will correctly use every detail.

## 5. What is Temperature?

Temperature is a generation setting that influences how predictable or varied the model's output is.

### Low Temperature

- Generally produces more predictable responses.
- Useful for structured or consistent outputs.

### High Temperature

- Can produce more varied responses.
- May be useful for creative tasks.

Temperature does not guarantee correctness or creativity.

## 6. Important Differences

| Concept | Meaning |
|---|---|
| Transformer | Neural-network architecture |
| Parameters | Learned numerical values |
| Tokens | Units of text processed by the model |
| Context Window | Amount of tokenized information a model can consider |
| Temperature | Generation setting that influences output variation |

## Key Takeaways

- Transformers use attention mechanisms to process relationships between tokens.
- Parameters are learned during training.
- Tokens are the units processed by an LLM.
- Context windows determine how much information can be considered in a request.
- Temperature influences output variation.
