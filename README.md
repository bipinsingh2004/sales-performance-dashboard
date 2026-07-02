#Sales Performance & Customer Insights Dashboard

Background

A retail company selling electronics, furniture, apparel, and home goods across five global regions had four years of order data sitting in spreadsheets, but no one could say with confidence how the business was actually performing. Leadership had a few specific worries going into a board review: were they discounting too aggressively, was the customer base actually growing or just recycling the same buyers, and were cancellations/returns quietly eating into revenue without anyone noticing.

I was asked to turn the raw order data into something the board could look at and trust.

The problem

Three things kept coming up in conversations before I started building anything:


Margins felt thin, but nobody had numbers to prove it. There was a general sense that certain product categories were being discounted too heavily, but no one had actually calculated profit margin by category or checked whether discounting was correlated with lower profitability.
Customer growth was assumed, not measured. Sales looked "fine" month to month, but no one had split out new customers from repeat customers, so there was no way to tell if the business was winning new accounts or just re-selling to the same 200 people.
Returns and cancellations weren't tracked anywhere visible. They existed in the raw data but were never surfaced, so by the time anyone noticed a spike, it was already a quarter late.


My approach

I started by modeling the data properly instead of working off one flat spreadsheet. I broke it into a fact table (order-level transactions) and four dimension tables (products, customers, sales reps, and a date table), connected through primary/foreign keys. This is the same star-schema structure most production BI systems use, and it made the DAX measures and filtering far more reliable than trying to do everything in one giant sheet.

From there I built three report pages, each answering a different question the board actually asked:


Overview — is the business healthy right now, and is anything trending the wrong way?
Customer Insights — who is actually buying, and are we growing or standing still?
Product & Sales Performance — what's selling, what's actually profitable, and who on the sales team is driving results?


I deliberately separated "what sells the most" from "what makes the most money" on the product page, because those turned out to be two different lists — a lesson that came up early when I noticed a few high-volume products had margins under 10%.

What I found


Discounting was concentrated in a small number of categories, and those same categories showed the lowest profit margins on the dashboard. Once it's laid out side by side (discount % against margin %), the pattern is obvious in a way it never was in the raw spreadsheet.
The customer base leaned more on repeat buyers than new ones. Splitting revenue into new vs. repeat customers showed the business was reasonably good at retention but not aggressively adding new accounts — which matched leadership's instinct, but now there was a number attached to it instead of a guess.
A handful of regions were carrying a disproportionate share of revenue, while a couple of others were underperforming relative to their sales rep headcount — a useful flag for where territory coverage might need rebalancing.
Order status data (cancelled/returned) had never been surfaced anywhere before. Putting it on the Overview page as a standing metric means it gets checked every time someone opens the report, not just when someone happens to go looking for it.


What I'd recommend


Revisit the discount policy on the categories where margin is weakest instead of applying blanket discount rules across the board.
Set an actual target for new customer acquisition, since right now growth is happening almost entirely through existing accounts.
Use the territory breakdown to decide whether headcount needs to shift between regions.
Review the cancellation/return rate monthly instead of only noticing it after it becomes a bigger problem.


Tools and data

Built in Power BI Desktop using a star-schema data model and DAX measures (total revenue, profit margin, average order value, new vs. repeat customers, and others). The underlying dataset (Sales_Revenue_PowerBI_Dataset.xlsx, included in this repo) is a synthetically generated dataset built to mirror a realistic retail sales scenario — roughly 5,200 orders, 1,200 customers, 282 products, and 25 sales reps across four years. It's not real company data, but it's structured and messy in the same ways real sales data usually is, which is what made it useful for practicing this kind of analysis.
Pages

Overview

<img width="1165" height="770" alt="Overview " src="https://github.com/user-attachments/assets/142dddd5-ada9-4393-9247-1be19514b1c8" />

Customer Insights
<img width="1147" height="766" alt="Customer Insights " src="https://github.com/user-attachments/assets/f70d7eac-6052-4f66-b3ce-d6d5585a7359" />


Product & Sales Performance
<img width="1170" height="768" alt="Product and sales Performance " src="https://github.com/user-attachments/assets/ab70ae0f-74c4-4b3e-9f41-cd47bbae2fbd" />

What's in this repo

Sales_Revenue_PowerBI_Dataset.xlsx — source data (star schema: fact table + 4 dimension tables)
Sales_Performance_InsightsWhat I'd do next

Add a discount vs. margin scatter plot to make the category-level pattern even clearer
Bring in real cost-of-acquisition data to properly measure new customer value, not just revenue
Connect this to a live data source instead of a static Excel file, so the report updates automatically__2022_2025_.pbix — the Power BI report file
Screenshots of all three dashboard pages

Built by - **Bipin Singh Baghel** 
LinkedIn URL - https://www.linkedin.com/in/bipin-singh-baghel-740862341/ 
Gmail - bipinsingh1509@gmail.com
