# Backpropagation from Scratch

A neural network with one hidden layer (8 neurons), written in NumPy only, with the forward pass, loss, backward pass, and gradient descent all coded by hand.

- Data: `make_moons` (two curved classes that a single perceptron can't separate)
- Loss: binary cross-entropy
- Result: accuracy 96%, loss falling from about 0.72 to 0.14
- The plot shows the curved decision boundary the hidden layer learns

## What I learned
- Backprop finds the gradient of the loss with respect to each weight, and gradient descent uses it to update the weights
- Checking the shape of every array catches most bugs
- A bug I hit: the training steps sat outside the loop, so the loss never changed. Printing the loss showed it.
- The learning rate controls the step size: too high overshoots, too low is slow

## Result:
![Decision boundary](decision_boundary.png)
