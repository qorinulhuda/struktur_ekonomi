<div align="center">

# 📊 Sectoral Productivity Dynamics & Policy Levers in Sumatra
**Integrating Data Envelopment Analysis (DEA), Malmquist Total Factor Productivity (TFP) Index, and Partial Least Squares Regression (PLS-R)**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![R Markdown](https://img.shields.io/badge/Workflow-R_Markdown-165CAA?style=for-the-badge&logo=markdown&logoColor=white)](https://rmarkdown.rstudio.com/)
[![Methods](https://img.shields.io/badge/Methods-DEA_%7C_Malmquist_TFP_%7C_PLS--R-0F766E?style=for-the-badge)]()
[![GitHub](https://img.shields.io/badge/Author-@qorinulhuda-181717?style=for-the-badge&logo=github)](https://github.com/qorinulhuda)

---

**Compiled by:** **Qorinul Huda**  
**Scope:** Provincial Panel Data across Primary, Secondary, and Tertiary Sectors in Sumatra

</div>

---

## 📌 Introduction & Research Overview

Productivity serves as a critical foundation for sustainable economic growth across **Sumatra**, whose regional economy is structured around **primary (agriculture)**, **secondary (industry)**, and **tertiary (services)** sectors. Despite sustained economic expansion, substantial disparities in sectoral efficiency and technological progress persist across Sumatra’s provinces, making uniform regional policies insufficient for closing performance gaps.

This repository documents the provincial panel data, sectoral efficiency outputs, and reproducible **R Markdown** analytical workflows designed to:
1. **Identify static productivity gaps** across provinces and economic sectors using **Data Envelopment Analysis (DEA)**.
2. **Examine dynamic productivity trajectories**—decomposing changes into efficiency catch-up and technological innovation—using the **Malmquist Total Factor Productivity (TFP) Index**.
3. **Determine sector-specific productivity levers** to support spatially and sectorally targeted policy using **Partial Least Squares Regression (PLS-R)**.

---

## 🔍 Key Empirical Findings

* **Substantial Cross-Provincial & Cross-Sectoral Heterogeneity:** Productivity performance varies markedly across provinces and economic sectors throughout Sumatra.
* **Largest Static Productivity Gaps:** The most pronounced efficiency deficits appear in the **industrial (secondary) sector of Aceh** and the **agricultural (primary) sector of South Sumatra and Bengkulu**.
* **Divergent Sources of Productivity Dynamics:** Malmquist TFP decompositions indicate that temporal productivity shifts differ across regions and sectors, driven by distinct combinations of technical efficiency change and technological frontier shifts.
* **Sector-Specific Policy Levers (PLS-R):**
  * **Primary (Agriculture) & Secondary (Industry) Sectors:** **MSME credit (*Kredit UMKM*)** emerges as the dominant lever driving productivity improvements.
  * **Tertiary (Services) Sector:** **Regional fiscal capacity** serves as the dominant lever supporting productivity performance.
* **Strategic Policy Implications:** Sustainable and inclusive economic growth in Sumatra requires spatially and sectorally calibrated policies that integrate targeted financing, technological upgrading, operational efficiency improvements, and cross-sectoral linkages across agriculture, industry, and services.

---

## 🛠️ Analytical Framework & Methodology

| Stage | Analytical Method | Output & Purpose |
| :--- | :--- | :--- |
| **1. Static Efficiency Benchmarking** | **Data Envelopment Analysis (DEA)** | Evaluates relative technical efficiency across provinces and identifies sectoral productivity gaps |
| **2. Dynamic Productivity Decomposition** | **Malmquist TFP Index** | Tracks intertemporal productivity changes and decomposes growth into efficiency change vs. technological change |
| **3. Determinant & Lever Identification** | **Partial Least Squares Regression (PLS-R)** | Handles multicollinearity among macroeconomic/institutional covariates to isolate dominant sector-specific policy levers |

---

## 📂 Repository Structure

```text
├── Data Sumatronomics 7.xlsx         # Master provincial panel dataset across Sumatra's economic sectors
├── MPI_DEA_Primer.xlsx               # DEA & Malmquist TFP index results — Primary Sector (Agriculture)
├── MPI_DEA_Sekunder.xlsx             # DEA & Malmquist TFP index results — Secondary Sector (Industry)
├── MPI_DEA_Tersier.xlsx              # DEA & Malmquist TFP index results — Tertiary Sector (Services)
├── MPI_Primer.xlsx                   # Supplementary Malmquist Productivity Index output — Primary Sector
├── Olah data sumatronomics 7.Rmd     # R Markdown script for data preprocessing, DEA, Malmquist TFP & PLS-R estimation
├── Sumatronomics 7 Final.Rmd         # Final consolidated R Markdown analytical report & policy synthesis
└── README.md                         # Repository documentation
```[cite: 4]

---

## 💻 Quick Start & Reproducibility

### 1. Prerequisites
Ensure **R ($\ge 4.2.0$)** and **RStudio** are installed along with the required data handling, efficiency benchmarking, and PLS regression packages:

```r
# Install required packages if not already available
install.packages(c("tidyverse", "readxl", "rmarkdown", "knitr", "Benchmarking", "deaR", "pls"))
