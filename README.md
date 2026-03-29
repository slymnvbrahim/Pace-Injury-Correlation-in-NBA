# NBA: Game Pace vs. Injury Correlation Analysis (2010-2026)

This repository contains analysis project investigating how the increasing speed of the game in NBA affects player injury rates. 

## Project Overview
The NBA has seen a significant shift towards a faster, "Small Ball" style of play. This project explores whether this increased intensity correlates with a rise in player injuries, specifically focusing on the distinction between **Soft-Tissue** (non-contact) and **Contact** injuries.

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib & Seaborn, SciPy.
- **Environment:** Google Colab / Jupyter Notebook.

## Key Features & Analysis
- **Data Simulation:** Generated a 15-season dataset reflecting real NBA trends, including the COVID-19 shortened seasons (2019-21) and 3pt revolution during mid 2010th.
- **Rolling Averages:** Applied a 3-year rolling mean to smooth out seasonal distortions and highlight long-term trends.
- **Statistical Proof:** Conducted Linear Regression (OLS) to calculate Correlation Coefficients ($r$) and $p$-values.
- **Advanced Visualization:** Created a professional multi-axis dashboard with dark-themed aesthetics.

## Results
The analysis reveals a **strong positive correlation** between Game Pace and Injury Rates. 
- As teams increase their offensive possessions, the strain on players' muscles leads to a higher frequency of soft-tissue injuries.
- The statistical model confirms the trend with a high degree of significance ($p < 0.05$).
