# Customer Churn Prediction using ANN

Binary classification with a neural network (Keras) to predict whether a bank customer will leave.

- Data: Credit Card Customer Churn Prediction (Kaggle)
- Steps: drop ID columns, one-hot encode, split, scale, train ANN (ReLU hidden layers, sigmoid output, binary cross-entropy)
- Result: test accuracy 79.75%, compared with a 79.6% "always predict no churn" baseline
- What I learned: always compare with a baseline, scale the data, and use a 0.5 threshold with a sigmoid output

Based on CampusX's video, with my own fixes.
