# Statistical Hypothesis Testing — Five Business Case Studies

A Python-based exploratory and inferential statistics project covering five business scenarios. The notebook applies statistical tests, summarizes findings, and visualizes the supplied datasets.

## Business problems

1. **Lending Club Loans** — examine relationships between loan amount and interest rate, loan length and interest rate, interest rate across loan purposes, and FICO score across home-ownership groups.
2. **Price Quotes** — compare Mary’s and Barry’s quotes for the same 12 orders using a paired t-test.
3. **New Life Residential Treatment Facility** — compare Prior and Post reengineering measures using Welch’s independent two-sample t-tests.
4. **Priority Assessment** — compare completion times across High, Medium, and Low priority groups using one-way ANOVA, with a Kruskal–Wallis sensitivity test.
5. **Film on the Rocks** — summarize satisfaction, examine ordinal associations with signage, parking, and cleanliness, and profile demographics and media reach.

## Tools and methods

- Python, Jupyter Notebook
- pandas, NumPy, SciPy
- Matplotlib, Seaborn
- Descriptive statistics and missing-value review
- Pearson correlation
- Paired t-test and Welch’s two-sample t-test
- One-way ANOVA and Kruskal–Wallis test
- Spearman rank correlation

## Repository structure

```text
.
├── hypothesis_testing_case_study.ipynb
├── data/
│   ├── LoansData.csv
│   ├── Price_Quotes.csv
│   ├── Treatment_Facility.csv
│   ├── Priority_Assessment.csv
│   └── Films.csv
├── requirements.txt
└── README.md
```

## Run locally

1. Clone or download this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter: `jupyter notebook`
4. Open `hypothesis_testing_case_study.ipynb` and run all cells.

The notebook reads the CSVs from the `data/` directory using relative paths.

## Selected results

All results below are calculated from the included CSV files, using a 0.05 significance level.

- **Loans:** loan amount and interest rate have a positive Pearson correlation (r = 0.3325, p < 0.001). Interest rate is also associated with loan length; mean interest rates differ across loan-purpose groups.
- **Price quotes:** Mary’s mean quote is $114.75 and Barry’s is $124.33. The paired t-test finds a statistically significant mean difference (p = 0.0284).
- **Treatment facility:** employee turnover does not show a statistically significant Prior/Post difference (p = 0.1521). VAR4 and VAR5 decrease significantly (p = 0.0023 and p = 0.0456 respectively). The source file labels these columns VAR4 and VAR5; their exact business definitions should be verified against the original data dictionary.
- **Priority assessment:** one-way ANOVA does not find sufficient evidence of different group means (p = 0.1641). The Kruskal–Wallis sensitivity test is significant (p = 0.0303), suggesting distributional differences that merit further investigation. This does not prove the proposed High < Medium < Low ordering.
- **Film on the Rocks:** 94.82% of respondents gave an Excellent or Good overall rating. Spearman correlations show positive associations between worse factor ratings and worse overall satisfaction for signage, parking, and cleanliness (all p < 0.001).

## Notes and limitations

- Statistical significance does not establish causation or practical importance.
- ANOVA indicates whether at least one group mean differs; post-hoc tests are needed to identify specific group pairs.
- The Kruskal–Wallis test evaluates distributional differences, not the proposed priority ordering.
- The treatment dataset uses `VAR4` and `VAR5`; these have intentionally not been relabelled without a verified data dictionary.
- `Films.csv` contains mixed-format category values and some missing values. The notebook handles the observed gender and marital-status labels, including the source spelling `Slngle`.
- Findings should not be generalized beyond the supplied samples without further validation.

## Author

**Abhishek Masih**  
Data Analytics Portfolio Project
