# 🏦 Advanced Decision & Game Theory Project

## 📌 Project Overview

This project combines **web scraping, NLP, fake news detection, financial sentiment analysis, and multi-criteria decision-making (TOPSIS)** to evaluate and rank banks based on media coverage.

It was developed for an **Advanced Decision & Game Theory** course.

The project is divided into two main streams:

- **Stream 1** → Data collection (Google News scraping + MongoDB storage)
- **Stream 2** → NLP processing, sentiment analysis, and TOPSIS ranking

---

# 🔎 Stream 1 – News Scraping & Database Storage

### 🎯 Objective
Collect news articles related to selected African banks and store them in a MongoDB database.

### ⚙️ Process

1. Use **Selenium (Edge WebDriver)** to scrape Google News
2. Open each article
3. Extract:
   - Title
   - Publisher
   - Link
   - Full article text
   - Matched keywords
4. Store structured data in **MongoDB** (`ADGT_DB → GAME_ARTICLES`)

### 📦 Technologies Used
- Selenium
- BeautifulSoup
- MongoDB (PyMongo)
- Regular Expressions
- Edge WebDriver

---

# 🧠 Stream 2 – NLP, Fake News Detection & Financial Sentiment

### 🎯 Objective
Analyze collected articles and evaluate each bank using quantitative criteria.

### 🔹 Step 1 – Text Cleaning & Preprocessing
- Lowercasing
- Stopword removal (NLTK)
- Lemmatization (SpaCy)
- Language detection
- Automatic translation to English

### 🔹 Step 2 – Fake News Detection
Using a zero-shot classification model:

- Model: `MoritzLaurer/deberta-v3-large-zeroshot-v2.0`
- Labels: `real news`, `fake news`
- Confidence threshold applied

Only **real news articles** are retained for decision analysis.

### 🔹 Step 3 – Financial Sentiment Analysis
Articles are classified into:

- Positive financial sentiment
- Neutral financial sentiment
- Negative financial sentiment

Each article receives a **sentiment score**.

---

# 📊 Multi-Criteria Decision Model (TOPSIS)

Each bank is evaluated using four criteria:

| Criterion | Description |
|------------|-------------|
| C1 | Average financial sentiment |
| C2 | Media exposure (number of articles) |
| C3 | Risk mentions (negative keywords) |
| C4 | Stability mentions (positive keywords) |

### 🏁 Method Used: TOPSIS

Steps:
1. Normalize decision matrix
2. Apply weights
3. Compute ideal best and worst solutions
4. Calculate distances
5. Compute closeness coefficient
6. Rank banks

Weights used:

- C1 → 0.4
- C2 → 0.2
- C3 → 0.2 (cost criterion)
- C4 → 0.2

The final output is a ranked list of banks based on their TOPSIS score.

---

# 🛠️ Requirements

Install dependencies:

```bash
pip install selenium pymongo beautifulsoup4 pandas numpy matplotlib seaborn nltk spacy transformers torch wordcloud langdetect deep-translator
```

Additional setup:

- Install Edge WebDriver
- Install MongoDB locally
- Download SpaCy model:

```bash
python -m spacy download en_core_web_sm
```

---

# 🎯 Learning Outcomes

- Web scraping automation
- Database integration with MongoDB
- NLP preprocessing pipeline
- Zero-shot classification
- Financial sentiment modeling
- Multi-criteria decision-making (MCDM)
- Application of TOPSIS in decision theory

---

# 🚀 Possible Extensions

- Apply AHP for weight optimization
- Add time-series analysis of sentiment
- Compare multiple MCDM methods (ELECTRE, PROMETHEE)
- Build dashboard (Streamlit / Power BI)
- Deploy as a decision-support system

---

This project demonstrates how AI, NLP, and decision theory can be combined to create a data-driven bank evaluation framework.

