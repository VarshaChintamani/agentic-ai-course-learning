
# Day 35 – Evaluation and Inference

## 1. What is Model Evaluation?

Model evaluation is the process of measuring how well a trained model performs.

It helps us understand whether the model is suitable for its intended task.

Evaluation can measure:
- Accuracy.
- Response quality.
- Relevance.
- Correctness.
- Instruction following.
- Safety.
- Efficiency.

## 2. Why is Evaluation Important?

A model may complete training successfully but still produce poor results.

Evaluation helps identify:
- Incorrect answers.
- Inconsistent responses.
- Overfitting.
- Poor generalization.
- Weak task performance.
- Unexpected behavior.

## 3. Training Loss and Evaluation Loss

### Training Loss

Measures the model's error on training data.

### Evaluation Loss

Measures the model's error on a separate evaluation dataset.

Both values help us understand model behavior.

If training loss decreases while evaluation loss increases, the model may be overfitting.

## 4. What is Inference?

Inference is the process of using a trained model to generate predictions or responses.

Example:

Input:
"What is machine learning?"

Output:
"Machine learning is a branch of AI that allows computers to learn patterns from data."

During ordinary inference, model parameters are not updated.

## 5. Training vs Inference

| Training | Inference |
|---|---|
| Learns from data | Uses learned parameters |
| Updates model weights | Normally does not update weights |
| Uses loss and optimization | Generates predictions or responses |
| Often more computationally expensive | Depends on model size and generation settings |

## 6. Common Evaluation Methods for LLMs

### Exact Match

Checks whether the predicted answer exactly matches the expected answer.

Useful for tasks with fixed answers.

### Accuracy

Measures the percentage of correct predictions.

### BLEU

Measures text similarity using overlapping n-grams.

Originally developed for machine translation evaluation.

### ROUGE

Measures overlap between generated text and reference text.

Commonly used for summarization evaluation.

### Perplexity

Measures how well a language model predicts a sequence of tokens.

Lower perplexity generally indicates better prediction of the evaluated text under the same evaluation setup.

However, perplexity alone does not guarantee better real-world answers.

## 7. Human Evaluation

Human evaluation involves people reviewing model outputs.

They can assess:
- Accuracy.
- Clarity.
- Relevance.
- Completeness.
- Helpfulness.
- Safety.

Human evaluation is especially useful when there is no single correct answer.

## 8. Automated Evaluation

Automated evaluation uses predefined metrics, test cases, or another model to assess outputs.

Advantages:
- Faster testing.
- Consistent evaluation procedures.
- Easier comparison across model versions.

Limitations:
- Metrics may not capture every aspect of quality.
- Automated judges can make mistakes.
- Results depend on the quality of evaluation data and criteria.

## 9. What is Benchmarking?

Benchmarking means comparing models using a defined set of tasks or datasets.

Example:

| Model | Task Accuracy |
|---|---:|
| Model A | 82% |
| Model B | 87% |
| Model C | 85% |

The results are meaningful only when models are tested under comparable conditions.

## 10. What is Generalization?

Generalization is a model's ability to perform well on new, unseen data.

A model that performs well only on training examples has not learned patterns that generalize effectively.

A separate test dataset helps measure generalization.

## 11. What is Overfitting During Fine-Tuning?

Overfitting occurs when a model becomes too specialized in the training examples.

Possible signs:
- Training loss keeps decreasing.
- Evaluation loss increases.
- Responses become repetitive.
- Performance on new examples becomes worse.

Possible ways to reduce overfitting:
- Improve dataset quality.
- Add more diverse examples.
- Reduce training epochs.
- Adjust learning rate.
- Use regularization techniques.
- Evaluate during training.

## 12. Model Inference Parameters

### Temperature

Controls randomness in token selection.

- Lower temperature generally produces more predictable outputs.
- Higher temperature generally produces more varied outputs.

### Top-k Sampling

Limits token selection to the top k candidate tokens.

### Top-p Sampling

Selects from the smallest set of candidate tokens whose cumulative probability reaches the chosen threshold.

### Max New Tokens

Controls the maximum number of new tokens generated.

These settings affect generation behavior, not the model's learned weights.

## 13. Model Deployment Considerations

Before deploying a fine-tuned model, consider:

- Model size.
- Memory requirements.
- Inference speed.
- Response quality.
- Hardware availability.
- API or serving requirements.
- Security and privacy.
- License restrictions.

## 14. Important Terms

| Term | Meaning |
|---|---|
| Evaluation | Measuring model performance |
| Inference | Generating predictions using a trained model |
| Training Loss | Error on training data |
| Evaluation Loss | Error on evaluation data |
| Exact Match | Exact comparison with expected output |
| BLEU | Text overlap metric |
| ROUGE | Text overlap metric |
| Perplexity | Measure of token prediction performance |
| Benchmark | Standardized evaluation task or dataset |
| Generalization | Performance on unseen data |
| Temperature | Controls generation randomness |
| Top-k | Sampling from top k candidate tokens |
| Top-p | Sampling using cumulative probability |

## 15. Key Takeaways

- Evaluation measures model performance.
- Training loss and evaluation loss provide different information.
- Inference uses learned model parameters to generate outputs.
- BLEU and ROUGE measure text overlap.
- Perplexity measures language-model prediction performance.
- Human evaluation helps assess answer quality.
- Benchmarking compares models under defined conditions.
- Generation parameters affect inference behavior.

## 16. Revision Questions

1. What is model evaluation?
2. What is the difference between training loss and evaluation loss?
3. What is inference?
4. What is the difference between training and inference?
5. What are BLEU and ROUGE?
6. What is perplexity?
7. What is benchmarking?
8. What is generalization?
9. What is overfitting?
10. What are temperature, top-k, and top-p?
