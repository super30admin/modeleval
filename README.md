# Model Evaluation Deep Dive — FAANG-Level Hands-On

**Goal:** Master evaluation choices under class imbalance and costs: ROC vs PR, thresholds, calibration, and confidence intervals.

**Outcome:** Students can:
- compute core metrics correctly,
- choose metrics aligned with product goals,
- tune decision thresholds using costs,
- diagnose calibration and improve it.

---

# How to Start

1. **Fork** this repository.  
2. Open `eval_student_lab.ipynb` in **Google Colab**.  
3. Complete all **TODO** sections.  
4. **Restart runtime → Run All** cells.  
5. Push changes and submit a **Pull Request**.  

⚠️ **Do NOT edit notebooks directly on GitHub.**

---

## Lab Rules (FAANG Style)

- ✅ Always separate ranking quality (ROC-AUC) from probability quality (calibration)
- ✅ Under imbalance, prioritize PR-AUC and threshold metrics
- ✅ Report uncertainty (bootstrap CI)
- ✅ Never pick thresholds on the test/holdout set

---

# Dataset

Default: synthetic imbalanced binary classification (repeatable).  
Optional: Kaggle Titanic (`data/titanic/train.csv`) to connect to real data.

---

## Section 1 — Confusion Matrix Metrics

### Task 1.1: Implement metrics from scratch

- precision, recall, F1
- TPR/FPR

**Checkpoint Questions:**

- When can accuracy be misleading?

---

## Section 2 — ROC vs PR

### Task 2.1: Compute ROC-AUC and PR-AUC

**FAANG Gotcha:**

- PR curves depend strongly on base rate; always report base rate.

---

## Section 3 — Thresholding with Costs

### Task 3.1: Choose threshold to minimize expected cost

**Interview Angle:**

- How do you pick a threshold if false negatives cost 10x false positives?

---

## Section 4 — Calibration

### Task 4.1: Reliability diagram + ECE

### Task 4.2: Temperature scaling (post-hoc)

---

## Section 5 — Uncertainty (Bootstrap CI)

### Task 5.1: Bootstrap CI for PR-AUC

---

## Submission Expectations

- Completed notebook
- Clear explanations for metric choices
- Threshold selected using validation, not test
- ECE reported and discussed

---

## FAANG Interview Evaluation Rubric

| Skill                          | Evaluated |
|-------------------------------|-----------|
| Metric correctness             | ✅        |
| Metric-product alignment       | ✅        |
| Calibration reasoning          | ✅        |
| Thresholding / cost reasoning  | ✅        |
| Statistical thinking (CI)      | ✅        |

---

## Stretch Problems (Optional)

- Compare calibration before/after isotonic regression (sklearn)
- Build a small “metric decision tree” for product scenarios
