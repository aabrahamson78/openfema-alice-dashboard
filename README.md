# United For ALICE: FEMA Individual Assistance Dashboard

An interactive, data-driven dashboard that provides insights into FEMA Individual Assistance (IA) data through the lens of the **ALICE** (Asset Limited, Income Constrained, Employed) socioeconomic framework.

[**View Live Dashboard**](https://aabrahamson78.github.io/openfema-alice-dashboard/)

## 🚀 Overview

This dashboard aggregates real-time data from the OpenFEMA API to help visualize disaster impacts on vulnerable populations. It bridges the gap between raw assistance numbers and the socioeconomic reality of households affected by major disasters.

### 🛠 Key Features

- **Multi-Disaster Analysis**: Select and aggregate data across multiple disaster declarations.
- **ALICE Socioeconomic Tiers**: Dynamic classification of applicants into *Above ALICE*, *ALICE*, and *Poverty* groups.
- **Geographic Insights**: Interactive Leaflet maps showing assistance distribution by County and Zip Code.
- **Household Demographics**: Detailed breakdowns of homeownership, insurance coverage, applicant age, and household composition.
- **Registration Samples**: Explore anonymized registration records to understand real-world assistance outcomes.

## 📊 Data & Methodology

- **Source**: [OpenFEMA API](https://www.fema.gov/about/openfema/api) (IHP Valid Registrations and RI-IHP datasets).
- **ALICE Estimates**: Socioeconomic categories are calculated based on reported gross income, household size, and regional poverty/ALICE thresholds.
- **Privacy**: All registration data is anonymized and aggregated to protect individual privacy.

## 💻 Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/aabrahamson78/openfema-alice-dashboard.git
   ```
2. Open `index.html` in any modern web browser.
3. No build step or server is required—this is a pure vanilla HTML/JS implementation.

## 📜 License

This project is licensed under the MIT License - see the LICENSE file for details.
