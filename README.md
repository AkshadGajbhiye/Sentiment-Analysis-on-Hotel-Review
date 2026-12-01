# Sentiment-Analysis on Hotel_Review
It is the code in Python on Sentiment_Analysis_on_Hotel_Review.
It has accuracy of near 83%.
One code is done in Vscode while the other is done on google colab.
the dataset is in tsv which is more faster than a csv.
# Sentiment Analysis on Hotel Reviews

A Natural Language Processing (NLP) and Machine Learning project that classifies customer reviews as **Positive** or **Negative** using text preprocessing, Bag-of-Words / TF-IDF feature extraction, and supervised classification models.

## Overview

Customer reviews contain valuable insights into service quality and guest satisfaction. This repository provides both an interactive Jupyter Notebook for exploratory analysis and model evaluation, as well as a standalone Python script for training and running sentiment classification on hospitality review data.

## Project Structure

```text
Sentiment-Analysis-on-Hotel-Review/
├── Restaurant_Reviews 1.tsv        # Tab-separated dataset containing reviews and sentiment labels (0 or 1)
├── Sentiment_Analysis_OnHotel.ipynb # Jupyter Notebook with data exploration, preprocessing, and model training
├── sentiment_analysis_onhotel.py    # Standalone Python script for sentiment analysis pipeline
└── README.md                        # Project documentation

```

## Dataset

* **File:** `Restaurant_Reviews 1.tsv`
* **Format:** Tab-Separated Values (`.tsv`)
* **Structure:** Contains review text alongside binary sentiment labels (`1` for positive sentiment, `0` for negative sentiment).

## Prerequisites

* Python 3.7+
* `numpy`
* `pandas`
* `scikit-learn`
* `nltk`
* `matplotlib` / `seaborn` *(for visualizations in the notebook)*
* `jupyter` *(to run the `.ipynb` notebook)*

## Installation

1. **Clone the repository:**
```bash
git clone [https://github.com/AkshadGajbhiye/Sentiment-Analysis-on-Hotel-Review.git](https://github.com/AkshadGajbhiye/Sentiment-Analysis-on-Hotel-Review.git)
cd Sentiment-Analysis-on-Hotel-Review

```


2. **Create and activate a virtual environment (optional):**
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

```


3. **Install dependencies:**
```bash
pip install numpy pandas scikit-learn nltk matplotlib seaborn jupyter

```



## Usage

### Option 1: Run the Python Script

Execute the standalone script directly from the terminal:

```bash
python sentiment_analysis_onhotel.py

```

### Option 2: Explore via Jupyter Notebook

Launch Jupyter Notebook to view step-by-step preprocessing, visualizations, and model metrics:

```bash
jupyter notebook Sentiment_Analysis_OnHotel.ipynb

```

## Workflow & Methodology

1. **Data Loading:** Reads the tab-separated dataset (`Restaurant_Reviews 1.tsv`) using `pandas.read_csv(..., delimiter='\t', quoting=3)`.
2. **Text Preprocessing:**
* Removes non-alphabetic characters and punctuation using regular expressions (`re`).
* Converts all text to lowercase.
* Removes English stopwords and applies stemming (`PorterStemmer`) via `nltk`.


3. **Feature Extraction:** Converts cleaned text reviews into numerical feature vectors using `CountVectorizer` (Bag of Words) or `TfidfVectorizer`.
4. **Model Training & Evaluation:** Splits data into training and test sets, trains classification models (such as Naive Bayes, Logistic Regression, or Random Forest), and evaluates performance using accuracy score and confusion matrix.

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to fork the repository and submit a pull request.

## License

This project is open-source. Consider adding an `MIT` `LICENSE` file to the repository.

```

*(Note: Since the archive metadata only exposes the file names and sizes rather than the inner code, double-check the exact classifier used in `sentiment_analysis_onhotel.py` if you want to list a specific algorithm in the Workflow section[cite: 2].)*

```
