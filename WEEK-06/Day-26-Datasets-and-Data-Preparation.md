
# Day 26 – Datasets and Data Preparation

## 1. What is a Dataset?

A dataset is a collection of information used to train, validate, or test a machine learning model.

A dataset can contain:
- Text
- Images
- Audio
- Video
- Numerical values
- Structured records

Example:

| Text | Label |
|---|---|
| I love this product | Positive |
| This product is terrible | Negative |
| The delivery was good | Positive |

Here:
- Text is the input.
- Label is the expected output.

## 2. Types of Datasets

### Structured Data
Information arranged in rows and columns.

Examples:
- CSV files
- Excel files
- SQL tables

### Unstructured Data
Information that does not follow a fixed table structure.

Examples:
- PDF documents
- Images
- Audio recordings
- Videos
- Text documents

### Semi-Structured Data
Information that has some organization but does not follow a strict table format.

Examples:
- JSON
- XML
- HTML

## 3. Training, Validation and Test Datasets

A dataset is commonly divided into three parts.

### Training Dataset
Used to teach the model.

The model learns patterns from this data.

### Validation Dataset
Used during model development to evaluate performance and adjust settings.

### Test Dataset
Used to evaluate the final model on data it has not used during training or model selection.

Example split:

| Dataset | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

These percentages are examples, not fixed rules.

## 4. Data Cleaning

Raw data may contain errors and inconsistencies.

Data cleaning helps improve data quality.

Common tasks:

- Remove duplicate records.
- Handle missing values.
- Correct inconsistent formats.
- Remove irrelevant information.
- Fix incorrect labels.
- Normalize text when appropriate.

Example:

Original:
- "GOOD PRODUCT"
- "good product"
- " Good Product "

After normalization:
- "good product"

Text normalization should be chosen carefully because capitalization and formatting can sometimes carry meaning.

## 5. Data Preprocessing

Preprocessing converts raw data into a format that a model can use.

For text:
- Remove unnecessary whitespace.
- Normalize text when appropriate.
- Tokenize text.
- Convert text into numerical representations.

For numerical data:
- Handle missing values.
- Scale numerical features when needed.
- Convert categorical values into numerical representations.

## 6. Data Leakage

Data leakage happens when information from outside the training process improperly influences model training or evaluation.

Example:

If information from the test dataset is used while preparing the training data, the final evaluation may become misleading.

Important practices:
- Split the dataset before fitting preprocessing transformations.
- Learn preprocessing parameters from training data only.
- Keep the test dataset separate until final evaluation.

## 7. What is a Label?

A label is the expected answer associated with a training example.

Examples:
- Email → Spam or Not Spam
- Review → Positive or Negative
- Image → Cat or Dog

Labels are especially important in supervised learning.

## 8. What is Data Annotation?

Data annotation means adding useful labels or descriptions to raw data.

Examples:
- Marking objects in images.
- Identifying named entities in text.
- Classifying customer reviews.
- Transcribing audio recordings.

High-quality annotation is important because models learn from the examples provided.

## 9. Datasets in LLM Applications

LLM datasets can contain:

- Instruction and response pairs.
- Question and answer pairs.
- Conversation messages.
- Text completion examples.
- Preference comparisons.

Example instruction dataset:

| Instruction | Response |
|---|---|
| Explain RAG | RAG retrieves relevant information before generating an answer. |
| What is an embedding? | An embedding is a numerical representation of information. |

## 10. Important Terms

| Term | Meaning |
|---|---|
| Dataset | Collection of examples |
| Feature | Input information used by a model |
| Label | Expected output |
| Training | Learning from examples |
| Validation | Checking performance during development |
| Testing | Final evaluation |
| Annotation | Adding labels to data |
| Data leakage | Improper use of information outside the training process |

## 11. Key Takeaways

- Data quality affects model quality.
- Training, validation and test datasets have different purposes.
- Data cleaning removes errors and inconsistencies.
- Preprocessing prepares data for models.
- Data leakage can produce misleading evaluation results.
- LLM fine-tuning requires carefully prepared examples.

## 12. Revision Questions

1. What is a dataset?
2. What is the difference between structured and unstructured data?
3. Why do we split datasets?
4. What is data leakage?
5. What is data annotation?
6. What is the difference between a feature and a label?
7. What kind of data is used for LLM fine-tuning?
