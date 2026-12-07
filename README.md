# pmf-and-pdf
# Bernoulli Distribution – Probability and Python Implementation

## 1. Project Overview

This assignment focuses on understanding and implementing the Bernoulli Probability Distribution using mathematical calculations and Python programming.

The Bernoulli Distribution is a discrete probability distribution that represents an experiment with only two possible outcomes: Success (1) and Failure (0).

This assignment covers real-world applications of Bernoulli Distribution in manufacturing, healthcare, e-commerce, education, and machine learning. It also demonstrates how to generate random variables, calculate probability mass functions, and visualize probability distributions using Python libraries.

## 2. Objectives

The main objectives of this assignment are:

- Understand the concept of Bernoulli Distribution.
- Calculate the probability of success and failure.
- Calculate the mean and variance.
- Find the standard deviation of a Bernoulli random variable.
- Solve real-world probability problems.
- Understand probability distribution tables.
- Generate Bernoulli random variables using NumPy.
- Perform multiple Bernoulli trials.
- Calculate Probability Mass Function (PMF) using SciPy.
- Visualize Bernoulli distributions using Matplotlib.
- Compare two Bernoulli distributions using graphical representation.

## 3. Mathematical Concepts and Formulas

A Bernoulli Distribution has two possible outcomes:

- Success (X = 1)
- Failure (X = 0)

Let p represent the probability of success.

The important formulas are:

**Probability of Success:**

P(X = 1) = p

**Probability of Failure:**

P(X = 0) = 1 - p

**Mean:**

E(X) = p

**Variance:**

Var(X) = p(1 - p)

**Standard Deviation:**

σ = √[p(1 - p)]

## 4. Section 2 – Application-Based Questions

This section applies Bernoulli Distribution concepts to real-world scenarios.

### Question 6: Manufacturing

Calculated the probability of defective and non-defective electronic chips when the defective probability is 0.04.

### Question 7: Healthcare

Calculated the mean and variance when the probability of patient recovery is 0.9.

### Question 8: E-commerce

Calculated the probability of a customer not clicking an advertisement when the clicking probability is 0.35.

### Question 9: Education

Calculated the probability of giving a wrong answer and the variance when the probability of a correct answer is 0.7.

### Question 10: Machine Learning

Calculated P(X = 1), P(X = 0), mean, and variance for spam email prediction when the probability of spam is 0.65.

## 5. Section 3 – Advanced Questions

This section focuses on solving advanced mathematical problems based on Bernoulli Distribution.

The following concepts were covered:

- Finding possible probability values when variance is given.
- Calculating variance and standard deviation when mean is given.
- Constructing a probability distribution.
- Calculating the mean of a probability distribution.
- Finding success and failure probabilities using the given mean.

The problems demonstrate the relationship between probability, mean, variance, and standard deviation.

## 6. Section 4 – Python Programming Questions

Python programming was used to implement Bernoulli Distribution concepts.

### Question 16: Generate a Bernoulli Random Variable

Used NumPy to generate a random variable with success probability 0.7.

### Question 17: Generate 100 Bernoulli Trials

Generated 100 random Bernoulli trials and calculated the total number of successes and failures.

### Question 18: Calculate PMF Using SciPy

Used the SciPy Bernoulli distribution to calculate the probability mass function for X = 0 and X = 1 when p = 0.4.

### Question 19: Plot a Bernoulli Distribution

Used Matplotlib to visualize the Bernoulli Distribution when p = 0.6.

### Question 20: Compare Two Bernoulli Distributions

Compared two Bernoulli distributions with probabilities p = 0.3 and p = 0.8 using a grouped bar chart.

## 7. Python Libraries Used

| Library | Purpose |
|---|---|
| NumPy | Generating random Bernoulli variables and performing calculations |
| SciPy | Calculating probability mass functions |
| Matplotlib | Plotting and comparing probability distributions |

## 8. Installation Requirements

Install the required Python libraries using the following command:

```bash
pip install numpy scipy matplotlib
```

Import the libraries into the Python program:

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import bernoulli
```

## 9. Results and Observations

The following mathematical results were obtained:

| Question | Result |
|---|---|
| Q6 | Defective = 0.04, Non-defective = 0.96 |
| Q7 | Mean = 0.9, Variance = 0.09 |
| Q8 | Not clicking = 0.65 |
| Q9 | Wrong answer = 0.3, Variance = 0.21 |
| Q10 | P(X=1) = 0.65, P(X=0) = 0.35 |
| Q11 | Possible p values = 0.3 or 0.7 |
| Q12 | Variance = 0.24, Standard deviation ≈ 0.4899 |
| Q13 | P(X=0) = 0.75, P(X=1) = 0.25, Mean = 0.25 when X represents failure |
| Q14 | Mean = 0.2, Variance = 0.16 |
| Q15 | Success = 0.8, Failure = 0.2 |

The Python programming tasks successfully demonstrate random variable generation, repeated trials, PMF calculations, and graphical visualization.

Note: Random trial outputs may change each time the program is executed.

## 10. Project Execution Steps

1. Install Python on the system.
2. Install NumPy, SciPy, and Matplotlib.
3. Open Visual Studio Code, Jupyter Notebook, or Google Colab.
4. Create a Python file or Jupyter Notebook.
5. Write the mathematical solutions for Questions 6–15.
6. Implement Python programs for Questions 16–20.
7. Execute the programs and verify the outputs.
8. Check the generated probability distribution graphs.
9. Save the completed assignment.

## 11. Files Included

- Python source code or Jupyter Notebook containing solutions and program implementations.
- README.md containing project description, objectives, mathematical concepts, libraries, results, and execution instructions.

## 12. Conclusion

This assignment provides practical knowledge of Bernoulli Probability Distribution through mathematical problem-solving and Python programming.

The application-based questions demonstrate how Bernoulli Distribution can be used in different real-world scenarios. The advanced questions improve understanding of probability, mean, variance, and standard deviation.

The Python programming exercises demonstrate how NumPy, SciPy, and Matplotlib can be used to generate random variables, calculate probability mass functions, and visualize probability distributions.

Overall, this assignment helped develop a strong understanding of probability distributions and their implementation using Python.

**Assignment Status: Completed**
