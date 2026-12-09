
# Day 14 – Model Quantization

## 1. What is Model Quantization?

Model quantization is a technique used to reduce the numerical precision of model parameters and, in some cases, other computations.

It helps reduce the memory required to store and run a model.

Quantization is especially useful when working with large language models because model size can make deployment expensive or difficult.

## 2. Why Do We Need Quantization?

Large models can require significant memory and computing resources.

Quantization can help:

- Reduce model memory usage.
- Make models easier to deploy.
- Improve inference efficiency in supported environments.
- Run models on hardware with fewer resources.
- Reduce some infrastructure costs.

## 3. What is Numerical Precision?

Computers represent numerical values using different data types and precision formats.

Examples include:

- FP32 – 32-bit floating-point representation.
- FP16 – 16-bit floating-point representation.
- BF16 – 16-bit brain floating-point representation.
- INT8 – 8-bit integer representation.
- INT4 – 4-bit integer representation.

The number of bits affects how values are represented and how much storage they require.

## 4. How Does Quantization Work?

A simplified quantization process:

1. Start with a trained model.
2. Select a lower-precision numerical format.
3. Convert eligible model values into that representation.
4. Load and run the quantized model.
5. Evaluate its performance and output quality.

Actual quantization methods can be more complex and may use calibration data or specialized algorithms.

## 5. Quantization and Model Quality

Reducing numerical precision can affect model accuracy or output quality.

The impact depends on:

- Model architecture.
- Quantization method.
- Bit precision.
- Calibration process.
- Hardware.
- Application requirements.

A lower-bit model is not automatically suitable for every task.

## 6. Quantization vs Full-Precision Models

| Full-Precision Model | Quantized Model |
|---|---|
| Uses higher numerical precision | Uses reduced numerical precision |
| Usually needs more memory | Usually needs less memory |
| Can preserve more numerical detail | May introduce some quality loss |
| Can require more computing resources | May improve efficiency on supported hardware |

## 7. Where is Quantization Useful?

- Running LLMs on local computers.
- Deploying models on resource-constrained systems.
- Reducing inference memory requirements.
- Making model deployment more efficient.
- Supporting experimentation with larger models.

## Key Takeaways

- Quantization reduces the numerical precision used by a model.
- It can reduce memory requirements.
- Common formats include FP32, FP16, BF16, INT8, and INT4.
- Quantization may affect model quality.
- The best quantization method depends on the model, hardware, and use case.
