# Analysis Notes

## 1. Exploratory Data Analysis

The historical Amazon Beauty dataset contains 5,094,563 reviews, including 33,213 Vine reviews, 5,061,313 non-Vine reviews, and 37 missing Vine labels.

| Metric | Vine | Non-Vine |
|---|---:|---:|
| Average star rating | 4.02 | 4.19 |
| Average review length (characters, excluding empty reviews) | 848.52 | 249.52 |
| 1-star reviews (%) | 2.00 | 8.98 |
| 2-star reviews (%) | 5.99 | 5.16 |
| 3-star reviews (%) | 17.17 | 7.73 |
| 4-star reviews (%) | 37.51 | 14.35 |
| 5-star reviews (%) | 37.33 | 63.79 |

Vine reviews are longer at every rating and less concentrated at either extreme. The full-dataset rating difference is descriptive, not causal.

## 2. Data Preprocessing

Of 1,254 products reviewed by both groups, 1,003 had at least five reviews per group. This yielded 175,310 reviews before cleaning and 173,309 afterward, retaining all 1,003 products.

| Metric | Vine | Non-Vine |
|---|---:|---:|
| Cleaned reviews | 26,253 | 147,056 |
| Mean characters | 837.78 | 330.05 |
| Mean words | 155.50 | 62.49 |
| Detected disclosure phrases (%) | 2.59 | 3.03 |

Vine reviews remain about 2.5 times longer in the selected cohort. Disclosure rates measure regex matches, not actual incentive prevalence. Some non-Vine reviews explicitly mention other incentives.

## 3. Sentiment Analysis

VADER was applied to 10,000 randomly sampled reviews per group. A mixed review contains at least one positive and one negative sentence (compound thresholds +0.05 and -0.05).

| Metric | Vine | Non-Vine |
|---|---:|---:|
| Mean compound score | 0.739 | 0.531 |
| Mixed sentiment (%) | 62.4 | 32.9 |
| Mean sentences | 9.30 | 4.48 |

Vine reviews had higher mean VADER scores within every star-rating category, including lower ratings. This does not mean their ratings were inflated; VADER measures textual sentiment rather than numerical ratings.

| Sentence count | Vine mixed (%) | Non-Vine mixed (%) |
|---|---:|---:|
| 1 or fewer | 0.0 | 0.0 |
| 2–3 | 25.4 | 18.4 |
| 4–5 | 42.8 | 42.5 |
| 6–10 | 65.7 | 67.6 |
| 11+ | 89.7 | 92.3 |

The raw mixed-sentiment difference shrinks or reverses when comparing similar sentence counts. This is an important finding: longer reviews naturally have more opportunities to express both positive and negative opinions. Across 810 products represented by both sampled groups, the mean within-product difference was +0.327, without adjusting for length.

### Manual VADER Evaluation

A human reviewer labeled 100 sampled reviews for mixed product feedback and compared the labels with VADER predictions.

| Metric | Score |
|---|---:|
| Accuracy | 0.610 |
| Precision | 0.529 |
| Recall | 0.643 |
| F1-score | 0.581 |

| Human label | Predicted not mixed | Predicted mixed |
|---|---:|---:|
| Not mixed | 34 | 24 |
| Mixed | 15 | 27 |

VADER correctly classified 61 reviews, with 24 false positives and 15 false negatives. It predicted 51 reviews as mixed, compared with 42 human-labeled mixed reviews. Accuracy was only three percentage points above the 58% majority-class accuracy in this audit. The results indicate limited reliability for detecting mixed feedback; contextual language about preexisting problems, other products or indirect criticism may contribute to errors. The audit used one human labeling process, and inter-annotator agreement and group-specific accuracy were not measured. Human judgments about product feedback may also differ from VADER's sentence-level definition. The observed group differences should therefore be described as VADER-estimated patterns rather than definitive evidence of balanced feedback. This audit does not independently validate the overall compound scores.

## 4. Language Analysis

The product- and star-rating-matched sample contains 18,119 reviews per group (36,238 total).

TF-IDF highlights words such as hair, skin, use, scent and brush in Vine reviews, versus love, great, good, works and bought in non-Vine reviews.

| Feature mentioned (%) | Vine | Non-Vine |
|---|---:|---:|
| Ingredients | 8.85 | 3.72 |
| Packaging | 12.11 | 4.82 |
| Effectiveness | 38.13 | 22.82 |
| Texture | 27.72 | 12.35 |
| Sensitivity | 16.31 | 7.41 |
| Scent | 26.57 | 11.10 |

Vine reviews mention more categories per review (1.297 vs. 0.622), but fewer dictionary mentions per 100 words (1.685 vs. 2.284). Thus, Vine reviews cover a wider range of features without necessarily being more information-dense.

The eight NMF topics include provisional themes related to skincare, haircare, general praise, shaving, oral care and product performance. Vine has higher mean topic weights for skincare (0.246 vs. 0.205) and haircare (0.234 vs. 0.185); non-Vine has higher weights for general praise topics. Representative topic examples were manually reviewed and the proposed topic labels were judged appropriate: skincare, haircare, product value, general positive feedback, shaving and grooming, oral care, product enthusiasm, and product performance. These remain qualitative interpretations of the modeled topics.

## 5. Text Classification

The product-held-out split contained 143,748 training and 28,179 testing reviews after removing cross-split duplicates. The natural test cohort was 18.3% Vine. The matched sensitivity experiment used 17,296 training and 4,412 testing reviews, balanced by label within product, rating and length bands.

| Test cohort | Model | Precision | Recall | F1 | Balanced accuracy | Average precision |
|---|---|---:|---:|---:|---:|---:|
| Natural | Majority | 0.000 | 0.000 | 0.000 | 0.500 | 0.183 |
| Natural | Length + rating | 0.385 | 0.774 | 0.514 | 0.749 | 0.425 |
| Natural | TF-IDF + LR | 0.587 | 0.856 | 0.697 | 0.861 | 0.779 |
| Matched | Majority | 0.000 | 0.000 | 0.000 | 0.500 | 0.500 |
| Matched | Length + rating | 0.516 | 0.464 | 0.488 | 0.514 | 0.513 |
| Matched | TF-IDF + LR | 0.742 | 0.752 | 0.747 | 0.745 | 0.812 |

The text model outperforms the length/rating baseline on each test cohort. The matched comparison suggests that language provides additional predictive information beyond coarse length bands and star ratings. The two test cohorts have different prevalence and should not be compared as though they were identical.

Important non-Vine features include bought, purchased, bzzagent and influenster. Vine features include this, scent, asin and several brand names. Remaining program names, product terms and disclosure clues may contribute to performance. A disclosure/brand sensitivity test and manual error review would strengthen the interpretation.

## Discussion

The main result is not that incentivized reviews are inherently better or worse. Vine reviews are longer, cover more product aspects per review, and show more raw mixed sentiment. Length adjustment substantially changes the interpretation of mixed sentiment and detail density. Text classification shows distinguishable language patterns, but does not establish honesty, bias or undisclosed incentivization.

Limitations include reviewer selection, review timing, historical Beauty-only data, non-Vine incentives, imperfect disclosure redaction, residual length differences, and limitations of automated sentiment and keyword measures. The manual VADER audit yielded 61% accuracy and 0.581 F1, so sentiment findings require particular caution. All findings are observational.

## Future Research

- Conduct a qualitative classification error analysis by examining false positives and false negatives. A local sample of 100 misclassified reviews is available for future review, but has not been manually categorized. This could help identify recurring patterns involving review length, generic feedback, product-specific language, and remaining incentive disclosures.
- Conduct a sensitivity analysis removing remaining incentive-program and brand terms to assess how much these clues contribute to classification performance.

The current computational analysis, manual sentiment evaluation, and topic interpretation are complete.

## References

- Hutto & Gilbert (2014). VADER. https://doi.org/10.1609/icwsm.v8i1.14550
- Mudambi & Schuff (2010). What makes a helpful online review? https://doi.org/10.2307/20721420
- Pang, Lee & Vaithyanathan (2002). Thumbs up? Sentiment classification using machine learning techniques. https://aclanthology.org/W02-1011/
- Amazon Vine: https://sell.amazon.com/programs/vine
- Dataset: https://www.kaggle.com/datasets/cynthiarempel/amazon-us-customer-reviews-dataset
