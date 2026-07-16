Business Problem

A logistics company wants to predict whether an order will arrive early, on time, 
or delayed, so they can proactively manage customer expectations and identify 
what drives late shipments.

Data

15,549 orders with delivery outcome labeled as:
- 1 = delayed (8,976 orders, ~58%)
- 0 = on time (3,028 orders)
- -1 = early (3,545 orders)

No missing values, no duplicate rows. Delayed orders are the majority class — 
worth noting for future modeling, since accuracy alone would be a misleading 
metric on this data.

Key Findings

Shipping mode is the dominant driver of delay — and the direction is counterintuitive.
Raw counts initially suggested Standard Class had the most delays, but rate-normalized 
analysis reversed this: First Class is delayed 98.5% of the time (the worst-performing 
mode), while Standard Class — despite the highest order volume — has the best 
on-time/early performance of any shipping mode (40.6% delay rate).

Region is not a meaningful driver of delay.** Delay rates stayed consistent 
(54-60%) across nearly all regions, ruling out geography as a major factor.

Product category has a real but modest effect.** Delay rates ranged from 49% 
(Baseball & Softball) to 73% (Golf Shoes) — a noticeable spread, but far smaller 
than the shipping mode effect.

Business Recommendation

Prioritize investigating First Class shipping reliability — it is the single 
strongest, most actionable lever for reducing delays, far outweighing regional 
or category-based interventions.

SQL Techniques Used
 GROUP BY with AVG(condition) to calculate rates rather than raw counts — 
critical here, since raw counts were actively misleading (Standard Class 
looked worst by volume, but was actually best by rate)
 HAVING to filter out low-volume categories before ranking
