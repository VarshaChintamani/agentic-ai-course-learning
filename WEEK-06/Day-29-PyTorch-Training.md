
# Day 29 – PyTorch Training

## 1. What is PyTorch?

PyTorch is an open-source deep learning framework.

It is used to:
- Build neural networks.
- Train deep learning models.
- Perform tensor operations.
- Calculate gradients.
- Develop and experiment with AI models.

PyTorch is widely used in research and AI development.

## 2. What is a Tensor?

A tensor is a data structure used to represent numerical information.

It is similar to:
- Scalar: Single number.
- Vector: One-dimensional data.
- Matrix: Two-dimensional data.
- Higher-dimensional array: Data with three or more dimensions.

Examples:

Scalar:
5

Vector:
[1, 2, 3]

Matrix:
[[1, 2], [3, 4]]

Tensors are the basic data structures used by PyTorch.

## 3. Why Do We Need Tensors?

Tensors allow models to process numerical data efficiently.

They support:
- Mathematical operations.
- Matrix multiplication.
- Automatic differentiation.
- CPU computation.
- GPU acceleration when supported hardware is available.

## 4. What is Automatic Differentiation?

Automatic differentiation calculates derivatives of mathematical operations.

PyTorch uses this functionality to calculate gradients during model training.

The main feature is called Autograd.

## 5. What is Autograd?

Autograd is PyTorch's automatic differentiation system.

It tracks operations performed on tensors and calculates gradients when requested.

These gradients are used to update model parameters.

## 6. Building a Neural Network with PyTorch

PyTorch provides the `torch.nn` module to build neural networks.

Important components:

### nn.Module

Base class used to create custom neural network models.

### nn.Linear

Creates a fully connected linear layer.

### nn.ReLU

Applies the ReLU activation function.

### nn.Sigmoid

Applies the sigmoid activation function.

## 7. Training Components

A typical PyTorch training workflow uses:

### Model

The neural network that makes predictions.

### Loss Function

Measures the difference between predictions and expected outputs.

### Optimizer

Updates model parameters using calculated gradients.

Common optimizers:
- SGD
- Adam
- AdamW

### Training Loop

Repeats the learning process over the dataset.

## 8. Basic PyTorch Training Workflow

1. Prepare the dataset.
2. Convert data into tensors.
3. Create the neural network.
4. Select a loss function.
5. Select an optimizer.
6. Perform forward propagation.
7. Calculate the loss.
8. Clear old gradients.
9. Perform backpropagation.
10. Update model parameters.
11. Repeat for multiple epochs.

## 9. Important Training Terms

### Epoch

One complete pass through the training dataset.

### Batch

A smaller group of training examples processed together.

### Batch Size

Number of examples processed in one batch.

### Iteration

One update step using a batch of data in a typical training loop.

### Optimizer

Algorithm responsible for updating model parameters.

## 10. What is GPU Training?

A GPU can perform many numerical operations in parallel.

Deep learning models often benefit from GPU acceleration.

PyTorch supports:
- CPU
- CUDA-compatible NVIDIA GPUs
- Other supported hardware backends

Google Colab can provide access to GPU resources depending on availability and account limits.

## 11. Training vs Inference

### Training

The model learns from data by updating its parameters.

### Inference

The trained model makes predictions using its learned parameters.

Inference does not normally update model weights.

## 12. PyTorch in LLM Development

PyTorch is widely used in LLM development.

It supports:
- Transformer architectures.
- Model training.
- Fine-tuning.
- Gradient calculations.
- GPU-based computation.

Libraries such as Hugging Face Transformers provide higher-level tools built on frameworks including PyTorch.

## 13. Important Terms

| Term | Meaning |
|---|---|
| PyTorch | Deep learning framework |
| Tensor | Numerical data structure |
| Autograd | Automatic gradient calculation |
| nn.Module | Base class for neural networks |
| Loss Function | Measures prediction error |
| Optimizer | Updates model parameters |
| Epoch | One pass through training data |
| Batch | Group of training examples |
| Inference | Using a trained model for predictions |

## 14. Key Takeaways

- PyTorch is used to build and train deep learning models.
- Tensors are its fundamental data structures.
- Autograd calculates gradients automatically.
- Loss functions measure model errors.
- Optimizers update model parameters.
- Training involves repeated forward and backward passes.
- GPUs can accelerate many deep learning workloads.

## 15. Revision Questions

1. What is PyTorch?
2. What is a tensor?
3. What is Autograd?
4. What is the purpose of nn.Module?
5. What is an optimizer?
6. What is an epoch?
7. What is batch size?
8. What is the difference between training and inference?
