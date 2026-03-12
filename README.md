# Customer Review Sentiment & Emotion Analysis  
### Datathon Project – Understanding Product Rating Decline

## Overview
This project was developed during a **5-day international Datathon**, where our team analyzed customer review data to identify products that initially received **high ratings but experienced a decline over time**.

The goal was to investigate **why customer sentiment changed** by analyzing review text and extracting insights about customer experiences. Using Natural Language Processing (NLP) techniques, the project performs **sentiment analysis, emotion detection, aspect identification, and visualization** to uncover the reasons behind declining product performance.

---

## Problem Statement
Some products start with strong customer satisfaction but later receive increasingly negative reviews.  

This project aims to answer:

- Why did the product's ratings drop over time?
- What issues are customers repeatedly mentioning?
- What emotions and sentiments are associated with the reviews?
- Which product aspects are driving negative feedback?

---

## Dataset
The analysis uses customer review datasets containing:

- Review text
- Product ratings
- Product information
- Customer feedback over time

---

## Methodology

### 1. Data Processing
Customer review data is processed using **Pandas** to prepare it for analysis.

Steps include:
- Loading review datasets
- Cleaning and formatting review text
- Handling missing values
- Structuring data for analysis

---

### 2. Sentiment Analysis (VADER)
The project applies **VADER (Valence Aware Dictionary and Sentiment Reasoner)** for sentiment analysis.

VADER is designed for short texts such as online reviews and produces four sentiment metrics:

- Positive score
- Neutral score
- Negative score
- Compound sentiment score

These scores help determine the overall sentiment expressed in each review.

---

### 3. Emotion Detection
To gain deeper insight beyond sentiment polarity, the project analyzes **customer emotions expressed in reviews** using language model APIs.

Detected emotions include examples such as:

- Joy
- Anger
- Sadness
- Trust
- Frustration

This helps identify **how customers feel about the product experience**.

---

### 4. Aspect-Based Insights
Customer reviews often mention specific product features. The analysis identifies frequently discussed aspects such as:

- Product quality
- Durability
- Performance
- Packaging
- Customer support

Linking sentiment and emotion to these aspects helps determine **which features are responsible for negative feedback**.

---

### 5. Visualization
Visualizations were generated using:

- **Matplotlib**
- **Seaborn**
- **WordCloud**

These visualizations help reveal patterns in customer feedback.

Examples include:
- Sentiment distribution across reviews
- Word clouds of commonly mentioned terms
- Patterns in review language

---

## Technologies Used

| Tool | Purpose |
|-----|-----|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| VADER | Sentiment analysis |
| OpenAI API | Emotion and aspect extraction |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| WordCloud | Keyword visualization |

---

## Workflow

1. Load review datasets
2. Preprocess review text
3. Apply VADER sentiment analysis
4. Detect emotions in customer reviews
5. Identify key aspects mentioned in feedback
6. Generate visualizations to identify patterns
7. Interpret insights explaining rating decline

---

## Results
The analysis highlights how **customer review text can reveal underlying product issues** that may not be immediately visible through ratings alone.

By combining **sentiment scores, emotional signals, and textual patterns**, the project identifies potential drivers of declining customer satisfaction.
