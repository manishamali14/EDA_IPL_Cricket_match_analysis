# IPL Cricket Match Analysis (2008 to 2019)

## About the project

For this project I picked IPL data from 2008 to 2019 because it is a large real dataset with a lot of things to explore. I wanted to see which teams did the best, if winning the toss really matters, which venues were used the most and who the top players were. It was also a good chance to practice cleaning messy data in Python.

## Questions I wanted to answer

* How many matches were played each season?
* Which team won the most and which team had the best win percentage?
* Does winning the toss help to win the match?
* Do teams prefer to bat or field after winning the toss?
* Which venues hosted the most matches?
* Who are the top run scorers and wicket takers?

## Dataset

I used the IPL Complete Dataset from Kaggle. It has two files:

* **matches.csv** with details of 756 matches like teams, toss, venue, winner and player of the match
* **deliveries.csv** with ball by ball data (179,078 rows) like batsman, bowler, runs and wickets

## Tools used

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook (on Kaggle) and GitHub.

## Steps I followed

**1. Looking at the data**

First I checked the shape of both files, the missing values and duplicates.

**2. Cleaning**

* Some team and venue names were written in different ways, for example Rising Pune Supergiant and Rising Pune Supergiants, or M Chinnaswamy Stadium and M. Chinnaswamy Stadium. I made them the same. I also counted Delhi Daredevils and Delhi Capitals as one team since only the name changed in 2019.
* Winner and player of the match were missing only for the 4 matches with no result, so I filled them as "No Result" and "No Award". The missing cities were all Dubai so I filled those too. I dropped umpire3 because most of it was empty.
* The dates for 2018 and 2019 were in a different format, so I converted all of them to the same format.
* Some super over balls were not marked properly, so I fixed that.
* I removed 22 duplicate deliveries. I did not just use drop_duplicates because one of the repeated rows was actually a real ball, so I only removed a repeat if the over had more than 6 legal balls.

**3. Checking**

After cleaning I checked again for missing values, wrong dates and duplicates. Everything came back as 0.

**4. Analysis**

I made charts for each question and wrote what I found under each chart in the notebook.

## Insights

* Mumbai Indians won the most matches (109) but Chennai Super Kings had the best win percentage (60.98%).
* The toss winner won only 52.3% of the matches, so the toss does not really decide the game.
* Teams chose to field first 460 times and bat first only 292 times, so most captains like chasing.
* M Chinnaswamy Stadium hosted the most matches (80), then Eden Gardens (77).
* V Kohli scored the most runs (5,429) and SL Malinga took the most wickets (170).
* 2013 had the most matches (76) because more teams played in those years.

## What I learned

Cleaning took more time than the actual analysis. Before I fixed the venue names, Eden Gardens was showing as the top venue, but after fixing them M Chinnaswamy Stadium came first. Small things like two spellings of the same stadium can change the result, so now I always check the text columns before grouping.

## What I want to improve

* Look at strike rate, average and economy instead of only total runs and wickets
* Check if batting first or chasing wins more at each venue
* Compare home and away win percentage
* Do a statistical test for the toss result
* Add data from 2020 onwards
* Make a dashboard in Power BI or Tableau

## How to run

Install the libraries:

```
pip install pandas numpy matplotlib seaborn jupyter
```

Then open the notebook **EDA_IPL_Cricket_Match_Analysis**. I made it on Kaggle, so the file paths point to Kaggle. If you want to run it on your computer, download matches.csv and deliveries.csv from Kaggle and change the two paths in the first code cell.
