Optimization and Hyperparameters
Optimizers
Stochastic Gradient Descent (SGD)

Simple and effective
Often with momentum to accelerate convergence

Adam

Adaptive learning rates
Good default choice for many tasks
Combines benefits of momentum and RMSprop

Other Optimizers

AdamW (Adam with weight decay)
RMSprop
Adagrad

Learning Rate
Most Critical Hyperparameter

Too high: training diverges or oscillates
Too low: training is slow and may get stuck

Learning Rate Schedules:

Step decay: reduce LR at specific epochs
Exponential decay: gradually decrease over time
Cosine annealing: smooth reduction following cosine curve
ReduceLROnPlateau: reduce when validation metric plateaus

Learning Rate Warm-up:

Gradually increase LR at the start of training
Helps stabilize training, especially with large batch sizes

Batch Size
Trade-offs:

Larger batches: more stable gradients, faster computation, more memory
Smaller batches: more noise, better generalization, less memory

Typical Ranges:

Small: 8-32 (limited memory, regularization effect)
Medium: 64-128 (good balance)
Large: 256+ (requires LR adjustment)

Other Important Hyperparameters

Number of Epochs: How many times to iterate through the entire dataset
Weight Decay: L2 regularization strength
Dropout Rate: Typically 0.2-0.5
Number of Layers: Depends on problem complexity
Hidden Units: Number of neurons per layer

Hyperparameter Tuning Strategies

Manual Tuning: Start with defaults, adjust based on observations
Grid Search: Try all combinations (expensive)
Random Search: Sample random combinations (more efficient)
Bayesian Optimization: Smart search using previous results
Learning Rate Finder: Run short training with increasing LR to find optimal range