# Global Energy Transition: Renewable Growth and Future Readiness by Country

## About the project
An exploratory data analysis (EDA) of electricity generation in 165 countries
from 2000 to 2024. The project studies how fast renewable energy is growing, which
countries still depend on fossil fuels, and how wealth, demand and emissions are linked.

## Objectives
1. Find which countries lead in renewable electricity
2. Study the growth of solar, wind and hydro generation
3. Understand the link between GDP, electricity demand and emissions
4. Identify countries that still depend heavily on fossil fuels

## Dataset
- **Source:** [Our World in Data - Energy dataset](https://github.com/owid/energy-data) (legacy release, last updated April 2026)
- **Period:** 2000 to 2024
- **Size after cleaning:** 4,028 rows, 18 columns
- **License:** CC BY 4.0, credit to Our World in Data and the underlying sources

## Project steps
1. Data selection (16 of the original 130 columns)
2. Initial analysis and data cleaning
3. Feature engineering (added, removed and updated columns)
4. Descriptive statistics
5. 15 questions: 7 pandas, 3 NumPy, 5 visualization
6. Conclusion

## Key findings
- Average renewable share rose from about 33% (2000) to about 42% (2024)
- Solar generation grew about 2,000-fold between 2000 and 2024
- Almost half of country-year records are still below 20% renewable
- GDP per capita and renewable share are weakly negatively correlated (about -0.18)

## Limitations
48 countries without GDP data were removed, so small island states and a few
other countries are not represented.

## Tools
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook


