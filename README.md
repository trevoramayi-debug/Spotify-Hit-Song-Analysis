#  Spotify Hit Song Analysis  Data Science Project

## Project Overview

This project analyzes Spotify’s top songs dataset to understand what factors influence song popularity and streaming success. It combines **statistics, machine learning, SQL, and Power BI** to build a complete end-to-end data science pipeline.

The goal is to answer:

> What makes a song a hit on Spotify?

---

##  Dataset

The dataset contains features of top Spotify songs including:

- Song metadata (artist, genre, country, release year)
- Audio features (danceability, energy, valence, BPM, acousticness)
- Streaming performance (total streams)

---

##  Project Workflow

### 1. Data Cleaning
- Checked missing values, duplicates, and inconsistencies
- Ensured dataset quality for analysis

### 2. Exploratory Data Analysis (EDA)
- Distribution of streams
- Genre analysis
- Artist performance trends

### 3. Statistical Analysis
- Hypothesis testing (explicit vs non-explicit songs)
- Confidence intervals for stream averages
- Probability reasoning

### 4. SQL Analytics
- Aggregation queries on song performance
- Artist and genre-level insights

### 5. Machine Learning Models
- Logistic Regression (baseline model)
- Random Forest (improved model)

### 6. Model Performance
| Model | Accuracy |
|------|--------|
| Logistic Regression | 60% |
| Random Forest | 70% |

### 7. Feature Importance
Key drivers of hit songs:
- Release year
- BPM (tempo)
- Danceability
- Valence (mood)
- Energy

### 8. A/B Testing Simulation
- Compared recommendation strategies
- No statistically significant difference found (p = 0.36)

---

##  Key Insights

- Audio features are stronger predictors of success than metadata
- Explicit content does NOT significantly impact streaming success
- Song success is driven more by sound characteristics than artist location or genre
- Recommendation strategies require more data for clear optimization

---

##  Tools & Technologies

- Python (Pandas, Scikit-learn, Matplotlib, Seaborn)
- SQL
- Power BI
- Statistics (Hypothesis Testing, Probability, Confidence Intervals)
- Machine Learning (Logistic Regression, Random Forest)

---

##  Business Impact

This project simulates how Spotify could:
- Predict hit songs before release
- Improve recommendation systems
- Optimize playlist curation
- Understand user engagement drivers

---

##  Future Improvements

- Add more features (listening behavior, user data)
- Build deep learning model
- Deploy model using Flask or FastAPI
- Create real-time prediction dashboard

---

##  Author

Built by Trevor Amayi a Data Analyst / Data Scientist in training  
Focused on analytics, machine learning, and real-world business applications.

---

##  Note

This project is for educational and portfolio purposes.