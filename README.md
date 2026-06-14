# Food Review Sentiment Analysis

## Overview

This project predicts customer sentiment from food reviews using Natural Language Processing and Machine Learning.

The application classifies reviews as Positive (Like) or Negative (Dislike) through an interactive Streamlit dashboard.

## Features

* Food review sentiment prediction
* Positive and Negative classification
* Real-time review analysis
* Bulk prediction through CSV upload
* Streamlit-based user interface

## Tech Stack

* Python
* Scikit-Learn
* Pandas
* Streamlit
* Joblib

## Application Workflow

1. User enters a food review.
2. The trained model analyzes the review.
3. The application predicts:

   * 👍 Like
   * 👎 Dislike
4. Multiple reviews can be analyzed through CSV upload.

## Project Structure

```text
├── food_review_sentiment.ipynb
├── app.py
├── food_review_sentiment.pkl
├── README.md
```

## Future Improvements

* Multi-class sentiment analysis
* Restaurant recommendation integration
* Deep Learning based sentiment models
* Deployment on cloud platforms
