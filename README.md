# AI Job Postings Across 12 Countries

**Mariam Mostafa Ahmed · Computer Science · Sohag University**

Which skills do AI jobs ask for, and how often are these jobs open to juniors? I explored 17,513 job postings collected from 12 countries and compared AI roles with similar jobs.

[View the notebook and saved results](./00_all_in_one_for_study.ipynb)

## Key findings

- Only 95 of the 4,261 AI postings were junior roles (about 2%).
- Of those 95 postings, 34 listed years of experience. The median was 3 years.
- LLMs appeared in 71% of AI postings and 9% of comparison postings.

The data came from separate searches, so these figures describe the sample and cannot estimate market share.

## Analysis and model

The notebook covers 10 questions, data cleaning, exploratory analysis and six charts. I kept missing experience values blank and added an availability flag.

I trained a Random Forest on 2,622 English-language AI postings and tested it on 656. It predicts which of 10 skills a posting mentions using the job field, seniority, country and three derived features. Python had the highest ROC AUC (0.77). The model scored zero on F1 for SQL, no-code and process.

## Run in Google Colab

The saved tables and charts can be viewed without running the notebook. To rerun it, you need the original CSV, which is separate from this repository.

1. Download `postings.csv` from [MariaScales on Hugging Face](https://huggingface.co/datasets/MariaScales/ai-job-postings-12-countries/tree/main) (CC BY 4.0). The analysis uses postings dated September 7 to October 22, 2026.
2. Open the notebook in a fresh Colab session. Add a code cell at the top and run it once. Select `postings.csv` when prompted.

   ```python
   from pathlib import Path
   from google.colab import files

   data = Path.cwd().parent / "data"
   (data / "raw").mkdir(parents=True, exist_ok=True)
   (data / "cleaned").mkdir(parents=True, exist_ok=True)
   uploaded = files.upload()
   (data / "raw" / "postings.csv").write_bytes(uploaded["postings.csv"])
   ```

3. Run the original cells in order. The first data check should show `(17513, 35)`. The cleaning step creates `../data/cleaned/postings_cleaned.csv` for the later sections.

**Libraries** — pandas, Matplotlib, seaborn and scikit-learn.
