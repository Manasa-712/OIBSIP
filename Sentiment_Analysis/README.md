# Sentiment Analysis

## Objective
To analyze Twitter text data and classify sentiments as positive, negative, or neutral in order to understand public opinion and trends using Natural Language Processing techniques.

## Dataset
The project uses a Twitter sentiment dataset containing preprocessed tweet text and sentiment labels.
- Text column: clean_text
- Label column: category (renamed to sentiment)

## Steps Performed
1. Loaded the Twitter sentiment dataset.
2. Inspected the dataset for structure, missing values, and inconsistencies.
3. Cleaned the data by removing empty text and invalid sentiment labels.
4. Converted text data into numerical features using TF-IDF vectorization.
5. Built a Naive Bayes classifier for sentiment classification.
6. Evaluated the model using accuracy, classification report, and confusion matrix.
7. Visualized sentiment distribution.
8. Generated sentiment predictions for the entire dataset.
9. Saved the final results as a CSV file.

## Files Included
- sentiment_analysis.ipynb  
- sentiment_results.csv  

## Output
A dataset containing original tweets along with predicted sentiment labels and a complete sentiment analysis notebook demonstrating the end-to-end NLP workflow.

## Notes
Some predictions may differ from actual labels due to sarcasm, ambiguity, and context in tweets, which is a known limitation of traditional machine learning models.

