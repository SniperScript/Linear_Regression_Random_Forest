# Linear_Regression_Random_Forest
Capstone Project for the Launched Global ML course

## Software Information
#### I made this project on Jupyter notebook, running on base(Python 3.13.7) using VS Code

## Project Overview
#### In this project, I aim to build a simple Linear regression and Random FOrest model to predict the expected ctc based on multiple features. By analyzing the relationship between expected ctc and features such as current_ctc, Total_experience etc, we can provide valuable insights for HR and applicants so that they can have a rough idea of what to expect.

## Exploratory data analysis
##### First, I import the dataset into the dataframe with the standard read_csv () function of pandas library and assign it to the df variable. Then, I conducted exploratory data analysis to get a feel for the data

## Independent and Dependent Variables
In this project, I refer Independent variable as Feature variable and Dependent variable as Target variable. These variables are also recognized by different names as follows:-

### Independent variable
Independent variable is also called Input variable and is denoted by X. In practical applications, independent variable is also called Feature variable or Predictor variable. We can denote it as:-

Independent or Input variable (X) = Feature variable = Predictor variable

### Dependent variable
Dependent variable is also called Output variable and is denoted by y.

Dependent variable is also called Target variable or Response variable. It can be denoted it as follows:-

Dependent or Output variable (y) = Target variable = Response variable

## Reshaping X and y
Since we are working with only one feature variable, so we need to reshape using Numpy reshape() method.

It specifies first dimension to be -1, which means "unspecified".

Its value is inferred from the length of the array and the remaining dimensions

## Splitting dataset for training and testing
Spliting the data into 2 parts namely- train and test sets
The model learns their relationship from the training data and predicts on test data.

# Mechanics of the Model
After Splitting the data into training and testing sets in the given ratio, we can now proceed to build the linear regression model and the random forest model using the training data.
Now the model is ready to make predictions on the test data (X_test). Hence, I predict on the test data using the predict method

## Regression Metrics for model performance
##### For problems involing a regression model, there are 2 main ways to compute model performance. They are:-
* RMSE (Root Mean Square Error)
* R-Squared Value

## RMSE
##### RMSE is the standard deviation of the residuals (prediction errors). It provides a measure of how well the model's predictions match the actual data.
##### It is calculated as the square root of the average of the squared differences between predicted and actual values. 
##### RMSE is an absolute measure of fit. It gives us how spread the residuals are, given by the standard deviation of the residuals. The more concentrated the data is around the regression line, the lower the residuals and hence lower the standard deviation of residuals. It results in lower values of RMSE.    So, comparatively lower values of RMSE indicate better fit of data.

## R2 Score
##### R2 Score is another metric to evaluate performance of a regression model. It is also called coefficient of determination. It gives us an idea of goodness of fit for the linear regression models. It indicates the percentage of variance that is explained by the model.

##### Mathematically,

    R2 Score = Explained Variation/Total Variation

###### In general, the higher the R2 Score value, the better the model fits the data. Usually, its value ranges from 0 to 1. So, we want its value to be as close to 1. Its value can become negative if our model is wrong.


  




