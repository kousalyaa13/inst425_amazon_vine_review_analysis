# Preliminary findings and analysis notes

## Confirmed EDA (full labeled Beauty dataset)
Vine: 33,213; non-Vine: 5,061,313. Mean ratings: 4.021799 vs. 4.188151. Mean review lengths: 848.519375 vs. 249.494805 characters. Vine reviews are longer within every rating group, with fewer extreme ratings. These statistics precede text cleaning; the original code treated missing text as zero characters.

The eligible cohort includes 1,003 shared products with at least five reviews from each group (26,255 Vine and 149,055 non-Vine reviews). Recalculate summaries after cleaning and distinguish full-dataset figures from the selected cohort.

## How to write up new results
- Sentiment: report group means, mixed-sentiment proportions, sentence-count strata, and within-product differences. Review the manual audit before treating VADER as ground truth.
- Language: distinguish common phrases, mean TF-IDF differences, aspect coverage and density, and NMF topic weights. Review examples locally before naming topics.
- Classification: report Vine precision, recall, F1, balanced accuracy, average precision, test prevalence, and confusion matrix. Compare against the majority and length/rating baselines on the same held-out products. The matched analysis has different prevalence.
- Limitations: reviewer selection, review timing, different product weights, historical Beauty category, heuristic disclosure removal, lexicon errors, and unobserved incentives.
- Never describe longer reviews or mixed sentiment as automatically helpful, fair or honest. Do not claim causal effects or detection of undisclosed incentivization.

## Methods references
Hutto, C. J., & Gilbert, E. (2014). VADER: A parsimonious rule-based model for sentiment analysis of social media text. ICWSM. https://doi.org/10.1609/icwsm.v8i1.14550

Mudambi, S. M., & Schuff, D. (2010). What makes a helpful online review? A study of customer reviews on Amazon.com. MIS Quarterly, 34(1), 185–200. https://doi.org/10.2307/20721420

Pang, B., Lee, L., & Vaithyanathan, S. (2002). Thumbs up? Sentiment classification using machine learning techniques. EMNLP. https://aclanthology.org/W02-1011/

Amazon Vine program: https://sell.amazon.com/programs/vine

Dataset: https://www.kaggle.com/datasets/cynthiarempel/amazon-us-customer-reviews-dataset

## Remaining work
Run all notebooks against the real dataset, manually validate the sentiment and language outputs, inspect disclosure leakage and classifier errors, then update the paper with actual results. Do not substitute synthetic metrics for measured results.
