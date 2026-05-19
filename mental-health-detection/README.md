# Mental Health Detection from Tweets

Detects stress and mental health disorders from social media tweets using NLP and multiple ML algorithms. Compares accuracy across five classifiers with a bar chart.

## How It Works

1. Upload a tweet dataset (CSV)
2. Preprocessing: lowercasing, stopword removal, tokenization, padding
3. Feature extraction using Keras `Tokenizer`
4. Train and evaluate five ML models:
   - **SVM** (RBF kernel)
   - **Random Forest**
   - **KNN** (K-Nearest Neighbors)
   - **K-Means** clustering
   - **Decision Tree**
5. Predict stress on new tweets
6. View an accuracy comparison bar chart across all models

## Project Structure

```
mental-health-detection/
├── Mentalhealth.py       # Main Tkinter GUI application
├── stress_tweets.csv     # Training dataset (~1000 labelled tweets)
└── test.csv              # Sample test tweets
```

## Requirements

```bash
pip install scikit-learn keras tensorflow pandas numpy nltk matplotlib
python -m nltk.downloader stopwords
```

## Usage

```bash
cd mental-health-detection
python Mentalhealth.py
```

**Steps in the GUI:**
1. Click **Upload Tweets Dataset** → select `stress_tweets.csv`
2. Click **Data Preprocessing & Features Extraction**
3. Run each algorithm (SVM, Random Forest, KNN, KMeans, DT)
4. Click **Accuracy Graph** to compare results
5. Click **Predict Stress** to test on `test.csv`

## Dataset

The dataset contains labelled tweets:
- `0` — Not stressed
- `1` — Stressed

## Tech Stack

- **scikit-learn** — SVM, Random Forest, KNN, K-Means, Decision Tree
- **Keras** — tokenization and sequence padding
- **NLTK** — stopword removal
- **pandas / NumPy** — data processing
- **matplotlib** — accuracy comparison chart
- **Tkinter** — GUI
