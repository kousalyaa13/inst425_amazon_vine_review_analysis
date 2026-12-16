
Vine README
 · MD
# Amazon Vine Review Analysis
 
INST425: AI for Text Analysis  
Anika Kagalavadi and Kousalya Potti
 
This project compares ratings, sentiment, language and product feedback in Amazon Vine and non-Vine Beauty reviews.
 
## Dataset
 
[Amazon US Customer Reviews – Beauty](https://www.kaggle.com/datasets/cynthiarempel/amazon-us-customer-reviews-dataset/data?select=amazon_reviews_us_Beauty_v1_00.tsv)
 
The original dataset contains over 5 million reviews. After selecting products with at least five reviews from each group and cleaning the text, our analysis includes **173,309 reviews across 1,003 products**.
 
## Main Findings
 
| Measure | Vine | Non-Vine |
|---|---:|---:|
| Average star rating (full dataset) | 4.02 | 4.19 |
| Average review length in characters (cleaned data) | 838 | 330 |
| Reviews with mixed sentiment | 62.4% | 32.9% |
| Product feature categories per review | 1.30 | 0.62 |
| Feature keywords per 100 words | 1.69 | 2.28 |
 
- **Length explains much of the mixed-sentiment gap.** Among reviews with four to five sentences, the rates are nearly identical (42.8% vs. 42.5%). Among reviews with two to three sentences, Vine reviews are still more likely to be mixed (25.4% vs. 18.4%).
- **Language helps predict Vine status.** The text model reaches an F1 of 0.697, compared with 0.514 using only length and rating. When reviews are matched on product, rating and length, the scores are 0.747 and 0.488.
- **VADER has limited accuracy here.** Against 100 hand-labeled reviews, its mixed-sentiment labels were 61% accurate (F1 of 0.581).
 
## Limitations
 
- Results describe associations, not effects caused by receiving free products.
- Some words that help the classifier, such as "bzzagent" and "influenster", refer to other review programs.
- The data covers only older US Beauty reviews, and one person labeled the 100 reviews.
 
## Notebooks
 
| Notebook | Analysis |
|---|---|
| [01](notebooks/01_exploratory_data_analysis.ipynb) | Exploratory data analysis |
| [02](notebooks/02_data_preprocessing.ipynb) | Data preprocessing |
| [03](notebooks/03_sentiment_analysis.ipynb) | VADER sentiment analysis |
| [04](notebooks/04_language_analysis.ipynb) | TF-IDF, product features and topic modeling |
| [05](notebooks/05_text_classification.ipynb) | Logistic regression and evaluation |
 
## Run the Project
 
1. Download `amazon_reviews_us_Beauty_v1_00.tsv` from the link above into the main project folder.
2. Install the packages (Python 3.12 or newer):
 
```bash
python3 -m pip install -r requirements.txt
```
 
3. Run notebooks 01–05 in order.
 
The raw dataset and the large cleaned data files are not included. Running the notebooks re-creates the cleaned files.
 
## Output Files
 
The `outputs/` folder contains:
 
- `figures/01_rating_distribution.png`: star ratings in the full dataset
- `figures/06_mixed_by_length.png`: mixed sentiment by sentence count
- `figures/08_aspect_coverage.png`: product features mentioned
- `figures/10_classifier_comparison.png`: F1 scores for the three models
- `manual_sentiment_audit.csv`: the 100 hand-labeled reviews
- `sentiment_audit_predictions.csv`: VADER's predictions for the same reviews
- `topic_examples.csv`: the strongest example reviews for each topic
- `classification_error_audit.csv`: a sample of 100 misclassified reviews
 
## Future Research
 
- Examine the misclassified reviews to find common error patterns.
- Test whether removing other review programs and brand names changes the classifier's performance.
