🏏 ODI World Cup Data Analysis
📘 Project Overview

This project focuses on analyzing ODI World Cup match data using Python.
The goal is to explore batting performance patterns — such as runs, balls faced, strike rate, and batting position — and visualize them using powerful data visualization tools.

The dataset used comes from the Cricsheet (Kaggle) collection, which includes 3,000+ YAML files containing detailed ball-by-ball data of ODI matches.

🎯 Objectives

Extract and combine match data from multiple .yaml files

Clean and organize the data using Pandas

Perform Exploratory Data Analysis (EDA) to understand player and team performance

Visualize insights using Matplotlib, Seaborn, and Plotly

Build clear and interactive graphs for easy understanding

🧩 Tech Stack
Tool / Library	Purpose
Python	Main programming language
Pandas	Data cleaning and manipulation
Matplotlib / Seaborn	Data visualization
Plotly	Interactive plotting
PyYAML	Reading YAML cricket data files
⚙️ Steps Involved
1. Data Extraction

Loaded 3000+ ODI match files in YAML format

Converted each file into a Pandas DataFrame

Combined all match data into one large dataset

2. Data Cleaning

Removed missing and irrelevant columns

Focused on essential batting metrics:
Match_ID, Team_Innings, Batsman_Name, Batting_Position, Runs, Balls, Strike_Rate, Fours, Sixes

3. Data Analysis & Visualization

Scatter Plots → Runs vs Balls, Strike Rate vs Batting Position

Regression Lines → To observe overall performance trends

Heatmaps → To check correlation between numeric features

Interactive Charts → Hover and explore player-wise stats

📊 Key Insights

Top-order batsmen face more balls and score more runs

Middle-order batsmen often maintain higher strike rates

Strong positive correlation between Balls Faced and Runs Scored

Visualizations help understand team-wise and player-wise consistency

🧠 Learnings

Working with large cricket datasets and YAML formats

Data cleaning, merging, and transformation in Pandas

Advanced plotting using Seaborn and Plotly

Turning raw sports data into meaningful visual stories

💻 How to Run the Project

Clone the repository

git clone https://github.com/<your-username>/World-Cup-Analysis.git


Open the notebook in Jupyter/Colab

Run the cells step-by-step to view analysis and plots

📁 Dataset Source

Kaggle: Cricsheet - A Retrosheet for Cricket

🏁 Conclusion

This project highlights how Data Science and Sports Analytics can be combined to understand player performances in depth.
By analyzing ODI World Cup data, we can gain valuable insights into batting patterns, team strengths, and overall trends in modern cricket.

👨‍💻 Author

Anuraj Kanojiya
Data Science Enthusiast | Cricket + Analytics Lover 🏏💻
