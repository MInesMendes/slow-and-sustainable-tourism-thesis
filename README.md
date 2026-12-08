# Beyond Mass Tourism — Motivations, Intentions & Perceived Impacts among Slow and Sustainable Travelers

**Master's Thesis in Information Management (Specialization in Business Intelligence) — NOVA IMS, 2026**

End-to-end quantitative research and Business Intelligence solution investigating the psychological, destination-level, and behavioral drivers of slow and sustainable tourism (`n = 495` primary survey respondents). The project combines **Python statistical modeling & unsupervised clustering** with a **10-page interactive Power BI decision-support dashboard** for Destination Management Organizations (DMOs).

---

## Research Question & Objectives
> *What role do psychological motivations (Push), destination attributes (Pull), and behavioral intention (Theory of Planned Behavior) play in shaping tourists' perceived contribution to destination sustainability across environmental, social, and economic dimensions?*

1. **Quantify Predictors:** Estimate 4 nested OLS regression models to isolate the impact of Push factors, Pull factors, TPB constructs, demographics, and primary transport mode.
2. **Segment Slow Tourists:** Apply K-Means cluster analysis (`K = 4`) and 2D PCA visualization to uncover actionable tourist typologies.
3. **Operationalize via BI:** Build a **10-page Power BI dashboard** translating empirical findings and statistical validation into a navigable decision-support tool.

---

## Methodology & Tech Stack
* **Primary Survey (`n = 495`):** 20 five-point Likert items + 5 demographic/behavioral variables, filtered for zero-variance straight-lining responses (NOVA IMS Ethics Committee approved).
* **Python Analytics (`notebooks/slow_tourism_analysis.ipynb`):**
  * **Reliability Testing:** Cronbach's alpha (`pingouin`) across 7 constructs (`Eco-Awareness α = 0.822`, `Perceived Impact α = 0.769`, `Push α = 0.759`, `TPB α = 0.754`, `Pull α = 0.752`, `Governance α = 0.741`).
  * **Regression Modeling:** 4 nested OLS models (`statsmodels`) with z-score standardization and VIF multicollinearity checks (`max VIF = 2.12`).
  * **Unsupervised ML:** K-Means clustering (`scikit-learn`) evaluated via Elbow Curve and Silhouette Scores (`K = 2..10`), plus 2D PCA projection.
* **Business Intelligence:** 10-page **Power BI** dashboard featuring Key Influencers AI validation, radar comparisons, segment scorecards, and driver interaction small-multiples.

---

## Key Empirical Results

### 1. Nested OLS Regression Comparison (Dependent Variable: Perceived Impact Index)

| Model | Predictors Added | R² | Adj. R² | R² Gain | F-Statistic |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Model 1** | Push Factor Index + Pull Factor Index | 0.438 | 0.436 | — | 192.1*** |
| **Model 2** | **+ TPB Index** | **0.510** | **0.507** | **+0.072** | **170.1*** |
| **Model 3** | + Age Group, Budget, Travel Frequency | 0.523 | 0.517 | +0.013 | 89.20*** |
| **Model 4** | + Primary Transport Mode (Plane, Car, Train vs. Bus) | 0.524 | 0.515 | +0.001 | 59.21*** |

* **TPB Dominance:** Adding the Theory of Planned Behavior Index produced the largest jump in explanatory power (**+7.2 pp**) and emerged as the strongest predictor (**β = 0.361, p < 0.001**), ahead of Pull (**β = 0.236***) and Push (**β = 0.223***).
* **Transport Mode Null Finding:** Despite **77.78%** of respondents traveling primarily by plane, transport mode had no statistically significant effect (`p > 0.69`, `ΔR² = +0.001`) once attitudes and intentions were controlled for.

### 2. Four Slow Tourist Typologies (K-Means Clustering, K = 4)

| Tourist Segment | n | % Sample | Avg Push | Avg Pull | Avg TPB | Avg Impact | Modal Age | Modal Budget |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Highly Engaged Slow Tourists** | 140 | 28.3% | 4.29 | 4.27 | 4.32 | 4.56 | 25–34 | High |
| **Moderate Sustainable Tourists** | 139 | 28.1% | 4.21 | 4.22 | 3.96 | 4.27 | 35–44 | Medium |
| **Older Reflective Tourists** | 136 | 27.5% | 3.66 | 3.50 | 3.46 | 3.59 | 45–54 | Medium |
| **Low Engagement Tourists** | 80 | 16.2% | 3.28 | 3.04 | 2.88 | 3.05 | 18–24 | Low |

### 3. Strategic & Managerial Insights
* **Economic Framing Gap:** Across all 4 clusters, tourists strongly preferred supporting local economies via **local spending** (`M = 3.93`) over paying an explicit **sustainability surcharge** (`M = 3.47`, `Δ = 0.46`).
* **Local Sourcing as Universal Entry Point:** Local food and craftsmanship ranked as the highest Pull subscore in every segment—including Low Engagement Tourists—outperforming formal certifications and infrastructure.
* **Closing the TPB Gap:** *Moderate Sustainable Tourists* share nearly identical values to *Highly Engaged Slow Tourists* (`Push 4.21 vs. 4.29`) but lag in Perceived Behavioral Control (`TPB 3.96 vs. 4.32`), making curated planning tools more effective than awareness campaigns.

---

## 10-Page Power BI Decision-Support Dashboard
The interactive dashboard operationalizes the Push-Pull-TPB-Impact framework across 10 sequential pages:
1. **Sample Overview** — Demographics, budgets, transport modes, and Push-Pull scatter plot.
2. **Model Validation** — Cronbach's alpha reliability table and R² progression across Models 1–4.
3. **Cluster Validation** — Adjusted R², F-statistic, max VIF (`2.12`), Silhouette curve, and cluster summary.
4. **Statistical Evidence** — Power BI **Key Influencers AI** visual independently replicating the OLS predictor ranking (`TPB > Pull > Push`).
5. **Tourist Segments** — Push vs. TPB bubble map and demographic/behavioral cluster profiles.
6. **Push Factor Analysis** — Radar and age-group breakdown across all 6 psychological motivations.
7. **Pull Factor Analysis** — Governance, Infrastructure, and Local Sourcing subscores + Cittaslow Awareness (`3.50`) vs. Certification Trust (`3.98`) gauge.
8. **Driver Interactions** — Multi-panel small multiples testing Pull subscore stability across budgets and transport modes.
9. **Impact Analysis** — Environmental (`4.08`), Social (`4.13`), and Economic (`3.70`) breakdown + Surcharge vs. Local Spending gap.
10. **Strategic Scorecard** — Executive KPI summary and Perceived Impact by age and cluster.

### Featured Dashboard Views

![Sample Overview](assets/01_sample_overview.png)
![Model Validation](assets/02_model_validation.png)
![Statistical Evidence](assets/04_statistical_evidence.png)
![Impact Analysis](assets/09_impact_analysis.png)

<details>
<summary>View remaining 6 dashboard pages & clustering diagnostics</summary>

![Cluster Validation](assets/03_cluster_validation.png)
![Tourist Segments](assets/05_tourist_segments.png)
![Push Factor Analysis](assets/06_push_factor_analysis.png)
![Pull Factor Analysis](assets/07_pull_factor_analysis.png)
![Driver Interactions](assets/08_driver_interactions.png)
![Strategic Scorecard](assets/10_strategic_scorecard.png)
![Elbow Method](assets/elbow_curve.png)
![PCA Clusters](assets/pca_clusters.png)

</details>

---

## Repository Structure

```text
slow-tourism-bi-thesis/
├── assets/                          # Power BI dashboard screenshots & PCA/Elbow visuals
├── docs/
│   └── Beyond_Mass_Tourism_Thesis.pdf   # Full Master's Thesis (NOVA IMS, 2026)
├── notebooks/
│   └── slow_tourism_analysis.ipynb  # Clean, documented Python analysis pipeline
├── powerbi/                         # (Optional) Power BI .pbix dashboard file
├── requirements.txt
└── README.md
```

---

## Author
**Maria Inês Gonçalves Mendes** — MSc in Information Management (Business Intelligence), NOVA Information Management School (NOVA IMS), Universidade NOVA de Lisboa.
Supervised by Prof. André Barriguinha.
