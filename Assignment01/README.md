# User Authentication using Biometric Features

## Advanced Biometric Systems and Security (AI461) — Assignment 1

**Student:** Aditya Gaur  
**Roll Number:** U23AI095  
**Institute:** Sardar Vallabhbhai National Institute of Technology (SVNIT)

---

## Objective

This assignment evaluates the performance of a biometric authentication system using the supplied biometric feature dataset.

The experiment compares two matching criteria:

- **Euclidean Distance**
- **Cosine Similarity**

The evaluation follows the assignment specification by computing:

- Genuine score distribution
- Impostor score distribution
- False Acceptance Rate (FAR)
- False Rejection Rate (FRR)
- Receiver Operating Characteristic (ROC)
- Equal Error Rate (EER)
- Decidability Index

The final objective is to determine which matching criterion performs better on the given biometric dataset.

---

## Dataset

The supplied dataset contains biometric feature vectors for **100 users**.

| Property | Value |
|---|---:|
| Users | 100 |
| Samples per user | 10 |
| Enrollment samples per user | 5 |
| Test samples per user | 5 |
| Features per sample | 144 |
| Total samples | 1000 |

The first five samples of every user are used for enrollment, while the remaining five samples are used for testing.

The raw dataset is stored as:

```text
144 features × 1000 samples
```

and is converted to:

```text
1000 samples × 144 features
```

for the matching experiment.

---

## Methodology

### 1. Enrollment and Test Split

For each user:

```text
Samples 1–5   → Enrollment
Samples 6–10  → Test
```

This gives:

```text
Enrollment samples = 100 × 5 = 500
Test samples       = 100 × 5 = 500
```

### 2. Template Generation

A single biometric template is generated for every user by taking the element-wise mean of the five enrollment feature vectors.

For user `u`:

```text
Template(u) = Mean(Sample 1, Sample 2, Sample 3, Sample 4, Sample 5)
```

Therefore, the final template matrix contains:

```text
100 templates × 144 features
```

### 3. Matching

Every test sample is compared with all 100 user templates.

```text
500 test samples × 100 templates = 50,000 comparisons
```

These comparisons consist of:

```text
Genuine comparisons  = 500
Impostor comparisons = 49,500
Total comparisons    = 50,000
```

A genuine comparison occurs when a test sample is matched with the template of the same user. An impostor comparison occurs when the test sample is matched with a different user's template.

---

## Matching Criteria

### Euclidean Distance

For a test vector `x` and template `T`:

```text
d(x, T) = sqrt(sum((x_i - T_i)^2))
```

Interpretation:

```text
Smaller distance → Better match
Larger distance  → Poorer match
```

### Cosine Similarity

For a test vector `x` and template `T`:

```text
cos(x, T) = (x · T) / (||x|| ||T||)
```

Interpretation:

```text
Larger similarity → Better match
Smaller similarity → Poorer match
```

---

## Performance Evaluation

### Genuine Distribution

The genuine distribution contains the matching scores obtained by comparing each test sample with the correct user's template.

```text
500 genuine scores
```

### Impostor Distribution

The impostor distribution contains the matching scores obtained by comparing test samples with templates belonging to different users.

```text
49,500 impostor scores
```

### False Acceptance Rate (FAR)

FAR measures the proportion of impostor comparisons that are incorrectly accepted.

For Euclidean distance:

```text
FAR(t) = Number of impostor distances ≤ t
         --------------------------------
         Total number of impostor comparisons
```

For cosine similarity:

```text
FAR(t) = Number of impostor similarities ≥ t
         ----------------------------------
         Total number of impostor comparisons
```

### False Rejection Rate (FRR)

FRR measures the proportion of genuine comparisons that are incorrectly rejected.

For Euclidean distance:

```text
FRR(t) = Number of genuine distances > t
         -------------------------------
         Total number of genuine comparisons
```

For cosine similarity:

```text
FRR(t) = Number of genuine similarities < t
         ---------------------------------
         Total number of genuine comparisons
```

### Receiver Operating Characteristic (ROC)

The ROC curve evaluates the matcher over different decision thresholds.

- **X-axis:** False Acceptance Rate (FAR)
- **Y-axis:** True Acceptance Rate (TAR)

where:

```text
TAR = 1 - FRR
```

The **Area Under the Curve (AUC)** is also reported as a summary measure of discrimination performance.

### Equal Error Rate (EER)

EER represents the operating point where FAR and FRR are approximately equal.

A lower EER indicates better biometric authentication performance.

### Decidability Index

The decidability index `d'` measures the separation between genuine and impostor score distributions.

```text
d' = |μg - μi| / sqrt((σg² + σi²) / 2)
```

where:

- `μg` = mean genuine score
- `μi` = mean impostor score
- `σg` = standard deviation of genuine scores
- `σi` = standard deviation of impostor scores

Higher `d'` indicates better separation.

---

## Results

The experiment was performed using the supplied dataset.

| Metric | Euclidean Distance | Cosine Similarity |
|---|---:|---:|
| Genuine comparisons | 500 | 500 |
| Impostor comparisons | 49,500 | 49,500 |
| Genuine mean | 291.616047 | 0.989501 |
| Genuine standard deviation | 135.459734 | 0.010957 |
| Impostor mean | 703.822776 | 0.960376 |
| Impostor standard deviation | 301.791799 | 0.018366 |
| AUC | 0.949556 | **0.968943** |
| EER | 11.5556% | **8.4616%** |
| Decidability Index (d') | 1.762246 | **1.925934** |

---

## Result Analysis

Cosine similarity performs better than Euclidean distance on the supplied biometric dataset.

The comparison shows:

- **Lower EER:** 8.4616% vs. 11.5556%
- **Higher AUC:** 0.968943 vs. 0.949556
- **Higher Decidability Index:** 1.925934 vs. 1.762246

Therefore, cosine similarity provides better separation between genuine and impostor comparisons and achieves better overall authentication performance for this dataset.

---

## Conclusion

**Cosine Similarity is the better matching criterion for this biometric authentication experiment.**

It provides:

```text
EER  = 8.4616%
AUC  = 0.968943
d'   = 1.925934
```

compared with:

```text
EER  = 11.5556%
AUC  = 0.949556
d'   = 1.762246
```

Hence, cosine similarity achieves better biometric authentication performance on the supplied feature dataset.

---
