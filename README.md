# Scalable Processing: Yelp Reviews and Authenticity

Assignment 1, Big Data Management (MSc), IT University of Copenhagen, Autumn 2024.

**Author:** Slobodan Separovic (slse@itu.dk)

## Overview

This project uses Apache Spark (PySpark) to analyse the Yelp Open Dataset. It covers DataFrame queries on businesses, users and reviews, studies the use of "authenticity" language in restaurant reviews, and builds a model that predicts a review's star rating. The cuisine types and authenticity language follow the article provided with the assignment.

## Data

| File | Content |
|---|---|
| `yelp_academic_dataset_business.json` | Businesses: name, location, categories, rating |
| `yelp_academic_dataset_user.json` | Users: review count, average stars |
| `yelp_academic_dataset_review.json` | Reviews: text, stars, user, business (6,990,280 rows) |

The files are expected in `/work/yelp/`. They are not included in this repository.

## Requirements

- UCloud with a Spark Cluster job and a JupyterLab job
- Spark 3.3.1
- JupyterLab 3.5.1
- Python 3.10
- 3 worker nodes with 24 GB RAM each

## How to run

1. Start the Spark Cluster job on UCloud and add the `yelp` dataset folder.
2. Start the JupyterLab job, connected to the cluster with hostname `spark-cluster`.
3. Keep the notebook inside your `Home` folder.
4. Open the notebook and run the cells from top to bottom.

**Skip the optional sampling cell for final results.** It replaces `reviews` with a random sample of about 2% (no fixed seed), which is only meant for development.

## 1. DataFrame queries

| Task | Result |
|---|---|
| Total reviews, summed over businesses | 6,745,508 |
| Businesses with 5 stars and at least 500 reviews | 9 |
| Influencers (users with more than 1,000 reviews) | list of `user_id` |
| Businesses reviewed by more than 5 influencers | 4,365 |
| Users ordered by average stars | sorted table |

## 2. Authenticity study

Apart from the first two questions, which search for a specific word, authenticity language means "authentic" or "legit".

- **Share of reviews containing "authentic":** 1.78%
- **Restaurant reviews containing "legitimate" by cuisine:** computed in two ways
  - Solution 1 counts a restaurant once in every listed cuisine it belongs to.
  - Solution 2 assigns each restaurant to the first matching cuisine only, and includes "Other".
- **By location:** counts of restaurant reviews with authenticity language per state and city.

### Authenticity and negative words

Negative words used: *dirty, kitsch, cheap, rude, simple*.

- **European:** French, Italian, Mediterranean
- **South American / Asian (non-European):** Mexican, Thai, Chinese, Indian, Japanese, Korean, Soul Food

| Group | Authenticity reviews | Negative reviews | Both | P(authentic \| negative) | P(negative \| authentic) |
|---|---|---|---|---|---|
| European | 19,888 | 41,499 | 1,454 | 3.5% | 7.3% |
| South American / Asian | 70,255 | 81,546 | 5,967 | 7.3% | 8.5% |

Negative reviews of South American / Asian restaurants are about 2.1 times more likely to contain authenticity language than negative reviews of European restaurants.

In the other direction the difference is much smaller: among reviews with authenticity language, 8.5% and 7.3% contain a negative word. The 2.1 ratio may therefore largely reflect that authenticity language is more common for the non-European group. The analysis does not show whether that group receives more negative comments overall.

## 3. Rating prediction

The task is modelled as multiclass classification (star ratings 1 to 5), using multinomial logistic regression on TF-IDF features (500 hashed features) with an 80/20 train/test split. Logistic regression gave the best result among the models tried.

| Model | Features | Test accuracy |
|---|---|---|
| 1 | Review text | 0.54 |
| 2 | Review text, authenticity flag, city, state | 0.55 |

Adding authenticity and location features gave little or no improvement.

## Limitations

- Text matching uses substrings: "legit" also matches "legitimate", and "simple" or "cheap" are not always negative.
- Soul Food is grouped with the non-European cuisines, which mixes it with South American and Asian ones.
- In the group comparison, each restaurant is assigned to one group only, based on the first matching category.
- Location counts are not normalised by the total number of reviews, so large cities dominate.
- The models were evaluated on a single split, without a baseline or hyperparameter tuning.
- The reported results are saved outputs from separate sessions; they were not re-run in a single pass.
