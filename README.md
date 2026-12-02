# 🔍 CSV Profiler

English | [Français](README.fr.md)

CSV Profiler profiles a CSV dataset before anything else happens to it. It infers a logical type per column, computes descriptive statistics, detects dominant content patterns (emails, phones, UUIDs, postal codes, ISO dates), scores quality per column and per dataset, measures inter-column correlations, and routes the user to the right suite tool for the next step (csv-cleaner, privacy-risk-lens, data-contract-studio). The generated profile is a decision-support artifact and does not certify correctness or fitness for production use.

![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat&logo=python&logoColor=white)
![Streamlit 1.44+](https://img.shields.io/badge/Streamlit-1.44%2B-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![pandas 2.2+](https://img.shields.io/badge/pandas-2.2%2B-150458?style=flat&logo=pandas&logoColor=white)
![NumPy 1.26+](https://img.shields.io/badge/NumPy-1.26%2B-013243?style=flat&logo=numpy&logoColor=white)
![charset-normalizer 3.3.2+](https://img.shields.io/badge/charset--normalizer-3.3.2%2B-4B8BBE?style=flat)
![pytest 8.0+](https://img.shields.io/badge/pytest-8.0%2B-0A9EDC?style=flat&logo=pytest&logoColor=white)

![overview](assets/screenshots/overview.png)

## Capabilities

- Import CSV files with automatic encoding and delimiter detection.
- Profile every column: inferred logical type (int, float, bool, date, categorical, string), null rate, distinct count, cardinality ratio, numeric statistics (min, max, mean, std, quartiles), string lengths, and top values.
- Detect dominant content patterns through regex heuristics (emails, phone numbers, UUIDs, French postal codes, ISO dates, URLs).
- Score quality 0-100 per column and per dataset: null rate, mixed types, unparsable dates, constant columns, stray whitespace, case duplicates.
- Measure inter-column associations: Pearson r (numeric pairs), Cramer's V (categorical pairs), correlation ratio eta (categorical x numeric).
- Produce recommendations routed to the other Data Suite tools: what to clean (csv-cleaner), what to assess (privacy-risk-lens), when to contract (data-contract-studio).
- Export the full profile and recommendations as JSON, Markdown, HTML, or a columns CSV.
- Switch the interface between French and English.

## Live demo

Try the app online:

<p align="left">
  <a href="https://csv-profiler.streamlit.app/" target="_blank">
    <img src="https://img.shields.io/badge/Open_Streamlit_Cloud-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Open Streamlit Cloud" />
  </a>
</p>

## Run locally

```bash
git clone https://github.com/maxin-dac/csv-profiler.git
cd csv-profiler
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

The application opens on http://localhost:8501.

## Docker

```bash
docker build -t csv-profiler .
docker run -p 8501:8501 csv-profiler
```

## Use the application

1. **Import** — upload a CSV; encoding and delimiter are detected automatically.
2. **Overview** — dataset-level KPIs: quality score, duplicates, null cells, memory, weakest columns, issue summary.
3. **Columns** — per-column deep dive: statistics, detected pattern, top values, issues.
4. **Correlations** — significant associations between columns, strongest first.
5. **Recommendations** — next steps routed to the right suite tool.
6. **Export** — download the profile (JSON, Markdown, HTML, CSV).

## How it works

- Type inference parses non-null values against int, float, boolean and date shapes; mostly-numeric columns are flagged `mixed_types`, mostly-date columns that fail to parse are flagged `date_parse_fail`.
- Quality scoring starts at 100 and subtracts points per issue (null rate up to -60, constant -25, mixed types -15, unparsable dates -15, whitespace -10, case duplicates -5). The dataset score is the weighted average of column scores (weight = non-null rows).
- Correlations use Pearson r for numeric pairs, Cramer's V (chi-square based, no bias correction) for categorical pairs, and the correlation ratio eta for categorical x numeric pairs; only associations at |strength| >= 0.6 are reported.

## Data handling and limitations

- Files are read entirely in memory (up to the configured row limit); nothing is uploaded anywhere.
- Cramer's V is computed without bias correction; on very small tables it overestimates association strength.
- Pattern detection is regex-based and heuristic; a column flagged `email` is not a proof of personal data - use privacy-risk-lens for a privacy assessment.
- The profiler never modifies your file.

## Project structure

```
app.py                  # entry point + ROUTES
core/
  profiler.py           # column & dataset profiling, quality scoring
  correlations.py       # Pearson / Cramer's V / eta
  recommendations.py    # suite-oriented recommendations
  io.py                 # CSV reading (encoding/delimiter detection)
report/exporters.py     # JSON / Markdown / HTML exports
ui/                     # theme, nav, components
i18n/                   # FR/EN catalogs
tests/                  # unit tests
```

## License

MIT - see [LICENSE](LICENSE).

## Author

Maxime NDACLEU - Data Analyst & BI

![GitHub](https://img.shields.io/badge/GitHub-maxin--dac-181717?style=flat&logo=github&logoColor=white)
![LinkedIn](https://img.shields.io/badge/LinkedIn-maximendacleu-0A66C2?style=flat&logo=linkedin&logoColor=white)
