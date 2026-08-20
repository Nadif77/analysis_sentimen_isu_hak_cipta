# YouTube Comment Sentiment Analysis

Streamlit app for classifying YouTube comments into positive, neutral, and negative sentiment categories. The project includes preprocessing tools, automated sentiment labeling with a pretrained NLP model, model training tools, saved machine learning models, and dataset overview pages.

## Live App

Open the deployed app here:

https://analysissentimenisuhakcipta-6bevvccg5myqv7bxpnp2ss.streamlit.app

## Features

- Predict sentiment for new text with trained Naive Bayes models.
- Preprocess uploaded YouTube comment datasets.
- Label comments automatically using a pretrained Transformers model.
- Train sentiment classifiers from CSV files.
- Explore dataset distributions and word clouds.

## Built With

- Python
- Streamlit
- Pandas
- scikit-learn
- NLTK
- Sastrawi
- Transformers
- PyTorch
- Matplotlib
- WordCloud

## Getting Started

### Clone the repository

```bash
git clone https://github.com/Nadif77/analysis_sentimen_isu_hak_cipta.git
cd analysis_sentimen_isu_hak_cipta
```

### Create and activate a virtual environment

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run locally

```bash
streamlit run Home.py
```

## Streamlit Deployment

This app is deployed from:

- Repository: `Nadif77/analysis_sentimen_isu_hak_cipta`
- Branch: `main`
- Main file path: `Home.py`
- Recommended Python version: `3.12`

## Project Structure

```text
Home.py
pages/
data/
model/
image/
requirements.txt
```

## About The Dataset

The dataset contains processed YouTube comments related to a copyright issue video. Text is cleaned and stemmed in the `cleaned_stemmed` column, then labeled into sentiment categories for training and analysis.
