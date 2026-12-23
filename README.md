# Which retail promotions worked?

I used MySQL to compare five promotion types across 1,500 promotion events, 10 cities and two festival campaigns (Diwali 2023 and Sankranti 2024).

## What the data says

| Promotion | Units before | Units after | Change |
|---|---:|---:|---:|
| Buy one, get one free | 58,180 | 215,253 | +270% |
| ₹500 cashback | 22,299 | 63,180 | +183% |
| 33% off | 63,321 | 90,576 | +43% |
| 50% off | 21,243 | 28,174 | +33% |
| 25% off | 44,007 | 38,290 | **-13%** |

- **25% off backfired.** It's the only promotion where units fell, and they fell in both campaigns.
- **A deeper discount wasn't better.** 50% off lifted units less than 33% off.
- **Sankranti brought in more extra units than Diwali.** Sales went from 98,731 to 252,069 units, against 110,319 to 183,404.

## What it doesn't say

- These are units, not profit. A free second item costs the store money, so the biggest lift isn't automatically the best deal.
- Revenue in the queries uses the base price, before any discount, so it overstates what was earned after each promotion.
- The promotions didn't all run on the same products. ₹500 cashback ran on a single combo pack, for example, so part of the gap may come from the product.

## Files

| File | What's in it |
|---|---|
| [`solutions.sql`](solutions.sql) | 20 queries, from filters to joins, CTEs and ranking with window functions |
| [`results.pdf`](results.pdf) | Each query with its output |
| [`questions.txt`](questions.txt) | The questions and the table layout |

The dataset isn't included. This was practice work during my postgraduate diploma at IIT Gandhinagar.
