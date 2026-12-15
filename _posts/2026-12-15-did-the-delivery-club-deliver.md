---
layout: post
title: Did the Delivery Club Deliver? Mailer Campaign A/B Test
image: "delivery-club-dashboard.png"
tags: [SQL, Python, A/B Testing, Chi-Square, Excel, Tableau]
---

A grocery store launched a $100/year Delivery Club and promoted it with two mailers, a basic and a premium one, plus a control group that got nothing. I analyzed whether the mailers worked, whether the premium mailer was worth its extra cost, and which customers the store should target next time.

🔗 [Interactive Tableau dashboard](https://public.tableau.com/app/profile/arailym.amir5535/viz/DidtheDeliveryClubDeliver/DeliveryClubDashboard) · [GitHub repository (SQL, Python, Excel)](https://github.com/arailym-amir/delivery-club-analysis)
![Delivery Club dashboard](/img/delivery-club-dashboard.png)

---

## The question
Marketing wanted to know: **Did the mailers work, was the premium mailer worth it, and who should we target next time?**

Customers were randomly split into three groups: **Mailer 1 (basic)**, **Mailer 2 (premium)**, and a **Control group** with no mailer. I used transactions from 3 months before and 3 months after the July 1, 2020 campaign.

## Key findings
1. **The mailers worked.** 35.2% of mailed customers signed up vs 11.9% of the Control group (chi-square, p < 0.001).
2. **The premium mailer did not clearly win.** Mailer 2 had a higher signup rate (37.8% vs 32.8%), but the difference is not statistically significant (p = 0.164).
3. **Members spent more after joining.** Average spend rose 44.6% for members, while non-members stayed flat (+0.3%).
4. **Members were profitable.** About $105 extra profit per member in 3 months, plus the $100 fee.
5. **Distance drives signups.** 73.8% of customers living 3+ miles away signed up, vs 4.8% of those under 1 mile.

## Recommendation
- **Target customers living 2+ miles from the store.**
- **Use the premium mailer only if it costs less than about $10 more per customer** than the basic one; otherwise, the basic mailer is the safer choice.

## Tools & method
- **SQL (PostgreSQL):** signup rates, spending and profit before vs after, customer profiles (CTEs, joins, CASE WHEN)
- **Python:** chi-square tests with `scipy.stats.chi2_contingency`
- **Excel:** pivot tables and a mailer break-even model
- **Tableau:** one-page dashboard

## Limitations
Members chose to join, so part of their extra spending may not be caused by the club. Delivery and mailer costs are not in the data, so profit figures use stated assumptions.

*Data: grocery database from the Data Science Infinity course, used for educational purposes.*
