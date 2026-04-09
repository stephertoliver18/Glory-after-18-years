This is the University (UofM) Project for Data 2010 on basic data science tools, including basic data cleaning tools, Exploratory Data Analysis and Visualisation, Data Analysis with Random Forests classification and K-Means Clustering to find out predictor variabes.

Setup:
<<<<<<< Updated upstream
Install the IPL Dataset from Kaggle: https://www.kaggle.com/datasets/chaitu20/ipl-dataset2008-2025
=======
(For Github Only):- **if you're not on the Github Repo, just skip to the next line**
1. Install the IPL Dataset from Kaggle : https://www.kaggle.com/datasets/chaitu20/ipl-dataset2008-2025
>>>>>>> Stashed changes

2. Unzip IPL.csv.zip — make sure the extracted IPL.csv file is in the same folder as rcb_analysis.ipynb

<<<<<<< Updated upstream
Open a terminal in that folder and launch Jupyter, or if you're using Google Colab make sure to include the IPL.csv file manually
=======
3. Open a terminal in that folder and launch Jupyter, or if you're using colab make sure to include the IPL.csv file manually
>>>>>>> Stashed changes

4. Run all the cells from top to bottom


The first cell will automatically install all required packages:
pandas
scikit-learn
matplotlib
seaborn
numpy


What the Notebook Does
The notebook runs three stages of analysis on RCB's ball-by-ball IPL data:

EDA and Trend Analysis — win rates, batting dependency, bowling economy, phase run rates, home/away splits, and death overs
Classification — Logistic Regression and Random Forest models to predict match outcomes
Clustering — K-Means with PCA to identify distinct performance eras across RCB's history

Output
Running all cells produces 10 figures saved as PNG files in the same directory, corresponding to Figures 1 through 10 in the report. Data 2010: From Heartbreak to Champions: A Data-Driven Story of Royal Challengers Bengaluru in the IPL 
