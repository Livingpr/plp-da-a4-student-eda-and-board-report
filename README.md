# Student Performance EDA and Duka Board Report

**Author:** EUNICE LIVINGPROOF | **Cohort:** 1MILDEVS

## Summary

1. **County education office.** `student_eda.ipynb` explores 1,200 students through five EDA steps (Structure, Univariate, Bivariate, Multivariate, Hypotheses), builds `average_score` and `performance_band`, tests whether the school-type gap survives controls for attendance and study hours, fits a trend line, and ends with findings, recommendations and limitations.
2. **Duka Electronics board.** `board_report.ipynb` starts from a storyboard (audience, decision, Big Idea, SCR), builds the charts, shows a before-and-after makeover, and produces the one-page report in `reports/`. `dashboard.md` links to a live Looker Studio dashboard.

## How to run

    pip install -r requirements.txt
    python generate_data.py
    jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb
    jupyter nbconvert --to notebook --execute --inplace board_report.ipynb

`generate_data.py` writes `student_performance.csv` (seed 55) and `duka_sales.csv` (seed 2026). The raw CSVs are not committed.

## Five key EDA insights



## Board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

## Board Summary

Duka Electronics sold KES 71.8 million between January and June 2026. Nairobi is our biggest branch, bringing in 36% of all revenue. Laptop earns the most money of any product (58% of revenue). The second quarter (April to June) shows a split. Eldoret grew 50% compared with the first quarter, and Nairobi grew 9%. But Mombasa fell 25% and Nakuru fell 27%. Monthly sales peaked in April at KES 13.5 million and were 19% lower by June. We recommend that the second-half marketing budget first goes to winning back customers in Mombasa and Nakuru, which together lost KES 3.9 million of quarterly sales. We also recommend finding out what worked in Eldoret and copying it. Online orders are worth about the same as in-store orders, so growing online sales is a low-risk way to add revenue. Note: June figures cover only the days up to 29 June.

## Dashboard

See [dashboard.md](dashboard.md) for the live Looker Studio link and screenshots.
