# IPL Cricket Match Analysis (2008 to 2019)

## About the project

In this project I analyzed 12 seasons of IPL data to understand team performance, the effect of the toss, venues and the top players. I wanted to practice cleaning real data that has mistakes in it and then find useful insights from it.

## Questions I wanted to answer

* How many matches were played in each season and when did each season start?
* Which teams won the most matches and which had the best win percentage?
* Does winning the toss help a team win the match?
* What do teams choose after winning the toss, batting or fielding?
* Which venues hosted the most matches?
* Who scored the most runs and who took the most wickets?

## Dataset

I used two files from the IPL Complete Dataset on Kaggle:

* **matches.csv** has one row per match (756 matches) with the season, teams, toss, venue, result, winner and player of the match.
* **deliveries.csv** has one row per ball (179,078 rows) with the batsman, bowler, runs, extras and dismissals.

## Tools used

* Python
* pandas and NumPy for cleaning and analysis
* Matplotlib and Seaborn for charts
* Jupyter Notebook on Kaggle
* GitHub

## Steps I followed

**1. Understanding the data**

I checked the size of both files, the column types, missing values and duplicate rows.

**2. Cleaning the data**

* Some team names were written in two ways (Rising Pune Supergiant and Rising Pune Supergiants), so I made them the same. I also treated Delhi Daredevils and Delhi Capitals as one team because it is the same franchise that was renamed in 2019.
* Some venues had different spellings, for example M Chinnaswamy Stadium and M. Chinnaswamy Stadium. I fixed these and also changed Bengaluru to Bangalore.
* The missing winner and player of the match values were only in the 4 matches that had no result, so I filled them as "No Result" and "No Award".
* All 7 missing cities were matches at Dubai International Cricket Stadium, so I filled them as Dubai.
* The 2 missing umpire names were filled as "Unknown" and I dropped the umpire3 column because 84% of it was empty.
* The blanks in the dismissal columns just mean no wicket fell on that ball, so I left them as they are.
* The 2018 and 2019 dates were in a different format from the other seasons, so I converted all dates to one format.
* Some super over balls were not marked as super overs, so I fixed that and left super overs out when counting runs and wickets.
* I removed 22 repeated deliveries. I only removed a repeated ball if its over had more than 6 legal balls, because one of the repeated rows was actually a real ball with the wrong ball number.

**3. Checking the cleaned data**

After cleaning I checked for missing values, wrong dates, duplicate match IDs, run totals and winners. All checks came back with 0 problems.

**4. Analysis and charts**

I made 7 charts and a few tables to answer the questions, and wrote a short explanation under each one in the notebook.

## Insights

* Mumbai Indians won the most matches (109), but Chennai Super Kings had the best win percentage (60.98%).
* The toss winner won the match only 52.3% of the time, so winning the toss does not give much of an advantage.
* After winning the toss, teams chose to field first 460 times and bat first only 292 times. Most teams prefer to chase.
* M Chinnaswamy Stadium hosted the most matches (80), followed by Eden Gardens (77). Before fixing the venue names Eden Gardens looked like the top venue, which showed me how much cleaning can change the results.
* V Kohli scored the most runs (5,429) and SL Malinga took the most wickets (170).
* 2013 had the most matches (76) because there were more teams in those seasons. From 2014 it stayed at around 60 matches per season.

## What I would like to improve

* Use strike rate, batting average and bowling economy instead of only total runs and wickets, because totals favour players who played more seasons.
* Check if teams batting first or chasing actually win more, overall and at each venue.
* Look at home advantage by comparing win percentage at home and away.
* Compare scoring in the powerplay, middle overs and death overs.
* Do a statistical test to check if the toss result is really significant.
* Add data from 2020 onwards to see if the trends are still the same.
* Make an interactive dashboard in Power BI or Tableau.

## How to run

Install the libraries:

```
pip install pandas numpy matplotlib seaborn jupyter
```

Then open the notebook **EDA_IPL_Cricket_Match_Analysis**. The notebook was made on Kaggle, so the data files are loaded from a Kaggle path. To run it on your own computer, download matches.csv and deliveries.csv from the IPL Complete Dataset on Kaggle and change the two file paths in the first code cell.
