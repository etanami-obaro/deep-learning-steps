Neural Network Fundamentals
Basic Components
Neurons (Nodes)

Basic computational units that receive inputs, apply weights, add bias, and pass through an activation function
Formula: output = activation(w₁x₁ + w₂x₂ + ... + wₙxₙ + b)

Layers

Input Layer: Receives the raw data
Hidden Layers: Intermediate layers that learn representations
Output Layer: Produces the final prediction

Weights and Biases

Weights: Parameters that determine the strength of connections between neurons
Biases: Additional parameters that allow shifting the activation function

Activation Functions

Introduce non-linearity into the network
Common types: ReLU, Sigmoid, Tanh, Softmax
Enable networks to learn complex patterns

How Neural Networks Learn
Neural networks learn through a process called backpropagation, which consists of two main phases:

Forward Pass: Data flows through the network to generate predictions
Backward Pass: Errors are propagated backwards to update weights

The learning process minimizes a loss function that measures the difference between predictions and actual values.