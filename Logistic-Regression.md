## Introduction 
The goal of this project is to implement logistic regression with Coordinate Descent (CD) and Stochastic Gradient Descent (SGD). We'll use the MNIST dataset, handwritten digits with the aim of classifying individual digits as the target digit, '1' or not, '0'. This wiki will go into the details of the math and algorithm underpinning this classification method. 

## Sigmoid

The goal of linear regression is to fit an S shaped curve to our data points. The name of this function is a Sigmoid function. The value of the Sigmoid function is between 0-1 and it represents the probability an observation belongs to a given class. We calculate this probability on the weighted sum of input features. The equation of the Sigmoid function is below. 

$$Sigmoid(x) = \frac{1}{1+e^{-x}}$$

## Calculating the Gradient 

Lets prove this bad boy... The below shows the upper bound on the loss of a single coordinate. 

 $$
     |S|\cdot\mathcal{L}(\mathbf{w}+\delta\mathbf{1}_j) \leq
       \kappa + \sum_i (\hat{y}_i - y_i) X_{ij} \, \delta + \frac18 \sum_i  X_{ij}^2 \, \delta^2 ~~.
$$

## Image Normalization  

## Setting the bias term   




