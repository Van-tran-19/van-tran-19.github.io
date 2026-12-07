---
title: "Linear Regression from First Principles: Gaussian Noise, MLE, and Ordinary Least Squares"
date: 2026-12-07 10:00:00 +0200
categories: [MachineLearning, Theory]
tags: [LinearRegression, OLS, MLE, GaussianDistribution, Statistics, Regression, MachineLearningTheory]
toc: true
math: true
---
# Linear models for Regression

## Prerequisites

### Gaussian Distribution

The guassian (normal) distribution, denoted $X \sim \mathcal{N}(\mu, \sigma^2)$ is a continous probability distribution fully defined by its mean $\mu$ (center) and variance $\sigma^2$ (spread).  

<img width="405" height="155" alt="image" src="https://github.com/user-attachments/assets/e00d576c-f239-49d2-ba9f-6d36b54a6ab2" />


As shown above, roughly **68.2%** of probability mass lies within $\mu \pm \sigma$, **95.4%** within $\mu \pm 2\sigma$, and **99.7%** within $\mu \pm 3\sigma$.

**Probability density function (PDF)**

$$
f(x) = \frac{1}{\sigma\sqrt{2\pi}} \exp\left(-\frac{(x - \mu)^2}{2\sigma^2}\right)
$$

The probability function is a function that describes the relative likelihood for this random variable to take on a given value. The probability of the random variable to fall within a particular region is given by thee integral of this variable’s PDF over the region: 

$P(a \le X \le b) = \int_a^b p(x)\,dx$

**Multivariate Gaussian distribution**

Let us denote $z = (z_1, …, z_D)^T$, the multivariate Gaussian or joint normal distribution of z is denoted by: 

$p(z)=\frac{1}{(2\pi)^{D/2}|\Sigma|^{1/2}} \exp\left\{ -\frac{1}{2}(z-\mu)^T\Sigma^{-1}(z-\mu) \right\}$

Where $\mu \in R^D$ is its mean, $\sum \in R^{D\text{x}D}$ is the covariance matrix and | | is the determinant. It’s denoted $\mathcal{N}(\mu, \sum)$. 

### Estimating height from Arm Span

Let’s take this dataset and the associated plot: 

<img width="226" height="139" alt="image 1" src="https://github.com/user-attachments/assets/d356c70f-8f71-4fa6-b171-a72f820c6d5c" />

The total number of training observations are $N = 12$. Different groups collect their own data. I notice that every groups get different answers. Even with the same algorithm (k-NN), different groups have different training datasets. k-NN makes prediction directly from its stored training instances, so the model prediction depends heavily on the specific training sample drawn, especially when N and k are small. 

**What happens if the training loss k = 1?** 

The training loss is a hyperparameter that tells the model how many closest data points to check when making a prediction. All 12 input values $x_i$ in the dataset are distinct, which means that the closest neighbor to any training point is itself, so the training loss (MSE or MAE) is 0. A training loss of 0 indicates severe overfitting. 

**How to choose k?** 

k is chosen during the validation process. To avoid bias-variance tradeoff, if k = 1, it’ too small because it overfits noise. If k is to high, it underfits because of high bias. 

I must first set prior knowledge. The good question is: What do I know about $f$ before fitting anything. The output $y \gt 0$, the function $f$ is increasing, he relationship looks linear.  Then, I must set assumptions. 

$y \in R$ are the data assumptions. 

$y = f(x), y_i = w*x_i$ are the model assumptions, where $w$ is a parameter. Let’s keep in mind there is no single perfect choice for all problems. Assumptions define the hypothesis class $H$. 

**What is the hypothesis class $H$?** 

$H$ is the full set of candidate functions or models that a machine learning algorithm can choose from map inputs to outputs. 

**Why are the points not on a line?** 

If $y_i = wx_i$ exactly, every points sit on the line, but they do not. They have missing variables such as sex, age, build, sport practice and measurement errors, so observations are noisy.  

To take noise into account, we can adapt our model with: 

$y_i = wx_i + \epsilon_i$

Adding error lead to error assumptions. I assume error can be positive or negative. The error must be independent for each $x_i$, it cannot be modeled exactly but it can be modeled as a continous random variable. 

Let’s test the gaussian distribution for error, but reviewing first model assumptions. 

$\epsilon_i \sim \mathcal{N}(0,\sigma^2)$, which is equivalent to $y_i \mid x_i \sim \mathcal{N}(w x_i,\sigma^2)$. 

There are two unknown parameters: $w$ and $\sigma^2$. 

**How can we find them from $D$?** 

I must look at properties of the Noise. $\epsilon_i$ is a random variable, its value is determined by chance and described by a probability density. Moreover, the error made when measuring one person tells us nothing about the error made for another one. 

### Maximum Likelihood estimation for constant model

MLE proceeds in two steps: 

- Make an explicit assumption about the distribution the data was sampled from.
- Set the parameters of this distribution so that the observed data is as likely as possible.

If I know nothing about you, I will use a model with no feature to best guess your height: 

$y_i = \mu + \epsilon_i$ where $\epsilon_i \sim \mathcal{N}(0,\sigma^2) \leftrightarrow y_i \sim \mathcal{N}(\mu, \sigma^2)$

<img width="418" height="175" alt="image 2" src="https://github.com/user-attachments/assets/c1ac1b48-bfca-43e1-a243-221f9cd70ee2" />

Choosing $\mu$ in the middle of the data lets every student is within about $2\sigma$. Notice that the errors are i.i.d (independent). To find where should be $\mu$ to make the product as large as possible, we use the likelihood function. 

**Why do we want the product as large as possible?** 

Because maximizing the product means finding the bell curve (finding $\mu$). Each vertical dashed line measures the $p(y_i | \mu, \sigma)$ for one student’s height which means how single data point is under the proposed bell curve. 

**Likelihood function for the constant model**

$$
L(\mu) = \prod_{i=1}^{N} p(y_i \mid \mu, \sigma)
$$

Multiplication penelizes poor fits severely. Centering at the sample mean keeps every student within roughly $2\sigma$ so no line collaspses to zero. The maximul likelood estimate is the value that makes the data most likely: 

$\hat{\mu} = \arg\max_{\mu} L(\mu) = \arg\max_{\mu} \sum_{i=1}^{N} \log p(y_i \mid \mu)$

**How estimate parameters with MLE?** 

First, write the likelihood of the data under the assumed distribution. Then, take the log. Compute the derivative with respect to the parameter and set it to zero. Finally, verify that is a maximum: the second derivative is negative. 

Let’s modify the model by changing the center with a value that depends on student arm span: $y_i = wx_i + \epsilon_i$. The model becomes: 

|  | **Constant model** | **Linear model** |
| --- | --- | --- |
| **Model** | $y_i = \mu + \epsilon_i$ | $y_i = w x_i + \epsilon_i$ |
| **Center of student** i's **bell** | $\mu$, the same for everyone | $w x_i$, depends on arm span |
| **Unknown** | $\mu$ | $w$ |
| Line length for student i | $p(y_i \mid \mu)$ | $p(y_i \mid x_i; w)$ |

$\mathcal{L}(w) = \prod_{i=1}^{N} \frac{1}{\sigma\sqrt{2\pi}} \exp\left\{ -\frac{(y_i - w x_i)^2}{2\sigma^2} \right\}$

$\ell(w) = \text{const} - \frac{1}{2\sigma^2} \sum_{i=1}^{N} (y_i - w x_i)^2$

$\frac{d\ell}{dw} = \frac{1}{\sigma^2} \sum_{i=1}^{N} x_i (y_i - w x_i) = 0$

$\hat{w} = \frac{\sum_i x_i y_i}{\sum_i x_i^2}$

Maximizing $\ell(w)$ is the same as minimizing $\hat{w}$ where 

$\hat{w} = \arg\min_{w} \sum_{i=1}^{N} (y_i - w x_i)^2$

which is the quadratic loss with: 

$\hat{w} = \arg\min_{w} \mathcal{L} = \arg\min_{w} \frac{1}{N} \sum_{i=1}^{N} l(y_i, h(x_i))$   with $l(y, h(x)) = (y - h(x))^2$

Maximum likelihood with gaussian noise is similar to minimizing the quadratic loss. 

<img width="2048" height="1366" alt="licensed-image" src="https://github.com/user-attachments/assets/d6eb2a3c-b41c-4e7d-b103-a4fb128269c7" />

Knowing the arm span reduces the sum of squared residuals from 1101 to 66. 

### Ordinary Least Squares

From the last model, I assume that the line passes through the origin. The model can be more general: 

$y = w_0 + w_1x$

Here, they have two parameters, which means two derivatives. With D features, we switch to matrices. 

$\mathbf{y} = \begin{bmatrix}y_1 \\\vdots \\y_N\end{bmatrix}$, $\mathbf{w} = \begin{bmatrix}w_0 \\\vdots \\w_D\end{bmatrix}$and: 

$\mathbf{X} = \begin{bmatrix}1 & x_{11} & \cdots & x_{1D} \\1 & x_{21} & \cdots & x_{2D} \\\vdots & \vdots & \ddots & \vdots \\1 & x_{N1} & \cdots & x_{ND}\end{bmatrix}$

Let’s solve the OLS: 

$$
\begin{aligned} \mathcal{L}(\mathbf{w}) &= \frac{1}{N} (\mathbf{y} - \mathbf{X}\mathbf{w})^T (\mathbf{y} - \mathbf{X}\mathbf{w}) \\ &= \frac{1}{N} \left( \mathbf{y}^T \mathbf{y} - 2\mathbf{w}^T \mathbf{X}^T \mathbf{y} + \mathbf{w}^T \mathbf{X}^T \mathbf{X} \mathbf{w} \right) \\ \frac{\partial \mathcal{L}}{\partial \mathbf{w}} &= \frac{1}{N} \left( -2\mathbf{X}^T \mathbf{y} + 2\mathbf{X}^T \mathbf{X} \mathbf{w} \right) = 0 \\ \Rightarrow \quad (\mathbf{X}^T \mathbf{X}) \hat{\mathbf{w}} &= \mathbf{X}^T \mathbf{y} \end{aligned}
$$

The expression obtained is known as the OLS: 

$(\mathbf{X}^T \mathbf{X}) \hat{\mathbf{w}} = \mathbf{X}^T \mathbf{y} \quad \Rightarrow \quad \hat{\mathbf{w}} = (\mathbf{X}^T \mathbf{X})^{-1} \mathbf{X}^T \mathbf{y}$

Once $\hat{w}$ has been estimated, the fitted model predicts new values: $\hat{y}_{new} = x_{new}\hat{w}$. 

### Uncertainty and Limits

**What is the role of $\sigma^2$?** 

$$
\begin{aligned} \ell(\sigma^2) &= \text{const} - \frac{N}{2} \log \sigma^2 - \frac{1}{2\sigma^2} \sum_{i=1}^{N} (y_i - \hat{w} x_i)^2 \\ \frac{\partial \ell}{\partial \sigma^2} &= -\frac{N}{2\sigma^2} + \frac{1}{2\sigma^4} \sum_{i=1}^{N} (y_i - \hat{w} x_i)^2 = 0 \\ \Rightarrow \quad \hat{\sigma}^2 &= \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{w} x_i)^2 \end{aligned}
$$

$\sigma^2$ is the average squared residual. Estimating it upgrades linear regression from outputting a single number to outputting a full probability distribution. The expected value $\hat{y}_{\text{new}} = \hat{w} x_{\text{new}}$ gives the solid blue line, while $y_{\text{new}} \sim \mathcal{N}(\hat{w} x_{\text{new}}, \hat{\sigma}^2)$ models the full bell curve of plausible heights for a given arm span. 

**Which variable carries the noise?** 

OLS assigns random error $\epsilon$ to the target variable $y$ while treating the input $x$ as exact. 

## Source

1. https://www.youtube.com/watch?v=rzFX5NWojp0
