
---

# 📘 Statistics I – Unit VI  
## Theorem Compendium  
### Hypothesis Testing

---

# 6.1 Elements of a Hypothesis Test

## 6.1.1 Null and Alternative Hypotheses

### **Definition — Null Hypothesis $H_0$**
A statement about a population parameter assumed true until evidence suggests otherwise.

### **Definition — Alternative Hypothesis $H_1$**
A statement contradicting $H_0$, representing the claim or effect being tested.

### **Types of Alternatives**
- **Two-sided:** $H_1: \theta \neq \theta_0$  
- **Right-sided:** $H_1: \theta > \theta_0$  
- **Left-sided:** $H_1: \theta < \theta_0$

---

## 6.1.2 Type I and Type II Errors

### **Definition — Type I Error**
Rejecting $H_0$ when it is true.  
Probability:


$$
\alpha = P(\text{Type I error})
$$



### **Definition — Type II Error**
Failing to reject $H_0$ when $H_1$ is true.  
Probability:


$$
\beta = P(\text{Type II error})
$$



### **Definition — Significance Level**


$$
\alpha = P(\text{reject } H_0 | H_0 \text{ true})
$$



---

## 6.1.3 Critical Region

### **Definition — Critical Region**
Set of sample outcomes for which $H_0$ is rejected.

### **Theorem — Critical Region for Z-test**
For known variance:


$$
Z = \frac{\bar{X}-\mu_0}{\sigma/\sqrt{n}}
$$


Reject $H_0$ if:
- Two-sided: $|Z| > z_{\alpha/2}$
- Right-sided: $Z > z_{\alpha}$
- Left-sided: $Z < -z_{\alpha}$

---

## 6.1.4 Power of a Test

### **Definition — Power**


$$
\text{Power} = 1 - \beta = P(\text{reject } H_0 | H_1 \text{ true})
$$



### **Theorem — Power Function**
For test statistic $T$ and critical region $C$:


$$
\pi(\theta) = P_\theta(T \in C)
$$



### **Corollary — Increasing Power**
Power increases with:
- Larger sample size $n$
- Larger effect size
- Lower variance
- One-sided tests (vs two-sided)

---

## 6.1.5 Neyman–Pearson Lemma, Significance Level

### **Theorem — Neyman–Pearson Lemma**
For testing simple hypotheses:


$$
H_0: \theta=\theta_0 \quad \text{vs} \quad H_1: \theta=\theta_1,
$$


the **most powerful test** at level $\alpha$ rejects $H_0$ when:


$$
\Lambda(x) = \frac{f(x|\theta_0)}{f(x|\theta_1)} \le k,
$$


where $k$ is chosen so that the test has significance level $\alpha$.

### **Definition — Likelihood Ratio**


$$
\Lambda(x) = \frac{L(\theta_0)}{L(\theta_1)}
$$



### **Definition — Uniformly Most Powerful (UMP) Test**
A test that is most powerful for all parameter values in $H_1$.

---

## 6.1.6 Likelihood Ratio Tests (LRT)

### **Definition — Likelihood Ratio Test Statistic**


$$
\lambda(x) = \frac{\sup_{\theta\in\Theta_0} L(\theta)}{\sup_{\theta\in\Theta} L(\theta)}
$$



### **Theorem — LRT Decision Rule**
Reject $H_0$ for small values of $\lambda(x)$.

### **Corollary — Asymptotic Distribution**
Under regularity conditions:


$$
-2\log\lambda(x) \xrightarrow{d} \chi^2_k,
$$


where $k$ is the number of restrictions imposed by $H_0$.

---

# 6.2 Tests for One Sample

## 6.2.1 Mean (Normal Population)

### **Theorem — Z-test (known variance)**


$$
Z = \frac{\bar{X}-\mu_0}{\sigma/\sqrt{n}}
\sim N(0,1)
$$



### **Theorem — t-test (unknown variance)**


$$
T = \frac{\bar{X}-\mu_0}{S/\sqrt{n}}
\sim t_{n-1}
$$



---

## 6.2.2 Proportion

### **Theorem — One-sample proportion test**


$$
Z = \frac{\hat{p}-p_0}{\sqrt{p_0(1-p_0)/n}}
\sim N(0,1)
$$



---

## 6.2.3 Variance

### **Theorem — Chi-square test for variance**


$$
\frac{(n-1)S^2}{\sigma_0^2} \sim \chi^2_{n-1}
$$



---

# 6.3 Tests for Two Samples

## 6.3.1 Difference of Means

### **Theorem — Two-sample Z-test (known variances)**


$$
Z = \frac{\bar{X}-\bar{Y}}{\sqrt{\sigma_X^2/n_X + \sigma_Y^2/n_Y}}
\sim N(0,1)
$$



### **Theorem — Two-sample t-test (equal variances)**


$$
T = \frac{\bar{X}-\bar{Y}}{S_p\sqrt{1/n_X + 1/n_Y}}
\sim t_{n_X+n_Y-2}
$$


where


$$
S_p^2 = \frac{(n_X-1)S_X^2 + (n_Y-1)S_Y^2}{n_X+n_Y-2}
$$



### **Theorem — Welch’s t-test (unequal variances)**


$$
T = \frac{\bar{X}-\bar{Y}}{\sqrt{S_X^2/n_X + S_Y^2/n_Y}}
\sim t_{\nu}
$$


with


$$
\nu = 
\frac{(S_X^2/n_X + S_Y^2/n_Y)^2}
{(S_X^2/n_X)^2/(n_X-1) + (S_Y^2/n_Y)^2/(n_Y-1)}
$$



---

## 6.3.2 Difference of Proportions

### **Theorem — Two-sample proportion test**


$$
Z = \frac{\hat{p}_1 - \hat{p}_2}
{\sqrt{\hat{p}(1-\hat{p})(1/n_1 + 1/n_2)}}
$$


where pooled proportion:


$$
\hat{p} = \frac{x_1 + x_2}{n_1 + n_2}
$$



---

## 6.3.3 Ratio of Variances

### **Theorem — F-test**


$$
F = \frac{S_X^2}{S_Y^2} \sim F_{n_X-1, n_Y-1}
$$



---

# 6.4 Software-Based Hypothesis Testing (CAS, R, Excel)

### **Principle — Software-Assisted Testing**
Software can compute:
- p-values  
- critical values  
- likelihood ratios  
- power curves  
- test statistics for Z, t, chi-square, F tests  

### **Theorem — Deterministic Output**
Given identical input and deterministic functions, CAS, R, and Excel produce identical test results up to machine precision.

### **Corollary — Reproducibility**
Scripts and parameters must be saved to ensure reproducibility.

---

# End of Theorem Compendium
