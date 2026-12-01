# Public Opinion Analysis on the #IndonesiaGelap Hashtag

## Overview

The **Indonesia Gelap** movement became a topic of public discussion on social media, reflecting various opinions and reactions from the public.

This project explores public opinion surrounding the **#IndonesiaGelap** hashtag through social media data analysis using Natural Language Processing (NLP) and text mining techniques.

The analysis focuses on examining public sentiment, identifying patterns in online discussions, and exploring groups of opinions expressed by social media users.

## Objectives

This project aims to:

- Analyze public opinions expressed through the #IndonesiaGelap hashtag.
- Perform text preprocessing to prepare unstructured social media data.
- Explore sentiment classification using NLP techniques.
- Apply text clustering to identify patterns and groups within public discussions.
- Generate insights from social media conversations related to the Indonesia Gelap movement.

## Dataset

The dataset consists of social media posts collected through a web scraping process using the #IndonesiaGelap hashtag.

| Information | Description |
|---|---|
| Data Type | Social Media Text |
| Data Source | Scraped Social Media Posts |
| Main Topic | #IndonesiaGelap |
| Data Format | Text |
| Data Characteristics | Unstructured Text Data |

*Note: Dataset size, collection period, and detailed data source information will be added after verification.*

## Methodology

### 1. Data Collection

Social media data was collected using a scraping approach based on the #IndonesiaGelap hashtag. The collected data serves as the basis for subsequent text analysis.

### 2. Text Preprocessing

Text preprocessing is performed to prepare raw social media text for further analysis.

The preprocessing stage focuses on transforming unstructured text into a more consistent representation suitable for NLP techniques.

### 3. Sentiment Analysis

Sentiment classification is explored using **IndoBERT**, a language model designed for Indonesian text processing.

This approach is used to examine the sentiment expressed in social media discussions surrounding the #IndonesiaGelap hashtag.

### 4. Text Clustering

Clustering techniques are explored to identify patterns and similarities within public opinions.

The methods used include:

- **K-Means**: Groups text representations into a predefined number of clusters.
- **DBSCAN**: Identifies clusters based on data density and can distinguish noise points.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Natural Language Processing (NLP)
- IndoBERT
- K-Means Clustering
- DBSCAN
- Jupyter Notebook

## Project Structure

```text
indonesia-gelap-public-opinion-analysis/
│
├── README.md
├── requirements.txt
│
├── notebooks/
│   └── analysis.ipynb
│
├── data/
│   └── README.md
│
└── results/
    └── visualizations/
```

*The project structure may be adjusted according to the final repository contents.*

## Results and Findings

This section will present the findings obtained from sentiment classification and text clustering.

The results will include relevant visualizations, sentiment distribution, clustering patterns, and interpretations of public discussions.

*Detailed quantitative results and visualizations will be added after verification of the final analysis.*

## Limitations

- Social media discussions may not represent the opinions of the entire Indonesian population.
- Scraped data may contain noise, duplicate posts, and irrelevant content.
- Indonesian informal language, slang, abbreviations, and sarcasm may affect sentiment classification.
- Clustering results depend on text representation and parameter selection.

## Academic Context

This project was developed as part of a group academic project in the **Bachelor of Data Science Program, Universitas Negeri Surabaya (UNESA)**.

The project explores the application of Natural Language Processing and machine learning techniques to understand public discussions on social media.
