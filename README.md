# AI Job Postings Across 12 Countries

**Mariam Mostafa Ahmed · Computer Science · Sohag University**

Which skills do AI jobs ask for, and how often are these jobs open to juniors? I explored 17,513 job postings collected from 12 countries and compared AI roles with similar jobs.

## Notebooks

1. [Data understanding](./notebooks/01_data_understanding.ipynb)
2. [Data analysis](./notebooks/02_data_analysis.ipynb)
3. [Cleaning](./notebooks/03_cleaning.ipynb)
4. [Exploratory analysis](./notebooks/04_eda.ipynb)
5. [Visualization](./notebooks/05_visualization.ipynb)
6. [Feature engineering](./notebooks/06_feature_engineering.ipynb)
7. [Model](./notebooks/07_model.ipynb)

[Report](./report/final_report.md) · [Presentation](./presentation/)

## Key findings

- Only 95 of the 4,261 AI postings were junior roles (about 2%).
- Of those 95 postings, 34 listed years of experience. The median was 3 years.
- LLMs appeared in 71% of AI postings and 9% of comparison postings.

The data came from separate searches, so these figures describe the sample and cannot estimate market share.

## Analysis and model

The notebooks cover 10 questions, data cleaning, exploratory analysis and visualization. I kept missing experience values blank and added an availability flag.

I trained a Random Forest on 2,622 English-language AI postings and tested it on 656. It predicts which of 10 skills a posting mentions using the job field, seniority, country and three derived features. Python had the highest ROC AUC (0.77). The model scored zero on F1 for SQL, no-code and process.

## Run the project

The saved tables and charts can be viewed without running the notebooks. To rerun them:

1. Install the libraries: `pip install pandas matplotlib seaborn scikit-learn notebook`
2. Run the notebooks from 01 to 07 in order. Notebook 03 creates `data/cleaned/postings_cleaned.csv`, and notebook 06 creates `data/cleaned/features.csv`.

The raw data is in `data/raw/postings.csv`, from [MariaScales on Hugging Face](https://huggingface.co/datasets/MariaScales/ai-job-postings-12-countries/tree/main) (CC BY 4.0). The analysis uses postings dated September 7 to October 22, 2026.

**Libraries** — pandas, Matplotlib, seaborn and scikit-learn.
