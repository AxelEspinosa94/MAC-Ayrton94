---
title: "Statistics I – Unit IV – Extraordinary Exam Exercise Notebook"
author: "Axel – MAC"
---

# Statistics I – Unit IV  
## Exercise Notebook – Extraordinary Level  
### Sampling Methods

---

# 4.1 Simple Random Sampling (SRS)

### **Exercise 4.1.1 — Identifying SRS**
For each scenario, determine whether the sampling method is **simple random sampling**. Justify your answer.

1. A researcher selects 50 students by drawing their IDs from a box containing all student IDs.  
2. A researcher selects every 10th student from an alphabetical list.  
3. A researcher selects 50 students, but only from those who attend morning classes.  
4. A researcher selects 50 students using a random number generator applied to the full student database.

---

### **Exercise 4.1.2 — Properties of SRS**
Let a population have mean $\mu$ and variance $\sigma^2$. A simple random sample of size $n$ is drawn.

1. Show that the sample mean $\bar{X}$ is unbiased.  
2. Derive the variance of $\bar{X}$ including the finite population correction (FPC).  
3. Explain when the FPC can be ignored.

---

### **Exercise 4.1.3 — SRS Estimation**
A population has size $N = 10{,}000$. A simple random sample of size $n = 200$ yields a sample mean of 52 and sample variance of 25.

1. Compute the estimated standard error of the mean with FPC.  
2. Compute the estimated standard error ignoring FPC.  
3. Explain the difference.

---

# 4.2 Sample Size Determination

### **Exercise 4.2.1 — Sample Size for Mean**
A researcher wants to estimate the average time spent on a website with margin of error $E = 2$ minutes at 95% confidence. The population standard deviation is estimated as $\sigma = 15$.

1. Compute the required sample size.  
2. Explain how the sample size changes if the margin of error is reduced to $E = 1$.  
3. Explain how the sample size changes if confidence level increases to 99%.

---

### **Exercise 4.2.2 — Sample Size for Proportion**
A company wants to estimate the proportion of customers who prefer a new product. Desired margin of error is $E = 0.03$ at 95% confidence.

1. Compute the required sample size assuming $p = 0.5$.  
2. Compute the required sample size assuming $p = 0.2$.  
3. Explain why using $p = 0.5$ is conservative.

---

### **Exercise 4.2.3 — Power-Based Sample Size**
A researcher wants to detect a mean difference of 5 units with standard deviation 20, significance level 0.05, and power 0.9.

1. Write the formula for power-based sample size for a one-sample z-test.  
2. Compute the required sample size.  
3. Explain why power-based sample sizes are typically larger than margin-of-error-based sizes.

---

# 4.3 Stratified Random Sampling

### **Exercise 4.3.1 — Stratified Mean Estimator**
A population is divided into three strata:

| Stratum | Size $N_h$ | Sample size $n_h$ | Sample mean $\bar{X}_h$ |
|--------|--------------|----------------------|----------------------------|
| 1      | 500          | 50                   | 40                         |
| 2      | 300          | 30                   | 55                         |
| 3      | 200          | 20                   | 60                         |

1. Compute the stratified mean estimator.  
2. Compute the weights $W_h$.  
3. Interpret the result.

---

### **Exercise 4.3.2 — Stratified Variance**
Using the same data, assume stratum variances:

| Stratum | $\sigma_h^2$ |
|--------|-----------------|
| 1      | 100             |
| 2      | 150             |
| 3      | 200             |

1. Compute the variance of the stratified mean estimator.  
2. Compute the standard error.  
3. Explain why stratification reduces variance.

---

### **Exercise 4.3.3 — Neyman Allocation**
Using the same strata:

1. Compute the optimal allocation $n_h$ for a total sample size of $n = 150$.  
2. Compare with proportional allocation.  
3. Explain why Neyman allocation is more efficient.

---

# 4.4 Cluster Sampling

### **Exercise 4.4.1 — One-Stage Cluster Sampling**
A population consists of 40 clusters. A researcher randomly selects 8 clusters and measures all elements inside them. The cluster means are:



$$
\{42, 45, 47, 50, 52, 55, 60, 63\}
$$



1. Compute the cluster sampling mean estimator.  
2. Compute the sample variance of cluster means.  
3. Compute the standard error of the estimator.

---

### **Exercise 4.4.2 — Cluster Sampling Efficiency**
Explain why cluster sampling is efficient when:

1. Within-cluster variance is high.  
2. Between-cluster variance is low.

Provide a numerical example illustrating this.

---

### **Exercise 4.4.3 — Two-Stage Cluster Sampling**
A population has 100 clusters. A researcher samples 10 clusters, then samples 5 elements from each selected cluster.

1. Write the formula for the two-stage estimator of the mean.  
2. Write the formula for its variance.  
3. Explain how increasing the number of clusters vs. increasing the number of elements per cluster affects variance.

---

# 4.5 Systematic Sampling

### **Exercise 4.5.1 — Systematic Sampling Procedure**
A population has size $N = 10{,}000$. A sample of size $n = 200$ is desired.

1. Compute the sampling interval $k$.  
2. Describe how to select the sample.  
3. Explain when systematic sampling is unbiased.

---

### **Exercise 4.5.2 — Periodicity Problem**
Give an example of a population where systematic sampling produces a biased sample due to periodicity.  
Explain how to detect and avoid this issue.

---

### **Exercise 4.5.3 — Systematic vs. SRS**
Compare systematic sampling and simple random sampling in terms of:

1. Variance  
2. Implementation cost  
3. Risk of bias

---

# 4.6 Multistage Sampling

### **Exercise 4.6.1 — Two-Stage Sampling**
A researcher samples 20 schools (primary units), then samples 10 students from each school.

1. Write the estimator for the overall mean.  
2. Write the variance decomposition formula.  
3. Explain why multistage sampling is cheaper than SRS.

---

### **Exercise 4.6.2 — Three-Stage Sampling**
Describe a three-stage sampling design for estimating average household income in a country.  
Explain how variance is controlled at each stage.

---

### **Exercise 4.6.3 — Multistage vs. Cluster Sampling**
Explain the difference between:

1. One-stage cluster sampling  
2. Two-stage cluster sampling  
3. Multistage sampling

Provide examples for each.

---

# 4.7 Non-Probabilistic Sampling

### **Exercise 4.7.1 — Bias in Non-Probabilistic Sampling**
Explain why each of the following sampling methods is biased:

1. Convenience sampling  
2. Judgment sampling  
3. Snowball sampling

Provide a real-world example for each.

---

### **Exercise 4.7.2 — Variance Issues**
Explain why variance cannot be computed analytically for non-probabilistic samples.  
Provide an example illustrating this.

---

### **Exercise 4.7.3 — When Non-Probabilistic Sampling Is Used**
Give three scenarios where non-probabilistic sampling is acceptable or necessary.  
Explain the risks.

---

# 4.8 Sample Size via CAS, R, Excel

### **Exercise 4.8.1 — R Sample Size Calculation**
Write R code to compute:

1. Sample size for estimating a mean  
2. Sample size for estimating a proportion  
3. Sample size for detecting a difference in means (power analysis)

---

### **Exercise 4.8.2 — Excel Sample Size Tools**
Explain how to compute sample size in Excel using:

1. Built-in functions  
2. Data Analysis Toolpak  
3. Solver

---

### **Exercise 4.8.3 — CAS Derivation**
Using a CAS (Mathematica, Maple, etc.):

1. Derive the sample size formula for a mean.  
2. Derive the sample size formula for a proportion.  
3. Explain how symbolic computation helps avoid algebraic mistakes.

---

# End of Exercise Notebook
