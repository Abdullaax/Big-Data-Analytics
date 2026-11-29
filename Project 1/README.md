# Big Data Analytics, Project 1

Name: Muhammad Abdullah Awan
Student ID: F2023376238
Section: A3
Subject: Big Data Analytics

## What this project does

It takes a public social-media dataset of 2,260 posts and uses it to answer a marketing question: which kind of content gets the most engagement, and what should a clothing brand test next? It then repeats the same analysis on copies of the data up to 1,000 times larger to see how time and memory change.

## Files

- BDA_Project1_F2023376238.ipynb: the full notebook (loading, data dictionary, quality checks, cleaning, EDA, charts, business recommendation, scaling experiment, limitations)
- social_media_sentiment_raw.csv: the original dataset, unchanged
- charts/: the saved figures

## Data source

GitHub repository mrudukp/social-media-sentiment-analysis by Mrudula KP. The repository has no license file, so the data is used here for coursework only. It is not data from Pakistani brands and the post texts look template-generated (150 distinct texts across 2,260 posts), so the results show the workflow and are not claims about any real brand.

## Main results

- After cleaning, 2,200 posts remain (60 duplicates removed, 8 impossible negative like counts set to missing).
- TikTok (median 56.5 total engagement) and Instagram (46) lead. LinkedIn is lowest (24).
- Positive posts have a median of 50, negative 40, neutral 35.
- Verified accounts have a median of 77 against 41 for unverified accounts, at similar follower counts.
- Hashtag count and weekday show no clear pattern.
- Scaling test: 2.2 million rows took 3.9 s to load and about 1.5 GB of memory on the machine I used. Pandas did not fail, but memory is the first limit.

## Recommendation

Run a four-week test on Instagram: half of the posts as short-form video with a positive caption, the rest in the current style, compared by median engagement using the same metric.

## How to run

1. Open the notebook in Google Colab or Jupyter.
2. Put social_media_sentiment_raw.csv in the same folder (in Colab, upload it from the Files panel). If the file is missing, the first cell downloads it from the original repository.
3. Run all cells from top to bottom. The scaling cell needs roughly 2 GB of free RAM, and the timings will differ from mine.

## Limitations

No reach, impressions or paid-campaign fields, so ROAS and ad performance cannot be calculated. The data is not about Pakistani brands.
