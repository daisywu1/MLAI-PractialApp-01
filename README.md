Will the Customer Accept the Coupon?

Project Overview

This project explores the factors that influence a driver's decision to accept a coupon delivered to their mobile phone while driving. Using data from the UCI Machine Learning Repository, we perform Exploratory Data Analysis (EDA) to distinguish between customers who accepted a coupon versus those who did not based on various scenarios (weather, passengers, time of day, etc.).

Data Context
The dataset was collected via surveys on Amazon Mechanical Turk. Drivers were presented with different scenarios (e.g., "You are driving with your partner in sunny weather at 2PM") and asked if they would accept a coupon for a nearby venue.

Coupon Types Studied:

Bar 🍺

Coffee House ☕

Carry Out & Take Away 🥡

Restaurant (<$20) 🍔

Restaurant ($20-$50) 🥩

🛠️ Key Findings & Analysis
1. General Acceptance Rate
Overall Acceptance: Approximately 56.8% of all delivered coupons were accepted.

Temperature Influence: Acceptance rates tend to be higher during warmer weather (80°F).

2. Deep Dive: Bar Coupons
We analyzed the specific characteristics of drivers who accepted coupons for Bars (which had a lower acceptance rate of ~41%).

The "Social" Factor: Drivers who go to bars more than once a month and have passengers who are not kids have a significantly higher acceptance rate (~50%).

Age Matters: Drivers over the age of 25 who are frequent bar-goers account for a large portion (35%) of bar coupon acceptances.

The Hypothesis: Drivers are most likely to accept bar coupons if they are frequent bar-goers, are not traveling with children, and are not widowed.

3. Independent Investigation: Coffee Houses
Demographics: Drivers between the ages of 21 and 31 are the most frequent acceptors of Coffee House coupons.

Gender Trends: Both male and female drivers in their early 20s show a strong preference for accepting coffee house coupons compared to older demographics.

💻 Technologies Used
Python 3.x

Pandas: Data manipulation and cleaning.

Matplotlib / Seaborn: Data visualization and distribution plots.

Jupyter Notebook / Google Colab: Development environment.

How to Run
Clone the repository:

Bash

git clone https://github.com/daisywu1/MLAI-PractialApp-01.git
Open the prompt.ipynb file in Jupyter Notebook or Google Colab.

Ensure the coupons.csv data file is located in the data/ directory.
