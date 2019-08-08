Machine Learning Introduction
============================
High level Steps to build and using your Model are

1) Define: -   What type of model will it be? A decision tree ? any other type of model ?
2) Fit: -      Capture pattern from provided data.This is the heart of the modelling.
3) Predict: -  Predict the target using the model
4) Evaluate :- Determine how accurate is the model’s prediction

**Evaluating your Model:-**

Model validation ensures the quality of the model. For most of the application the higher quality refers to the prediction accuracy of the model. The closure the predicted value with target the higher the quality.
In ML error is defined as difference between actual value and predicted value.
     Error = Actual value-Predicted value
Error shows the how accurate is your model 
When we are predicting for large number of inputs(features) its impossible to find out Error for each prediction,hence we use Mean Absolute Error method.It basically take the average of absolute value of errors.

We use a python library for that
**From sklearn.metrics import mean_absolute_errors**

File :- Melbourne_HousingPrice_Prediction1.py 

Above file predicts the housing price for top five houses and also calculates the MAE value for those prediction.
But there is a issue with the prediction due to the use of sample dataset.

**The Problem with In-smaple scores:-**

The problem with above prediction is we perform both the modelling and validation using the same set of data.
In real estate market color of the door never influence the price of the house but in our training data we have green color doors for all high priced houses hence during fitting process the model will search for the pattern and conclude that if house door color is green then house price will be high . Since this pattern was derived from training data the prediction will always be with high accuracy with training data but when we will test the model against different set of data where door color is something different then the prediction will fail .
To tackle this what we can do ..we can remove some of the data from input set and create model. Once model is ready ,we will validate it against those left out data and see the prediction. Those set of data called validation data.

In above prediction we have MAE is:  434.715945771 (In sample)

Now lets try with Out sample


