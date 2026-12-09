
# Day 19 – LLM Evaluation Metrics

## 1. What is LLM Evaluation?

LLM evaluation is the process of measuring how well a language model performs on a particular task.

It helps determine whether a model is accurate, useful, reliable, and suitable for an application.

Evaluation can involve automated metrics, human judgment, or a combination of both.

## 2. Why is Evaluation Important?

LLM outputs are not always correct.

A model may generate responses that are:

- Incorrect.
- Irrelevant.
- Incomplete.
- Repetitive.
- Misleading.
- Poorly formatted.

Evaluation helps identify these issues before deploying a model in a real application.

## 3. Important Evaluation Metrics

### Accuracy

Accuracy measures the percentage of correct predictions in tasks where answers can be clearly classified as correct or incorrect.

It is commonly used for classification tasks.

### Precision

Precision measures how many of the items predicted as positive are actually positive.

Formula:

Precision = True Positives / (True Positives + False Positives)

### Recall

Recall measures how many actual positive items were correctly identified.

Formula:

Recall = True Positives / (True Positives + False Negatives)

### F1 Score

F1 score combines precision and recall using their harmonic mean.

Formula:

F1 = 2 × (Precision × Recall) / (Precision + Recall)

It is useful when both precision and recall matter.

### BLEU

BLEU is a metric originally developed for evaluating machine translation.

It compares generated text with reference text using overlapping word sequences.

### ROUGE

ROUGE is a family of metrics commonly used for evaluating text summarization.

It measures overlap between generated text and reference text.

### Perplexity

Perplexity measures how well a language model predicts a sequence of tokens.

Lower perplexity generally indicates better predictive performance on the evaluated text, but it does not automatically mean better real-world answers.

## 4. Human Evaluation

Some aspects of LLM quality are difficult to measure using a single mathematical metric.

Human evaluation can assess:

- Relevance.
- Clarity.
- Helpfulness.
- Factual correctness.
- Completeness.
- Instruction following.

Human reviewers can compare multiple responses and judge which one is more useful.

## 5. LLM-as-a-Judge

LLM-as-a-Judge is an evaluation approach where one language model evaluates the output of another model.

The evaluating model may score responses based on criteria such as:

- Relevance.
- Accuracy.
- Clarity.
- Completeness.
- Instruction following.

However, the judging model can also make mistakes or show bias.

Its evaluations should be validated with human review and reliable test cases.

## 6. Choosing the Right Evaluation Metric

Different tasks require different metrics.

| Task | Possible Evaluation Methods |
|---|---|
| Text classification | Accuracy, precision, recall, F1 |
| Machine translation | BLEU and human evaluation |
| Text summarization | ROUGE and human evaluation |
| Language modeling | Perplexity |
| Question answering | Correctness, relevance, human evaluation |
| Chat applications | Helpfulness, relevance, factuality |

## 7. Evaluation Dataset

An evaluation dataset contains examples used to test a model.

A good evaluation dataset should:

- Represent the real application.
- Include different types of inputs.
- Contain reliable expected answers where applicable.
- Avoid unnecessary duplication.
- Be separate from training data when measuring generalization.

## Key Takeaways

- Evaluation measures model performance.
- Different tasks require different metrics.
- Accuracy, precision, recall, and F1 are useful for classification.
- BLEU and ROUGE compare generated text with reference text.
- Perplexity measures language-model prediction performance.
- Human evaluation is important for subjective response quality.
- LLM-as-a-Judge can help evaluate outputs but needs validation.
