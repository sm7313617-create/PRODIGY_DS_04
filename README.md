# Twitter Sentiment Analysis

## Project Overview

This project analyzes sentiment patterns in Twitter data to understand how people express their opinions online. Using natural language processing techniques, I classified tweets into three categories: positive, negative, and neutral. The goal was to explore sentiment distribution and identify patterns in social media language.

## Dataset

The dataset contains 100 Twitter samples with the following structure:
- **Tweet ID**: Unique identifier for each tweet
- **Text**: The tweet content
- **Sentiment Label**: Pre-labeled sentiment (positive, negative, or neutral)

The tweets cover various topics and everyday experiences, providing a diverse sample for sentiment analysis.

## Approach

1. **Data Cleaning**: Removed URLs, special characters, and extra whitespace. Converted all text to lowercase.
2. **Sentiment Analysis**: Used TextBlob to calculate:
   - **Polarity**: How positive or negative the sentiment is (-1 to +1)
   - **Subjectivity**: How objective or subjective the text is (0 to 1)
3. **Classification**: Categorized tweets based on polarity scores into positive, negative, and neutral.
4. **Analysis**: Examined sentiment distribution, word frequency, and patterns across categories.

## Visualizations

The project generates four key visualizations:

- **Sentiment Distribution**: Shows the percentage of positive, negative, and neutral tweets
- **Polarity Histogram**: Distribution of sentiment scores across the dataset
- **Polarity vs Subjectivity**: Scatter plot showing the relationship between polarity and subjectivity
- **Word Frequency**: Top words used in positive, negative, and neutral tweets

These help identify which words and patterns are most common in each sentiment category.

## Tools Used

- **Python 3.12.7**
- **Pandas & NumPy**: Data manipulation and analysis
- **TextBlob**: Sentiment analysis
- **NLTK**: Natural language processing utilities
- **Matplotlib & Seaborn**: Data visualization
- **Jupyter Notebook**: Interactive analysis environment

## How to Run

1. Install required packages:
   ```
   pip install pandas numpy textblob nltk matplotlib seaborn
   ```

2. Open the Jupyter notebook:
   ```
   jupyter notebook task4_sentiment_analysis.ipynb
   ```

3. Run all cells to:
   - Load and preprocess the data
   - Perform sentiment analysis
   - Generate visualizations
   - Display summary insights

Output files will be saved to the `outputs/` folder.

## Author

Sayan Mondal