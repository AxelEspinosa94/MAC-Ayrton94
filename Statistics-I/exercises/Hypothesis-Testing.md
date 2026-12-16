---
title: "Statistics I – Unit VI – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Statistics I – Unit VI  
## Exercise Notebook – Extraordinary Level  
### Hypothesis Testing

---

# 6.1 Elements of a Hypothesis Test

## 6.1.1 Null and Alternative Hypotheses

### **Exercise 6.1.1 — Formulating Hypotheses**
For each scenario, write appropriate $H_0$ and $H_1$:

1. A factory claims the mean weight of its product is 500 g.  
2. A researcher believes a new drug increases mean recovery time.  
3. A company claims at least 40% of customers prefer product A.  
4. A scientist suspects the variance of a chemical process has increased.

---

### **Exercise 6.1.2 — One-sided vs Two-sided**
Determine whether each situation requires a one-sided or two-sided test:

1. Testing whether a machine is miscalibrated (unknown direction).  
2. Testing whether a new teaching method improves scores.  
3. Testing whether a pollutant level exceeds the legal limit.  
4. Testing whether a coin is fair.

---

## 6.1.2 Type I and Type II Errors

### **Exercise 6.1.3 — Identifying Errors**
For each scenario, describe Type I and Type II errors:

1. Testing whether a patient has a disease.  
2. Testing whether a batch of products meets quality standards.  
3. Testing whether a bridge material is strong enough.

---

### **Exercise 6.1.4 — Computing Error Probabilities**
Let $X\sim N(\mu,4)$, $n=25$. Test:



$$
H_0:\mu=10,\quad H_1:\mu>10
$$



Critical region: reject if $\bar{X}>11$.

1. Compute $\alpha$.  
2. Compute $\beta$ when $\mu=12$.  
3. Compute the power at $\mu=12$.

---

## 6.1.3 Critical Region

### **Exercise 6.1.5 — Critical Values**
For each test, determine the critical region at 5% significance:

1. $Z$-test, two-sided.  
2. $Z$-test, right-sided.  
3. $t$-test with $n=20$, left-sided.  
4. Chi-square test for variance with $n=15$.

---

## 6.1.4 Power of a Test

### **Exercise 6.1.6 — Power Function**
Let $X\sim N(\mu,1)$, $n=16$. Test:



$$
H_0:\mu=5,\quad H_1:\mu>5
$$



Critical region: $\bar{X}>5.5$.

1. Derive the power function $\pi(\mu)$.  
2. Compute power at $\mu=6$.  
3. Plot (conceptually) the power curve.

---

## 6.1.5 Neyman–Pearson Lemma

### **Exercise 6.1.7 — Most Powerful Test**
Let $X\sim N(\mu,1)$. Test:



$$
H_0:\mu=0,\quad H_1:\mu=1
$$



1. Use the Neyman–Pearson lemma to derive the most powerful test.  
2. Identify the critical region.  
3. Compute the power at $\mu=1$.

---

## 6.1.6 Likelihood Ratio Tests

### **Exercise 6.1.8 — Likelihood Ratio Test**
Let $X_1,\dots,X_n\sim N(\mu,\sigma^2)$ with known $\sigma^2$. Test:



$$
H_0:\mu=\mu_0,\quad H_1:\mu\neq\mu_0
$$



1. Derive the likelihood ratio statistic.  
2. Show that the LRT reduces to the usual $Z$-test.  
3. State the rejection rule.

---

# 6.2 One-Sample Tests

## 6.2.1 Mean

### **Exercise 6.2.1 — Z-test**
Let $X_1,\dots,X_{36}\sim N(\mu,9)$. Test:



$$
H_0:\mu=50,\quad H_1:\mu\neq 50
$$



Sample mean: $\bar{X}=52$.

1. Compute the test statistic.  
2. Compute the p-value.  
3. State the decision at $\alpha=0.05$.

---

### **Exercise 6.2.2 — t-test**
Let $X_1,\dots,X_{20}$ be a sample with:



$$
\bar{X}=15,\quad S=4
$$



Test:



$$
H_0:\mu=13,\quad H_1:\mu>13
$$



1. Compute the test statistic.  
2. Compute the p-value.  
3. State the decision.

---

## 6.2.2 Proportion

### **Exercise 6.2.3 — One-sample proportion test**
A survey of 200 people finds 130 prefer brand A.

Test:



$$
H_0:p=0.6,\quad H_1:p>0.6
$$



1. Compute the test statistic.  
2. Compute the p-value.  
3. State the decision.

---

## 6.2.3 Variance

### **Exercise 6.2.4 — Chi-square test**
Let $X_1,\dots,X_{25}$ be a sample with variance $S^2=16$. Test:



$$
H_0:\sigma^2=9,\quad H_1:\sigma^2>9
$$



1. Compute the test statistic.  
2. Compute the p-value.  
3. State the decision.

---

# 6.3 Two-Sample Tests

## 6.3.1 Difference of Means

### **Exercise 6.3.1 — Two-sample t-test (equal variances)**
Sample A: $n_1=20$, $\bar{X}_1=40$, $S_1^2=25$  
Sample B: $n_2=25$, $\bar{X}_2=36$, $S_2^2=20$

Test:



$$
H_0:\mu_1=\mu_2,\quad H_1:\mu_1>\mu_2
$$



1. Compute pooled variance.  
2. Compute the test statistic.  
3. State the decision.

---

### **Exercise 6.3.2 — Welch’s t-test**
Same data as above, but assume unequal variances.

1. Compute the Welch test statistic.  
2. Compute the degrees of freedom.  
3. State the decision.

---

## 6.3.2 Difference of Proportions

### **Exercise 6.3.3 — Two-sample proportion test**
Group A: 80 successes out of 120  
Group B: 70 successes out of 150

Test:



$$
H_0:p_1=p_2,\quad H_1:p_1\neq p_2
$$



1. Compute pooled proportion.  
2. Compute the test statistic.  
3. Compute the p-value.

---

## 6.3.3 Ratio of Variances

### **Exercise 6.3.4 — F-test**
Sample A variance: $S_1^2=18$, $n_1=15$  
Sample B variance: $S_2^2=10$, $n_2=12$

Test:



$$
H_0:\sigma_1^2=\sigma_2^2,\quad H_1:\sigma_1^2>\sigma_2^2
$$



1. Compute the test statistic.  
2. Compute the p-value.  
3. State the decision.

---

# End of Exercise Notebook
