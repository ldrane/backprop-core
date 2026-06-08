# backprop-core
**Status:** 🔨 In Progress  

## What this is
A fully-connected neural network built from scratch using only NumPy.
No PyTorch. No TensorFlow. No torch.nn. Linear.
Every forward pass, every gradient, every weight update — no abstraction layer.


## Architecture implemented
- DenseLayer (forward + backward with explicit chain rule)
- ActivationLayer (Sigmoid, ReLU, Tanh + derivatives)
- CrossEntropyLoss (forward + backward)
- SGD Optimizer
- NeuralNetwork class (train loop)

## Result
Classifies MNIST digits with >90% accuracy.
Training curve shows clear convergence.

## Run it
```bash
pip install -r requirements.txt
python src/train.py
```

## What I learned
