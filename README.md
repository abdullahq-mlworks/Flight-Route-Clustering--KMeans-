# ✈️ Flight Route Clustering (KMeans)
This repository contains an unsupervised machine learning project that clusters flight routes using K‑Means. It categorizes flights into Short‑haul, Medium‑haul, and Long‑haul based on key flight features such as duration, price, and airline schedule.

---

## 📂 Project Structure
- Flight-Route-Clustering-(KMeans)/
- Flight Route Clustering.ipynb
- airlines_flights_data.csv
- requirements.txt
- README.md

**Task**: Unsupervised clustering using K‑Means
**Clustering Output**: Short‑haul, Medium‑haul, Long‑haul

---

## 📊 About the Dataset
The dataset contains flight information like:
- duration
- price
- departure_time
- arrival_time
- airline
- There is no target variable since this is unsupervised learning.

---

## ⚙️ Pipeline Workflow
1. **Data Loading**
- Load the dataset using Pandas and inspect for missing values.
2. **Preprocessing**
Encode categorical features:
- departure_time
- arrival_time
- airline
using OneHotEncoder from scikit‑learn.
3. **Feature Scaling**
Apply StandardScaler to scale numeric and encoded features for robust clustering.
4. **Clustering**
Use KMeans with n_clusters=3 to find similar flight groups.
Assign cluster labels and map them to:
- Short_haul
- Medium_haul
- Long_haul

---

5. **Visualization**
Plot clusters using a scatter plot of duration vs price.

---

## 📈 Example Results
After clustering, flights are grouped into three clusters.
Cluster centroids can be interpreted by:
- fl.groupby("cluster")[["duration", "price"]].mean()

Visual clusters indicate different route categories based on distance and price.

---

## 🚀 How to Run
Clone the repository
git clone https://github.com/abdullahq-mlworks/Flight-Route-Clustering--KMeans-.git
cd Flight-Route-Clustering-(KMeans)

---

**Install dependencies**
- pip install -r requirements.txt
- Open the main notebook
- Open and run Flight Route Clustering.ipynb in Jupyter.

---

## 📦 Requirements
Add the following to your requirements.txt:
- pandas
- scikit-learn
- matplotlib
These packages are essential for preprocessing, modeling, and visualization.

---

## ✨ Future Improvements
You can extend this project by:
- Using the Elbow Method or Silhouette Score to optimize the number of clusters.
- Adding additional flight features (e.g., distance, number of stops).
- Using alternate clustering algorithms (e.g., DBSCAN, Agglomerative Clustering).
- Deploying an interactive dashboard (e.g., Streamlit or Plotly Dash).

---# Flight-Route-Clustering--KMeans-
