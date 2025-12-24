Movie Analysis and Cross-Domain Recommendation System Along with Box Office Predictions

This project analyzes IMDb movie metadata to develop a content-based recommendation system and classification models for predicting movie verdict. The system uses structured attributes such as genres, ratings, runtime, certification, cast information, and gross revenue to understand similarity between movies and categorize commercial performance.


# Project Overview

The goal of this project is to examine how movie-level features influence audience preferences and financial outcomes.  
The system implements:

- Data preprocessing and feature engineering  
- One-hot encoding and TF-IDF representation for enhanced feature extraction  
- Cosine similarity–based movie recommendations  
- Dimensionality reduction using PCA  
- Multi-class classification for predicting movie success levels  

The dataset originates from IMDb and contains structured metadata across multiple years.

---

## Key Components

### Data Preprocessing

- Handled missing values and removed duplicates  
- Cleaned numeric fields (Gross, Runtime, IMDB Rating, Meta Score)  
- Extracted primary genre from multi-genre entries  
- Encoded categorical variables using one-hot encoding (e.g., genres, certificate)  
- Standardized numerical variables for modeling  

### Feature Engineering

- Applied **One-Hot Encoding** for categorical attributes (Primary Genre, Certificate, etc.)  
- Applied **TF-IDF Vectorization** on text-based fields such as:
  - Movie plot/description  
  - Cast fields (if combined into a text corpus)  
  - Keywords or tags  

TF-IDF enabled richer text representations and improved similarity calculations by capturing important terms across movie descriptions.

### Content-Based Recommendation

- Constructed a cosine similarity matrix using:
  - Standardized numerical features  
  - One-hot encoded categorical features  
  - TF-IDF text feature vectors  

- Recommended movies by retrieving nearest neighbors in the combined feature space  

### Dimensionality Reduction (PCA)

- Applied PCA on standardized + encoded features  
- Generated explained variance and cumulative variance plots  
- Used PCA-transformed vectors for classification model training  

### Movie Success Classification

Movies were categorized into four revenue-based classes:

- Flop  
- Average  
- Hit  
- Blockbuster  

Models implemented:

- Decision Tree  
- Naive Bayes  
- Support Vector Machine (SVM)  
- Random Forest  


---

## Libraries Used

- pandas  
- numpy  
- scikit-learn  
- matplotlib  
- seaborn  
- scipy  
- warnings  
- collections  
- os  

---

## How to Run

1. Install all required Python libraries.  
2. Execute the project files in the following order:
   - IMDB_Analysis.ipynb
   - Spotify_Analysis.ipynb
   - Cross_Domain_Recommendation.ipynb

