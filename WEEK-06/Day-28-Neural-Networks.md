
# Day 28 – Neural Networks

## 1. What is a Neural Network?

A Neural Network is a machine learning model inspired by the way biological neurons are connected.

It learns patterns by processing information through connected layers of artificial neurons.

Neural networks are the foundation of Deep Learning.

They are used in:
- Image recognition.
- Speech recognition.
- Natural Language Processing.
- Generative AI.
- Large Language Models.

## 2. Structure of a Neural Network

A basic neural network contains three types of layers.

### Input Layer

Receives the input data.

Example:
- Age
- Salary
- Experience

### Hidden Layers

Process the information and learn patterns.

A network can contain one or multiple hidden layers.

### Output Layer

Produces the final prediction.

Example:
- Spam or Not Spam.
- Predicted house price.
- Positive or Negative sentiment.

## 3. What is a Neuron?

A neuron receives inputs, multiplies them by weights, adds a bias, and applies an activation function.

A simplified formula:

z = (w1 × x1) + (w2 × x2) + b

Where:
- x = Input
- w = Weight
- b = Bias
- z = Weighted sum

The activation function transforms this value.

## 4. Weights and Biases

### Weights

Weights determine how strongly an input affects the output.

During training, the model adjusts weights to improve predictions.

### Bias

Bias is an additional learnable value that helps shift the neuron's output.

Both weights and biases are learned during training.

## 5. Activation Functions

Activation functions help neural networks learn non-linear relationships.

Common activation functions:

### ReLU

Rectified Linear Unit.

ReLU(x) = max(0, x)

Negative values become zero, while positive values remain unchanged.

### Sigmoid

Converts values into a range between 0 and 1.

Often used for binary classification outputs.

### Softmax

Converts a set of values into probabilities that sum to 1.

Commonly used for multi-class classification.

### Tanh

Converts values into a range between -1 and 1.

## 6. What is Forward Propagation?

Forward propagation is the process of passing input data through the network to generate a prediction.

Basic flow:

Input → Hidden Layers → Output

The model uses its current weights and biases to calculate the output.

## 7. What is a Loss Function?

A loss function measures how far the model's prediction is from the expected answer.

Example:

Expected output: 1

Predicted output: 0.2

The loss function calculates the prediction error.

Common loss functions:
- Mean Squared Error (MSE)
- Binary Cross-Entropy
- Categorical Cross-Entropy

The training process aims to reduce the loss.

## 8. What is Backpropagation?

Backpropagation calculates how much each model parameter contributes to the prediction error.

It uses gradients to determine how weights and biases should change.

Basic training process:

1. Send input through the network.
2. Generate a prediction.
3. Calculate the loss.
4. Calculate gradients using backpropagation.
5. Update model parameters.
6. Repeat.

## 9. What is Gradient Descent?

Gradient Descent is an optimization method used to minimize the loss function.

It updates model parameters in the direction that reduces the loss.

The learning rate controls the size of each update.

### Learning Rate

A learning rate that is too high may cause unstable training.

A learning rate that is too low may make training very slow.

## 10. What is Deep Learning?

Deep Learning uses neural networks with multiple layers.

The word "deep" refers to the presence of multiple layers.

Deep learning is used in:
- LLMs.
- Image generation.
- Speech recognition.
- Autonomous systems.

## 11. How Neural Networks Connect to Transformers

Transformers are deep learning architectures used in modern LLMs.

They contain neural network components such as:
- Embedding layers.
- Attention mechanisms.
- Feed-forward networks.
- Normalization layers.

Understanding neural networks helps explain how transformer models learn.

## 12. Important Terms

| Term | Meaning |
|---|---|
| Neural Network | Model made of connected artificial neurons |
| Neuron | Basic processing unit |
| Weight | Learnable parameter |
| Bias | Additional learnable parameter |
| Activation Function | Introduces non-linearity |
| Forward Propagation | Producing predictions |
| Loss Function | Measures prediction error |
| Backpropagation | Calculates gradients |
| Gradient Descent | Updates parameters to reduce loss |
| Learning Rate | Controls update size |

## 13. Key Takeaways

- Neural networks are the foundation of deep learning.
- A network contains input, hidden, and output layers.
- Weights and biases are learned during training.
- Activation functions introduce non-linearity.
- Forward propagation generates predictions.
- Backpropagation calculates gradients.
- Gradient descent updates model parameters.

## 14. Revision Questions

1. What is a neural network?
2. What are the three main types of layers?
3. What are weights and biases?
4. Why do we need activation functions?
5. What is forward propagation?
6. What is backpropagation?
7. What is gradient descent?
8. What is the relationship between neural networks and LLMs?
