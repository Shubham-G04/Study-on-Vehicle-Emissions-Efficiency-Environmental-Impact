# Study on Vehicle Emissions, Efficiency & Environmental Impact

> **BMAT202L — Probability and Statistics Project**  
> **Faculty Guide:** Dr. Mythili G. Y.  
> **Institution:** School of Advanced Sciences / Automotive Engineering Studies  

---

## 📌 Executive Summary

This repository contains the statistical study, analytical methodology, R codebase, and detailed empirical results investigating key determinants of automotive emissions and fuel efficiency. Utilizing a comprehensive dataset of over 45,000 vehicle records from Kaggle, the study evaluates the mathematical and statistical relationships between engine displacement, transmission systems, fuel types (Diesel vs. Petrol), and manufacturer performance.

The study employs **Pearson Correlation Analysis**, **Two-Sample Welch t-Tests**, and **Data Aggregation Techniques** executed in R Studio to deliver evidence-based insights for automotive engineering, consumer choice, and policy reform.

---

## 👥 Team Members

| Name | Registration Number | Role / Contribution |
| :--- | :---: | :--- |
| **Adithya V** | `23BVD1001` | Data Preprocessing & Statistical Modeling |
| **Upamanyu Sengupta** | `23BVD1021` | Literature Review & Hypothesis Testing |
| **Subham Pr. Gupta** | `23BVD1039` | R Scripting, Data Visualization & Documentation |
| **Jairus S. Solomon** | `23BVD1040` | Policy Formulation & Results Verification |

---

## 📁 Repository Structure

```gcode
.
├── README.md                      # Project overview, navigation, and summary
├── RESULTS.md                     # Comprehensive statistical results and empirical tables
├── P&S Project (ts).pdf           # Final review slide presentation deck
└── docs/
    ├── STUDY_OVERVIEW.md          # In-depth theoretical background, abstract, and study framework
    └── METHODOLOGY.md             # Detailed statistical tests, formulas, and R code implementation
```

---

## 🎯 Key Findings Overview

Below is a summary of the four central research objectives evaluated in this study:

| Objective | Research Hypothesis | Statistical Test | Key Result | Statistical Significance |
| :--- | :--- | :--- | :--- | :--- |
| **1. Engine Capacity vs. $\text{CO}_2$** | Strong positive correlation between displacement and $\text{CO}_2$ emissions | Pearson Correlation | $r = 0.79801$ | **High** ($r \approx 0.80$, strong linear relationship) |
| **2. Transmission vs. Fuel Efficiency** | Automatic transmissions differ significantly in fuel efficiency from Manual | Two-Sample $t$-test | $t = 59.52$, $\Delta = +1.41$ | **Significant** ($p < 2.2 \times 10^{-16}$) |
| **3. Particulate Matter (Diesel vs. Petrol)** | Diesel cars emit significantly different PM levels than Petrol | Two-Sample $t$-test | $t = -1.956$, $p = 0.079$ | **Not Significant** at $\alpha = 0.05$ level ($p = 0.079$) |
| **4. Manufacturer Emission Ranking** | Distinct manufacturer tiering exists based on fleet average $\text{CO}_2$ | Mean Aggregation | Top: Smart ($117 \text{ g/km}$) | Descriptive ranking across 52+ manufacturers |

> [!NOTE]
> For complete statistical outputs, box plots, scatter plots, confidence intervals, and full manufacturer tables, consult the dedicated [RESULTS.md](file:///c:/Users/Shubham/OneDrive/Documents/College/Projects/Study%20on%20Vehicle%20Emissions,%20Efficiency%20&%20Environmental%20Impact/RESULTS.md) document.

---

## 🛠️ Software & Technical Stack

- **Primary Language & IDE**: R (v4.x) / RStudio
- **Data Manipulation**: `dplyr` (filtering, grouping, summarizing, missing value handling)
- **Data Visualization**: `ggplot2` (scatter plots with `geom_smooth(method="lm")`, comparative box plots)
- **Dataset**: Kaggle Car Emissions Dataset ($45,000+$ rows)

```r
# Key R Libraries Used
library(ggplot2)
library(dplyr)
```

---

## 📖 Quick Links to Documentation

- [RESULTS.md](file:///c:/Users/Shubham/OneDrive/Documents/College/Projects/Study%20on%20Vehicle%20Emissions,%20Efficiency%20&%20Environmental%20Impact/RESULTS.md) — Comprehensive empirical results, test statistics, and tables for Git deployment.
- [STUDY_OVERVIEW.md](file:///c:/Users/Shubham/OneDrive/Documents/College/Projects/Study%20on%20Vehicle%20Emissions,%20Efficiency%20&%20Environmental%20Impact/docs/STUDY_OVERVIEW.md) — Comprehensive overview of the study scope, abstract, reforms, and limitations.
- [METHODOLOGY.md](file:///c:/Users/Shubham/OneDrive/Documents/College/Projects/Study%20on%20Vehicle%20Emissions,%20Efficiency%20&%20Environmental%20Impact/docs/METHODOLOGY.md) — Mathematical formulas, statistical test specifications, and executable R code blocks.

---

## 📚 References

1. **Mock, C., Kühn, P., & Schöggl, M.** — *The Impact of Engine Downsizing on $\text{CO}_2$ Emissions and Fuel Consumption in Passenger Cars*.
2. **Schiffer, L., & Kourist, B.** — *Evaluating the Environmental Performance of Automotive Manufacturers Based on Emission Standards*.
3. **Kaggle** — *Car Emissions Data Set ($45\text{K}+$ vehicle records)*.
