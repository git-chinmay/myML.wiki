Machine Leaning Introduction
============================
High level Steps to build and using your Model are

1) Define: -   What type of model will it be? A decision tree ? any other type of model ?
2) Fit: -      Capture pattern from provided data.This is the heart of the modelling.
3) Predict: -  Predict the target using the model
4) Evaluate :- Determine how accurate is the model’s prediction

Evaluating your Model:-

Model validation ensures the quality of the model. For most of the application the higher quality refers to the prediction accuracy of the model. The closure the predicted value with target the higher the quality.
In ML error is defined as difference between actual value and predicted value.
     Error = Actual value-Predicted value
Error shows the how accurate is your model 
When we are predicting for large number of inputs(features) its impossible to find out Error for each prediction,hence we use Mean Absolute Error method.It basically take the average of absolute value of errors.

We use a python library for that
**From sklearn.metrics import mean_absolute_errors**





