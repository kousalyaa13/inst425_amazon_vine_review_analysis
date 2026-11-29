# Amazon Vine Review Analysis

INST425: AI for Text Analysis | University of Maryland

This project compares ratings, sentiment, language and product feedback in Amazon Vine and non-Vine Beauty reviews.

## Dataset

[Amazon US Customer Reviews – Beauty](https://www.kaggle.com/datasets/cynthiarempel/amazon-us-customer-reviews-dataset/data?select=amazon_reviews_us_Beauty_v1_00.tsv)

The original dataset contains over 5 million reviews. After selecting products with at least five reviews from each group and cleaning the text, our analysis includes **173,309 reviews across 1,003 products**.

## Findings

- Vine reviews have a lower average star rating (4.02 vs. 4.19) in the full dataset.
- In the cleaned cohort, Vine reviews average 838 characters compared with 330 for non-Vine.
- Mixed sentiment occurs in 62.4% of sampled Vine reviews and 32.9% of non-Vine reviews, but the difference largely disappears or reverses in comparable sentence-count bands.
- Vine reviews mention more product aspects per review, but fewer aspect keywords per 100 words.
- TF-IDF and Logistic Regression achieve a Vine-class F1 of 0.697 on the natural held-out cohort and 0.747 in the matched experiment.

See [analysis notes](analysis_notes.md) for detailed results and limitations.

## Notebooks

| Notebook | Analysis |
|---|---|
| [01](notebooks/01_exploratory_data_analysis.ipynb) | Exploratory data analysis |
| [02](notebooks/02_data_preprocessing.ipynb) | Data preprocessing |
| [03](notebooks/03_sentiment_analysis.ipynb) | VADER sentiment analysis |
| [04](notebooks/04_language_analysis.ipynb) | TF-IDF, product features and topic modeling |
| [05](notebooks/05_text_classification.ipynb) | Logistic Regression and evaluation |

## Run the project

Use Python 3.12. Download the Beauty TSV (or TSV.GZ) into the repository root, install dependencies, and run notebooks 01–05 in order.

```bash
python -m pip install -r requirements.txt
```

Generated data and PNG figures are saved in `outputs/` and `outputs/figures/`, respectively. These files remain local; the executed notebooks include the main figures and output tables. Do not commit the raw dataset or review-level audit files.

## Main Figures

- `01_rating_distribution.png`: full-dataset rating distribution.
- `06_mixed_by_length.png`: mixed sentiment by sentence count.
- `08_aspect_coverage.png`: product-feature mentions in the matched sample.
- `10_classifier_comparison.png`: Vine-class F1 across the three models.

Additional results, including sentiment evaluation, topic weights, distinctive terms and classification coefficients, are reported in tables instead of separate plots.

## Status

All five notebooks have been executed, including the 100-review manual VADER evaluation (61% accuracy and 0.581 F1). Representative topic examples have also been reviewed. Results describe associations, not causal effects of receiving free products.

## Future Research

- Manually examine false positives and false negatives to identify recurring classification error patterns. A sample of 100 misclassified reviews was exported locally, but has not been manually evaluated.
- Test whether removing remaining incentive-program and brand references changes classification performance.
