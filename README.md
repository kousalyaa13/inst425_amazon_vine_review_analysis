# Amazon Vine Review Analysis

INST425: AI for Text Analysis | University of Maryland

## Research questions
1. Do Vine and non-Vine Beauty reviews differ in ratings and length?
2. Do they differ in sentiment balance and product-specific language?
3. Can text classify Vine participation on unseen products beyond length and rating?

## Data
Download the [Amazon US Customer Reviews – Beauty TSV](https://www.kaggle.com/datasets/cynthiarempel/amazon-us-customer-reviews-dataset/data?select=amazon_reviews_us_Beauty_v1_00.tsv). Place `amazon_reviews_us_Beauty_v1_00.tsv` or its gzipped version in the repository root. Do not commit the raw file.

Previously reported EDA: 5,061,313 non-Vine and 33,213 Vine reviews; 37 missing labels. The product-overlap cohort with at least five reviews per group contains 1,003 products and 175,310 reviews before cleaning. Vine reviews averaged 4.02 stars and 849 characters; non-Vine averaged 4.19 stars and 249 characters.

## Run locally
```bash
python -m pip install -r requirements.txt
jupyter lab
```

Run notebooks in order (01–05), from the repository root or notebooks directory. Notebook 01 can generate the first three figures from the existing EDA statistics before requiring the TSV. Subsequent cells require the raw dataset. All generated CSVs and 300-dpi PNG/SVG figures are saved locally to outputs/. Review text and local audit files should not be published. The original Python EDA scripts are retained.

| Notebook | Analysis |
|---|---|
| 01 | EDA, product cohort, rating and length plots |
| 02 | Cleaning, disclosure redaction, cohort validation |
| 03 | VADER sentiment and sentence-level mixed sentiment |
| 04 | TF-IDF, bigrams, aspect coverage, NMF themes |
| 05 | Grouped train/test split, baselines, classification and errors |

## Status
Existing EDA statistics are confirmed from the team's earlier runs. The new notebook code must be executed against the local TSV; new NLP metrics have not yet been measured. The results are observational and do not establish that Vine participation causes differences. Non-Vine labels do not rule out other incentives.

See [analysis notes](analysis_notes.md) for interpretation and reporting guidance.
