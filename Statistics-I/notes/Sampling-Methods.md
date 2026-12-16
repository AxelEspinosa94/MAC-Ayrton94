
---

# 📘 Statistics I – Unit IV  
## Theorem Compendium  
### Sampling Methods

---

## 4.1 Simple Random Sampling (SRS)

### **Definition — Simple Random Sample (SRS)**
A sample of size $n$ drawn from a population of size $N$ is a **simple random sample** if every subset of size $n$ has the same probability of being selected.

### **Theorem — Unbiasedness of the Sample Mean under SRS**
Let $X_1, \dots, X_n$ be an SRS from a finite population with mean $\mu$.  
Then:

$$
E(\bar{X}) = \mu.
$$

### **Theorem — Variance of the Sample Mean under SRS**

$$
Var(\bar{X}) = \frac{\sigma^2}{n}\left(1 - \frac{n}{N}\right),
$$

where $\sigma^2$ is the population variance.

### **Corollary — Finite Population Correction (FPC)**

$$
\text{FPC} = \sqrt{1 - \frac{n}{N}}.
$$

---

## 4.2 Sample Size Determination

### **Definition — Margin of Error**
For estimating a mean:

$$
E = z_{\alpha/2}\frac{\sigma}{\sqrt{n}}.
$$

### **Theorem — Sample Size for Mean Estimation**

$$
n = \left( \frac{z_{\alpha/2}\sigma}{E} \right)^2.
$$

### **Theorem — Sample Size for Proportion Estimation**

$$
n = \frac{z_{\alpha/2}^2 p(1-p)}{E^2}.
$$

### **Corollary — Conservative Proportion Sample Size**
If $p$ unknown:

$$
n = \frac{z_{\alpha/2}^2}{4E^2}.
$$

---

## 4.3 Stratified Random Sampling

### **Definition — Stratified Sampling**
The population is divided into homogeneous groups (strata), and SRS is performed within each stratum.

### **Theorem — Stratified Estimator of the Mean**

$$
\bar{X}_{st} = \sum_{h=1}^L W_h \bar{X}_h,
$$

where $W_h = \frac{N_h}{N}$.

### **Theorem — Variance of Stratified Mean**

$$
Var(\bar{X}_{st}) = \sum_{h=1}^L W_h^2 \frac{\sigma_h^2}{n_h}\left(1 - \frac{n_h}{N_h}\right).
$$

### **Corollary — Neyman Optimal Allocation**
To minimize variance:

$$
n_h = n \frac{N_h\sigma_h}{\sum_{k=1}^L N_k\sigma_k}.
$$

---

## 4.4 Cluster Sampling

### **Definition — Cluster Sampling**
The population is divided into clusters; a subset of clusters is sampled, and all (or some) elements within selected clusters are observed.

### **Theorem — Cluster Sampling Mean Estimator**
For one-stage cluster sampling:

$$
\bar{X}_{cl} = \frac{1}{M}\sum_{i=1}^M \bar{X}_{i},
$$

where $M$ is the number of sampled clusters.

### **Theorem — Variance of Cluster Sampling Estimator**

$$
Var(\bar{X}_{cl}) = \frac{1}{M}\left(1 - \frac{M}{C}\right) S_{\bar{X}}^2,
$$

where $C$ is total number of clusters.

### **Lemma — Cluster Sampling Efficiency**
Cluster sampling is efficient when **within-cluster heterogeneity is high** and **between-cluster homogeneity is high**.

---

## 4.5 Systematic Sampling

### **Definition — Systematic Sampling**
Select every $k$-th element after a random start:

$$
k = \frac{N}{n}.
$$

### **Theorem — Unbiasedness of Systematic Sampling Mean**
If the population is randomly ordered:

$$
E(\bar{X}_{sys}) = \mu.
$$

### **Lemma — Risk of Periodicity**
Systematic sampling may be biased if the population has periodic patterns aligned with the sampling interval.

---

## 4.6 Multistage Sampling

### **Definition — Multistage Sampling**
Sampling is performed in multiple stages, typically combining cluster sampling and SRS.

### **Theorem — Two-Stage Sampling Variance**
For two-stage sampling:

$$
Var(\bar{X}) = Var_1(E_2(\bar{X})) + E_1(Var_2(\bar{X})),
$$

where subscripts denote stage-level expectations and variances.

### **Corollary — Multistage Efficiency**
Multistage sampling reduces cost when:
- Primary sampling units are expensive to enumerate,
- Secondary units are numerous.

---

## 4.7 Non-Probabilistic Sampling

### **Definition — Non-Probabilistic Sampling**
Sampling methods where selection probabilities are unknown or uncontrolled.

Types include:
- Convenience sampling  
- Judgment sampling  
- Quota sampling  
- Snowball sampling  

### **Theorem — Bias in Non-Probabilistic Sampling**
Non-probabilistic samples generally produce **biased estimators**:

$$
E(\hat{\theta}) \neq \theta.
$$

### **Lemma — Lack of Variance Formula**
Since selection probabilities are unknown, variance of estimators cannot be computed analytically.

---

## 4.8 Sample Size via CAS, R, Excel

### **Principle — Software-Assisted Sample Size Calculation**
Software can compute:
- Required sample size for means,
- Required sample size for proportions,
- Power-based sample size,
- Stratified sample size allocation.

### **Theorem — Deterministic Output**
Given identical inputs, CAS, R, and Excel produce identical sample size results up to machine precision.

### **Corollary — Reproducibility Requirement**
Scripts and parameters must be saved to ensure reproducibility.

---

# End of Theorem Compendium

---

