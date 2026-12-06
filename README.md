# Bellabeat Case Study (Python)

## Introduction
This is my case study for the Google Data Analytics Certificate. Bellabeat makes health-focused smart devices for women.
The task is to study how people use their fitness trackers, and recommend how Bellabeat can market its products better.

**Tools used:** Python (pandas, NumPy, Matplotlib, Seaborn), Jupyter notebook on Kaggle, Microsoft Excel

## Data
[FitBit Fitness Tracker Data](https://www.kaggle.com/datasets/arashnic/fitbit) on Kaggle (public domain, CC0).
The analysis uses the daily activity file: 940 rows from 33 users.

## Steps
The notebook follows the six phases of data analysis: **Ask, Prepare, Process, Analyze, Share, Act.**
- **Process:** changed data types, added day-of-week columns, and checked for missing values and duplicates (there were none).
- **Analyze:** grouped users by average daily steps (sedentary, active, very active) and by how long they wear the device.
- **Share:** charts of steps vs calories, average steps per day of the week, and time spent at each activity level.

## Findings
- Many users wear their tracker for longer on weekends than during the week.
- There is a strong positive relationship between total steps and calories burned.
- Users take the fewest steps on Thursdays and Fridays, and the most on Saturdays and Wednesdays.

## Recommendation
Bellabeat could show how its products go everywhere with users during daily routines, like going to work,
and help them track their fitness and health. This would appeal to women from many backgrounds who care about their overall health.

## How to run it
Open `bellabeat-case-study.ipynb` on [Kaggle](https://www.kaggle.com/) and add the FitBit dataset above, or view it directly on GitHub.
