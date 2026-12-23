# python-data-analysis-libraries
Practice and examples of core Python concepts and libraries used in data analysis, including NumPy, Pandas, Matplotlib, and Seaborn.

## AI Jobs Market Analysis 2025-2026

An end-to-end data analysis of **1,500 AI job postings** (January 2025 to March 2026). The project follows a learning path through the Python data stack: **NumPy → Pandas → Matplotlib → Seaborn → Streamlit**.

It answers practical questions such as: *Do LLM roles really pay more? Which skills do employers ask for? Does the country, education or remote work change pay?*
### Dataset

- **File:** `ai_jobs_market_2025_2026.csv`
- **Size:** 1,500 rows x 25 columns
- **Period:** January 2025 to March 2026 (15 months)
- **Main columns:** job title and category, experience level, education, salary (annual, min, max), country and city, remote work type, company size, industry, required skills, demand score, demand growth, benefits score, and LLM role flag.
### Data notes

- **Postings jump about 4x in January 2026** for both LLM and non-LLM roles. About 58% of all rows fall in the 3 months of 2026. A check showed that pay and job mix did not change after the jump, so overall results are not distorted by it.
- **`years_of_experience` does not match `experience_level`** (for example, Entry roles list up to 15 years, and every level has a median of 6). The analysis uses `experience_level` instead.
- **"Global" is not a country.** It is excluded from the USA vs rest-of-world comparison.
- **Demand score, demand growth and AI salary premium come precomputed in the dataset.** Their method is unknown, so they are described as "values in the data".
- Correlation shows that columns move together, not that one causes the other.
### Project Structure

```
├── ai_jobs_market_2025_2026.csv
├── numpy_analysis.ipynb
├── pandas_analysis.ipynb
├── matplotlib_analysis.ipynb
├── seaborn_analysis.ipynb
├── streamlit_app.py      
└── README.md

