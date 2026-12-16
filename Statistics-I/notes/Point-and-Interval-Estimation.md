# 📘 Statistics I – Unit V  
## Theorem Compendium  
### Point and Interval Estimation

---

# 5.1 Introduction to Point Estimation

### **Definition — Point Estimator**
A **point estimator** of a parameter $\theta$ is a statistic $\hat{\theta} = g(X_1,\dots,X_n)$ used to estimate $\theta$.

### **Definition — Estimate**
The numerical value obtained from the estimator:


$$
\hat{\theta}(x_1,\dots,x_n).
$$



### **Definition — Parameter vs. Statistic**
- **Parameter:** numerical characteristic of a population.  
- **Statistic:** numerical characteristic computed from a sample.

---

# 5.2 Properties of Point Estimators

### **Definition — Unbiasedness**
An estimator $\hat{\theta}$ is **unbiased** if:


$$
E(\hat{\theta}) = \theta.
$$



### **Definition — Consistency**
$\hat{\theta}$ is **consistent** if:


$$
\hat{\theta} \xrightarrow{P} \theta \quad \text{as } n\to\infty.
$$



### **Definition — Efficiency**
Among unbiased estimators, $\hat{\theta}_1$ is **more efficient** than $\hat{\theta}_2$ if:


$$
Var(\hat{\theta}_1) < Var(\hat{\theta}_2).
$$



### **Definition — Sufficiency**
A statistic $T(X)$ is **sufficient** for parameter $\theta$ if:


$$
f(x|\theta) = g(T(x),\theta)h(x),
$$


i.e., the conditional distribution of the sample given $T$ does not depend on $\theta$.

### **Theorem — Factorization Criterion (Neyman–Fisher)**
A statistic $T(X)$ is sufficient for $\theta$ iff:


$$
f(x_1,\dots,x_n|\theta) = h(x_1,\dots,x_n)\, g(T(x_1,\dots,x_n),\theta).
$$



---

# 5.3 Mean Squared Error (MSE), Loss, Risk, Bias

### **Definition — Bias**


$$
\text{Bias}(\hat{\theta}) = E(\hat{\theta}) - \theta.
$$



### **Definition — Mean Squared Error (MSE)**


$$
\text{MSE}(\hat{\theta}) = E[(\hat{\theta}-\theta)^2]
= Var(\hat{\theta}) + \text{Bias}(\hat{\theta})^2.
$$



### **Definition — Loss Function**
A function $L(\theta,\hat{\theta})$ measuring the cost of estimating $\theta$ by $\hat{\theta}$.

### **Definition — Risk Function**


$$
R(\theta,\hat{\theta}) = E[L(\theta,\hat{\theta})].
$$



### **Definition — Admissibility**
An estimator $\hat{\theta}$ is **admissible** if no other estimator has uniformly lower risk.

---

# 5.4 Efficiency, Fisher Information, Rao–Cramér Inequality

### **Definition — Fisher Information**
For density $f(x|\theta)$:


$$
I(\theta) = E\left[\left(\frac{\partial}{\partial\theta}\log f(X|\theta)\right)^2\right].
$$



### **Theorem — Cramér–Rao Lower Bound (CRLB)**
For any unbiased estimator $\hat{\theta}$:


$$
Var(\hat{\theta}) \ge \frac{1}{I(\theta)}.
$$



### **Corollary — Efficiency**
An unbiased estimator achieving the CRLB is **efficient**.

### **Lemma — Fisher Information for i.i.d. Samples**
If $X_1,\dots,X_n$ are i.i.d.:


$$
I_n(\theta) = n I_1(\theta).
$$



---

# 5.5 Methods for Constructing Point Estimators

## 5.5.1 Maximum Likelihood Estimation (MLE)

### **Definition — Likelihood Function**


$$
L(\theta|x_1,\dots,x_n) = \prod_{i=1}^n f(x_i|\theta).
$$



### **Definition — MLE**


$$
\hat{\theta}_{MLE} = \arg\max_{\theta} L(\theta|x_1,\dots,x_n).
$$



### **Theorem — Invariance Property of MLE**
If $\hat{\theta}_{MLE}$ is the MLE of $\theta$, then for any function $g$:


$$
g(\hat{\theta}_{MLE})
$$


is the MLE of $g(\theta)$.

---

## 5.5.2 Method of Moments (MoM)

### **Definition — Method of Moments Estimator**
Solve:


$$
m_k = E(X^k|\theta)
$$


and equate sample moments:


$$
\frac{1}{n}\sum_{i=1}^n X_i^k = m_k.
$$



### **Theorem — Existence and Uniqueness**
If the moment equations uniquely determine $\theta$, the MoM estimator exists and is unique.

---

## 5.5.3 Least Squares Estimation (LS)

### **Definition — Least Squares Estimator**
Given model $y_i = g(x_i,\theta) + \epsilon_i$, LS estimator minimizes:


$$
Q(\theta) = \sum_{i=1}^n (y_i - g(x_i,\theta))^2.
$$



### **Theorem — LS = MLE for Normal Errors**
If $\epsilon_i \sim N(0,\sigma^2)$, then LS estimator is the MLE.

---

## 5.5.4 Bayesian Estimation

### **Definition — Prior Distribution**


$$
\pi(\theta)
$$



### **Definition — Posterior Distribution**


$$
\pi(\theta|x) = \frac{f(x|\theta)\pi(\theta)}{\int f(x|\theta)\pi(\theta)d\theta}.
$$



### **Definition — Bayes Estimator**
Under loss $L$:


$$
\hat{\theta}_{Bayes} = \arg\min_{\hat{\theta}} E[L(\theta,\hat{\theta})|x].
$$



### **Theorem — Bayes Estimator under Squared Error Loss**


$$
\hat{\theta}_{Bayes} = E[\theta|x].
$$



---

# 5.6 Sufficiency, Factorization, Rao–Blackwell

### **Theorem — Factorization Criterion**
A statistic $T(X)$ is sufficient for $\theta$ iff:


$$
f(x|\theta) = h(x)g(T(x),\theta).
$$



### **Definition — Rao–Blackwell Improvement**
Given estimator $\hat{\theta}$ and sufficient statistic $T$:


$$
\hat{\theta}_{RB} = E[\hat{\theta}|T].
$$



### **Theorem — Rao–Blackwell**


$$
Var(\hat{\theta}_{RB}) \le Var(\hat{\theta}).
$$



### **Corollary — UMVUE**
If $\hat{\theta}$ is unbiased and $T$ is complete and sufficient, then Rao–Blackwellization yields the **unique minimum-variance unbiased estimator (UMVUE)**.

---

# 5.7 Introduction to Interval Estimation

### **Definition — Confidence Interval**
An interval $[L(X), U(X)]$ such that:


$$
P(L(X) \le \theta \le U(X)) = 1 - \alpha.
$$



### **Definition — Confidence Coefficient**


$$
1 - \alpha.
$$



### **Definition — Margin of Error**


$$
E = \frac{U(X) - L(X)}{2}.
$$



---

# 5.8 Pivot Method for Confidence Intervals

### **Definition — Pivot**
A pivot is a function $Z(X,\theta)$ whose distribution does not depend on $\theta$.

### **Theorem — Pivot-Based Confidence Interval**
If $Z(X,\theta)$ has known distribution:


$$
P(a \le Z(X,\theta) \le b) = 1 - \alpha,
$$


solve inequalities for $\theta$ to obtain CI.

### **Examples of Pivots**
- Normal mean (known variance):  
  

$$
  Z = \frac{\bar{X}-\mu}{\sigma/\sqrt{n}}.
  $$


- Normal mean (unknown variance):  
  

$$
  T = \frac{\bar{X}-\mu}{S/\sqrt{n}}.
  $$


- Variance:  
  

$$
  \frac{(n-1)S^2}{\sigma^2} \sim \chi^2_{n-1}.
  $$



---

# 5.9 Confidence Coefficient, Error Bounds, Significance

### **Definition — Significance Level**


$$
\alpha = P(\text{Type I error}).
$$



### **Definition — Error Bound**
For mean:


$$
E = z_{\alpha/2}\frac{\sigma}{\sqrt{n}}.
$$



### **Corollary — CI Length**


$$
\text{Length} = 2E.
$$



### **Lemma — Effect of Sample Size**
CI length decreases as $n^{-1/2}$.

---

# 5.10 Estimation via CAS, R, Excel

### **Principle — Software-Assisted Estimation**
Software can compute:
- MLEs  
- MoM estimators  
- LS estimators  
- Bayesian posteriors  
- Confidence intervals  
- Fisher information  

### **Theorem — Deterministic Output**
Given identical input and deterministic functions, CAS, R, and Excel produce identical results up to machine precision.

### **Corollary — Reproducibility**
Scripts and parameters must be saved to ensure reproducibility.

---

# End of Theorem Compendium
