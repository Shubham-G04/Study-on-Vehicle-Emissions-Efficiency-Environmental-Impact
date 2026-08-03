# Statistical Methodology & Technical Implementation

> **Course:** BMAT202L — Probability and Statistics Project  
> **Faculty Guide:** Dr. Mythili G. Y.  
> **Document Type:** Mathematical Methodology & R Codebase Reference  

---

## 📐 Overview of Statistical Framework

This document outlines the formal mathematical definitions, statistical test criteria, hypothesis structures, and executable R code snippets utilized in analyzing vehicle emissions and efficiency.

---

## 1. Objective 1: Correlation Analysis ($\text{CO}_2$ vs. Engine Capacity)

### 1.1 Mathematical Formulation
The Pearson product-moment correlation coefficient $r$ evaluates the linear dependence between engine capacity ($X$) and carbon dioxide emissions ($Y$):

\[
r_{XY} = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^{n} (x_i - \bar{x})^2} \sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2}}
\]

### 1.2 R Code Implementation
```r
# Load necessary libraries
library(ggplot2)
library(dplyr)

# Read CSV Dataset
data <- read.csv("car_emissions.csv")

# 1. Calculate Pearson Correlation Coefficient
correlation_result <- cor(data$engine_capacity, data$co2, use = "complete.obs")
cat("Correlation between Engine Capacity and CO2 Emissions:", correlation_result, "\n")

# 2. Generate Scatter Plot with Fitted Regression Line
ggplot(data, aes(x = engine_capacity, y = co2)) +
  geom_point(alpha = 0.5) +
  geom_smooth(method = "lm", se = FALSE, color = "blue") +
  labs(
    title = "Relationship between CO2 Emissions and Engine Capacity",
    x = "Engine Capacity (cc)",
    y = "CO2 Emissions (g/km)"
  ) +
  theme_minimal()
```

---

## 2. Objectives 2 & 3: Two-Sample Hypothesis Testing ($t$-Test)

### 2.1 Mathematical Formulation (Welch's $t$-Test)
Welch's $t$-test is used when sample sizes and variances between two groups ($G_1, G_2$) may differ:

\[
t = \frac{\bar{X}_1 - \bar{X}_2}{\sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}}
\]

Degrees of freedom ($\nu$) are calculated via the Welch–Satterthwaite equation:

\[
\nu \approx \frac{\left(\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}\right)^2}{\frac{(s_1^2/n_1)^2}{n_1 - 1} + \frac{(s_2^2/n_2)^2}{n_2 - 1}}
\]

The $95\%$ Confidence Interval for the difference in means $(\mu_1 - \mu_2)$ is:

\[
\text{CI}_{95\%} = (\bar{X}_1 - \bar{X}_2) \pm t_{\alpha/2, \nu} \cdot \sqrt{\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}}
\]

### 2.2 R Code Implementation (Transmission Impact on Fuel Efficiency)
```r
# Filter data for Automatic vs Manual transmissions
trans_data <- data %>% filter(transmission_type %in% c("Automatic", "Manual"))

# Perform Welch Two-Sample t-test
t_test_trans <- t.test(fuel_efficiency ~ transmission_type, data = trans_data)
print(t_test_trans)

# Generate Box Plot for Transmission Type
ggplot(trans_data, aes(x = transmission_type, y = fuel_efficiency, fill = transmission_type)) +
  geom_boxplot() +
  labs(
    title = "Fuel Efficiency by Transmission Type",
    x = "Transmission Type",
    y = "Fuel Efficiency (combined metric)"
  ) +
  theme_minimal()
```

### 2.3 R Code Implementation (Particulate Matter: Diesel vs Petrol)
```r
# Filter data for Diesel vs Petrol fuel types
fuel_data <- data %>% filter(fuel_type %in% c("Diesel", "Petrol"))

# Perform Welch Two-Sample t-test
t_test_pm <- t.test(particulate_emissions ~ fuel_type, data = fuel_data)
print(t_test_pm)

# Generate Box Plot for Particulate Emissions
ggplot(fuel_data, aes(x = fuel_type, y = particulate_emissions, fill = fuel_type)) +
  geom_boxplot() +
  labs(
    title = "Particulate Emissions by Fuel Type",
    x = "Fuel Type",
    y = "Particulate Emissions"
  ) +
  theme_minimal()
```

---

## 3. Objective 4: Manufacturer Aggregation & Ranking

### 3.1 Mathematical Formulation
For each manufacturer $m \in M$, the mean fleet emission $\bar{E}_m$ is computed over non-null observations:

\[
\bar{E}_m = \frac{1}{N_m} \sum_{i=1}^{N_m} \text{CO}_{2, mi}
\]

Manufacturers are then sorted in ascending order of $\bar{E}_m$:

\[
\text{Rank}(m) = \text{Order}(\bar{E}_m)
\]

### 3.2 R Code Implementation
```r
# Group by manufacturer, compute average CO2, and rank ascending
manufacturer_ranking <- data %>%
  group_by(manufacturer) %>%
  summarize(
    avg_co2 = mean(co2, na.rm = TRUE),
    vehicle_count = n()
  ) %>%
  arrange(avg_co2)

# Display Top 10 Manufacturers with Lowest Emissions
print(head(manufacturer_ranking, 10))
```

---

## ⚙️ Software Environment & Dependencies

| Tool / Package | Version Requirement | Functionality |
| :--- | :--- | :--- |
| **R Language** | `R >= 4.0.0` | Execution Engine & Statistical Routines |
| **RStudio** | `v2023.06+` | Integrated Development Environment |
| **`dplyr`** | `v1.1.0+` | Grouping, Summarizing, Filtering Data |
| **`ggplot2`** | `v3.4.0+` | Plotting Boxplots, Scatterplots, Trends |
