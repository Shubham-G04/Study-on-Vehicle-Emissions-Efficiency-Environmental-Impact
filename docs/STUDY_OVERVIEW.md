# Study Overview: Vehicle Emissions, Efficiency & Environmental Impact

> **Course:** BMAT202L — Probability and Statistics Project  
> **Faculty Guide:** Dr. Mythili G. Y.  
> **Document Type:** Comprehensive Study Specification & Overview  

---

## 📖 Table of Contents
1. [Abstract](#-abstract)
2. [Introduction & Background](#-introduction--background)
3. [Dataset Description & Sampling](#-dataset-description--sampling)
4. [Research Objectives](#-research-objectives)
5. [Suggested Policy & Technological Reforms](#-suggested-policy--technological-reforms)
6. [Limitations of the Study](#-limitations-of-the-study)
7. [Conclusion](#-conclusion)
8. [References & Academic Context](#-references--academic-context)

---

## 📝 Abstract

This empirical study provides a comprehensive statistical analysis of key factors influencing automotive emissions and fuel efficiency, focusing on the complex relationships between engine capacity, transmission type, fuel types (diesel vs. petrol), and manufacturer performance.

Using a dataset of over **45,000 vehicle records** sourced from Kaggle.com, the research investigates four specific dimensions:
1. The degree to which engine displacement ($\text{cc}$) correlates with carbon dioxide ($\text{CO}_2$) emissions ($\text{g/km}$).
2. The statistical significance of fuel efficiency differences between automatic and manual transmission systems.
3. Comparative particulate matter ($\text{PM}$) emissions between diesel and petrol-powered internal combustion engines.
4. Ranking automotive manufacturers based on average fleet emissions to identify eco-friendly leaders.

The analytical findings indicate a strong positive linear correlation ($r = 0.798$) between engine capacity and $\text{CO}_2$ emissions, confirming the environmental benefits of engine downsizing. Automatic transmissions demonstrate statistically significantly higher average fuel efficiency ($8.57$) than manual options ($7.16$, $p < 2.2 \times 10^{-16}$). While sample averages suggested lower particulate matter in diesel vehicles ($3.30$) compared to petrol ($21.11$), the difference was not statistically significant ($p = 0.079$) due to data missingness and variance. Finally, manufacturers specializing in micro and subcompact vehicles (Smart, Micro Compact Car, Dacia) lead the industry in low average emissions.

---

## 🚗 Introduction & Background

The automotive sector is a primary contributor to global greenhouse gas emissions and urban air pollution. As environmental regulations tighten globally (e.g., Euro 6 standards, EPA guidelines), understanding the exact physical and operational factors driving vehicle emissions is paramount.

Engine size, transmission mechanics, and fuel chemistry directly dictate fuel consumption and tailpipe emissions. While theoretical thermodynamics provides baseline expectations, empirical statistical validation across diverse consumer vehicle fleets is critical to informing regulatory policies, consumer purchasing choices, and manufacturer R&D investments.

---

## 📊 Dataset Description & Sampling

- **Source:** Kaggle.com — *Car Emissions Data Set*
- **Sample Size:** $45,000+$ rows
- **Key Features Included:**
  - `manufacturer`: Vehicle brand/make (52+ unique manufacturers).
  - `model`: Specific model designation.
  - `description`: Engine specification, trim level, valve count.
  - `euro_standard`: Regulatory emission standard compliance level (Euro 2 through Euro 6).
  - `transmission` & `transmission_type`: Manual (`M5`, `M6`) vs. Automatic (`A3`, `A4`, `A5`, etc.).
  - `engine_capacity`: Engine displacement measured in cubic centimeters ($\text{cc}$).
  - `fuel_type`: Primary fuel used (Petrol, Diesel).
  - `noise_level`: Acoustic output in decibels ($\text{dB}$).
  - `co2`: Carbon dioxide emissions in grams per kilometer ($\text{g/km}$).
  - `thc_emissions` / `co_emissions` / `particulate_emissions`: Tailpipe pollutant measures.

---

## 🎯 Research Objectives

```mermaid
flowchart TD
    Data[Kaggle Dataset: 45K+ Vehicle Records] --> Preprocess[Data Wrangling & Cleaning via dplyr]
    Preprocess --> Obj1[Obj 1: CO2 vs Engine Capacity]
    Preprocess --> Obj2[Obj 2: Transmission vs Fuel Efficiency]
    Preprocess --> Obj3[Obj 3: PM Emissions: Diesel vs Petrol]
    Preprocess --> Obj4[Obj 4: Manufacturer Emission Ranking]

    Obj1 --> Pearson[Pearson Correlation: r = 0.798]
    Obj2 --> TTest1[Welch t-test: p < 2.2e-16]
    Obj3 --> TTest2[Welch t-test: p = 0.079]
    Obj4 --> Rank[Mean Aggregation & Sorting]
```

### Objective 1: $\text{CO}_2$ Emissions vs. Engine Capacity
- **Goal:** Quantify the linear association between displacement and $\text{CO}_2$ output.
- **Method:** Pearson correlation coefficient $r$ and scatter plot with fitted linear regression line.

### Objective 2: Impact of Transmission Type on Fuel Efficiency
- **Goal:** Compare urban, extra-urban, and combined fuel efficiency metrics across transmission types.
- **Method:** Welch Two-Sample $t$-test and comparative box plot.

### Objective 3: Particulate Matter Emissions in Diesel vs. Petrol Cars
- **Goal:** Evaluate whether fuel type significantly impacts particulate emissions.
- **Method:** Welch Two-Sample $t$-test and box plot analysis.

### Objective 4: Manufacturer Ranking by Fleet Emissions
- **Goal:** Group models by brand and calculate mean $\text{CO}_2$ output to rank eco-friendly manufacturers.
- **Method:** Aggregation (`group_by` and `summarize`) in `dplyr`.

---

## 💡 Suggested Policy & Technological Reforms

Based on the statistical insights, four major reform areas are recommended:

1. **Engine Downsizing & Turbocharging Incentives:**
   - Encourage adoption of smaller, turbocharged, or hybrid-assisted engines through scaled vehicle taxation based on displacement ($\text{cc}$).
2. **Transmission Efficiency Standards:**
   - Promote multi-ratio modern automatic systems (CVTs, Dual-Clutch) which demonstrate a $+1.41$ unit advantage over traditional manual gearboxes in combined fuel efficiency.
3. **Targeted Diesel Regulations & PM Filters:**
   - Accelerate the deployment of advanced Diesel Particulate Filters (DPFs) and transition heavy fleets toward electric or hybrid powertrains.
4. **Manufacturer Subsidies & Recognition:**
   - Grant tax credits or green certification labels to manufacturers maintaining fleet average $\text{CO}_2$ below $130\text{ g/km}$.

---

## ⚠️ Limitations of the Study

- **Data Missingness & Sparsity:** Particulate matter readings were sparsely populated in the dataset, widening confidence intervals ($\text{CI} = [-38.09, 2.48]$) and reducing statistical power for Objective 3.
- **Confounding Variables:** Key physical factors such as vehicle curb weight, frontal surface area (aerodynamics), tire rolling resistance, and driving style were unmeasured.
- **Proprietary Hybrid Technologies:** Mild-hybrid and cylinder-deactivation systems could not be separately isolated from transmission effects.
- **Temporal Bias:** The dataset pools models across multiple production years without controlling for evolving Euro standards over time.
- **Metric Oversimplification:** Standardized lab testing cycles may differ from real-world driving emissions (RDE).

---

## 🏁 Conclusion

This study demonstrates that engine displacement is a dominant linear predictor of vehicle $\text{CO}_2$ emissions ($r = 0.798$), and that modern automatic transmission technology offers significant fuel efficiency benefits over manual options ($p < 2.2 \times 10^{-16}$). While particulate matter differences between diesel and petrol required more complete sampling, fleet ranking highlights that brand product mix heavily governs manufacturer environmental performance.

---

## 📚 References & Academic Context

- **Mock, C., Kühn, P., & Schöggl, M.** — *The Impact of Engine Downsizing on $\text{CO}_2$ Emissions and Fuel Consumption in Passenger Cars*.
- **Schiffer, L., & Kourist, B.** — *Evaluating the Environmental Performance of Automotive Manufacturers Based on Emission Standards*.
- **Dataset Source:** [Kaggle Car Emissions Data Set](https://www.kaggle.com).
