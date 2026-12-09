
# Day 30 – Supervised Fine-Tuning (SFT)

## 1. What is Fine-Tuning?

Fine-tuning is the process of taking an already trained model and training it further on a specific dataset.

The goal is to adapt the model to a particular task, domain, or response style.

Example:

A general LLM can answer questions about many subjects.

After fine-tuning on carefully prepared legal-domain examples, it may become better at following legal-domain instructions.

Fine-tuning does not automatically guarantee factual correctness or professional expertise.

## 2. What is Supervised Fine-Tuning?

Supervised Fine-Tuning (SFT) is a fine-tuning method where a model learns from labeled examples.

Each training example contains:
- An input or instruction.
- An expected response.

Example:

Instruction:
Explain what an API is.

Expected response:
An API is a way for software applications to communicate with each other.

The model learns to generate responses similar to the provided examples.

## 3. Pretraining vs Fine-Tuning

### Pretraining

The model learns general language patterns from a very large dataset.

It learns:
- Language structure.
- Word relationships.
- General knowledge patterns.
- Text generation patterns.

### Fine-Tuning

The model is trained further using a more focused dataset.

It learns to:
- Follow specific instructions.
- Adopt a desired response format.
- Perform specialized tasks.
- Follow domain-specific examples.

| Pretraining | Fine-Tuning |
|---|---|
| Broad training data | Focused training data |
| Learns general patterns | Adapts existing capabilities |
| Usually computationally expensive | Often less expensive than pretraining |
| Creates the initial model | Starts from an existing model |

## 4. How SFT Works

Basic workflow:

1. Select a pretrained model.
2. Prepare a supervised dataset.
3. Format examples into the expected training structure.
4. Tokenize the dataset.
5. Configure training parameters.
6. Train the model.
7. Evaluate the fine-tuned model.
8. Save and use the model.

## 5. SFT Dataset Format

A common format is instruction-response data.

Example:

```json
{
  "instruction": "Explain machine learning",
  "input": "",
  "output": "Machine learning allows computers to learn patterns from data."
}
```

Another common format uses chat messages:

```json
{
  "messages": [
    {
      "role": "user",
      "content": "What is RAG?"
    },
    {
      "role": "assistant",
      "content": "RAG retrieves relevant information before generating an answer."
    }
  ]
}
```

The exact format depends on the model and training library.

## 6. What is Tokenization in SFT?

Before training, text is converted into tokens.

The tokenizer converts the text into numerical token IDs that the model can process.

Example:

Text:
"Machine learning is useful."

The tokenizer converts it into a sequence of token IDs.

The model trains using these numerical representations rather than raw text characters.

## 7. What is a Training Objective?

During SFT, the model is trained to predict the expected next tokens in the response.

The training process compares predicted tokens with the expected tokens and calculates a loss.

The optimizer updates model parameters to reduce this loss.

## 8. What is Teacher Forcing?

Teacher forcing is a training approach where the model receives the correct previous tokens as context when learning to predict the next token.

It helps the model learn from the expected sequence during training.

## 9. Full Fine-Tuning vs Parameter-Efficient Fine-Tuning

### Full Fine-Tuning

Updates all or most of the model's parameters.

Advantages:
- Can adapt the entire model.
- Provides flexibility for specialized training.

Limitations:
- Requires more memory.
- Can be computationally expensive.
- Often requires more storage.

### Parameter-Efficient Fine-Tuning (PEFT)

Updates a smaller set of additional or selected parameters rather than the entire model.

Advantages:
- Reduces trainable parameters.
- Can reduce memory requirements.
- Makes adaptation more accessible.

Examples:
- LoRA
- QLoRA

These methods will be covered in Week 7.

## 10. When Should We Use SFT?

SFT can be useful when we want a model to:
- Follow a particular instruction format.
- Generate structured responses.
- Follow a consistent writing style.
- Perform a focused task.
- Learn from high-quality domain examples.

Fine-tuning is not always necessary.

For frequently changing knowledge or information stored in external documents, RAG may be a better approach.

## 11. RAG vs Fine-Tuning

| RAG | Fine-Tuning |
|---|---|
| Retrieves external information | Updates model parameters |
| Uses a knowledge source at inference time | Learns from training examples |
| Useful for changing information | Useful for behavior and task adaptation |
| Does not require retraining the base model for every document update | Requires a training process to change learned behavior |

RAG and fine-tuning can also be used together.

## 12. Common Challenges in SFT

- Poor-quality training examples.
- Incorrect or inconsistent responses.
- Too little training data.
- Overfitting.
- High computational requirements.
- Incorrect formatting.
- Poor evaluation strategy.

A good dataset is often more valuable than simply increasing the number of training examples.

## 13. Important Terms

| Term | Meaning |
|---|---|
| Fine-Tuning | Further training an existing model |
| SFT | Training with labeled examples |
| Pretrained Model | Model trained before fine-tuning |
| Instruction Dataset | Collection of instructions and expected responses |
| Tokenization | Converting text into token IDs |
| Teacher Forcing | Using correct previous tokens during training |
| Full Fine-Tuning | Updating all or most model parameters |
| PEFT | Updating a smaller set of parameters |
| LoRA | Parameter-efficient fine-tuning technique |
| QLoRA | Quantization-based approach to parameter-efficient fine-tuning |

## 14. Key Takeaways

- Fine-tuning adapts an existing pretrained model.
- SFT uses instruction-response examples.
- Training data quality is very important.
- Text is tokenized before model training.
- The model learns to predict expected response tokens.
- Full fine-tuning updates all or most model parameters.
- PEFT reduces the number of trainable parameters.
- LoRA and QLoRA are important PEFT techniques.

## 15. Revision Questions

1. What is fine-tuning?
2. What is Supervised Fine-Tuning?
3. What is the difference between pretraining and fine-tuning?
4. What does an SFT dataset contain?
5. Why is tokenization required?
6. What is teacher forcing?
7. What is the difference between full fine-tuning and PEFT?
8. What is the difference between RAG and fine-tuning?
9. What are LoRA and QLoRA?
