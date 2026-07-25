# 🎵 Spotify Tracks Dataset — Exploratory Data Analysis

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) and data visualization on the Spotify Tracks Dataset.

The objective is to understand the structure of the dataset, analyze different numerical and categorical features, identify patterns and relationships, and communicate insights through meaningful visualizations.

## 📂 Dataset

The dataset contains information about Spotify tracks, including:

- Track name
- Artist
- Album
- Genre
- Popularity
- Danceability
- Energy
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Liveness
- Valence
- Tempo
- Explicit content

## 🔍 Exploratory Data Analysis

The analysis included:

- Understanding the dataset structure
- Identifying numerical and categorical features
- Descriptive statistical analysis
- Checking missing values
- Checking duplicate records
- Examining relationships between numerical features
- Correlation analysis

## 📊 Visualizations

### 1. Distribution of Track Popularity

**Chart Type:** Histogram

**Insight:**  
The distribution shows how track popularity is spread across the dataset. Most tracks fall within a moderate popularity range, while fewer tracks have very high popularity.

### 2. Top 10 Music Genres

**Chart Type:** Bar Chart

**Insight:**  
The chart shows the genres with the highest number of tracks in the dataset and highlights which genres are most represented.

### 3. Track Popularity by Explicit Content

**Chart Type:** Box Plot

**Insight:**  
The box plot compares the popularity distribution of explicit and non-explicit tracks and shows differences in their spread and potential outliers.

### 4. Danceability vs Energy

**Chart Type:** Scatter Plot

**Insight:**  
The scatter plot helps examine the relationship between danceability and energy and shows how these audio characteristics vary across tracks.

### 5. Top 10 Genres by Average Popularity

**Chart Type:** Bar Chart

**Insight:**  
Average track popularity varies across genres, with some genres showing higher average popularity than others.

### 6. Correlation Between Spotify Audio Features

**Chart Type:** Heatmap

**Insight:**  
The heatmap shows relationships between audio features such as energy, loudness, danceability, acousticness, and valence.

## 💡 Overall Findings

The analysis shows that Spotify tracks have diverse musical characteristics and popularity levels. Different genres have different levels of representation and average popularity.

The correlation analysis also helps identify relationships between audio features. Visualization makes these patterns easier to understand and communicate.

## 🎯 Conclusion

Exploratory Data Analysis of the Spotify Tracks Dataset helped uncover important patterns related to track popularity, genres, explicit content, and audio characteristics.

Using Matplotlib and Seaborn, the dataset was transformed into meaningful visual stories that make the underlying trends and relationships easier to understand.

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 📁 Project Files

- `visualization.ipynb` — Complete EDA, visualizations, and analysis
- `README.md` — Project documentation and insights
