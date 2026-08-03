# Statistical Analysis Results & Findings

> **Project:** Study on Vehicle Emissions, Efficiency & Environmental Impact  
> **Course:** BMAT202L — Probability and Statistics  
> **Deployment Target:** Git Repository Results Document  

---

## 📊 Overview of Empirical Results

This document presents the detailed empirical findings, statistical test outputs, numerical estimates, confidence intervals, and technical interpretations derived from analyzing the $45,000+$ row Kaggle Car Emissions Dataset in R Studio.

The research evaluated four main hypotheses across engine sizing, transmission efficiency, fuel combustion dynamics, and automotive manufacturer performance.

---

## 1. Engine Capacity vs. $\text{CO}_2$ Emissions

### 1.1 Objective & Hypothesis
- **Objective:** Evaluate the linear relationship between engine displacement capacity ($\text{cc}$) and carbon dioxide emissions ($\text{CO}_2$ in $\text{g/km}$).
- **Hypothesis ($H_1$):** There is a strong positive correlation between engine capacity and $\text{CO}_2$ emissions.

### 1.2 Statistical Methodology
Pearson's product-moment correlation coefficient ($r$) was computed using pairwise complete observations:

\[
r = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}
\]

where $x$ represents `engine_capacity` ($\text{cc}$) and $y$ represents `co2` emissions ($\text{g/km}$).

### 1.3 Empirical Results

| Metric | Value |
| :--- | :--- |
| **Pearson Correlation Coefficient ($r$)** | **$0.7980096$** ($\approx 0.798$) |
| **Relationship Strength** | Strong Positive Linear Correlation |
| **Trend Line Model** | Linear Regression ($y = \beta_0 + \beta_1 x$) via `geom_smooth(method = "lm")` |

> [!IMPORTANT]
> **Key Finding:** A correlation coefficient of $r = 0.798$ confirms that vehicle engine displacement is one of the strongest direct drivers of carbon emissions. As engine capacity increases from $1000\text{ cc}$ toward $6000+\text{ cc}$, $\text{CO}_2$ output increases almost linearly.

### 1.4 Visual Interpretation (Scatter Plot)
- **Scatter Plot Characteristics:** Data points form an upward-sloping linear band.
- **Trend Line:** A positive-slope blue fitted regression line passes through the core density of data points across displacement intervals ($0 - 8000 \text{ cc}$).
- **Policy Implication:** Supports engine downsizing strategies (turbocharged small-displacement engines) and displacement-based vehicle taxation.

---

## 2. Impact of Transmission Type on Fuel Efficiency

### 2.1 Objective & Hypothesis
- **Objective:** Determine whether transmission type (Automatic vs. Manual) exerts a statistically significant effect on vehicle fuel efficiency (combined metric).
- **Null Hypothesis ($H_0$):** $\mu_{\text{Automatic}} = \mu_{\text{Manual}}$ (No difference in mean fuel efficiency).
- **Alternative Hypothesis ($H_a$):** $\mu_{\text{Automatic}} \neq \mu_{\text{Manual}}$ (Significant difference in mean fuel efficiency).

### 2.2 Statistical Methodology
A Welch Two-Sample $t$-test was conducted in R Studio to compare mean fuel efficiency values:

\[
t = \frac{\bar{X}_1 - \bar{X}_2}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}
\]

### 2.3 Empirical Results

| Metric | Automatic Transmission | Manual Transmission |
| :--- | :---: | :---: |
| **Sample Mean ($\bar{X}$)** | **$8.57$** | **$7.16$** |
| **Mean Difference ($\Delta$)** | \multicolumn{2}{c|}{$+1.41$ units in favor of Automatic} |
| **$t$-Statistic** | \multicolumn{2}{c|}{$t = 59.52$} |
| **$p$-Value** | \multicolumn{2}{c|}{$p < 2.2 \times 10^{-16}$} |
| **95% Confidence Interval** | \multicolumn{2}{c|}{$\text{CI}_{95\%} = [1.36, 1.45]$} |
| **Statistical Decision** | \multicolumn{2}{c|}{**Reject $H_0$** ($p < 0.05$)} |

> [!NOTE]
> **Key Finding:** Automatic transmission vehicles demonstrate a statistically significantly higher mean fuel efficiency ($8.57$) compared to manual vehicles ($7.16$). The $95\%$ confidence interval indicates that automatic transmissions provide an expected fuel saving of $1.36$ to $1.45$ units under combined testing protocols.

### 2.4 Visual Interpretation (Box Plot)
- **Automatic Distribution:** Higher median line, shifted upper quartile box ($Q_1 \approx 6.5$, $Q_2 \approx 7.8$, $Q_3 \approx 9.2$).
- **Manual Distribution:** Lower median line ($Q_2 \approx 6.7$).
- **Engineering Note:** Modern multi-ratio automatics (e.g. 8-speed, dual-clutch, and continuous variators) optimize engine RPM operating points far more effectively than traditional manual gear shifts, particularly in urban stop-and-go driving cycles.

---

## 3. Particulate Matter Emissions in Diesel vs. Petrol Cars

### 3.1 Objective & Hypothesis
- **Objective:** Compare particulate matter ($\text{PM}$) emissions between Diesel-powered and Petrol-powered vehicles.
- **Null Hypothesis ($H_0$):** $\mu_{\text{Diesel}} = \mu_{\text{Petrol}}$ (No significant difference in PM emissions).
- **Alternative Hypothesis ($H_a$):** $\mu_{\text{Diesel}} \neq \mu_{\text{Petrol}}$ (Significant difference in PM emissions).

### 3.2 Statistical Methodology
A Welch Two-Sample $t$-test was executed on available particulate emission records.

### 3.3 Empirical Results

| Metric | Diesel Vehicles | Petrol Vehicles |
| :--- | :---: | :---: |
| **Sample Mean Particulate Emission** | **$3.30$** | **$21.11$** |
| **$t$-Statistic** | \multicolumn{2}{c|}{$t = -1.956$} |
| **$p$-Value** | \multicolumn{2}{c|}{$p = 0.079$} |
| **95% Confidence Interval** | \multicolumn{2}{c|}{$\text{CI}_{95\%} = [-38.09, 2.48]$} |
| **Statistical Decision** | \multicolumn{2}{c|}{**Fail to Reject $H_0$** at $\alpha = 0.05$ ($p = 0.079 > 0.05$)} |

> [!WARNING]
> **Key Finding & Data Caveat:** Although sample mean values indicate lower recorded particulate matter for diesel vehicles ($3.30$) compared to petrol ($21.11$), the difference is **not statistically significant** at the standard $5\%$ level ($p = 0.079$). 
> 
> The extremely wide confidence interval ($[-38.09, 2.48]$) stems from severe data missingness and high sample variance in the particulate emission attribute within the dataset. Consequently, this result cannot be generalized without additional controlled sampling.

### 3.4 Visual Interpretation (Box Plot)
- **Diesel Distribution:** Interquartile range concentrated near zero ($0.00 - 0.30$), with a long tail of high-value outliers reaching up to $1.00+$.
- **Petrol Distribution:** Wider interquartile range ($0.65 - 0.85$) centered near $0.75$.

---

## 4. Manufacturers with the Lowest Emissions

### 4.1 Objective & Methodology
- **Objective:** Rank vehicle manufacturers based on fleet-average carbon dioxide ($\text{CO}_2$) emissions across all cataloged models.
- **Data Aggregation Pipeline (R):**
  ```r
  manufacturer_ranking <- data %>%
    group_by(manufacturer) %>%
    summarize(avg_co2 = mean(co2, na.rm = TRUE)) %>%
    arrange(avg_co2)
  ```

### 4.2 Top 10 Lowest Emission Manufacturers

| Rank | Manufacturer | Average $\text{CO}_2$ Emissions ($\text{g/km}$) | Primary Vehicle Segments |
| :---: | :--- | :---: | :--- |
| **1** | **Smart** | **$117.0$** | Microcars / City Cars |
| **2** | **Micro Compact Car** | **$118.0$** | Subcompact / City Cars |
| **3** | **Dacia** | **$133.0$** | Economy Compacts |
| **4** | **Perodua** | **$141.0$** | Small Hatchbacks |
| **5** | **Mini** | **$149.0$** | Premium Subcompacts |
| **6** | **Abarth** | **$152.0$** | Compact Performance |
| **7** | **Fiat** | **$156.0$** | Compact & Subcompact Cars |
| **8** | **Seat** | **$158.0$** | Compact & Hatchback Cars |
| **9** | **Daihatsu** | **$158.0$** | Subcompact / Mini Vehicles |
| **10** | **Skoda** | **$158.0$** | Compact & Family Cars |

*Note: Total dataset spans 52+ distinct automotive manufacturers.*

> [!TIP]
> **Fleet Composition Impact:** Manufacturers occupying the top 10 positions specialize predominantly in small-displacement, light-curb-weight city vehicles. Premium and SUV-heavy manufacturers exhibit substantially higher fleet average $\text{CO}_2$ ratings.

---

## 📑 Consolidated Results Matrix

```
+-----------------------------------+--------------------+------------------+-----------------------+-------------------------+
| Objective                         | Test Used          | Test Statistic   | Numerical Result      | Decision / Significance |
+-----------------------------------+--------------------+------------------+-----------------------+-------------------------+
| 1. Engine Capacity vs. CO2        | Pearson Cor        | r                | 0.7980096             | Strong Positive Cor     |
| 2. Transmission vs. Efficiency    | Welch t-test       | t = 59.52        | p < 2.2e-16           | Statistically Significant|
|                                   |                    |                  | Mean: Auto=8.57,Man=7.16| CI = [1.36, 1.45]     |
| 3. Particulate Matter (Diesel/Pet)| Welch t-test       | t = -1.956       | p = 0.079             | Not Significant (p>0.05)|
|                                   |                    |                  | Mean: D=3.30, P=21.11 | CI = [-38.09, 2.48]     |
| 4. Manufacturer Ranking           | Mean Aggregation   | Group Mean       | Top: Smart (117 g/km) | Descriptive Ranking     |
+-----------------------------------+--------------------+------------------+-----------------------+-------------------------+
```

---

## 📌 Summary & Next Steps

1. **Engine Downsizing:** Strong correlation ($r = 0.798$) confirms policy focus on displacement limits and turbocharging.
2. **Transmission Selection:** Modern automatics yield $+1.41$ units efficiency gain over manuals ($p < 10^{-15}$).
3. **PM Sampling:** Future studies require standardized particulate sampling to resolve data missingness ($p = 0.079$).
4. **Git Repository Links:** Refer to [STUDY_OVERVIEW.md](file:///c:/Users/Shubham/OneDrive/Documents/College/Projects/Study%20on%20Vehicle%20Emissions,%20Efficiency%20&%20Environmental%20Impact/docs/STUDY_OVERVIEW.md) for full project context and [METHODOLOGY.md](file:///c:/Users/Shubham/OneDrive/Documents/College/Projects/Study%20on%20Vehicle%20Emissions,%20Efficiency%20&%20Environmental%20Impact/docs/METHODOLOGY.md) for code implementation details.
