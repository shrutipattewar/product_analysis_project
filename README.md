E-commerce Product Analytics

I picked up this project to build hands-on experience in product analytics — specifically to practice the kind of analysis that sits at the intersection of data and product decisions. I used a real-world dataset from Olist, Brazil's largest e-commerce marketplace, which has 100,000+ actual orders, reviews, delivery data, and product information.

The goal was not just to analyze numbers but to think like a product analyst — find where things are breaking, understand why users behave the way they do, and recommend what the product team should do about it.

---

## What I Used
- Python — Pandas, NumPy, Matplotlib, Seaborn, Scipy
- Power BI — for the final dashboard
- Jupyter Notebook
- Dataset — Olist Brazilian E-commerce from Kaggle

---

## Part 1 — Funnel Analysis

The first thing I wanted to understand was how many orders actually make it from placement to delivery — and where the drop-offs happen.

**What I found:**
Out of 99,441 total orders, 96,478 were successfully delivered — a 97% completion rate which is actually impressive. But the remaining 3% told an interesting story:

- 625 orders were canceled
- 609 were marked unavailable — meaning the product was out of stock after the order was placed
- 301 were stuck in processing — which suggests either a payment issue or a seller not fulfilling in time
- 1,107 were still in transit at the time of the data snapshot

The unavailable orders stood out the most. If a customer places an order and it gets canceled because the item is out of stock, that is a terrible experience that could have been prevented with a real-time inventory check at the point of purchase.

**What I would recommend:**
- Add a real-time stock availability check before confirming the order to eliminate the 609 unavailable cancellations
- Set an automated escalation trigger for orders sitting in processing for more than 24 hours
- Do a deeper cut of cancellations by product category to find which categories are driving the most drop-off
---

## Part 2 — Cohort Retention Analysis

I wanted to understand whether customers were coming back for a second purchase or if Olist was entirely dependent on acquiring new customers every month.

**What I found:**
This is where things got interesting. When I ran the cohort analysis, every single customer showed as a one-time buyer — zero repeat purchases across 99,441 customers. At first I thought my code was wrong but after digging deeper I realized it was a data infrastructure problem.

Olist generates a new unique customer ID for every order. So even if the same person orders twice, they appear as two different customers in the dataset. This makes retention tracking completely impossible with the current data structure — and that itself is a critical product finding.

The monthly acquisition trend did show healthy growth — from about 400 new customers in September 2016 to a peak of 7,400 in November 2017. But growth plateaued from January 2018 onwards which is worth investigating.

**What I would recommend:**
- The most urgent fix is building a unified customer identity system that links orders by email or phone number. Without this the business literally cannot measure whether its retention efforts are working
- Once that is in place a re-engagement sequence at Day 7, Day 30, and Day 60 post-purchase with personalized recommendations would be a good starting point for building loyalty
- The January 2018 growth plateau needs investigation — whether it is competition, seasonality, or a drop in marketing investment

---

## Part 3 — A/B Test: Does Delivery Speed Actually Affect Customer Satisfaction?

My hypothesis going in was simple — customers who receive their orders faster should be happier. But I wanted to prove it statistically rather than just assume it.

**How I set it up:**
- Group A — orders delivered in 7 days or less (33,670 orders)
- Group B — orders delivered in more than 7 days (62,396 orders)
- I compared the average review scores between both groups using an independent samples t-test

**What I found:**

| | Group A (7 days or less) | Group B (more than 7 days) |
|---|---|---|
| Orders | 33,670 | 62,396 |
| Avg Review Score | 4.41 | 4.03 |
| Difference | +0.38 (+9.4%) | — |
| T-statistic | 44.40 | — |
| P-value | 0.000000 | Statistically Significant |

The difference is statistically significant — not a coincidence. Fast delivery scores 9.4% higher on average. What concerned me more was that 62% of all orders fall in Group B — meaning the majority of customers are on the slower, lower-satisfaction side of this split.

**What I would recommend:**
- Prioritize bringing more sellers onboard in regions with strong logistics networks so more orders can hit the 7-day window
- Introduce a delivery speed badge on product listings for sellers who consistently deliver in under 7 days — this sets clearer customer expectations upfront
- For orders that are going to miss the 7-day mark send a proactive notification. Based on this analysis the negative review impact is real — but being transparent about delays can partially offset it


---

## Part 4 — Power BI Dashboard

After completing the Python analysis I built a dashboard in Power BI to bring everything together in one view. I loaded the merged master dataset (114,092 rows, 19 columns) and built four visuals around the key questions from the analysis.

**Dashboard numbers at a glance:**
- Total Orders: 114,092
- Average Review Score: 4.02 / 5.0
- Average Delivery Days: 12.42 days

**What the dashboard showed:**
- Health & Beauty is the highest revenue category by a significant margin — over 1 million in total sales
- CDs, DVDs & Music has the highest customer satisfaction scores — close to a perfect 5
- Fashion and Food categories sit at the bottom on satisfaction despite being popular
- There is a noticeable dip in order volume in October that I would want to investigate further with marketing and ops data
- The most striking finding is that the top revenue categories and the top satisfaction categories are completely different — which suggests the categories making the most money are not necessarily delivering the best customer experience

---

## Summary of Recommendations

| Finding | Recommendation | Priority |
|---|---|---|
| 609 unavailable orders | Real-time stock check before order confirmation | High |
| 301 orders stuck in processing | Automated 24-hour escalation trigger | High |
| No measurable retention due to ID structure | Unified customer identity system | High |
| 62% of orders take more than 7 days | Expand fast-delivery seller network | High |
| Revenue and satisfaction leaders don't overlap | Experience audit for top revenue categories | Medium |
| Growth plateau from Jan 2018 | Investigate acquisition and marketing trends | Medium |
| October order volume dip | Seasonal analysis and contingency planning | Medium |

---

## Skills Practiced
Funnel Analysis · Cohort Retention · A/B Testing · Statistical Significance · User Behavior Analysis · KPI Dashboard Development · Data Cleaning · Data Visualization · Business Recommendations

---

**Shruti Pattewar**  
[LinkedIn](https://www.linkedin.com/in/shruti-pattewar) · [GitHub](https://github.com/shrutipattewar)
