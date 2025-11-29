# Yelp Review Classifier & Best Restaurant Area Analysis

**Course:** CS105 - Data Mining (Group 8)  
**Project:** High/Low Review Classifier + Best Restaurant Area  

## Project Overview
This project utilizes the Yelp Open Dataset to perform two main tasks:
1.  **Supervised Learning:** A text-based classification system that predicts whether a restaurant review is **High Rating (4-5 stars)** or **Low Rating (1-3 stars)** using Natural Language Processing (NLP) techniques.
2.  **Unsupervised Learning:** A clustering analysis to determine geographical areas in the U.S. with the highest concentration of top-rated restaurants.

## Contributors
* **Jaime Valencia Lopez:** Preprocessing, Labeling, TF-IDF, KNN Classification.
* **Angelina How:** Data preprocessing, K-Means Clustering (Elbow Method), Results analysis.
* **Melody Lu:** Report formatting, outlining, and conclusion.
* **Francis San Juan:** Logistic Regression model, PCA + KNN classification, Visualizations.
* **Tiffany Truong:** Exploratory Data Analysis (EDA), Correlation analysis, Visualizations.

## Methodologies
### Data Preprocessing
* Filtered Yelp dataset for restaurants in the US.
* Converted large JSON files (`yelp_academic_dataset_review.json`) into manageable chunks.
* Binary labeling: Reviews with 4-5 stars = `1` (High), 1-3 stars = `0` (Low).

### Machine Learning Models
* **TF-IDF Vectorization:** Used to convert text reviews into numerical vectors for classification.
* **Logistic Regression:** Employed as the primary classifier for review sentiment.
* **K-Nearest Neighbors (KNN):** Used for classification, optimized using K-fold validation.
* **Principal Component Analysis (PCA):** Applied to reduce dimensionality and improve KNN performance.
* **K-Means Clustering:** Used with the Elbow Method to group restaurants by location and identify high-quality dining hubs.

## Key Results
* **Best Restaurant Areas:** The unsupervised clustering identified **Santa Barbara, CA** and **New Orleans, LA** as areas with some of the highest average restaurant ratings.
* **Model Performance:** Logistic Regression consistently outperformed KNN on this specific dataset.
* **Feature Importance:** Including "stop words" actually improved the macro F1 score for KNN, suggesting they carried contextual meaning in reviews.

## Technologies Used
* Python 3
* Pandas & NumPy
* Scikit-learn (sklearn)
* Matplotlib & Seaborn
* Jupyter Notebook

## 🚀 How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR-USERNAME/CS105-Yelp-Classifier.git](https://github.com/YOUR-USERNAME/CS105-Yelp-Classifier.git)
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Download Data:**
    Download the [Yelp Open Dataset](https://business.yelp.com/data/resources/open-dataset/) and place the JSON files in a `data/` folder.
4.  **Run the Notebook:**
    Launch Jupyter Notebook and open `TextBasedClassifier.ipynb`.

## License
This project is for educational purposes using the Yelp Open Dataset.