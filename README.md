# 🐦 Twitter Sentiment Analysis using Natural Language Processing and Machine Learning

## 📌 Project Overview
This project focuses on implementing Natural Language Processing (NLP) and Machine Learning to classify Twitter sentiments into four categories: Positive, Negative, Neutral, and Irrelevant.
The dataset consists of 74,682 training records and 1,000 validation records covering 32 entities. Before building the models, the data is prepared through data cleaning, outlier handling, exploratory data analysis, and text preprocessing.
Bag of Words and TF-IDF are applied to transform textual data into numerical features. Four classification algorithms, Logistic Regression, LinearSVC, Decision Tree, and Random Forest, are implemented and compared to determine which model provides the best prediction performance.

## 🎯 Objective
- Identify sentiment patterns in Twitter conversations.
- Improve data quality through data cleaning and outlier handling.
- Explore frequently used words and sentiment distribution across different entities.
- Apply Natural Language Processing techniques to prepare textual data.
- Transform text into numerical features using Bag of Words and TF-IDF.
- Build and compare four Machine Learning classification models.
- Identify the best-performing model based on prediction accuracy and training time.

## 📊 Key Features Used
- Tweet ID (Identifier)
- Entity (Input Feature)
- Tweet Content (Input Feature)
- Sentiment (Target)

## 🔄 Data Analysis Process
- **Data Cleaning:** Remove missing values, duplicate records, and extreme tweet lengths.
- **Exploratory Data Analysis (EDA):** Analyze sentiment distribution, WordCloud, and entity frequency.
- **Text Preprocessing:** Apply tokenization, POS tagging, stopword removal, and lemmatization.
- **Feature Extraction:** Transform textual data into numerical features using Bag of Words and TF-IDF.
- **Modelling & Evaluation:** Train, evaluate, and compare four classification algorithms.

## 📈 Model Performance
- **LinearSVC:** 97.1% validation accuracy, with a training time of 5.10 seconds.
- **Logistic Regression:** 94.1% validation accuracy, with a training time of 4.58 seconds.
- **Random Forest:** 66.0% validation accuracy, with a training time of 12.97 seconds.
- **Decision Tree:** 65.9% validation accuracy, with a training time of 15.89 seconds.

LinearSVC achieved the highest validation accuracy, correctly classifying 971 out of 1,000 validation records.

## 🔍 Key Insights
- A total of 858 missing tweet contents and 2,691 duplicate records were successfully removed during data cleaning.
- After data cleaning and outlier handling, 70,060 training records remained.
- Negative sentiment was the largest category, accounting for approximately 30.3% of the cleaned dataset.
- WordCloud visualization revealed different word patterns across the four sentiment categories.
- MaddenNFL and NBA2K showed high numbers of negative tweets, while Assassin's Creed showed a high number of positive tweets.
- LinearSVC achieved the best prediction performance with a validation accuracy of 97.1%.
- Linear models performed better than tree-based models on the dataset and textual features used in this project.

## 💡 Recommendations
- Use LinearSVC as the primary model for further sentiment classification development.
- Improve text preprocessing by handling emojis, hashtags, abbreviations, and negation.
- Evaluate model performance using precision, recall, F1-score, and a confusion matrix.
- Optimize model performance through hyperparameter tuning.
- Develop sentiment analysis for individual brands or entities to generate useful business insights.
- Check for overlapping tweets between training and validation datasets and test the model on new, independent data.

## 🛠 Tools Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- WordCloud
- Scikit-learn
- Google Colab
- Natural Language Processing (NLP)
- Bag of Words
- TF-IDF
- Logistic Regression
- LinearSVC
- Decision Tree
- Random Forest

## 📂 Project Deliverables
- Natural Language Processing Notebook (.ipynb)
- Twitter Sentiment Training Dataset
- Twitter Sentiment Validation Dataset
- Data Cleaning and Outlier Handling
- Exploratory Data Analysis and Visualization
- Text Preprocessing
- Feature Extraction using Bag of Words and TF-IDF
- Machine Learning Classification Models
- Model Performance Evaluation
- Project Presentation (Portfolio)


## 📝 Notes
This project was developed for learning and portfolio purposes to demonstrate the implementation of Natural Language Processing and Machine Learning in social media sentiment analysis.

The project compares Logistic Regression, LinearSVC, Decision Tree, and Random Forest using Bag of Words and TF-IDF features. LinearSVC achieved the best validation performance with an accuracy of 97.1%.

Future improvements may include enhanced text preprocessing, class imbalance handling, hyperparameter tuning, and more comprehensive model evaluation using independent datasets.
