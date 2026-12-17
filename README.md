# Amazon customer reviews across product categories

Our team used R to study how rating patterns and review language vary across categories, including digital software, furniture and mobile electronics. We used star ratings to group reviews before comparing their vocabulary. We also fitted a six-topic model to each input file.

## Where to start

| Question | R script | Analysis |
|---|---|---|
| How often does each rating appear? | [rating_counts.R](rating_counts.R) | [Rating charts](project_group6.Rmd) |
| Which terms occur most often in higher and lower ratings? | [word_ana.R](word_ana.R) | [Word frequency plots](project.Rmd) |
| Which terms tend to occur together? | [topic_ana.R](topic_ana.R) | [Topic plots](project2.Rmd) |

The word analysis groups four- and five-star reviews together and puts three-star reviews in the lower group. These groups are proxies for sentiment. The topic model uses latent Dirichlet allocation with six topics and seed 479. Topic numbers are local to each fitted model.

## Try the rating counter

From the repository root, use base R to run the original script on the included [synthetic example](examples/amazon_reviews_us_Sample_v1_00.tsv).

```sh
Rscript rating_counts.R examples/amazon_reviews_us_Sample_v1_00.tsv
cat Sample_counts.csv
```

The eight fictional reviews should give the following counts.

| Stars | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| Count | 1 | 1 | 1 | 2 | 3 |

The example only checks the rating counter. Eight rows are too few for meaningful topic analysis.

## Working with the original analysis

The text scripts read tab-separated files containing `review_id`, `review_body` and `star_rating`. Keep the `us_CATEGORY_v1` portion of the filename so the scripts can extract a category. For the word script, run it in the directory containing the input and pass the filename without a directory prefix.

The text scripts use tidytext, dplyr, tidyverse, topicmodels and reshape2. The original R Markdown files expect locally generated CSV files and may need path changes. The cluster submission files retain course-specific paths and are archived for reference. The full review dataset and cluster environment are not included.
