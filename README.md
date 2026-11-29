# Uncovering Patterns in Sri Lanka's Child Protection

### A Statistical Exploration of Reported Child-Protection Cases (2010–2025)

---

## 📌 Project Overview

This project explores reported child-protection cases in Sri Lanka using statistical analysis and data visualisation.

The main objective is to identify patterns and variations in reported cases over time, across geographical regions, and among different categories of complaints.

The findings are presented through an A1 infographic designed to communicate important statistical insights in an accessible and informative way.

## 🎯 Research Objectives

- Examine annual trends in reported child-protection cases from 2010 to 2025.
- Explore geographical variations in reported cases across Sri Lankan districts and provinces.
- Compare reported cases relative to the child population.
- Investigate the distribution of different child-protection complaint categories.
- Communicate the findings through effective statistical visualisations.

## 📊 Data Sources

The analysis uses publicly available secondary data from official Sri Lankan sources.

1. **National Child Protection Authority (NCPA)** – Annual reports and reported child-protection statistics.
   - https://childprotection.gov.lk/

2. **Department of Census and Statistics (DCS), Sri Lanka** – Child Protection statistics:
   - [Table 01 – Cases Reported to NCPA by District and Year](https://www.statistics.gov.lk/ChildStatistics/StaticalInformation/ChildProtection)
   - [Table 02 – Cases Reported by Type of Abuse and Year](https://www.statistics.gov.lk/ChildStatistics/StaticalInformation/ChildProtection)

3. **Department of Census and Statistics (DCS)** – Child population statistics.
   - https://www.statistics.gov.lk/

4. **Ministry of Women and Child Affairs** – Performance reports.
   - https://www.childwomenmin.gov.lk/

5. **Sri Lanka National Spatial Data Infrastructure (NSDI)** – Geographical district boundary data.
   - https://www.gisapps.nsdi.gov.lk/server/rest/services/Srilanka/Boundaries/MapServer/3

## 🛠️ Tools and Technologies

- **Python** – Data analysis and processing.
- **Pandas** – Data cleaning, transformation and aggregation.
- **NumPy** – Numerical operations.
- **Matplotlib and Seaborn** – Statistical visualisation.
- **GeoPandas** – Geographical data processing and mapping.
- **Jupyter Notebook** – Analysis workflow and documentation.

## 🔍 Methodology

The project followed a descriptive statistical analysis approach.

### 1. Data Preparation
- Imported and examined the collected datasets.
- Cleaned and transformed data into suitable formats.
- Prepared district-wise, province-wise and annual summaries.
- Examined missing and inconsistent values.

### 2. Temporal Analysis
- Explored changes in reported cases over the years.
- Visualised annual variations using trend charts.

### 3. Geographical Analysis
- Aggregated reported cases by district and province.
- Used geographical boundary data to create district-level choropleth maps.
- Compared district-level reported cases across the study period.

### 4. Population-Adjusted Analysis
Calculated district-level reported-case rates using:

**Reporting rate per 10,000 children:**

\[
\frac{\text{Reported cases}}{\text{Child population}}\times 10,000
\]

This provides a population-adjusted perspective alongside raw case counts.

### 5. Complaint Category Analysis
- Examined the distribution of reported complaint categories.
- Compared the contribution of different categories to the total recorded complaints.
- Highlighted the proportion classified as miscellaneous complaints.

## 📈 Key Findings

- The highest annual number of reported cases in the 2010–2024 annual series was recorded in **2021**, with 11,187 cases.
- The Western Province recorded the highest cumulative number of reported cases from 2010 to 2024.
- Colombo recorded the highest cumulative district-level number of reported cases.
- Polonnaruwa recorded the highest 2024 population-adjusted reporting rate, at **19.05 per 10,000 children**.
- Cruelty represented approximately **22.9%** of the complaint-category distribution presented in the infographic.
- Approximately **18.9%** of complaints were classified as miscellaneous.

## 🖼️ Final Infographic

The final infographic was developed to present the major findings through statistical charts, geographical maps and explanatory information.

**Competition Achievement: 2nd Place – University of Colombo Infographic Competition.**

<img width="2246" height="3177" alt="Uncovering Patterns in Sri Lanka&#39;s Child-Protection Reports (1)" src="https://github.com/user-attachments/assets/909069da-f63a-4922-b51f-0bf088c892e8" />


## ⚠️ Limitations and Considerations

- Reported cases do not necessarily represent the actual prevalence of child abuse in Sri Lanka.
- Underreporting may occur due to differences in awareness, accessibility and willingness to report.
- The 2025 district-level data are incomplete for one district, so its cumulative total may be underestimated.
- Population-adjusted rates use 2024 child-population estimates and represent reported cases relative to the child population, not the number of unique children affected.
- The analysis is descriptive and does not establish causal relationships.
- Differences in reporting coverage across data sources should be considered when interpreting the findings.

## 📁 Repository Structure

```text
sri-lanka-child-protection-analysis/
│
├── data/
│   └── Dataset.xlsx
│
├── notebooks/
│   └── Info_final.ipynb
│
├── images/
│   └── infographic_preview.png
│
├── poster/
│   └── Final_Infographic.pdf
│
├── README.md
└── requirements.txt
└── summary.pdf
```

*File and folder names may differ depending on the uploaded files.*

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Follow the notebook cells to explore the data preparation, statistical analysis and visualisations.

Install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn geopandas scipy pymannkendall
```

## 👩‍💻 Author

**Janavi J. Sooriarachchi**

Department of Statistics  
University of Colombo, Sri Lanka

---

*This project was developed as part of the University of Colombo infographic competition to explore and communicate statistical insights related to child protection in Sri Lanka.*
