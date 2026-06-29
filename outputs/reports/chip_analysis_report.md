# Quantium Retail Analytics
## Chip Category Analysis - Final Report

**Prepared by:** ChegeMutonyi
**Client:** Julia - Category Manager, Chips
**Manager:** Zilinka
**Period:** July 2018 - June 2019
**Date:** June 2026

---

## 1. Executive Summary

Analysis of 246,740 chip transactions across 72,637 customers
reveals clear customer segment patterns that can drive the chip
category strategy for the next 6 months.

Key Finding: Older Families are the highest value customers
by spend per person. Mainstream Young Singles are the largest
group and show statistically proven impulse buying behaviour.

---

## 2. Dataset Overview

| Metric | Value |
|--------|-------|
| Total Transactions | 246,740 |
| Total Customers | 72,636 |
| Total Revenue | $1,934,615 |
| Period | Jul 2018 - Jun 2019 |
| Brands | 21 |
| Pack Sizes | 21 |

Data Quality Issues Resolved:
- DATE column converted from Excel serial number to datetime
- 2 outlier transactions removed (customer 226000)
- 18,094 salsa product rows removed from chips category
- 29 inconsistent brand names standardised to 21 clean brands
- PACK_SIZE and BRAND features engineered from PROD_NAME

---

## 3. Customer Segment Analysis

### 3.1 Total Sales by Segment
1. Older Families - Budget: $168,363
2. Young Singles/Couples - Mainstream: $157,622
3. Retirees - Mainstream: $155,677

### 3.2 Average Spend Per Customer
1. Older Families - Mainstream: $36.54 per customer
2. Older Families - Budget: $36.01 per customer
3. Older Families - Premium: $35.49 per customer

### 3.3 Key Insight
Older Families consistently outspend all other segments
regardless of budget tier. Young Singles despite being the
largest group spend only $19.49 per customer.

---

## 4. Price Per Unit Analysis

| Segment | Avg Price Per Unit |
|---------|-------------------|
| Young Singles - Mainstream | $4.07 |
| Midage Singles - Mainstream | $3.99 |
| Overall Average | $3.83 |
| Young Singles - Budget | $3.60 |

T-Test Result: Mainstream Young and Midage Singles pay
significantly more per packet than all other segments
(t=37.83, p<0.001). Confirms impulse buying behaviour.

---

## 5. Brand Analysis

### 5.1 Top Brands by Total Sales
1. Kettle - $390,240
2. Doritos - $240,591
3. Smiths - $224,660
4. Pringles - $177,656

### 5.2 Brand Affinity - Mainstream Young Singles
Most likely to buy:
- Tyrrells: 23% more likely than rest of population
- Twisties: 22% more likely
- Doritos: 21% more likely
- Kettle: 20% more likely

Least likely to buy:
- Burger Rings: 56% less likely
- Woolworths brand: 51% less likely
- Sunbites: 50% less likely

---

## 6. Pack Size Analysis

### 6.1 Top Pack Sizes by Sales
1. 175g - $485,437
2. 150g - $304,289
3. 134g - $177,656

### 6.2 Pack Size Affinity - Mainstream Young Singles
- 27% more likely to buy 270g packs
- 270g packs are exclusively Twisties
- Confirms brand preference not pack size preference

---

## 7. Seasonal Analysis

- Sales consistent year round
- December shows slight uplift - Christmas snacking
- Christmas Day 2018-12-25 - zero transactions, stores closed
- Christmas Eve shows highest single day transactions

---

## 8. Strategic Recommendations

### Priority 1 - Target Older Families
Highest spend per customer across all budget tiers.
Run family focused promotions and multipack deals.

### Priority 2 - Capitalise on Mainstream Young Singles
Statistically proven to pay more per packet.
Place chips in high visibility impulse locations.
Stock Tyrrells, Twisties, Doritos prominently.

### Priority 3 - Double Down on Kettle
Nearly double the sales of second placed Doritos.
Maximise shelf space and ensure consistent stock.

### Priority 4 - Prioritise 175g Pack Size
Clear category winner at $485,437 in sales.
Review and reduce space for 70g and 90g packs.

### Priority 5 - Christmas Strategy
Stock heavily in week leading up to Christmas Eve.
Plan for zero sales on Christmas Day.

### Priority 6 - Review Underperforming Brands
Consider delisting: Burger Rings, French, Sunbites.

---

## 9. Conclusion

The chip category generates consistent year round revenue of
$1.9M. Growth opportunity lies in targeting Older Families
with family deals and leveraging impulse buying behaviour of
Mainstream Young Singles through strategic product placement
of premium brands like Tyrrells and Kettle.

---
Analysis completed using Python - pandas, matplotlib, seaborn, scipy
Data source: QVI Transaction Data & QVI Purchase Behaviour
