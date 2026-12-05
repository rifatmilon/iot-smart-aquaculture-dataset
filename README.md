# IoT Smart Aquaculture Dataset

### IoT-based Phytoplankton and Zooplankton Growth Monitoring System for Smart Aquaculture

**IoT Sensing · Arduino & ESP8266 · Phytoplankton · Zooplankton · Dissolved Oxygen · Machine Learning · Smart Aquaculture**

![Dataset](https://img.shields.io/badge/Dataset-~3%2C553%20Samples-0D9488)
![Columns](https://img.shields.io/badge/Columns-7-2563EB)
![Study Sites](https://img.shields.io/badge/Sites-13%20Fish%20Ponds-4C8BF5)
![Methods](https://img.shields.io/badge/Models-LR%20%7C%20SVM%20%7C%20DT%20%7C%20RF%20%7C%20KNN-8A2BE2)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## TL;DR

This repository releases the dataset accompanying the study **"IoT-based Phytoplankton and Zooplankton Growth Monitoring System for Smart Aquaculture"**.

Water quality parameters (**temperature, pH, TDS, and turbidity**) were collected twice daily using IoT sensors connected to an **Arduino** microcontroller with an **ESP8266 Wi-Fi module**, alongside **dissolved oxygen (DO)** measured using a **DO-5510 meter**, across **13 fish ponds** in **Dhaka (Botanical Garden), Magura, and Noakhali, Bangladesh** from **January 1 to June 15** (approximately **3,553 samples**). Plankton samples were collected fortnightly and analyzed in the laboratory using a **25 µm plankton net** and **Sedgewick-Rafter counting chamber**, then divided into **10 ordinal abundance levels** (`Level 1` to `Level 10`) for phytoplankton and zooplankton.

Five machine learning classifiers (**Logistic Regression, Support Vector Machine, Decision Tree, Random Forest, and K-Nearest Neighbors**) were trained and evaluated using **5-fold cross-validation** under a **DO-driven two-stage prediction workflow**. KNN achieved **90.57%** accuracy for zooplankton abundance and **88%** (matching SVM's **88%**) for phytoplankton abundance, and was integrated into the mobile application for real-time pond monitoring.

> **Research-use notice:** This repository distributes the dataset and summarizes the methodology reported in the associated study. Training scripts, model artifacts, and mobile application source code are not included in this release.

---

## Highlights

- **IoT Hardware & Cloud Logging:** Arduino microcontroller with DS18B20 (temperature), EN-00239 (pH), SEN-00222 (TDS), and SEN-00179 (turbidity) sensors, transmitting via ESP8266 Wi-Fi module to ThingSpeak and Google Sheets.
- **Multi-Site Field Collection:** 13 fish ponds across Magura, Noakhali, and the Botanical Garden in Dhaka, Bangladesh (January 1 to June 15).
- **Dual-Frequency Measurement:** Physicochemical parameters and DO recorded twice daily (9 to 10 AM and 5 to 6 PM); plankton sampled fortnightly.
- **Laboratory Plankton Quantification:** Formalin-preserved samples filtered through a 25 µm mesh plankton net and counted in a Sedgewick-Rafter chamber under a binocular microscope (cells/L).
- **Ordinal Plankton Levels:** Raw cell counts divided into 10 abundance levels (`Level 1` to `Level 10`) categorized into Neutral, Optimal, Warning, and Harmful ranges.
- **DO-Driven Two-Stage Pipeline:** Dissolved oxygen is first estimated from temperature, pH, and turbidity, then passed alongside TDS for phytoplankton and zooplankton classification.
- **5-Fold Cross-Validation:** Grid-search hyperparameter tuning and evaluation across LR, SVM, DT, RF, and KNN.

---

## Method at a Glance

The data collection and machine-learning workflow described in the manuscript:

```mermaid
flowchart TD
    A["IoT Sensor Node<br/>DS18B20 · EN-00239 · SEN-00222 · SEN-00179<br/>Arduino + ESP8266 Wi-Fi"]
    B["DO Meter DO-5510<br/>13 Fish Ponds (Jan 1 to Jun 15)"]
    C["Fortnightly Lab Sampling<br/>25 µm Net · Sedgewick-Rafter Chamber"]

    A --> D["ThingSpeak & Google Sheets<br/>Temp · pH · TDS · Turbidity"]
    B --> D
    C --> E["Cell Counts (cells/L)<br/>Discretized to Levels 1 to 10"]

    D --> F["Processed Dataset<br/>data/data.csv"]
    E --> F

    F --> G["Z-Score Feature Scaling<br/>5-Fold Cross-Validation"]
    G --> H["Stage 1: DO Estimation<br/>Temp, pH, Turbidity → DO"]
    H --> I["Stage 2: Plankton Classification<br/>Temp, pH, TDS, Turbidity, DO → Level"]

    I --> J["LR · SVM · DT · RF · KNN"]
    J --> K["Model Evaluation & Selection<br/>KNN Integrated into Mobile App"]
```

---

## 1. Dataset

### Overview

| Property | Value |
|---|---|
| File | `data/data.csv` |
| Collected Samples | Approximately 3,553 |
| Variables | 7 (5 physicochemical parameters, 2 plankton targets) |
| Collection Period | January 1 to June 15 |
| Collection Sites | 13 fish ponds, Bangladesh |
| Regions | Dhaka (Botanical Garden), Magura, Noakhali |

### Feature and Target Variables

| Column | Description | Unit | Measurement Device / Method |
|---|---|---|---|
| `Temp` | Water temperature | °C | DS18B20 digital temperature sensor |
| `pH` | Water acidity/alkalinity (0 to 14 scale) | Unitless | EN-00239 analog pH sensor |
| `TDS` | Total Dissolved Solids | ppm | SEN-00222 analog TDS sensor |
| `Turbidity` | Water turbidity | NTU | SEN-00179 analog turbidity sensor |
| `DO` | Dissolved Oxygen | mg/L | DO-5510 dissolved oxygen meter |
| `Phytoplankton` | Phytoplankton abundance level (Levels 1 to 10) | Categorical level | Laboratory count (cells/L) discretized per Table 3 |
| `Zooplankton` | Zooplankton abundance level (Levels 1 to 10) | Categorical level | Laboratory count (cells/L) discretized per Table 3 |

### Plankton Abundance Level Discretization (Paper Table 3)

Continuous plankton counts ($\text{cells/L}$) were divided into 10 levels:

| Level | Phytoplankton ($\text{cells/L}$) | Phytoplankton Category | Zooplankton ($\text{cells/L}$) | Zooplankton Category |
|---|---:|---|---:|---|
| Level 1 | $\le 10{,}000$ | Neutral | $\le 1{,}000$ | Neutral |
| Level 2 | $\le 50{,}000$ | Neutral | $\le 10{,}000$ | Optimal |
| Level 3 | $\le 100{,}000$ | Optimal | $\le 20{,}000$ | Optimal |
| Level 4 | $\le 500{,}000$ | Optimal | $\le 30{,}000$ | Optimal |
| Level 5 | $\le 1{,}000{,}000$ | Optimal | $\le 40{,}000$ | Optimal |
| Level 6 | $\le 2{,}000{,}000$ | Optimal | $\le 50{,}000$ | Optimal |
| Level 7 | $\le 3{,}000{,}000$ | Warning | $\le 70{,}000$ | Warning |
| Level 8 | $\le 4{,}000{,}000$ | Warning | $\le 100{,}000$ | Warning |
| Level 9 | $\le 5{,}000{,}000$ | Harmful | $\le 200{,}000$ | Harmful |
| Level 10 | $> 5{,}000{,}000$ | Harmful | $> 200{,}000$ | Harmful |

### Data Availability

The dataset is distributed directly in this repository at [`data/data.csv`](data/data.csv) under the [MIT License](LICENSE).

---

## 2. Data Collection and Processing

### 2.1 Study Sites and Sampling Schedule

Data were collected from **13 ponds** located in **Magura**, **Noakhali**, and the **Botanical Garden in Dhaka**, Bangladesh, from **January 1 to June 15** (approximately 3,553 samples collected).

- **Water quality parameters & DO:** Monitored twice daily (**9 to 10 AM** and **5 to 6 PM**).
- **Plankton samples:** Collected **fortnightly** from each pond and preserved in formalin solution for laboratory analysis.

### 2.2 IoT Sensor System

Each monitoring setup used an **Arduino** microcontroller paired with an **ESP8266 Wi-Fi module** and four water-quality sensors, with DO measured separately using a handheld meter:

- **DS18B20:** Digital temperature sensor (°C)
- **EN-00239:** Analog pH sensor
- **SEN-00222:** Analog TDS sensor (ppm / mg/L)
- **SEN-00179:** Analog turbidity sensor (NTU)
- **DO-5510:** Dissolved oxygen meter (mg/L)

Sensor measurements were transmitted via Wi-Fi in real time to the **ThingSpeak** cloud platform and stored in **Google Sheets**.

### 2.3 Laboratory Plankton Quantification

Water samples were filtered through a **25 µm mesh plankton net** and plankton density was counted using a **Sedgewick-Rafter counting chamber** under a binocular microscope:

$$N = \frac{A \times C}{V \times F \times L}$$

where:
- $N$: concentration of plankton cells or units per liter ($\text{cells/L}$)
- $A$: total count of plankton observed
- $C$: volume of the final concentrated sample ($\text{mL}$)
- $V$: volume of a single field ($\text{mL}$)
- $F$: number of fields analyzed
- $L$: volume of the original water sample ($\text{L}$)

### 2.4 Data Processing

In preprocessing, the dataset was checked to be clean and free of missing or duplicate values. A data balancing strategy and feature modification were applied to reduce bias across target levels, `Phytoplankton` and `Zooplankton` counts were divided into 10 levels (Table 3), and numeric variables (`Temp`, `pH`, `TDS`, `Turbidity`, `DO`) were standardized using Z-score feature scaling:

$$X_{\text{scaled}} = \frac{X - \bar{X}}{\sigma_X}$$

---

## 3. Machine Learning Methodology and Results

### 3.1 DO-Driven Two-Stage Classification

To eliminate the need for expensive DO sensors in deployment, the proposed method first estimates DO from `Temp`, `pH`, and `Turbidity`, and then uses the estimated DO together with `Temp`, `pH`, `TDS`, and `Turbidity` to classify phytoplankton and zooplankton abundance levels:

$$y_{\text{DO}} = f_{\text{Model}}(\text{Temperature},\ \text{pH},\ \text{Turbidity})$$

$$y_{\text{Phyto and Zoo}} = g_{\text{Model}}(\text{Temperature},\ \text{pH},\ \text{TDS},\ \text{Turbidity},\ y_{\text{DO}})$$

### 3.2 Evaluated Classifiers and Hyperparameter Search Spaces

| Model | Hyperparameter Grid (Paper Section 4.4) |
|---|---|
| Logistic Regression (LR) | `C` $\in \{0.01, 0.1, 1, 10, 100\}$ |
| Support Vector Machine (SVM) | `C` $\in \{0.1, 1, 10, 100\}$, `kernel` $\in \{\text{linear, polynomial, RBF}\}$ |
| Decision Tree (DT) | `criterion` $\in \{\text{gini, entropy}\}$, `max_depth` $\in \{\text{None}, 10, 30, 40, 60\}$, `min_samples_split` $\in \{2, 5, 7\}$, `min_samples_leaf` $\in \{1, 2, 4\}$, `max_features` $\in \{\text{None, sqrt, log2}\}$ |
| Random Forest (RF) | `n_estimators` $\in \{50, 100, 200, 300\}$, `max_depth` $\in \{\text{None}, 10, 30, 50\}$, `min_samples_split` $\in \{2, 5, 10\}$, `min_samples_leaf` $\in \{0.5, 1, 3\}$, `max_features` $\in \{\text{None, sqrt, log2}\}$, `bootstrap` $\in \{\text{True, False}\}$ |
| K-Nearest Neighbors (KNN) | `n_neighbors` $\in \{3, 5, 7, 9\}$, `weights` $\in \{\text{uniform, distance}\}$ |

### 3.3 Phytoplankton Classification Performance (Paper Table 4)

| Model | Accuracy | Precision (Macro / Weighted) | Recall (Macro / Weighted) | F1-Score (Macro / Weighted) |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.54 | 0.36 / 0.46 | 0.37 / 0.54 | 0.36 / 0.49 |
| **SVM** | **0.88** | 0.80 / 0.90 | 0.84 / 0.88 | 0.81 / 0.88 |
| Decision Tree | 0.84 | 0.75 / 0.86 | 0.74 / 0.85 | 0.74 / 0.85 |
| Random Forest | 0.86 | 0.76 / 0.87 | 0.77 / 0.86 | 0.76 / 0.86 |
| **KNN** | **0.88** | 0.80 / 0.88 | 0.84 / 0.88 | 0.82 / 0.88 |

In one-vs-rest ROC evaluation (Figure 12), **SVM** achieved class-wise AUC values between **0.94 and 1.00**, whereas Logistic Regression ranged from **0.77 to 0.99**.

### 3.4 Zooplankton Classification Performance (Paper Table 5)

| Model | Accuracy | Precision (Macro / Weighted) | Recall (Macro / Weighted) | F1-Score (Macro / Weighted) |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.48 (0.4866) | 0.52 / 0.49 | 0.48 / 0.49 | 0.47 / 0.47 |
| SVM | 0.89 (0.8987) | 0.90 / 0.91 | 0.90 / 0.90 | 0.89 / 0.90 |
| Decision Tree | 0.87 (0.8748) | 0.87 / 0.89 | 0.88 / 0.87 | 0.87 / 0.88 |
| Random Forest | 0.89 (0.8917) | 0.88 / 0.90 | 0.90 / 0.89 | 0.89 / 0.89 |
| **KNN** | **0.90 (0.9057)** | 0.90 / 0.91 | 0.91 / 0.91 | 0.90 / 0.91 |

In one-vs-rest ROC evaluation (Figure 13), **KNN** achieved class-wise AUC values between **0.98 and 1.00**, whereas Logistic Regression ranged from **0.77 to 1.00**. In the complete system, **KNN** was selected for predicting phytoplankton and zooplankton in the mobile application.

### 3.5 Five-Fold Cross-Validation Scores (Paper Table 6)

| Model | Target | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Mean CV Score |
|---|---|---:|---:|---:|---:|---:|---:|
| LR | Phytoplankton | 0.5940 | 0.5862 | 0.5827 | 0.5757 | 0.5651 | 0.5808 |
| LR | Zooplankton | 0.4938 | 0.5193 | 0.4841 | 0.4841 | 0.5422 | 0.5048 |
| SVM | Phytoplankton | 0.8840 | 0.8838 | 0.8943 | 0.8855 | 0.8521 | 0.8799 |
| SVM | Zooplankton | 0.8927 | 0.9014 | 0.8785 | 0.8890 | 0.8873 | 0.8898 |
| DT | Phytoplankton | 0.6863 | 0.8607 | 0.6971 | 0.5000 | 0.5352 | 0.6559 |
| DT | Zooplankton | 0.4149 | 0.5541 | 0.4422 | 0.6169 | 0.4309 | 0.4918 |
| RF | Phytoplankton | 0.8734 | 0.8556 | 0.8732 | 0.8521 | 0.8609 | 0.8630 |
| RF | Zooplankton | 0.8910 | 0.8820 | 0.8996 | 0.8679 | 0.8961 | 0.8873 |
| **KNN** | **Phytoplankton** | 0.8927 | 0.8943 | 0.8961 | 0.8838 | 0.8679 | **0.8870** |
| **KNN** | **Zooplankton** | 0.8910 | 0.8943 | 0.8890 | 0.8961 | 0.8978 | **0.8937** |

---

## 4. Repository Structure

```text
iot-smart-aquaculture-dataset/
│
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   └── data.csv
└── docs/
    └── REPRODUCIBILITY.md
```

- [`data/data.csv`](data/data.csv) contains the dataset (`Temp`, `pH`, `TDS`, `Turbidity`, `DO`, `Phytoplankton`, `Zooplankton`).
- [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md) summarizes the data collection and modeling setup from the manuscript.

---

## 5. Quick Start

```python
import pandas as pd

df = pd.read_csv("data/data.csv")
print(df.shape)
print(df.head())
```

---

## 6. Reproducibility

| Setting | Value |
|---|---|
| Dataset File | `data/data.csv` |
| Feature Scaling | Z-score standardization |
| Cross-Validation | 5-fold cross-validation |
| Hyperparameter Search | Grid search |
| Evaluation Metrics | Accuracy, Precision, Recall, F1-score, ROC-AUC |

Further notes are documented in [`docs/REPRODUCIBILITY.md`](docs/REPRODUCIBILITY.md).

---

## 7. Scope and Limitations

As noted in the manuscript:

- Data were collected from **13 fish ponds** in **Dhaka (Botanical Garden), Magura, and Noakhali**, Bangladesh, between **January 1 and June 15**; expanding to different aquaculture ecosystems and geographic regions is needed for broader verification.
- Using more efficient and accurate sensors and hardware devices is recommended for improved system performance.
- More advanced data-balancing strategies and dedicated plankton growth forecasting algorithms could further improve predictive precision.
- Training scripts, saved models, and mobile application source code are not included in this dataset release.

---

## Citation

If you use this dataset, please cite the associated journal paper when its final bibliographic information becomes available.

Author information, publication details, and DOI can be added following the formal publication of the research.

---

## Acknowledgements

Acknowledgements and contributor details can be added following formal publication.

---

### IoT Smart Aquaculture Dataset

**IoT Sensing · Plankton Abundance · Machine Learning · Smart Aquaculture**
