## Roster
- Jayden Allen
- Joseph Nelson
- Jonah Kunzler
- Jared Rodriguez
- Mario Rodriguez

## Pitch
Have you ever wanted to make better predictions for your March Madness Bracket? Imagine a platform where fans can easily view historical team statistics, compare matchups, and instantly receive win probabilities using machine learning all in one place. With March Madness Matrix, users can leverage the power of neural networks and historical data to create informed brackets and even explore potential upsets. The platform is simple to use: just input teams and explore statistical data, and the app provides predictions and insights. The best part is we can test the model this coming March.

## Background
The idea for March Madness Matrix originated from my fascination with the intersection of sports and data science. Every year, millions of fans fill out brackets, often relying on intuition, team loyalty, or superficial statistics. However, with the increasing availability of sports data and advancements in machine learning, it is possible to make more informed predictions.

In previous courses, I have built and trained lightweight neural networks for various tasks, including data based predictions, using tools like Google Colab and Kaggle datasets. This project expands on those experiences by creating an accessible, user-friendly application where anyone can analyze teams, predict outcomes, and even explore potential upsets.

## Features
- Planned
	- Team Comparison Tool: Users can input two teams' and receive a win probability for each matchup. Additionally matchups will show a comparison of relevant historical data.
	- Interactive Interface: Python built using Streamlit, with inputs for team matchups and real-time predictions.
	- Insights and Visualizations: Display predictions, probabilities, and factors driving outcomes through easy-to-read charts.

- Possible
	- Bracket Simulation: Predict outcomes for an entire tournament based on user-selected or default stats.
	- Historical Comparisons: Include an archive of past tournaments for pattern and trend analysis.
	- Upset Alerts: Highlight games with a high potential for upsets based on model predictions.


## Architecture

### Frontend
- Planned: Python using Streamlit for a simple and interactive UI, matplotlib and Plotly for charts and graphs.
- Possible: Use resources like Bootstrap if transitioning to a React-based front end.

### Backend
- Planned: Python Model trained using TensorFlow or PyTorch in Google Colab and exported to be hosted on Streamlit Community Cloud. Historical Data can be stored in DynabmoDB or even googlesheets for free using the sheets API. Data sourced from Kaggle datasets. e.g. [2013-2024 CBB Dataset](https://www.kaggle.com/datasets/andrewsundberg/college-basketball-dataset)
- Possible: More robust hosting options (e.g., AWS) for scalability.

## Organization
![image](https://github.com/user-attachments/assets/64c01ef8-d43c-433a-888c-989005d43875)

## Status Reports
[Feb. 8](https://docs.google.com/spreadsheets/d/1bDY6uUvwcVS9QqgrfK9HGY7qX1BUbRVmZ2-21pWIwFE/edit?usp=sharing)