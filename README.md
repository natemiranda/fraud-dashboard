# Credit card fraud dashboard

A set of Tableau dashboards that show where and when card fraud happens. It was a group project for a Data Visualization course at UT Arlington, Spring 2026.

**The data:** 555,719 card transactions from June 21 to December 31, 2020, of which 2,145 (0.39%) were fraud. The data file is not included.

## What it shows

**Online shopping has the highest fraud rate.** Three of 14 categories stand out: online shopping (1.21%), other online purchases (0.98%) and in-store groceries (0.92%). Most of the others are below 0.3%.

![Fraud by category and month](images/fraud-by-category.png)

**Fraud happens at night.** Between 10 PM and 4 AM the rate was 0.9% to 1.9%. For the rest of the day it stayed at or below 0.13%.

![Fraud by category and time of day](images/fraud-by-hour.png)

**More sales does not mean more fraud.** December had the most transactions (139,538) but the lowest fraud rate (0.18%). August had the most fraud cases (415).

## What a business could do with it

- Put the strictest checks on online purchases and late-night transactions.
- Watch the fraud rate, not only the number of cases, during busy months.

## Built with

Tableau: time trends, a category heat map, a scatter plot, a time-of-day chart and a map.

## My part

I had a hand in every part of the project, mostly structure and coordination.
