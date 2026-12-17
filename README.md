# News Category Classification

A machine learning project that classifies news articles based on their text. Built with Python and Scikit-learn, the project uses CountVectorizer to represent article text as word counts and Multinomial Naive Bayes to predict the news category.

## Project Overview

Manually sorting large volumes of news articles can be time-consuming. This project explores how machine learning can automate that process by learning from previously labeled articles and predicting the category of new text.

## Dataset

The project uses `news_category_classification.csv`.

| Column | Description |
| --- | --- |
| `content` | Text of the news article |
| `category` | Category assigned to the article |

## Methodology

1. Load the dataset using Pandas.
2. Split the data into 75% for training and 25% for testing.
3. Convert article text into numerical features using CountVectorizer.
4. Train a Multinomial Naive Bayes classifier on the training data.
5. Evaluate the classifier using accuracy on the test set.
6. Use the trained model to predict categories for new text.

## Technologies Used

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Getting Started

### 1. Set up the project

Place both files in the same folder:

```text
news-category-classification/
├── NEWS_CATEGORY_CLASSIFICATION.ipynb
└── news_category_classification.csv
```

### 2. Install dependencies

```bash
pip install pandas scikit-learn notebook
```

### 3. Run the notebook

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open `NEWS_CATEGORY_CLASSIFICATION.ipynb` and run the cells in order. If needed, update the CSV path in the data-loading cell:

```python
data = pd.read_csv("news_category_classification.csv")
```

## Example Prediction

After training the model, pass a new piece of text to the fitted pipeline:

```python
p.predict(["Innovations in artificial intelligence continue"])
```

## Key Takeaways

This project demonstrates a basic text classification workflow, from converting raw text into numerical features to training and evaluating a model on unseen articles.
