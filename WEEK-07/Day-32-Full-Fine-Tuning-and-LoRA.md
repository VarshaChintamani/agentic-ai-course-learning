
# Day 32 – Full Fine-Tuning and LoRA

## 1. What is Full Fine-Tuning?

Full fine-tuning is a process where all or nearly all model parameters are updated using a task-specific dataset.

It starts with a pretrained model and trains it further for a particular task.

Example:

A general-purpose LLM is fine-tuned using medical-domain question-and-answer examples.

The goal is to adapt the model to the required task.

## 2. How Full Fine-Tuning Works

Basic workflow:

1. Load a pretrained model.
2. Prepare a training dataset.
3. Tokenize the dataset.
4. Configure the training process.
5. Calculate the training loss.
6. Perform backpropagation.
7. Update model parameters.
8. Evaluate the fine-tuned model.

The process updates the model's existing parameters.

## 3. Challenges of Full Fine-Tuning

Full fine-tuning can require significant resources.

Common challenges:

- High GPU memory requirements.
- High computational cost.
- Longer training time.
- Large checkpoint storage.
- Risk of overfitting.
- Possible loss of some previously learned capabilities.

The exact requirements depend on the model, dataset, sequence length, and training configuration.

## 4. What is Parameter-Efficient Fine-Tuning?

Parameter-Efficient Fine-Tuning (PEFT) adapts a pretrained model while updating only a small number of parameters.

Instead of updating the entire model, PEFT methods introduce or select a smaller set of trainable parameters.

Advantages:
- Lower memory requirements.
- Reduced training cost.
- Smaller adapter checkpoints.
- Easier experimentation.
- Ability to maintain the original base model.

## 5. What is LoRA?

LoRA stands for Low-Rank Adaptation.

It is a parameter-efficient fine-tuning technique.

Instead of directly updating the original weight matrix, LoRA adds small trainable matrices to selected model layers.

The original weights are generally kept frozen during LoRA training.

## 6. How LoRA Works

Imagine a large weight matrix in a neural network.

Full fine-tuning updates the original matrix.

LoRA represents the weight update using two smaller matrices.

Simplified formula:

W' = W + ΔW

Where:

- W = Original pretrained weight matrix.
- ΔW = Learned weight update.
- W' = Adapted weight matrix.

LoRA represents the update as:

ΔW = B × A

The matrices A and B have a smaller intermediate dimension called rank.

This reduces the number of trainable parameters.

## 7. What is LoRA Rank?

Rank controls the size of the low-rank matrices used by LoRA.

Common example values:
- 4
- 8
- 16
- 32
- 64

A higher rank can increase adaptation capacity, but it also increases the number of trainable parameters.

The best rank depends on the model and task.

## 8. Important LoRA Parameters

### Rank (r)

Controls the dimension of the low-rank update.

### Alpha (α)

A scaling parameter that controls the contribution of the LoRA update.

### Dropout

Helps reduce overfitting by randomly dropping some activations during training.

### Target Modules

Specifies which model layers or projections receive LoRA adapters.

Common transformer targets include attention projections such as:
- Query
- Key
- Value
- Output

Exact target names depend on the model architecture.

## 9. Full Fine-Tuning vs LoRA

| Full Fine-Tuning | LoRA |
|---|---|
| Updates all or most model parameters | Updates small adapter parameters |
| Higher memory requirements | Lower memory requirements |
| Larger trained model checkpoints | Smaller adapter checkpoints |
| More expensive in many cases | More resource-efficient |
| Directly changes base weights | Usually keeps base weights frozen |

## 10. What is an Adapter?

An adapter is a small set of additional trainable parameters used to adapt a pretrained model.

With LoRA, adapter weights can be saved separately from the base model.

This makes it possible to use different adapters with the same base model, subject to compatibility.

## 11. When Should We Use LoRA?

LoRA is useful when:
- GPU memory is limited.
- We want to experiment with fine-tuning.
- We need task-specific model behavior.
- We want smaller training outputs.
- We want to maintain a reusable base model.

## 12. Important Terms

| Term | Meaning |
|---|---|
| Full Fine-Tuning | Updating all or most model parameters |
| PEFT | Parameter-Efficient Fine-Tuning |
| LoRA | Low-Rank Adaptation |
| Adapter | Small set of trainable parameters |
| Rank | Dimension of the low-rank update |
| Alpha | Scaling parameter |
| Target Modules | Layers selected for adaptation |
| Frozen Weights | Parameters that are not updated during training |

## 13. Key Takeaways

- Full fine-tuning updates all or most model parameters.
- It can require substantial computational resources.
- PEFT reduces the number of trainable parameters.
- LoRA adds small trainable low-rank matrices.
- LoRA commonly keeps original model weights frozen.
- Rank and alpha are important LoRA configuration parameters.
- Adapters can be saved separately from base model weights.

## 14. Revision Questions

1. What is full fine-tuning?
2. What is PEFT?
3. What does LoRA stand for?
4. How does LoRA reduce trainable parameters?
5. What is LoRA rank?
6. What is LoRA alpha?
7. What are target modules?
8. What is the difference between full fine-tuning and LoRA?
