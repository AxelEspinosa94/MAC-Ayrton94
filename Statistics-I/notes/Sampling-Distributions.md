
---

# 📘 Statistics I – Unit III  
## Theorem Compendium  
### Sampling Distributions

---

## 3.1 Random Sample Definition

### **Definition — Random Sample**
A collection of random variables $X_1, X_2, \dots, X_n$ is called a **random sample** from a population with distribution $F$ if:
1. The variables are **independent**, and  
2. Each variable has the **same distribution** $F$.

Formally:

$$
X_i \overset{\text{i.i.d.}}{\sim} F.
$$

### **Definition — Sample Mean**

$$
\bar{X} = \frac{1}{n}\sum_{i=1}^n X_i.
$$

### **Definition — Sample Variance**

$$
S^2 = \frac{1}{n-1}\sum_{i=1}^n (X_i - \bar{X})^2.
$$

### **Lemma — Expectation of Sample Mean**
If $E(X_i) = \mu$, then:

$$
E(\bar{X}) = \mu.
$$

### **Lemma — Variance of Sample Mean**
If $Var(X_i) = \sigma^2$, then:

$$
Var(\bar{X}) = \frac{\sigma^2}{n}.
$$

---

## 3.2 Sampling Distribution of the Mean (Normal Population)

Assume:

$$
X_1, \dots, X_n \overset{\text{i.i.d.}}{\sim} N(\mu, \sigma^2).
$$

### **Theorem — Distribution of the Sample Mean**

$$
\bar{X} \sim N\left(\mu, \frac{\sigma^2}{n}\right).
$$

### **Corollary — Standardized Sample Mean**

$$
Z = \frac{\bar{X} - \mu}{\sigma/\sqrt{n}} \sim N(0,1).
$$

### **Theorem — t Distribution for Unknown Variance**
If $\sigma^2$ is unknown, then:

$$
T = \frac{\bar{X} - \mu}{S/\sqrt{n}} \sim t_{n-1}.
$$

### **Lemma — Independence of Mean and Variance (Normal Case)**
For normal samples:

$$
\bar{X} \quad \text{and} \quad S^2 \quad \text{are independent}.
$$

This property is **unique to the normal distribution**.

---

## 3.3 Central Limit Theorem (CLT)

### **Theorem — Lindeberg–Levy CLT**
Let $X_1, X_2, \dots, X_n$ be i.i.d. with mean $\mu$ and variance $\sigma^2 < \infty$.  
Define:

$$
\bar{X}_n = \frac{1}{n}\sum_{i=1}^n X_i.
$$

Then:

$$
\frac{\bar{X}_n - \mu}{\sigma/\sqrt{n}}
\overset{d}{\longrightarrow}
N(0,1)
\quad \text{as } n\to\infty.
$$

### **Corollary — Approximate Normality of the Sample Mean**
For sufficiently large $n$:

$$
\bar{X}_n \approx N\left(\mu, \frac{\sigma^2}{n}\right).
$$

### **Corollary — Sum of i.i.d. Variables**

$$
S_n = X_1 + \cdots + X_n
\approx N(n\mu, n\sigma^2).
$$

### **Lemma — CLT for Non-Normal Populations**
Even if the population is skewed or heavy-tailed, the sample mean becomes approximately normal as $n$ grows.

---

## 3.4 Sampling Distribution of the Variance

Assume:

$$
X_1, \dots, X_n \overset{\text{i.i.d.}}{\sim} N(\mu, \sigma^2).
$$

### **Theorem — Chi-square Distribution of Sample Variance**

$$
\frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}.
$$

### **Corollary — Expectation of Sample Variance**

$$
E(S^2) = \sigma^2.
$$

### **Corollary — Variance of Sample Variance**

$$
Var(S^2) = \frac{2\sigma^4}{n-1}.
$$

### **Lemma — Independence of $\bar{X}$ and $S^2$**
For normal samples:

$$
\bar{X} \perp S^2.
$$

### **Theorem — Distribution of Standardized Variance**

$$
\frac{S}{\sigma} = \sqrt{\frac{\chi^2_{n-1}}{n-1}}.
$$

### **Corollary — Confidence Intervals for Variance**
From the chi-square distribution:

$$
P\left(
\frac{(n-1)S^2}{\chi^2_{1-\alpha/2}} 
\le \sigma^2 \le 
\frac{(n-1)S^2}{\chi^2_{\alpha/2}}
\right) = 1-\alpha.
$$

---

# End of Theorem Compendium

---

