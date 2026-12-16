---
title: "Statistics I – Unit III – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Statistics I – Unit III  
## Exercise Notebook – Extraordinary Level  
### Sampling Distributions

---

# 3.1 Random Sample Definition

### **Exercise 3.1.1 — Identifying Random Samples**
For each case, determine whether the variables form a **random sample**. Justify your answer.

1. $X_1, X_2, X_3$ are independent, each with distribution $N(5,4)$.  
2. $X_1, X_2, X_3$ follow the same distribution, but $X_2 = 2X_1$.  
3. $X_1, X_2, X_3$ are independent, but  
   

$$
   X_1 \sim N(0,1),\quad X_2 \sim N(1,1),\quad X_3 \sim N(2,1).
$$


4. A sample of size $n$ drawn *without replacement* from a finite population.

---

### **Exercise 3.1.2 — Properties of the Sample Mean**
Let $X_1, \dots, X_n$ be i.i.d. with mean $\mu$ and variance $\sigma^2$.

1. Prove that $E(\bar{X}) = \mu$.  
2. Prove that $Var(\bar{X}) = \sigma^2/n$.  
3. Explain why $\bar{X}$ is a **consistent estimator** of $\mu$.

---

### **Exercise 3.1.3 — Sample Variance Properties**
Let $S^2 = \frac{1}{n-1}\sum_{i=1}^n (X_i - \bar{X})^2$.

1. Show that $E(S^2) = \sigma^2$.  
2. Explain why dividing by $n-1$ instead of $n$ is necessary.  
3. Show that $S^2$ is an unbiased estimator of $\sigma^2$.

---

# 3.2 Sampling Distribution of the Mean (Normal Population)

### **Exercise 3.2.1 — Exact Distribution of the Mean**
Let $X_1, \dots, X_n \sim N(\mu, \sigma^2)$.

1. Derive the distribution of $\bar{X}$.  
2. Compute $P(\mu - \sigma/\sqrt{n} \le \bar{X} \le \mu + \sigma/\sqrt{n})$.  
3. Interpret the probability in terms of sampling error.

---

### **Exercise 3.2.2 — Standardized Mean**
Let $X_1, \dots, X_{25} \sim N(10, 4)$.

1. Compute the distribution of $\bar{X}$.  
2. Compute the distribution of  
   

$$
   Z = \frac{\bar{X} - 10}{2/\sqrt{25}}.
$$


3. Evaluate $P(Z > 1.5)$.

---

### **Exercise 3.2.3 — Unknown Variance Case**
Let $X_1, \dots, X_n \sim N(\mu, \sigma^2)$ with $\sigma^2$ unknown.

1. Show that  
   

$$
   T = \frac{\bar{X} - \mu}{S/\sqrt{n}} \sim t_{n-1}.
   $$


2. Explain why the t distribution has heavier tails than the normal.  
3. Compute  
   

$$
   P\left( -t_{0.975,n-1} \le T \le t_{0.975,n-1} \right).
$$



---

# 3.3 Central Limit Theorem (CLT)

### **Exercise 3.3.1 — CLT Approximation**
Let $X_1, \dots, X_{50}$ be i.i.d. with mean 20 and variance 25.  
Define $S_{50} = X_1 + \cdots + X_{50}$.

1. Approximate the distribution of $S_{50}$.  
2. Compute $P(S_{50} > 1100)$.  
3. Explain why the approximation is valid even if the population is not normal.

---

### **Exercise 3.3.2 — CLT for Skewed Populations**
Let $X$ follow an exponential distribution with rate $\lambda = 1$.  
Let $\bar{X}_n$ be the sample mean of $n$ i.i.d. exponentials.

1. Derive the mean and variance of $\bar{X}_n$.  
2. Use the CLT to approximate  
   

$$
   P(\bar{X}_n < 0.8)
$$


   for $n = 40$.  
3. Compare the approximation with the exact gamma distribution.

---

### **Exercise 3.3.3 — Berry–Esseen Bound (Conceptual)**
Explain how the Berry–Esseen theorem improves the CLT by providing a bound on the approximation error.  
Then apply it conceptually to a sample of size $n = 30$ from a skewed distribution.

---

# 3.4 Sampling Distribution of the Variance

### **Exercise 3.4.1 — Chi-square Distribution of Variance**
Let $X_1, \dots, X_n \sim N(\mu, \sigma^2)$.

1. Show that  
   

$$
   \frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}.
$$


2. Compute  
   

$$
   P\left( \chi^2_{n-1} < (n-1)S^2/\sigma^2 \right)
$$


   for a given observed value of $S^2$.  
3. Explain why this result is essential for variance confidence intervals.

---

### **Exercise 3.4.2 — Confidence Interval for Variance**
Let $X_1, \dots, X_{15} \sim N(\mu, \sigma^2)$.  
Suppose the sample variance is $S^2 = 9$.

1. Construct a 95% confidence interval for $\sigma^2$.  
2. Interpret the interval.  
3. Explain how the interval changes as $n$ increases.

---

### **Exercise 3.4.3 — Independence of Mean and Variance**
Let $X_1, \dots, X_n \sim N(\mu, \sigma^2)$.

1. Show that $\bar{X}$ and $S^2$ are independent.  
2. Explain why this property fails for non-normal populations.  
3. Provide an example where dependence between mean and variance causes bias in inference.

---

# End of Exercise Notebook
