---
title: "Statistics I – Unit V – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Statistics I – Unit V  
## Exercise Notebook – Extraordinary Level  
### Point and Interval Estimation

---

# 5.1 Introduction to Point Estimation

### **Exercise 5.1.1 — Identifying Estimators**
For each statistic, identify the parameter it estimates and classify it as a point estimator:

1. $\bar{X}$  
2. $S^2$  
3. $\hat{p} = X/n$ for Bernoulli trials  
4. $\max(X_1,\dots,X_n)$ for a Uniform$(0,\theta)$ population  

Explain whether each estimator is reasonable.

---

### **Exercise 5.1.2 — Constructing Estimators**
Given a population with density:


$$
f(x|\theta) = \theta x^{\theta-1},\quad 0<x<1,
$$


construct a point estimator for $\theta$ using:

1. The sample mean  
2. The sample log-mean  
3. A function of the maximum  

Discuss which estimator seems more stable.

---

# 5.2 Properties of Point Estimators

### **Exercise 5.2.1 — Unbiasedness**
Let $X_1,\dots,X_n$ be i.i.d. with mean $\mu$ and variance $\sigma^2$.

1. Show that $\bar{X}$ is unbiased for $\mu$.  
2. Show that $S^2$ is unbiased for $\sigma^2$.  
3. Determine whether $\tilde{\mu} = \frac{1}{n+1}\sum X_i$ is unbiased.

---

### **Exercise 5.2.2 — Consistency**
Let $\hat{\theta}_n = \frac{1}{n}\sum_{i=1}^n X_i$.

1. Show that $\hat{\theta}_n$ is consistent for $\mu$.  
2. Provide an example of an estimator that is unbiased but **not** consistent.  
3. Provide an example of an estimator that is biased but **consistent**.

---

### **Exercise 5.2.3 — Efficiency**
Let two unbiased estimators of $\mu$ be:



$$
\hat{\mu}_1 = \bar{X},\qquad \hat{\mu}_2 = \frac{X_1 + X_2}{2}.
$$



1. Compute their variances.  
2. Determine which estimator is more efficient.  
3. Explain why efficiency matters in practice.

---

# 5.3 Mean Squared Error, Loss, Risk, Bias

### **Exercise 5.3.1 — MSE Calculation**
Let $X_1,\dots,X_n\sim N(\mu,\sigma^2)$. Consider estimator:


$$
\hat{\mu}_c = c\bar{X}.
$$



1. Compute the bias of $\hat{\mu}_c$.  
2. Compute the MSE of $\hat{\mu}_c$.  
3. Determine the value of $c$ that minimizes MSE.

---

### **Exercise 5.3.2 — Risk Under Squared Error Loss**
Let $\hat{\theta}$ be an estimator of $\theta$. Under squared error loss:

1. Write the risk function.  
2. Compute the risk of $\hat{\theta} = \bar{X}$ for normal samples.  
3. Explain why minimizing risk is equivalent to minimizing MSE.

---

### **Exercise 5.3.3 — Admissibility**
Provide an example of:

1. An admissible estimator  
2. An inadmissible estimator  
3. Explain why inadmissible estimators are still sometimes used

---

# 5.4 Efficiency, Fisher Information, Rao–Cramér Bound

### **Exercise 5.4.1 — Fisher Information**
Let $X\sim N(\mu,\sigma^2)$ with known $\sigma^2$.

1. Compute the Fisher information for $\mu$.  
2. Compute the Fisher information for a sample of size $n$.  
3. Explain why information increases linearly with $n$.

---

### **Exercise 5.4.2 — Cramér–Rao Bound**
Let $\hat{\mu}$ be unbiased for $\mu$ in a normal population.

1. Compute the CRLB for $\mu$.  
2. Compare the variance of $\bar{X}$ with the CRLB.  
3. Conclude whether $\bar{X}$ is efficient.

---

### **Exercise 5.4.3 — Efficiency Comparison**
Let $X\sim \text{Exp}(\theta)$. Consider estimators:



$$
\hat{\theta}_1 = \bar{X},\qquad \hat{\theta}_2 = X_{(1)}.
$$



1. Compute their biases.  
2. Compute their variances.  
3. Determine which estimator is more efficient.

---

# 5.5 Methods for Constructing Estimators

## 5.5.1 Maximum Likelihood Estimation (MLE)

### **Exercise 5.5.1 — MLE for Normal Mean**
Let $X_1,\dots,X_n\sim N(\mu,\sigma^2)$ with known $\sigma^2$.

1. Derive the likelihood.  
2. Compute the MLE of $\mu$.  
3. Show that the MLE is unbiased and efficient.

---

### **Exercise 5.5.2 — MLE for Exponential Parameter**
Let $X_1,\dots,X_n\sim \text{Exp}(\theta)$.

1. Derive the likelihood.  
2. Compute the MLE of $\theta$.  
3. Compute its bias and MSE.

---

## 5.5.2 Method of Moments

### **Exercise 5.5.3 — MoM for Gamma Distribution**
Let $X\sim \Gamma(\alpha,\beta)$.

1. Write the first two theoretical moments.  
2. Equate them to sample moments.  
3. Solve for $\hat{\alpha}$ and $\hat{\beta}$.

---

## 5.5.3 Least Squares

### **Exercise 5.5.4 — LS Estimator**
Given model:


$$
y_i = \theta x_i + \epsilon_i,
$$


derive the LS estimator of $\theta$.

---

## 5.5.4 Bayesian Estimation

### **Exercise 5.5.5 — Bayesian Posterior**
Let prior $\theta\sim N(0,1)$ and likelihood $X|\theta\sim N(\theta,1)$.

1. Derive the posterior distribution.  
2. Compute the Bayes estimator under squared error loss.  
3. Compare with the MLE.

---

# 5.6 Sufficiency, Factorization, Rao–Blackwell

### **Exercise 5.6.1 — Factorization Criterion**
Let $X_1,\dots,X_n\sim \text{Exp}(\theta)$.

1. Apply the factorization criterion to show that $T=\sum X_i$ is sufficient.  
2. Explain why sufficiency reduces dimensionality.  
3. Provide another example of a sufficient statistic.

---

### **Exercise 5.6.2 — Rao–Blackwell Improvement**
Let $X_1,\dots,X_n\sim N(\mu,1)$. Consider estimator $\hat{\mu}_0 = X_1$.

1. Compute the Rao–Blackwellized estimator using $T=\bar{X}$.  
2. Compute its variance.  
3. Show that it is more efficient than $\hat{\mu}_0$.

---

# 5.7 Interval Estimation

### **Exercise 5.7.1 — CI for Mean (Known Variance)**
Let $X_1,\dots,X_n\sim N(\mu,\sigma^2)$ with known $\sigma^2$.

1. Derive the 95% CI for $\mu$.  
2. Compute the CI for sample mean 12, $\sigma=4$, $n=25$.  
3. Interpret the interval.

---

# 5.8 Pivot Method

### **Exercise 5.8.1 — Pivot for Variance**
Let $X_1,\dots,X_n\sim N(\mu,\sigma^2)$.

1. Write the pivot for $\sigma^2$.  
2. Derive the CI for $\sigma^2$.  
3. Compute the CI for $n=20$, $S^2=9$.

---

# 5.9 Confidence Coefficient, Error Bounds, Significance

### **Exercise 5.9.1 — Margin of Error**
Let $\bar{X}=50$, $\sigma=10$, $n=100$.

1. Compute the margin of error at 95% confidence.  
2. Compute the CI.  
3. Explain how CI width changes with $n$.

---

# 5.10 Estimation via CAS, R, Excel

### **Exercise 5.10.1 — R Estimation**
Write R code to compute:

1. MLE for normal mean  
2. MoM estimator for gamma  
3. CI for variance  

---

### **Exercise 5.10.2 — Excel Estimation**
Explain how to compute:

1. Sample mean and variance  
2. MLE for exponential parameter  
3. CI for mean using built-in functions  

---

# End of Exercise Notebook
