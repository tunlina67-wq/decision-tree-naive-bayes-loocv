# Decision Tree & Naïve Bayes Classification with LOOCV Evaluation

A data mining project that classifies employees as **Senior** or **Junior** using two classic algorithms, a **Decision Tree (ID3 / information gain)** and **Naïve Bayes**, both calculated step by step in Excel and evaluated with **Leave-One-Out Cross-Validation (LOOCV)**.

📄 **Quick view:** [Slides (PDF)](presentation.pdf) · [Decision tree calculations (PDF)](decision_tree_calculations.pdf)

## Dataset
- **165 employee records** (grouped into 11 attribute combinations with counts)
- **Class attribute:** `status`, with Senior = 52 and Junior = 113
- **Attributes:** `department`, `age`, `salary`

## Method

### 1. Decision Tree (information gain)
| Attribute | Information gain |
|---|---|
| Department | 0.048 bits |
| Age | 0.425 bits |
| **Salary** | **0.537 bits** ✅ |

`Info(D) = 0.899 bits`. **Salary** has the highest information gain, so it was chosen as the root splitting attribute.

### 2. Naïve Bayes
Calculated prior probabilities, class likelihoods (conditional probabilities) and posterior probabilities for each class, then predicted the class with the highest posterior.

### 3. LOOCV evaluation
Each of the 11 groups was left out in turn, the model was rebuilt on the rest, and the held-out group was predicted.

## Results
- **Decision Tree:** Salary remained the best splitting attribute in all 11 LOOCV iterations, so the tree is stable.
- **Naïve Bayes (LOOCV, Senior = positive class):**

| | Predicted Senior | Predicted Junior |
|---|---|---|
| **Actual Senior** | 1 | 4 |
| **Actual Junior** | 0 | 6 |

| Metric | Value |
|---|---|
| Accuracy | 63.6% |
| Precision | 1.00 |
| Recall / Sensitivity | 0.20 |
| Specificity | 1.00 |
| F1 score | 0.33 |

**Insight:** Naïve Bayes leaned toward the majority class (Junior) because of its higher prior and zero-frequency probabilities. Laplace smoothing would be a natural next improvement.

## Files
| File | Description |
|---|---|
| `presentation.pdf` / `.pptx` | Project slides |
| `decision_tree_calculations.pdf` / `.docx` | Step-by-step entropy and information gain calculations |
| `decision_tree_loocv.xlsx` | Decision tree LOOCV, one sheet per iteration |
| `naive_bayes_loocv.xlsx` | Naïve Bayes calculations, LOOCV and confusion matrix |

## Skills
Classification · Decision Trees (entropy, information gain) · Naïve Bayes · Cross-validation (LOOCV) · Confusion matrix and evaluation metrics · Excel

## Author
**Tun Lin Aung** – [GitHub](https://github.com/tunlina67-wq)
