<!--
  ╔══════════════════════════════════════════════════════════════════════╗
  ║  README for Credit-Card-Customer-Segmentation                        ║
  ║  Author: Jeel Prajapati                                              ║
  ║                                                                      ║
  ║  ▸ To set your video: find "YOUR_VIDEO_ID" below and replace it      ║
  ║    with the real YouTube ID (the 11 characters after youtu.be/).     ║
  ║  ▸ All images live in /assets. Keep the folder when you upload.      ║
  ╚══════════════════════════════════════════════════════════════════════╝
-->

<!-- ════════════════════════ HEADER ════════════════════════ -->

<div align="center">
  <img src="assets/header.gif" alt="Credit Card Customer Segmentation — animated header" width="100%" />
</div>

<div align="center">
  <img src="assets/logo.png" alt="Project logo" width="110" />
  <h1>Credit Card Customer Segmentation</h1>
  <h3>Turning 8,950 anonymous cardholders into 4 customer types a bank can actually act on</h3>
  <p><i>Unsupervised Machine Learning · K-Means · Agglomerative (Ward) · DBSCAN · scikit-learn</i></p>
</div>

<!-- ════════════════════════ BADGES ════════════════════════ -->

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-1.x-013243?style=flat-square&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Algorithms](https://img.shields.io/badge/Algorithms-3-00C2A8?style=flat-square)
![Segments](https://img.shields.io/badge/Segments-4-FFB703?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-success?style=flat-square)

![Stars](https://img.shields.io/github/stars/jeelprajapati0606/Credit-Card-Customer-Segmentation?style=social)
![Forks](https://img.shields.io/github/forks/jeelprajapati0606/Credit-Card-Customer-Segmentation?style=social)

</div>

<!-- ════════════════════════ BUTTONS ════════════════════════ -->

<div align="center">

[![Python Notebook](https://img.shields.io/badge/📓_PYTHON_FILE-Open_the_Notebook-3776AB?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/jeelprajapati0606/Credit-Card-Customer-Segmentation/blob/main/Customer%20Segmentation/CreditCardSegmentation_UnsupervisedLearning.ipynb)
[![Question File](https://img.shields.io/badge/📝_QUESTION_FILE-Read_Brief-FFB703?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](assets/Question_File.pdf)
[![Theory PDF](https://img.shields.io/badge/📘_THEORY_PDF-Learn_the_Math-E53935?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](assets/Credit_Card_Segmentation_Theory.pdf)
[![Video](https://img.shields.io/badge/▶️_VIDEO_EXPLANATION-Watch_Walkthrough-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.dropbox.com/scl/fi/hb5230hq1t0odsua13yva/cc.mp4?rlkey=gphi755sa9gjj3qjl2ods98ng&st=jk2sptq3&dl=0)

[![Dataset](https://img.shields.io/badge/🗂️_DATASET-Kaggle_CC_GENERAL-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://github.com/jeelprajapati0606/Credit-Card-Customer-Segmentation/blob/main/Customer%20Segmentation/CC%20GENERAL.csv)
[![Report Bug](https://img.shields.io/badge/🐛_REPORT-Bug-555555?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jeelprajapati0606/Credit-Card-Customer-Segmentation/issues)
[![Star Repo](https://img.shields.io/badge/⭐_STAR-This_Repo-FF5A5F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/jeelprajapati0606/Credit-Card-Customer-Segmentation)

</div>

> **Note on the buttons:** the *Python File*, *Question File* and *Theory PDF* buttons open files that live inside this repository. The *Video* button points to a placeholder — replace `YOUR_VIDEO_ID` in the link with your own YouTube ID before publishing.

---

<!-- ════════════════════════ TOC ════════════════════════ -->

## 📑 Table of Contents

<details open>
<summary><b>Click to expand / collapse the map of this document</b></summary>

| # | Section | What you will find |
|---|---------|--------------------|
| 1 | [The Business Problem](#1-the-business-problem) | Why a bank needs segments, explained like a story |
| 2 | [Why Unsupervised Learning?](#2-why-unsupervised-learning) | Clustering vs classification, in plain words |
| 3 | [Dataset Overview](#3-dataset-overview) | 8,950 cardholders, 17 behavioural columns |
| 4 | [Project Pipeline](#4-project-pipeline) | Mermaid flow-chart of the entire project |
| 5 | [Exploratory Data Analysis](#5-step-1--exploratory-data-analysis) | Distributions, correlations, the 80/20 check |
| 6 | [Feature Engineering & Preprocessing](#6-step-2--feature-engineering--preprocessing) | 4 new ratios, outliers, log1p, scaling |
| 7 | [Model 1 — K-Means](#7-step-3--model-1-k-means) | Elbow, silhouette, the 4 personas |
| 8 | [Model 2 — Hierarchical](#8-step-4--model-2-agglomerative-hierarchical) | Dendrogram, linkage bake-off, ARI |
| 9 | [Model 3 — DBSCAN](#9-step-5--model-3-dbscan) | k-NN knee, eps grid, the noise story |
| 10 | [Algorithm Comparison](#10-step-6--algorithm-comparison) | Three metrics side by side + stability test |
| 11 | [Deployment Guide](#11-step-7--from-notebook-to-deployment) | joblib, `predict_segment()`, how to score |
| 12 | [Results & Key Findings](#12-results--key-findings) | The one-page summary |
| 13 | [Business Playbook](#13-business-playbook) | What to offer each of the 4 segments |
| 14 | [Tech Stack](#14-tech-stack) | Every library and why it was used |
| 15 | [Project Structure](#15-project-structure) | What every file in the repo is |
| 16 | [How to Run](#16-how-to-run-this-project) | Copy-paste setup instructions |
| 17 | [Limitations & Future Work](#17-limitations--future-work) | Honest gaps + what to build next |
| 18 | [FAQ](#18-faq) | Answers to the questions everyone asks |
| 19 | [Video Explanation](#19-video-explanation) | Walkthrough + credits |

</details>

---

## 1. The Business Problem

> *"A bank has 8,950 credit-card customers. It sends the same offer, the same email and the same upgrade to all of them. Half of that budget is wasted."*

Think about two real customers behind those rows:

| Customer A — "Rohan" | Customer B — "Meera" |
|---|---|
| Spends ₹2,500 a month on the card | Takes ₹1,700 in **cash advances** |
| Buys on 0% EMI during sales | Purchases almost nothing (≈ ₹20) |
| Pays the full bill every month | Pays only the minimum, month after month |
| Zero interest income for the bank — but a happy customer who shops | **High interest income** — but a customer drifting toward debt |
| Wants: travel points, higher limit | Wants: lower interest, a way to convert cash debt to EMI |

Sending Rohan an *interest-rate offer* is pointless. Sending Meera *travel miles* is worse than pointless — it costs money and she never uses it.

**Customer segmentation** is simply the discipline of discovering groups like these **from the data itself**, and then designing a *different* product, message and price for each group.

Because nobody has labelled Rohan or Meera as "premium" or "revolver", no column in the CSV tells us the answer. The pattern has to be **discovered** — that is exactly what clustering does.

<div align="center">
  <img src="assets/18_segment_sizes.png" alt="Segment sizes donut chart" width="620" />
  <br/>
  <sub><b>End result:</b> the 8,950 cardholders split into four roughly equal, business-meaningful segments.</sub>
</div>

### What success looks like

| Before this project | After this project |
|---|---|
| 1 mass email to 8,950 people | 4 campaigns to 4 segments, each with its own message |
| "Who are our best customers?" → a guess | Premium Transactors identified: **1,635 customers** with ~₹2,516 purchases each |
| Cash-advance risk discovered after default | Cash-Advance Only segment flagged: **2,349 customers** with almost zero purchases |
| Wasted marketing spend | Every rupee targets a behaviour that actually exists |

---

## 2. Why Unsupervised Learning?

There are two ways a model can learn. Choosing the wrong one would make the entire project impossible, so it is worth 60 seconds:

| | Supervised learning | **Unsupervised learning (this project)** |
|---|---|---|
| **Needs a target column?** | Yes — e.g. `churn = yes/no` | **No** |
| **Question it answers** | "Predict the label for this row" | "**What structure exists in these rows?**" |
| **Typical algorithms** | Logistic regression, Random Forest, XGBoost | **K-Means, Hierarchical, DBSCAN**, PCA |
| **Metric used** | Accuracy, F1, ROC-AUC | **Silhouette, Davies-Bouldin, Calinski-Harabasz** |
| **Our dataset** | ❌ has no segment/churn/risk label | ✅ perfectly suited |

The dataset is a **6-month behavioural snapshot** — balance, purchases, cash advances, payments. Nowhere in it does it say *"this customer is premium"*. There is nothing to predict, but there is plenty to **discover**. That is the definition of an unsupervised problem: *find the naturally occurring groups, then let a human name them and decide what to do with them.*

> **Key idea of the whole project:** the algorithm produces **numbered groups** (0, 1, 2, 3). The analyst produces the **meaning** ("Premium Transactors"). Both halves are required — a cluster with no business action attached is just a paint job.

---

## 3. Dataset Overview

<div align="center">

| Property | Value |
|---|---|
| **Name** | Credit Card Dataset for Clustering (`CC GENERAL.csv`) |
| **Source** | [Kaggle · arjunbhasin2013/ccdata](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) |
| **Licence** | CC0 — Public Domain |
| **Rows** | **8,950** active cardholders |
| **Columns** | **18** (17 behavioural features + `CUST_ID`) |
| **Period covered** | 6 months of usage, aggregated per customer |
| **Missing values** | 313 in `MINIMUM_PAYMENTS`, 1 in `CREDIT_LIMIT` |
| **Duplicate rows** | 0 |

</div>

### The 17 behavioural features, explained

<details>
<summary><b>📖 Click to open the full data dictionary (17 features in 4 families)</b></summary>

<br/>

**💰 Balance — what the customer owes**

| Column | Meaning |
|---|---|
| `BALANCE` | Balance left in the account to make purchases |
| `BALANCE_FREQUENCY` | How often the balance was updated — 0 to 1 (1 = frequently) |

**🛒 Spending — how the card is used to buy things**

| Column | Meaning |
|---|---|
| `PURCHASES` | Total amount of purchases made from the account |
| `ONEOFF_PURCHASES` | Largest single one-off purchase amount |
| `INSTALLMENTS_PURCHASES` | Amount of purchases bought on instalments (EMI) |
| `PURCHASES_TRX` | Number of purchase transactions |
| `PURCHASES_FREQUENCY` | How often purchases are made — 0 to 1 |
| `ONEOFF_PURCHASES_FREQUENCY` | How often one-off purchases are made — 0 to 1 |
| `PURCHASES_INSTALLMENTS_FREQUENCY` | How often instalment purchases are made — 0 to 1 |

**🏧 Cash advances — withdrawals against the card (high interest, high risk)**

| Column | Meaning |
|---|---|
| `CASH_ADVANCE` | Cash withdrawn in advance by the customer |
| `CASH_ADVANCE_FREQUENCY` | How often cash advance is taken — 0 to 1 |
| `CASH_ADVANCE_TRX` | Number of cash-advance transactions |

**💳 Credit & repayment — head-room and discipline**

| Column | Meaning |
|---|---|
| `CREDIT_LIMIT` | Credit limit of the customer |
| `PAYMENTS` | Total amount the customer has paid back |
| `MINIMUM_PAYMENTS` | Minimum amount paid by the customer |
| `PRC_FULL_PAYMENT` | Percentage of months where the full balance was paid |
| `TENURE` | Months the card has been held |

</details>

### Five facts about this data you should know before modelling

These came straight out of the EDA and each one shaped a later decision:

| # | Fact | Why it matters |
|---|------|----------------|
| 1 | **7,584 of 8,950 customers (84.7%)** have `TENURE = 12`; the mean is 11.5 | Tenure cannot separate anyone — it is nearly constant, so it carries no clustering signal |
| 2 | **2,044 customers (22.8%)** have never made a purchase (`PURCHASES = 0`) | Nearly a quarter of the portfolio is purchase-inactive — a segment must exist for them |
| 3 | The **top 2,346 customers (26.2%)** generate **80% of all purchases** | The 80/20 rule is strong; a small premium group is worth protecting |
| 4 | `PURCHASES` and `ONEOFF_PURCHASES` correlate at **0.92** | Redundant information; distances get double-counted — noted as a limitation |
| 5 | Money columns are heavily **right-skewed** (skew ≈ 1.4–1.8) | Without log + capping, a handful of whales would define every cluster |

> ⚠️ **Data note for this repository:** the `CC GENERAL.csv` committed here appears to be a **trimmed 10-column export** (it stops after `CASH_ADVANCE`, `PURCHASES_FREQUENCY`...), while the notebook and every result below use the **full 18-column Kaggle file**. Before re-running the notebook, download `CC GENERAL.csv` from Kaggle and replace the copy in the repo. Everything else in the notebook runs unchanged.

---

## 4. Project Pipeline

Every stage of the project, end to end:

<div align="center">
  <img src="assets/01_pipeline.png" alt="End-to-end pipeline banner" width="100%" />
</div>

### Mermaid flow-chart of the pipeline

```mermaid
flowchart LR
    A["📥 RAW DATA<br/>CC GENERAL.csv<br/>8,950 × 18"] --> B["🧹 CLEAN<br/>drop CUST_ID<br/>median-impute 314 nulls<br/>drop duplicates"]
    B --> C["🔍 EDA<br/>histograms · heatmap<br/>Pareto · utilisation"]
    C --> D["⚙️ FEATURE ENGINEERING<br/>Monthly_Avg_Purchase<br/>Monthly_Avg_Cash<br/>Limit_Usage<br/>Pay_to_Min"]
    D --> E["✂️ OUTLIERS<br/>winsorise at Q3 + 3·IQR<br/>rows kept, tail capped"]
    E --> F["📐 LOG TRANSFORM<br/>log1p on 12 money columns<br/>skew 1.8 → 0.2"]
    F --> G["📏 SCALE<br/>StandardScaler<br/>μ = 0, σ = 1"]

    G --> H1["🔵 K-MEANS<br/>elbow + silhouette<br/>k = 4, k-means++"]
    G --> H2["🌳 HIERARCHICAL<br/>Ward linkage<br/>cut at distance 120"]
    G --> H3["🔴 DBSCAN<br/>k-NN knee eps<br/>grid search"]

    H1 --> I["📊 EVALUATE<br/>Silhouette<br/>Davies-Bouldin<br/>Calinski-Harabasz"]
    H2 --> I
    H3 --> I

    I --> J["🏆 SELECT<br/>K-Means wins<br/>+ stability check"]
    J --> K["👥 PROFILE<br/>4 personas<br/>business meaning"]
    K --> L["🚀 DEPLOY<br/>joblib scaler + model<br/>predict_segment()"]

    style A fill:#FF5A5F,color:#fff,stroke:#fff
    style G fill:#7B61FF,color:#fff,stroke:#fff
    style H1 fill:#2D9CDB,color:#fff,stroke:#fff
    style H2 fill:#00C2A8,color:#fff,stroke:#fff
    style H3 fill:#F76F8E,color:#fff,stroke:#fff
    style J fill:#FFB703,color:#0B1F3A,stroke:#fff
    style L fill:#00A68F,color:#fff,stroke:#fff
```

### Mermaid — how the model was chosen

```mermaid
flowchart TD
    Q1{"Does the bank need<br/>4 clean campaign groups?"} -->|yes| KM["K-Means k = 4<br/>silhouette 0.197<br/>CH 2,035 ✅"]
    Q1 -->|"no — need a second opinion"| HI["Agglomerative Ward k = 4<br/>silhouette 0.139<br/>CH 1,613"]
    Q1 -->|"no — need to find<br/>unusual customers"| DB["DBSCAN eps 1.8 · min 8<br/>1 huge cluster + 14.6% noise"]

    KM --> D1["Deploy as the<br/>segmentation engine"]
    HI --> D2["Keep as a yearly<br/>cross-check"]
    DB --> D3["Deploy as an<br/>outlier / risk alert"]

    style KM fill:#00C2A8,color:#fff,stroke:#fff
    style HI fill:#7B61FF,color:#fff,stroke:#fff
    style DB fill:#FF5A5F,color:#fff,stroke:#fff
```

### Segment composition at a glance

```mermaid
pie showData
    title K-Means segments (k = 4, n = 8,950)
    "Premium Transactors" : 1635
    "Mixed Revolvers" : 2400
    "Cash-Advance Only" : 2349
    "Low-Balance Light Users" : 2566
```

---

## 5. Step 1 — Exploratory Data Analysis

> **Goal:** understand the shape of the data *before* touching an algorithm. Every later decision (log transform, capping, k = 4) is a direct consequence of something found here.

### 5.1 Loading and inspecting

```python
import pandas as pd, numpy as np
import matplotlib.pyplot as plt, seaborn as sns

df = pd.read_csv("CC GENERAL.csv")
print("shape of data :", df.shape)          # (8950, 18)

df.info()       # dtype audit — all numeric except CUST_ID
df.head(10)     # eyeball the first 10 cardholders

df = df.drop("CUST_ID", axis=1)             # an ID is not behaviour
print("shape after dropping CUST_ID :", df.shape)   # (8950, 17)
```

**Why drop `CUST_ID`?** It is a *categorical identifier*. If left in, a distance-based algorithm would treat "customer number" as a numeric quantity and cluster customers by how large their ID happens to be — pure noise that destroys the segmentation.

### 5.2 Missing values and duplicates

```python
miss = df.isnull().sum()
print("total missing values :", miss.sum())
print(miss[miss > 0])
# MINIMUM_PAYMENTS    313
# CREDIT_LIMIT          1

for col in df.columns:                      # median imputation
    if df[col].isnull().sum() > 0:
        df[col] = df[col].fillna(df[col].median())

print("duplicate rows :", df.duplicated().sum())   # 0
df = df.drop_duplicates().reset_index(drop=True)
```

**Why the median and not the mean?** Because the columns are right-skewed (see 5.3). The mean is dragged upward by the whales; the median lands on the typical customer. Imputing with the mean would invent customers who look richer than the actual population.

### 5.3 The money columns are extremely right-skewed

```python
cols = ["BALANCE", "PURCHASES", "CASH_ADVANCE", "CREDIT_LIMIT", "PAYMENTS"]

fig, ax = plt.subplots(2, 3, figsize=(15, 8))
for c, a in zip(cols, ax.ravel()):
    sns.histplot(df[c], bins=40, log_scale=True, ax=a)   # log x-axis for readability
    a.set_title(c + " (log x)")
plt.tight_layout(); plt.show()
```

<div align="center">
  <img src="assets/02_distributions_logx.png" alt="Distribution of money features on a log x-axis" width="100%" />
  <sub><b>All five money features are long-tailed:</b> most customers cluster near zero, a thin tail stretches to very large values.</sub>
</div>

**What this tells us:** a cluster centroid is a *mean*. If one customer has `PURCHASES = ₹49,000` and 8,000 have ≈ ₹0, the centroid gets pulled toward the whale and swallows thousands of ordinary customers into the "big spender" cluster. This single plot is the reason for both the **log1p transform** (Step 2.3) and the **winsorisation** (Step 2.2).

### 5.4 Tenure is nearly constant

```python
sns.boxplot(x=df["TENURE"]); plt.title("TENURE of cardholders (in months)"); plt.show()
print(df["TENURE"].value_counts().sort_index())
print("mean tenure :", round(df["TENURE"].mean(), 2), "months")   # 11.52
```

| Tenure | Customers | Share |
|---|---|---|
| 6 months | 204 | 2.3% |
| 7 months | 190 | 2.1% |
| 8 months | 196 | 2.2% |
| 9 months | 175 | 2.0% |
| 10 months | 236 | 2.6% |
| 11 months | 365 | 4.1% |
| **12 months** | **7,584** | **84.7%** |

**Conclusion:** tenure is a *feature of the product*, not of the customer. Almost everyone joined at the same time. It stays in the dataset (it is mathematically valid) but it will not be the reason any cluster exists — an honest analyst says this out loud instead of pretending all 17 features matter equally.

### 5.5 Correlation structure

```python
plt.figure(figsize=(12, 9))
sns.heatmap(df.corr(), annot=True, fmt=".1f", cmap="coolwarm", annot_kws={"size": 7})
plt.title("Correlation heatmap of all 17 features")
plt.show()
```

<div align="center">
  <img src="assets/03_correlation_heatmap.png" alt="Correlation heatmap of the 17 behavioural features" width="92%" />
</div>

**Top correlated pairs (|r|):**

| Pair | r | Reading |
|---|---|---|
| `PURCHASES` ↔ `ONEOFF_PURCHASES` | **0.92** | One-off purchases *are* most of the purchases — near-duplicate features |
| `PURCHASES_FREQUENCY` ↔ `PURCHASES_INSTALLMENTS_FREQUENCY` | **0.86** | People who shop often also use instalments often |
| `CASH_ADVANCE_FREQUENCY` ↔ `CASH_ADVANCE_TRX` | **0.80** | Frequency and count measure the same habit |
| `PURCHASES` ↔ `PURCHASES_TRX` | 0.69 | More spend usually means more transactions |
| `PURCHASES` ↔ `INSTALLMENTS_PURCHASES` | 0.68 | Instalment buyers also spend one-off |

**What it changes:** correlated features double-count the same behaviour inside the Euclidean distance. The project keeps all 17 (so the story stays simple and nothing is thrown away), notes the redundancy openly, and points to PCA as the standard fix — the optional PCA run needs **12 components to keep 95% of the variance**, which confirms the columns are not perfectly redundant (17 → 12, not 17 → 4).

### 5.6 Customer-level analysis

```python
util = df["PURCHASES"] / df["CREDIT_LIMIT"]          # rough utilisation measure
print(util.describe().round(3))
print("customers using more than 50% of limit :", (util > 0.5).sum())
```

| Metric | Value | Meaning |
|---|---|---|
| Median PURCHASES / CREDIT_LIMIT | **0.117** | The typical customer uses ~12% of the limit to buy things |
| Customers above 50% | **1,443** | A small, heavily-engaged group worth targeting for limit increases |

```python
top10 = df.sort_values("CASH_ADVANCE", ascending=False).head(10)
print("avg purchases of these top 10 :", round(top10["PURCHASES"].mean(), 2))
print("avg purchases of all         :", round(df["PURCHASES"].mean(), 2))
print("how many of these 10 have 0 purchases :", (top10["PURCHASES"] == 0).sum())
```

**Findings:** the ten biggest cash-advance users purchase *far below* the portfolio average — several purchase literally nothing. Cash-advance behaviour and shopping behaviour are **two different personalities living in the same product**, which is precisely the split K-Means will later find on its own.

### 5.7 The 80/20 (Pareto) check

```python
s = df["PURCHASES"].sort_values(ascending=False).values
total, run, count = s.sum(), 0, 0
for v in s:
    run += v; count += 1
    if run >= 0.8 * total: break

print("customers who together give 80% of purchases :", count)   # 2346
print("that is only", round(count / len(s) * 100, 2), "% of all customers")  # 26.21 %
```

<div align="center">
  <img src="assets/04_pareto_curve.png" alt="Pareto curve of purchases" width="78%" />
  <sub><b>26.2% of cardholders generate 80% of all purchases</b> — the classic 80/20 pattern, slightly milder than textbook.</sub>
</div>

### 5.8 EDA scorecard

| Question | Answer | Consequence |
|---|---|---|
| Missing values? | 314 total | Median impute |
| Duplicates? | 0 | Nothing to do |
| Skewed? | Yes — skew 1.4 to 1.8 | log1p + winsorise |
| Outliers? | Yes, every money column | Cap at Q3 + 3·IQR |
| Inactive customers? | 2,044 (22.8%) never purchased | Must appear as a segment |
| Concentrated revenue? | 26.2% of customers = 80% of purchases | Premium segment is critical |
| Useful constant? | Tenure (84.7% = 12 months) | Carries no signal |

---

## 6. Step 2 — Feature Engineering & Preprocessing

> **Goal:** turn raw totals into *comparable, well-behaved* numbers. This is where most of the real modelling skill lives — the clustering at the end is almost mechanical.

<div align="center">
  <img src="assets/05_outlier_capping.png" alt="Outlier capping before and after" width="100%" />
  <sub><b>Winsorisation keeps all 8,950 rows</b> but pulls the extreme tail inside Q3 + 3·IQR. Compare the top row (before) with the bottom row (after).</sub>
</div>

### 6.1 Four behavioural ratios

Raw totals reward customers who are simply *old* or *rich*. Ratios describe **behaviour per unit of opportunity** — the thing a marketer can actually change.

```python
df["Monthly_Avg_Purchase"] = df["PURCHASES"]    / df["TENURE"]
df["Monthly_Avg_Cash"]     = df["CASH_ADVANCE"] / df["TENURE"]

# some customers can have 0 limit → replace 0 with NaN to avoid divide-by-zero
df["Limit_Usage"] = df["BALANCE"] / df["CREDIT_LIMIT"].replace(0, np.nan)
df["Pay_to_Min"]  = df["PAYMENTS"] / (df["MINIMUM_PAYMENTS"] + 1)

df["Limit_Usage"] = df["Limit_Usage"].fillna(0)
print("shape after feature engineering :", df.shape)
```

| New feature | Formula | Business question it answers |
|---|---|---|
| `Monthly_Avg_Purchase` | $\dfrac{\text{PURCHASES}}{\text{TENURE}}$ | How much does this customer spend **per month** on the card? |
| `Monthly_Avg_Cash` | $\dfrac{\text{CASH\_ADVANCE}}{\text{TENURE}}$ | How much cash does this customer withdraw **per month**? |
| `Limit_Usage` | $\dfrac{\text{BALANCE}}{\text{CREDIT\_LIMIT}}$ | What **fraction** of the available limit is being used? |
| `Pay_to_Min` | $\dfrac{\text{PAYMENTS}}{\text{MINIMUM\_PAYMENTS} + 1}$ | Is this customer paying the minimum, or substantially more? |

Three deliberate safeguards in the code above:

1. `CREDIT_LIMIT.replace(0, np.nan)` — a zero limit would create `inf`; `inf` destroys StandardScaler.
2. `+ 1` in the denominator — a customer with `MINIMUM_PAYMENTS = 0` would divide by zero; adding 1 keeps large payments large and never explodes.
3. `fillna(0)` afterwards — a customer with no limit has, by definition, no measured usage.

### 6.2 Outlier handling — winsorisation

Deleting outliers would throw away exactly the whales the bank cares most about. Instead, values above an upper fence are **capped** (clipped) at the fence:

$$\text{IQR} = Q_3 - Q_1 \qquad \text{cap} = Q_3 + 3 \times \text{IQR} \qquad x' = \min(x, \text{cap})$$

```python
bx = ["BALANCE", "PURCHASES", "CASH_ADVANCE", "CREDIT_LIMIT", "PAYMENTS"]

print("column -> cap value -> values capped")
for c in bx:
    q1, q3 = df[c].quantile(0.25), df[c].quantile(0.75)
    iqr = q3 - q1
    high = q3 + 3 * iqr
    n = (df[c] > high).sum()
    df[c] = np.where(df[c] > high, high, df[c])     # cap, do not drop
    print(c, "->", round(high, 2), "->", n)
```

**Actual fences and how many rows each touched:**

| Column | Cap value | Customers capped |
|---|---|---|
| `BALANCE` | ₹7,831.71 | 194 |
| `PURCHASES` | ₹4,321.62 | 391 |
| `CASH_ADVANCE` | ₹4,455.28 | 486 |
| `PAYMENTS` | ₹6,454.71 | 402 |
| `CREDIT_LIMIT` | ₹21,200.00 | 10 |

That is roughly 1,480 adjustments out of 44,750 cells (≈ 3.3%) — the shape of the distribution is preserved while the distance Killer whales stop dominating.

### 6.3 Log transform

$$\text{skew}(x) = \frac{\frac{1}{n}\sum (x_i - \bar{x})^3}{\left[\frac{1}{n}\sum (x_i - \bar{x})^2\right]^{3/2}}$$

A skew near 0 is symmetric; above ~1 is heavily right-tailed. `np.log1p(x)` = $\log(1+x)$ is used instead of `log(x)` because **many customers have exactly 0** and $\log(0) = -\infty$.

```python
money = ["BALANCE", "PURCHASES", "ONEOFF_PURCHASES", "INSTALLMENTS_PURCHASES",
         "CASH_ADVANCE", "CREDIT_LIMIT", "PAYMENTS", "MINIMUM_PAYMENTS",
         "Monthly_Avg_Purchase", "Monthly_Avg_Cash", "Limit_Usage", "Pay_to_Min"]

print("skew before log :", df[log_cols].skew().round(2))
for c in money:
    df[c] = np.log1p(df[c])
print("skew after log  :", df[log_cols].skew().round(2))
```

<div align="center">
  <img src="assets/06_log_transform.png" alt="Histograms before and after log1p" width="100%" />
  <sub><b>Top row:</b> raw, long right tails. <b>Bottom row:</b> after log1p — near-symmetric, well-behaved features.</sub>
</div>

| Column | Skew before | Skew after log1p |
|---|---|---|
| `BALANCE` | +1.73 | **−0.88** |
| `PURCHASES` | +1.79 | **−0.81** |
| `CASH_ADVANCE` | +1.69 | **+0.24** |
| `CREDIT_LIMIT` | +1.45 | **−0.10** |

A slight negative skew is *fine* (it is symmetric enough for Euclidean distance); what mattered was removing the multi-thousand-percent outliers, and 1.8 → 0.2 does exactly that.

### 6.4 Standardisation — the step that makes or breaks clustering

All three algorithms measure **Euclidean distance**. Without scaling, a balance of ₹8,000 contributes ~64,000,000 to the squared distance while a frequency of 0.9 contributes 0.81 — the algorithm would effectively cluster on balance alone.

$$z = \frac{x - \mu}{\sigma} \qquad \Rightarrow \qquad \text{mean}(z) = 0,\ \text{std}(z) = 1$$

```python
from sklearn.preprocessing import StandardScaler

feat_cols = list(df.columns)          # frozen column order — needed again at prediction time
sc = StandardScaler()
cc_scaled = sc.fit_transform(df)

print("shape of scaled data :", cc_scaled.shape)     # (8950, 21)
print("mean of all features :", round(cc_scaled.mean(), 4))   # 0.0
print("std of all features  :", round(cc_scaled.std(), 4))    # 1.0
```

| Check | Result | Verdict |
|---|---|---|
| Mean of every column | ≈ 0.00 | ✅ |
| Std of every column | ≈ 1.00 | ✅ |
| Shape | `(8950, 21)` | 17 original + 4 engineered |

### 6.5 Optional sanity check with PCA

```python
pca = PCA(n_components=0.95, random_state=42)
pc = pca.fit_transform(cc_scaled)
print("components needed for 95% variance :", pca.n_components_)      # 12
print("variance explained :", round(pca.explained_variance_ratio_.sum()*100, 2), "%")
```

<div align="center">
  <img src="assets/07_pca_variance.png" alt="PCA cumulative explained variance" width="66%" />
  <sub><b>12 of 21 components</b> are needed to keep 95% of the variance — the data is genuinely multivariate, not 3 features in disguise.</sub>
</div>

**Decision:** PCA is used **only as a diagnostic**, not as a preprocessing step. Interpreting a cluster in principal-component space is far harder for a business audience than in the original (log) currency units.

---

## 7. Step 3 — Model 1: K-Means

> **Goal:** partition 8,950 customers into $k$ groups so that customers inside a group are as similar as possible, and groups are as far apart as possible.

### 7.1 The maths in one box

$$\underset{C_1,\dots,C_k}{\text{minimise}} \; J = \sum_{j=1}^{k} \sum_{x \in C_j} \lVert x - \mu_j \rVert^2$$

with Lloyd's two-step iteration:

$$\text{ASSIGN: } c(x) = \arg\min_j \lVert x - \mu_j \rVert^2 \qquad \text{UPDATE: } \mu_j = \frac{1}{|C_j|}\sum_{x \in C_j} x$$

`inertia_` in scikit-learn is exactly $J$ (called WCSS). It **always decreases** as $k$ grows — which is why "lowest inertia" is not a model-selection criterion and the *elbow* is used instead.

### 7.2 Choosing k — elbow and silhouette

```python
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

ks, inertia, sil = range(2, 11), [], []

for k in ks:
    km = KMeans(n_clusters=k, init="k-means++", n_init=10, random_state=42)
    lbl = km.fit_predict(cc_scaled)
    inertia.append(km.inertia_)
    sil.append(silhouette_score(cc_scaled, lbl))
    print("k =", k, "| inertia =", round(km.inertia_, 1), "| silhouette =", round(sil[-1], 4))
```

<div align="center">
  <img src="assets/08_elbow_silhouette.png" alt="Elbow curve and silhouette score" width="100%" />
  <sub><b>Left:</b> inertia drops steeply until k = 4, then flattens. <b>Right:</b> silhouette peaks at k = 2 and settles around 0.197 at k = 4.</sub>
</div>

| k | Inertia (WCSS) | Silhouette |
|---|---|---|
| 2 | 143,120.8 | **0.2363** ← mathematically best |
| 3 | 123,072.6 | 0.2109 |
| **4** | **111,710.2** | **0.1971** ← chosen |
| 5 | 102,713.5 | 0.1919 |
| 6 | 95,205.4 | 0.1969 |
| 7 | 90,864.0 | 0.1965 |
| 8 | 87,219.1 | 0.1903 |
| 9 | 83,783.9 | 0.1702 |
| 10 | 80,544.3 | 0.1848 |

> **The honest tension, stated openly:** the silhouette is highest at k = 2 (0.2363). But k = 2 would only separate *"cash users"* from *"shoppers"* — two groups that cannot support four different campaigns. The **elbow at k = 4** and the business need for four actionable plays outweigh a 0.04-point metric gain. A good README says this instead of pretending 0.197 was the maximum.

### 7.3 Training the final model

```python
k_opt = 4

km = KMeans(n_clusters=k_opt, init="k-means++", n_init=20,
            max_iter=500, random_state=42)
km_lab = km.fit_predict(cc_scaled)

df_raw["KMeans_Cluster"] = km_lab
print(df_raw["KMeans_Cluster"].value_counts().sort_index())

# 0    1635
# 1    2400
# 2    2349
# 3    2566
```

`n_init=20` means 20 different k-means++ initialisations are tried and the best-inertia one is kept — cheap insurance against a bad random start.

### 7.4 Watching K-Means actually learn

<div align="center">
  <img src="assets/kmeans_demo.gif" alt="Animated K-Means centroid convergence" width="620" />
  <sub><b>Live animation:</b> each iteration reassigns points to the nearest centroid (✕) and recomputes the means, until the ✕ marks stop moving.</sub>
</div>

### 7.5 The clusters, visualised

<div align="center">
  <img src="assets/09_kmeans_scatter.png" alt="K-Means clusters on BALANCE vs PURCHASES and CREDIT_LIMIT vs CASH_ADVANCE" width="100%" />
  <sub><b>Left:</b> a compact low-balance group, a huge purchase-active middle, and a separate cash-advance band. <b>Right:</b> cash advance is almost independent of limit — it is a behaviour, not a size.</sub>
</div>

<div align="center">
  <img src="assets/10_kmeans_3d.png" alt="K-Means clusters in 3D" width="640" />
  <sub><b>3-D view</b> on (BALANCE, PURCHASES, CASH_ADVANCE) — the premium cluster floats top-front, the cash-only cluster sits on the right wall.</sub>
</div>

### 7.6 Profiling the clusters → the 4 personas

```python
key  = ["BALANCE", "PURCHASES", "CASH_ADVANCE", "CREDIT_LIMIT", "PAYMENTS", "TENURE"]
prof = df_raw.groupby("KMeans_Cluster")[key].mean().round(1)
prof["Customers"] = df_raw["KMeans_Cluster"].value_counts()
prof = prof.sort_values("CREDIT_LIMIT", ascending=False)

persona = {0: "Premium Transactors", 1: "Mixed Revolvers",
           2: "Cash-Advance Only",   3: "Low-Balance Light Users"}
prof["Persona"] = [persona[i] for i in prof.index]
```

| Cluster | Persona | Customers | BALANCE | PURCHASES | CASH ADV | CREDIT LIMIT | PAYMENTS |
|---|---|---|---|---|---|---|---|
| **0** | 🥇 **Premium Transactors** | **1,635** | 1,326.6 | **2,515.9** | 173.9 | **6,846.8** | **2,684.5** |
| **1** | 🔁 **Mixed Revolvers** | **2,400** | **2,461.3** | 912.2 | 1,117.7 | 4,303.6 | 1,585.2 |
| **2** | 🏧 **Cash-Advance Only** | **2,349** | 2,214.4 | **19.8** | **1,773.8** | 4,155.0 | 1,485.9 |
| **3** | 💤 **Low-Balance Light Users** | **2,566** | **119.6** | 451.5 | 35.3 | 3,470.7 | 657.7 |

(TENURE ≈ 11.4–11.9 months in every cluster — confirming again that tenure separates nobody.)

<div align="center">
  <img src="assets/17_persona_radar.png" alt="Radar chart of persona fingerprints" width="640" />
  <sub><b>Persona fingerprints</b> (z-scored means). Each shape is a different customer personality: 🥇 spends big and rarely withdraws, 🏧 withdraws and never spends, 💤 barely uses the card at all.</sub>
</div>

**How each name was justified (never by the algorithm — always by the analyst):**

<details>
<summary><b>🥇 Premium Transactors — "our best customers, protect them"</b></summary>
<br/>

Highest credit limit (~₹6,847), highest purchases (~₹2,516), high payments (~₹2,685) and almost no cash advance (~₹174). They shop on the card and pay it back properly. Merchant fee income + zero default risk + high wallet share. **The bank's most valuable group: 1,635 customers.**

</details>

<details>
<summary><b>🔁 Mixed Revolvers — "both shopping and cash, carrying balance"</b></summary>
<br/>

Medium limit (~₹4,304), meaningful purchases (~₹912) *and* meaningful cash advance (~₹1,118) with the highest balance of any cluster (~₹2,461). They use the card for everything and rarely clear the balance — reliable interest income. **2,400 customers.**

</details>

<details>
<summary><b>🏧 Cash-Advance Only — "the revolver who never shops"</b></summary>
<br/>

Purchases are almost zero (~₹20), but cash advance is the **highest of all clusters** (~₹1,774) on a high balance (~₹2,214). Every rupee of value comes from cash-advance interest — the most profitable and most fragile behaviour. **2,349 customers.**

</details>

<details>
<summary><b>💤 Low-Balance Light Users — "at risk of becoming inactive"</b></summary>
<br/>

Balance is nearly nothing (~₹120), purchases are small (~₹452), cash advance is negligible (~₹35) and the limit is the lowest (~₹3,471). This is a low-usage group — the natural target for a reactivation campaign before the card dies. **2,566 customers (the largest segment).**

</details>

---

## 8. Step 4 — Model 2: Agglomerative Hierarchical

> **Goal:** build the same segmentation *bottom-up* — start with 8,950 individual clusters, repeatedly merge the two closest, and record the family tree.

### 8.1 The maths

Linkage defines what "closest" means:

| Linkage | Distance between clusters A, B | Character |
|---|---|---|
| Single | $d(A,B) = \min_{a\in A, b\in B} d(a,b)$ | chains — bad for blobs |
| Complete | $d(A,B) = \max_{a\in A, b\in B} d(a,b)$ | compact but very unequal sizes |
| Average | mean of all cross-pair distances | in between |
| **Ward** ✅ | $\Delta = \dfrac{\lvert A\rvert \lvert B\rvert}{\lvert A\rvert + \lvert B\rvert}\, \lVert \mu_A - \mu_B \rVert^2$ | **equal, spherical clusters** |

Ward merges whichever pair increases the total within-cluster variance **the least** — mathematically the hierarchical cousin of K-Means' objective, which is why it is the right comparison here.

### 8.2 The dendrogram

```python
from scipy.cluster.hierarchy import linkage, dendrogram, fcluster

z = linkage(cc_scaled, method="ward")

plt.figure(figsize=(14, 6))
dendrogram(z, truncate_mode="level", p=5)
plt.axhline(y=120, color="red", linestyle="--")
plt.title("Dendrogram (ward linkage) with cut line")
plt.show()
```

<div align="center">
  <img src="assets/11_dendrogram.png" alt="Ward dendrogram with cut line at 120" width="100%" />
  <sub><b>Reading a dendrogram:</b> height = the ward distance at which two branches merge. Cut the tree horizontally and every branch it crosses becomes one cluster.</sub>
</div>

```python
for h in [100, 120, 170]:
    n = len(set(fcluster(z, h, criterion="distance")))
    print("cut at distance", h, "-> gives", n, "clusters")
# cut at distance 100 -> gives 6 clusters
# cut at distance 120 -> gives 4 clusters   ← chosen (same k as K-Means)
# cut at distance 170 -> gives 3 clusters
```

Cutting at distance 120 gives **4 clusters** — the same k as K-Means, which makes the two models directly comparable.

### 8.3 Ward vs complete vs average — the linkage bake-off

```python
for m in ["ward", "complete", "average"]:
    a = AgglomerativeClustering(n_clusters=4, linkage=m)
    l = a.fit_predict(cc_scaled)
    print(m, "| silhouette =", round(silhouette_score(cc_scaled, l), 4),
          "| sizes =", pd.Series(l).value_counts().sort_index().tolist())
```

| Linkage | Silhouette | Cluster sizes | Verdict |
|---|---|---|---|
| **ward** ✅ | 0.1388 | `[2457, 2306, 2407, 1780]` | **Balanced — chosen** |
| complete | 0.0979 | `[1114, 7469, 361, 6]` | One blob of 7,469 — useless for campaigns |
| average | **0.3403** ⚠️ | `[91, 8852, 1, 6]` | **Looks best, is worst** — a 1-customer and a 6-customer "cluster" inflate the score |

> **Lesson worth more than the metric:** `average` linkage scores 0.34 — twice Ward's — and yet is completely useless. A silhouette of a 1-point cluster is trivially perfect. **Never read a metric without reading the cluster sizes next to it.**

### 8.4 Do K-Means and Ward agree?

```python
print("adjusted rand score :", round(adjusted_rand_score(km_lab, agg_lab), 3))  # 0.532
print(pd.crosstab(df_raw["KMeans_Cluster"], df_raw["Agg_Cluster"]))
```

<div align="center">
  <img src="assets/12_agg_scatter_crosstab.png" alt="Hierarchical clusters and K-Means vs Ward crosstab" width="100%" />
  <sub><b>Left:</b> the Ward partition. <b>Right:</b> the crosstab — same broad structure, different borders.</sub>
</div>

**ARI = 0.532.** Both methods independently discover a premium high-spend group and a cash-advance group — strong evidence the structure is real. The disagreement is at the *border*: average customers who are half-shopper/half-revolver can fall either way, because K-Means weighs the cash-advance distance heavily while Ward tries to keep cluster sizes equal.

**Ward personas (for comparison):**

| Cluster | Persona | Customers | BALANCE | PURCHASES | CASH ADV | LIMIT |
|---|---|---|---|---|---|---|
| 3 | 🥇 Premium Transactors | 1,780 | 1,660.1 | 2,349.6 | 378.9 | 6,831.1 |
| 0 | 🏧 Cash-Advance Heavy | 2,457 | 2,330.1 | 161.0 | 1,885.1 | 4,334.9 |
| 1 | 🔁 Mixed Moderate Users | 2,306 | 1,874.9 | 674.6 | 730.0 | 3,860.5 |
| 2 | 🛒 Low-Balance Shoppers | 2,407 | 241.4 | 570.7 | 97.5 | 3,521.7 |

---

## 9. Step 5 — Model 3: DBSCAN

> **Goal:** a completely different philosophy. Instead of "nearest centroid", ask *"is this region dense?"* — and explicitly label the isolated customers as **noise** instead of forcing them into a group.

### 9.1 The definitions

$$\text{core point: } \lvert N_{\varepsilon}(p) \rvert \ge \text{min\\_samples} \qquad \text{where } N_{\varepsilon}(p) = \{q : d(p,q) \le \varepsilon\}$$

<div align="center">

| Point type | Meaning | Label |
|---|---|---|
| **Core** | ≥ `min_samples` neighbours inside radius `eps` | cluster id |
| **Border** | not core, but within `eps` of a core point | the core's cluster id |
| **Noise** | neither | **−1** |

</div>

### 9.2 Choosing eps with the k-NN distance plot

```python
from sklearn.neighbors import NearestNeighbors

nn = NearestNeighbors(n_neighbors=5); nn.fit(cc_scaled)
dist, idx = nn.kneighbors(cc_scaled)
d5 = np.sort(dist[:, -1])       # distance to the 5th nearest neighbour

plt.plot(d5); plt.axhline(y=2.0, color="red", linestyle="--")
plt.title("k-NN distance plot (k = MinPts − 1)"); plt.show()
```

<div align="center">
  <img src="assets/13_dbscan_knn.png" alt="k-NN distance curve for choosing epsilon" width="82%" />
  <sub><b>The knee ≈ 2.0</b> — below it, points sit inside dense regions; above it, the curve shoots up into isolated customers. eps is searched around the knee.</sub>
</div>

### 9.3 Grid search over eps × min_samples

```python
eps_list = [0.3, 0.5, 0.7, 1.0, 1.5]        # coarse pass
eps_list2 = [1.5, 1.8, 2.0, 2.2, 2.5]       # fine pass around the knee
ms_list = [3, 5, 8, 10]

for e in eps_list + eps_list2:
    for m in ms_list:
        l = DBSCAN(eps=e, min_samples=m).fit_predict(cc_scaled)
        good = l != -1
        # silhouette is computed on the non-noise points only
```

<div align="center">
  <img src="assets/14_dbscan_heatmap.png" alt="DBSCAN silhouette grid search heatmaps" width="100%" />
  <sub><b>Two grid passes.</b> The best non-degenerate cell is <b>eps = 1.8, min_samples = 8</b>.</sub>
</div>

> ⚠️ **Trap avoided:** small `eps` values can produce a *perfect* silhouette by creating dozens of 3-point clusters. The grid therefore requires at least 2 clusters **and** more than 10 points before a silhouette is even recorded (`np.nan` otherwise).

### 9.4 Final DBSCAN result

```python
db2 = DBSCAN(eps=1.8, min_samples=8, metric="euclidean")
db_lab2 = db2.fit_predict(cc_scaled)

print("clusters found :", len(set(db_lab2)) - (1 if -1 in db_lab2 else 0))   # 5
print("noise % :", round((db_lab2 == -1).mean() * 100, 2))                   # 14.59
```

| Label | −1 (noise) | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|---|
| Customers | **1,306** | **7,521** | 12 | 57 | 46 | 8 |

<div align="center">
  <img src="assets/15_dbscan_result.png" alt="DBSCAN clusters and sizes" width="100%" />
  <sub><b>One giant dense cluster</b> holding 84% of customers, four micro-clusters, and 14.6% grey noise points scattered everywhere.</sub>
</div>

### 9.5 Who is in the noise? (the interesting part)

```python
ok = df_raw["DBSCAN_Cluster"] != -1
print((df_raw[~ok][key].mean() / df_raw[key].mean()).round(2))
```

| Feature | Noise average ÷ portfolio average |
|---|---|
| `CASH_ADVANCE` | **1.68×** |
| `PAYMENTS` | **1.50×** |
| `PURCHASES` | **1.43×** |
| `CREDIT_LIMIT` | 1.15× |
| `BALANCE` | 1.04× |
| `TENURE` | 0.90× |

The noise group is **not garbage** — it is the portfolio's *extreme* customers, sitting far from everyone else on purchases, cash advances and payments. DBSCAN therefore fails as a segmenter (one giant blob) but succeeds brilliantly as an **outlier detector**: "these 1,306 customers don't behave like anyone else — send them to the risk team."

---

## 10. Step 6 — Algorithm Comparison

### 10.1 The three internal metrics

<div align="center">

| Metric | Formula | Better when | What it means |
|---|---|---|---|
| **Silhouette** | $s(i) = \dfrac{b(i) - a(i)}{\max(a(i), b(i))}$ | **Higher** (max 1) | Is each point closer to its own cluster than to the next one? |
| **Davies-Bouldin** | $DB = \frac{1}{k}\sum_i \max_{j \ne i} \frac{\sigma_i + \sigma_j}{d(\mu_i,\mu_j)}$ | **Lower** | Tight clusters / far centroids ratio |
| **Calinski-Harabasz** | $CH = \dfrac{\text{tr}(B_k)/(k-1)}{\text{tr}(W_k)/(n-k)}$ | **Higher** | Between-cluster variance ÷ within-cluster variance |

</div>

### 10.2 The comparison table

```python
cmp = pd.DataFrame({
    "Algorithm":        ["K-Means", "Agglomerative (ward)", "DBSCAN"],
    "Clusters":         [4, 4, 5],
    "Silhouette":       [0.197, 0.139, 0.141],
    "Davies-Bouldin":   [1.711, 1.949, 0.893],
    "Calinski-Harabasz":[2035.169, 1612.815, 77.460],
    "Noise %":          [0.0, 0.0, 14.59],
})
```

| Algorithm | Settings | Clusters | Silhouette ↑ | Davies-Bouldin ↓ | Calinski-Harabasz ↑ | Noise |
|---|---|---|---|---|---|---|
| **🏆 K-Means** | k = 4, k-means++ | 4 | **0.197** | 1.711 | **2,035.17** | 0% |
| Agglomerative Ward | n_clusters = 4 | 4 | 0.139 | 1.949 | 1,612.82 | 0% |
| DBSCAN | eps = 1.8, min = 8 | 5 | 0.141 | **0.893** ⚠️ | 77.46 | 14.59% |

<div align="center">
  <img src="assets/16_algorithm_comparison.png" alt="Bar chart comparing the three algorithms on three metrics" width="100%" />
</div>

**Why DBSCAN's 0.893 Davies-Bouldin is a mirage:** the score is computed **after** the 1,306 hardest customers (14.6%) were removed as noise. Of course the remaining clusters look tight — the difficult points are gone. It is not a fair comparison, and the notebook says so explicitly rather than claiming DBSCAN won.

### 10.3 Stability check — would we get the same answer tomorrow?

```python
scores = []
for rs in [0, 7, 21, 42, 99]:
    m = KMeans(n_clusters=4, init="k-means++", n_init=20, max_iter=500, random_state=rs)
    scores.append(silhouette_score(cc_scaled, m.fit_predict(cc_scaled)))
    print("random_state =", rs, "| silhouette =", round(scores[-1], 4))
```

| random_state | Silhouette |
|---|---|
| 0 | 0.1971 |
| 7 | 0.1971 |
| 21 | 0.1970 |
| 42 | 0.1970 |
| 99 | 0.1972 |
| **Mean ± std** | **0.1971 ± 0.0001** |

A standard deviation of **0.0001** across five seeds means the segmentation is effectively deterministic. The clusters do not move when the random state changes — the structure is in the data, not in the initialisation.

### 10.4 Final ranking and verdict

<div align="center">

| Rank | Algorithm | Why |
|---|---|---|
| 🥇 | **K-Means (k = 4)** | Best CH (2,035), good silhouette, balanced sizes, deterministic, millisecond prediction |
| 🥈 | Agglomerative Ward | Nearly the same structure (ARI 0.53) — keep as an annual cross-check |
| 🥉 | DBSCAN | Poor segmenter, **excellent outlier detector** — deploy as a risk alert |

</div>

> **Deploy K-Means for segmentation. Deploy DBSCAN for anomaly alerts. They answer different questions — this is not a competition, it is a division of labour.**

---

## 11. Step 7 — From Notebook to Deployment

### 11.1 Saving the artefacts

```python
import joblib

joblib.dump(sc, "cc_scaler.pkl")            # the fitted StandardScaler
joblib.dump(km, "cc_segmentation_model.pkl")  # the fitted KMeans
print("scaler and model saved")
```

Both must be saved **together** — the scaler *is* part of the model. Scaling a new customer with a fresh `StandardScaler` would use the new customer's mean and std, not the training set's, and every prediction would be wrong.

### 11.2 A production-ready scoring function

```python
def predict_segment(row):
    """row is a dict with the 17 raw values of one customer.
       returns (cluster label, persona name)"""

    d = pd.DataFrame([row])

    # the same 4 engineered features as in training
    d["Monthly_Avg_Purchase"] = d["PURCHASES"] / d["TENURE"]
    d["Monthly_Avg_Cash"]     = d["CASH_ADVANCE"] / d["TENURE"]
    d["Limit_Usage"]          = d["BALANCE"] / d["CREDIT_LIMIT"].replace(0, np.nan)
    d["Pay_to_Min"]           = d["PAYMENTS"] / (d["MINIMUM_PAYMENTS"] + 1)
    d["Limit_Usage"]          = d["Limit_Usage"].fillna(0)

    # the same log transform, applied to whatever columns exist
    for c in money:
        if c in d.columns:
            d[c] = np.log1p(d[c])

    d = d[feat_cols]          # EXACT same column order as training
    x = sc.transform(d)       # the saved scaler
    lab = km.predict(x)[0]    # the saved model

    return lab, persona[lab]
```

Three subtle bugs this function avoids on purpose:

| Bug waiting to happen | Prevented by |
|---|---|
| `ValueError: X has 21 features, expected 17` | recomputing the 4 engineered columns first |
| `ValueError: feature names must match` / silently wrong centroids | `d = d[feat_cols]` — reindexing to the frozen training order |
| `inf` / `NaN` in the scaled matrix | the `replace(0, np.nan)` + `fillna(0)` guard |

### 11.3 Scoring a new customer

```python
new_customer = {
    "BALANCE": 3500, "BALANCE_FREQUENCY": 0.9, "PURCHASES": 4200,
    "ONEOFF_PURCHASES": 2000, "INSTALLMENTS_PURCHASES": 2200,
    "CASH_ADVANCE": 0, "PURCHASES_FREQUENCY": 0.8,
    "ONEOFF_PURCHASES_FREQUENCY": 0.5, "PURCHASES_INSTALLMENTS_FREQUENCY": 0.6,
    "CASH_ADVANCE_FREQUENCY": 0, "CASH_ADVANCE_TRX": 0, "PURCHASES_TRX": 30,
    "CREDIT_LIMIT": 12000, "PAYMENTS": 4300, "MINIMUM_PAYMENTS": 400,
    "PRC_FULL_PAYMENT": 0.8, "TENURE": 12,
}

label, name = predict_segment(new_customer)
print(f"Cluster {label} → {name}")     # Cluster 0 → Premium Transactors ✅
```

A high-limit, high-purchase, zero-cash customer is correctly routed to **Premium Transactors**; a zero-purchase / high-cash customer lands in **Cash-Advance Only**. Sanity checks like these are the cheapest possible unit tests for a clustering pipeline.

---

## 12. Results & Key Findings

<div align="center">

| Finding | Evidence |
|---|---|
| 🏆 **K-Means with k = 4 is the right model** | Highest Calinski-Harabasz (2,035.2), silhouette 0.197, balanced sizes, σ = 0.0001 across seeds |
| 👥 **The portfolio splits into 4 real personalities** | Premium 1,635 · Mixed 2,400 · Cash-Only 2,349 · Light 2,566 |
| 🏧 **Cash-advance users barely shop** | Cash-Advance Only cluster: purchases ≈ ₹20 vs portfolio average ≈ ₹1,003 |
| 💤 **A quarter of customers barely use the card** | 2,044 (22.8%) made zero purchases; 2,566 sit in the Light Users segment |
| 🥇 **Revenue is concentrated** | 26.2% of customers generate 80% of purchases |
| 🚨 **1,306 customers behave like nobody else** | DBSCAN noise averages 1.43–1.68× the portfolio on spend, cash and payments |
| 🧩 **The structure is real, not an artefact** | Two independent algorithms agree (ARI 0.53) on the same premium + cash split |
| 📉 **Tenure is useless as a feature** | 84.7% of customers are at exactly 12 months |

</div>

---

## 13. Business Playbook

### Memo (as written in the notebook)

> **To:** Head of Cards & Payments
> **From:** Analytics Team
> **Subject:** Cardholder segmentation for targeted offers
>
> **1. Deploy K-Means (k = 4).** Best CH score, good silhouette, stable across seeds, almost-equal cluster sizes (good for campaign planning) and millisecond scoring of new customers. Keep Ward as an annual cross-check; run DBSCAN separately as an outlier alert for the risk team.
>
> **2. The four segments and what to do with each:**

| Segment | Size | One-line description | Recommended action |
|---|---|---|---|
| 🥇 **Premium Transactors** | ~1,635 | High limit, high purchases, pays well, almost no cash advance | Travel & dining reward upgrades + credit-limit increase. **Protect from competitor cards** — this is the group worth a personal relationship manager |
| 🔁 **Mixed Revolvers** | ~2,400 | Medium limit, medium purchases, regular cash advance, high minimum payments | EMI conversion on purchases + balance-transfer at a lower rate. They already carry balance — help them do it at a rate the bank controls |
| 🏧 **Cash-Advance Only** | ~2,349 | High balance, almost zero purchases, only cash withdrawals | Cash-to-EMI conversion + a shopping cashback offer to shift behaviour toward purchases (better for both risk and merchant fees) |
| 💤 **Low-Balance Light Users** | ~2,566 | Small balance, small purchases, no cash advance | Reactivation campaign: fee waiver on a minimum spend + UPI-linked small-ticket offers |

### Campaign design cheat-sheet

```mermaid
flowchart LR
    P["🥇 Premium<br/>1,635"] --> P1["Travel & dining<br/>reward multiplier"]
    P --> P2["Limit increase<br/>invitation"]
    M["🔁 Mixed<br/>2,400"] --> M1["Purchase → EMI<br/>conversion"]
    M --> M2["Balance transfer<br/>at lower rate"]
    C["🏧 Cash-Only<br/>2,349"] --> C1["Cash → EMI<br/>conversion"]
    C --> C2["Shopping cashback<br/>to shift behaviour"]
    L["💤 Light<br/>2,566"] --> L1["Fee waiver on<br/>minimum spend"]
    L --> L2["UPI small-ticket<br/>offers"]

    style P fill:#FF5A5F,color:#fff
    style M fill:#00C2A8,color:#fff
    style C fill:#FFB703,color:#0B1F3A
    style L fill:#7B61FF,color:#fff
```

### Expected impact of segmenting

| Metric | Without segmentation | With segmentation |
|---|---|---|
| Offer relevance | 1 message for 8,950 people | 4 messages, each matched to behaviour |
| Premium retention | No early-warning view | Directly identifiable and protectable (1,635) |
| Cash-advance risk | Discovered at default | Flagged by segment (2,349) + DBSCAN noise (1,306) |
| Reactivation | Untargeted blast | Focused on the 2,566 lowest-usage cards |

---

## 14. Tech Stack

<div align="center">

| Tool | Version | Why it is in this project |
|---|---|---|
| ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) | 3.10+ | The language everything runs on |
| ![pandas](https://img.shields.io/badge/-pandas-150458?style=flat-square&logo=pandas&logoColor=white) | 2.x | DataFrames, groupby profiling, crosstabs |
| ![NumPy](https://img.shields.io/badge/-NumPy-013243?style=flat-square&logo=numpy&logoColor=white) | 1.x | `log1p`, `where` capping, vectorised maths |
| ![scikit-learn](https://img.shields.io/badge/-scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) | 1.x | The 3 algorithms, scaler, PCA, all metrics |
| ![SciPy](https://img.shields.io/badge/-SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) | 1.x | `linkage`, `dendrogram`, `fcluster` for Ward |
| ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white) | 3.x | Base plotting, 3-D scatter |
| ![Seaborn](https://img.shields.io/badge/-Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white) | 0.13 | Histograms, heatmaps, boxplots |
| ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) | — | Narrative notebook: code + markdown side by side |
| `joblib` | — | Persisting the fitted scaler and model |

</div>

---

## 15. Project Structure

```
Credit-Card-Customer-Segmentation/
│
├── 📓 CreditCardSegmentation_UnsupervisedLearning.ipynb   ← the whole analysis, top to bottom
├── 📊 CC GENERAL.csv                                      ← dataset (replace with full 18-col Kaggle file)
├── 📄 README.md                                           ← you are here
│
└── 📁 assets/                                             ← every image used in this README
    ├── 🎬 header.gif                    ← animated header
    ├── 🎬 footer.gif                    ← animated footer
    ├── 🎬 kmeans_demo.gif               ← live centroid animation
    ├── 🖼️ logo.png                      ← project mark
    ├── 🖼️ 01_pipeline.png               ← pipeline banner
    ├── 🖼️ 02_distributions_logx.png     ← EDA histograms
    ├── 🖼️ 03_correlation_heatmap.png    ← correlation matrix
    ├── 🖼️ 04_pareto_curve.png           ← 80/20 curve
    ├── 🖼️ 05_outlier_capping.png        ← winsorisation before/after
    ├── 🖼️ 06_log_transform.png          ← log1p before/after
    ├── 🖼️ 07_pca_variance.png           ← PCA variance curve
    ├── 🖼️ 08_elbow_silhouette.png       ← k selection
    ├── 🖼️ 09_kmeans_scatter.png         ← K-Means 2-D views
    ├── 🖼️ 10_kmeans_3d.png              ← K-Means 3-D view
    ├── 🖼️ 11_dendrogram.png             ← Ward dendrogram
    ├── 🖼️ 12_agg_scatter_crosstab.png   ← Ward + agreement check
    ├── 🖼️ 13_dbscan_knn.png             ← k-NN eps curve
    ├── 🖼️ 14_dbscan_heatmap.png         ← eps grid search
    ├── 🖼️ 15_dbscan_result.png          ← DBSCAN clusters + noise
    ├── 🖼️ 16_algorithm_comparison.png   ← three-metric bar chart
    ├── 🖼️ 17_persona_radar.png          ← persona fingerprints
    ├── 🖼️ 18_segment_sizes.png          ← segment donut
    ├── 📕 Question_File.pdf             ← project brief
    └── 📘 Credit_Card_Segmentation_Theory.pdf  ← the maths, 7 pages
```

---

## 16. How to Run This Project

### Option A — Read it on GitHub

Open the notebook directly. Every chart renders inline, and each section is explained in markdown between the cells.

### Option B — Run it locally

```bash
# 1. clone
git clone https://github.com/jeelprajapati0606/Credit-Card-Customer-Segmentation.git
cd Credit-Card-Customer-Segmentation

# 2. environment (recommended)
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. dependencies
pip install pandas numpy matplotlib seaborn scikit-learn scipy joblib jupyter

# 4. the dataset — use the FULL 18-column file from Kaggle
#    https://www.kaggle.com/datasets/arjunbhasin2013/ccdata
#    download CC GENERAL.csv and place it next to the notebook

# 5. launch
jupyter notebook CreditCardSegmentation_UnsupervisedLearning.ipynb
```

### Option C — Google Colab

1. Upload the notebook to [colab.research.google.com](https://colab.research.google.com)
2. Upload `CC GENERAL.csv` via the file panel (or `files.upload()`)
3. `Runtime → Run all`

> ⏱️ The full notebook runs in roughly **1–2 minutes** — there is no deep learning and no GPU needed.

### Reproducibility

| Choice | Value | Why |
|---|---|---|
| `random_state` | 42 | Same answer for anyone who re-runs it |
| `n_init` (K-Means) | 20 | 20 restarts, best inertia kept |
| `max_iter` | 500 | Plenty for 8,950 × 21 features |
| Bounds | `Q3 + 3·IQR` | Generous fence — keeps 96.7% of values untouched |
| Train/test split | **Not used** | Unsupervised learning has no target to hold out |

---

## 17. Limitations & Future Work

### Honest limitations

<details>
<summary><b>1. One snapshot, no time dimension</b></summary>
<br/>

The data is a single 6-month summary per customer. We cannot see whether someone is *becoming* a revolver or *recovering* from one — the segments have no direction of travel.

</details>

<details>
<summary><b>2. No risk variables</b></summary>
<br/>

Late-payment days, bureau score, income, age and city tier are all absent. The segments describe **usage**, not **creditworthiness**. A "Premium Transactor" today can default tomorrow — this model cannot know.

</details>

<details>
<summary><b>3. Weak tenure signal</b></summary>
<br/>

84.7% of customers sit at exactly 12 months, so tenure cannot separate anyone. In a future dataset where tenure genuinely varies, it could become a valuable feature.

</details>

<details>
<summary><b>4. Correlated features double-count</b></summary>
<br/>

`PURCHASES` and `ONEOFF_PURCHASES` correlate at 0.92, so purchase behaviour is effectively weighted twice in the Euclidean distance. PCA (12 components for 95%) or feature selection would address this.

</details>

<details>
<summary><b>5. Soft segment borders</b></summary>
<br/>

ARI of 0.53 between K-Means and Ward means a sizeable band of "average" customers could be assigned to either group. Segment membership is a *description*, not a hard physical truth.

</details>

<details>
<summary><b>6. Dataset copy in this repository is trimmed</b></summary>
<br/>

The committed `CC GENERAL.csv` has 10 columns; the notebook was developed against the full 18-column Kaggle file. Replace the CSV before re-running.

</details>

### Future work — the roadmap

```mermaid
flowchart LR
    A["📅 Monthly transaction<br/>history"] --> D["📈 Trend features<br/>is the customer<br/>improving or worsening?"]
    B["🏦 Credit bureau +<br/>income + demographics"] --> E["⚠️ Risk-adjusted<br/>segments"]
    C["📱 App & channel<br/>engagement logs"] --> F["🎯 Next-best-action<br/>recommender"]
    D --> G["segment-then-predict<br/>supervised models<br/>inside each segment"]
    E --> G
    F --> G

    style G fill:#00C2A8,color:#fff,stroke:#fff
```

| Priority | What to build | Why |
|---|---|---|
| 1 | Monthly transaction data | Turns a static picture into trends; enables churn/attrition prediction |
| 2 | Bureau score + income band | Separates "genuine spender" from "credit-hungry" |
| 3 | Merchant-category data | Lets rewards be targeted by spend category (fuel, grocery, travel) |
| 4 | App/NB engagement logs | Measures engagement — the leading indicator of attrition |
| 5 | Segment-then-predict | Keep the cluster as a context feature and predict upgrade / attrition / default within it |
| 6 | Streamlit demo app | Let a relationship manager score any customer live |

---

## 18. FAQ

<details>
<summary><b>❓ Why k = 4 and not k = 2, when the silhouette is higher at k = 2?</b></summary>
<br/>

Because silhouette is one input, not the decision. k = 2 gives 0.2363 but only separates "cash users" from "shoppers" — not enough to run four different campaigns. The elbow is sharp at k = 4 (inertia 143k → 123k → **111.7k** → 102.7k, a clear kink), the four clusters are almost equal in size, and each maps to a distinct business action. The 0.04 silhouette sacrifice buys a much more useful segmentation — and that trade-off is documented rather than hidden.

</details>

<details>
<summary><b>❓ Is a silhouette of 0.197 not too low?</b></summary>
<br/>

For clean, well-separated geometric blobs you would expect 0.5+. **Real behavioural data is not blob-shaped** — customers form overlapping gradients, not islands. A silhouette near 0.2 on human behaviour with 21 features is normal and usable. The correct signal of quality here is that *two independent algorithms find the same structure* (ARI 0.53) and that *the result is stable across seeds* (σ = 0.0001).

</details>

<details>
<summary><b>❓ Why not use PCA before clustering?</b></summary>
<br/>

PCA was run as a diagnostic and needs 12 components for 95% of the variance — it would not compress 21 features into 3–4 interpretable axes. More importantly, business stakeholders must read cluster profiles in currency units ("₹2,516 purchases"), not in principal-component scores. PCA stays a diagnostic; clustering runs on the standardised, interpretable features.

</details>

<details>
<summary><b>❓ Why log-transform if we already cap outliers?</b></summary>
<br/>

They solve different problems. **Capping** stops single extreme values from dominating. **Log transform** fixes the *shape* of the whole distribution — a distribution with skew 1.8 still leans heavily right even after capping, and Euclidean distance is sensitive to that lean. Capping removes ten impossible values; log fixes thousands of moderately large ones. Both are needed.

</details>

<details>
<summary><b>❓ Why is DBSCAN's Davies-Bouldin better but not declared the winner?</b></summary>
<br/>

Because it is computed on only **85.4%** of the customers — 1,306 hard points were removed as noise first. Any method that deletes the difficult points will look tight. Comparing its DB of 0.893 to K-Means' 1.711 (on 100% of customers) is comparing two different datasets, not two algorithms. And with one 7,521-customer cluster, it produces no usable segments anyway.

</details>

<details>
<summary><b>❓ Can I use this on my own customer data?</b></summary>
<br/>

Yes — the recipe is domain-independent: (1) drop identifiers, (2) median-impute, (3) cap at Q3 + 3·IQR, (4) log1p the money columns, (5) StandardScaler, (6) elbow + silhouette, (7) profile and name clusters. You will need to re-tune k and the DBSCAN parameters, and you must re-run `StandardScaler` (the saved `cc_scaler.pkl` is specific to this dataset's 21 features).

</details>

<details>
<summary><b>❓ What if my numbers differ slightly from the README?</b></summary>
<br/>

Small differences (in the third decimal) can appear across scikit-learn versions because `KMeans` internals and default `n_init` changed in 1.4. The **structure** (4 personas, ~1,635/2,400/2,349/2,566) is stable; exact means may move marginally. Every number quoted here was produced with `random_state = 42`.

</details>

<details>
<summary><b>❓ How do I score a brand-new customer?</b></summary>
<br/>

Use `predict_segment()` from Section 11.2. The three requirements are non-negotiable: recompute the 4 engineered features, apply `log1p` to the same money columns, and reindex to the frozen `feat_cols` order before calling `sc.transform()`.

</details>

---

## 19. Video Explanation

<div align="center">

<a href="https://youtu.be/YOUR_VIDEO_ID">
  <img src="https://img.shields.io/badge/▶️_WATCH_THE_FULL_WALKTHROUGH-15_MINUTES-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch the video explanation" />
</a>

<br/><br/>

| Timestamp | Section |
|---|---|
| 00:00 | What problem are we solving? |
| 01:30 | The dataset — 8,950 cardholders, 17 features |
| 04:00 | EDA: skew, outliers, the 80/20 check |
| 07:00 | Feature engineering & preprocessing (log, scale) |
| 10:00 | K-Means: elbow, silhouette, the 4 personas |
| 13:00 | Hierarchical clustering & the dendrogram |
| 15:30 | DBSCAN and the 1,306 unusual customers |
| 18:00 | Comparing the three models honestly |
| 20:00 | Business recommendations & deployment |

</div>

> 🔧 **To publish:** replace `YOUR_VIDEO_ID` (appears twice, right above) with your YouTube video ID.

---

## 📚 References

| Resource | Link |
|---|---|
| 📂 Dataset — Credit Card Dataset for Clustering | [kaggle.com/arjunbhasin2013/ccdata](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) |
| 📘 scikit-learn — Clustering guide | [scikit-learn.org/stable/modules/clustering.html](https://scikit-learn.org/stable/modules/clustering.html) |
| 📗 scikit-learn — Silhouette analysis | [scikit-learn.org — silhouette](https://scikit-learn.org/stable/auto_examples/cluster/plot_kmeans_silhouette_analysis.html) |
| 📙 Original K-Means paper (MacQueen, 1967) | *Some methods for classification and analysis of multivariate observations* |
| 📕 DBSCAN paper (Ester et al., 1996) | *A density-based algorithm for discovering clusters in large spatial databases with noise* |
| 📓 Ward's method (Ward, 1963) | *Hierarchical grouping to optimize an objective function* |

---

## 🙌 Contributing

Contributions, issues and feature requests are welcome.

1. Fork the repository
2. Create your branch: `git checkout -b feature/amazing-idea`
3. Commit your changes: `git commit -m "Add amazing idea"`
4. Push: `git push origin feature/amazing-idea`
5. Open a Pull Request

---

<div align="center">

### ⭐ If this project helped you understand clustering, please star the repo — it genuinely helps.

<a href="https://github.com/jeelprajapati0606/Credit-Card-Customer-Segmentation/stargazers">
  <img src="https://img.shields.io/github/stars/jeelprajapati0606/Credit-Card-Customer-Segmentation?style=for-the-badge&logo=github&color=FF5A5F" alt="Star this repo" />
</a>

<br/><br/>

<img src="assets/footer.gif" alt="Animated footer" width="100%" />

<br/>

**Made with ❤️ and a lot of `log1p` by [Jeel Prajapati](https://github.com/jeelprajapati0606)**

<a href="#-table-of-contents">⬆️ Back to top</a>

</div>
