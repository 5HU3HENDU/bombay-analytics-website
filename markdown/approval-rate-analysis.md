<!-- Source for approval-rate-analysis.html. Navigation, footer and mobile bar live in the page template, not here. Numbers below are the raw data — totals, rates, sparklines and charts are computed from them on the page. -->

# Approval Rate Analysis

Guide 01 · Funnel Monitoring

Whenever customers apply for a loan, they are either approved or rejected based on policy. Changes in policy or incoming population change the approval rate — so it must be tracked continuously, and every movement must be located in a segment.

> Approval rate is a function of incoming population and underwriting policy.

Dataset: **synthetic** — 7 days of decisioned loan applications (10–16 Aug 2024), created only to demonstrate the method. Approval rate = Approved ÷ (Approved + Rejected).

## Overall metrics

Totals, rates and the funnel bars are computed on the page from the daily table below.

## 1 · Approval rate trend

- Track approval rate every day. A sudden jump or drop is the first signal of a policy, population or system change.
- In this sample, the rate swings between **41.1%** and **48.2%** in one week — wide enough to investigate, segment by segment.
- Click any day in the table to inspect it.

### Daily decisions

| Day | Applications | Approved | Rejected |
| --- | --- | --- | --- |
| 10 Aug 2024 | 1100 | 486 | 614 |
| 11 Aug 2024 | 1110 | 512 | 598 |
| 12 Aug 2024 | 1110 | 468 | 642 |
| 13 Aug 2024 | 1110 | 535 | 575 |
| 14 Aug 2024 | 1120 | 498 | 622 |
| 15 Aug 2024 | 1100 | 452 | 648 |
| 16 Aug 2024 | 1110 | 521 | 589 |

## 2 · Reject reasons trend

- An increase or decrease in any reject reason can highlight a policy change, a population change, or incorrect rejections from system/tech issues.
- Here, **Low CIBIL Score** is the largest reason and edges up (32% → 34% of rejects), while **Bureau Derogatory** eases down (30% → 28%).

### Reject reasons (share of rejects, % by day)

| Reject reason | Share | 10 Aug | 11 Aug | 12 Aug | 13 Aug | 14 Aug | 15 Aug | 16 Aug |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Low CIBIL Score | 34 | 32 | 33 | 34 | 35 | 34 | 33 | 34 |
| Bureau Derogatory Found | 28 | 30 | 29 | 28 | 27 | 28 | 29 | 28 |
| Other | 16 | 16 | 16 | 16 | 16 | 16 | 16 | 16 |
| Age Reject | 12 | 13 | 12 | 12 | 11 | 12 | 13 | 12 |
| Location Reject | 10 | 9 | 10 | 10 | 11 | 10 | 9 | 10 |

## 3 · Population & segment analysis

One dataset, three questions: Who is coming in? Who is getting approved? And what is the approval rate inside each segment?

### Age view

Age view: 26–35 is the largest incoming segment and its share rises mid-week; 18–25 carries the lowest approval rate.

| Segment | Applications | Approved | Incoming % by day | Approved share % by day |
| --- | --- | --- | --- | --- |
| 18 to 25 | 1680 | 588 | 23, 22, 21, 20, 21, 23, 22 | 18, 17, 16, 16, 17, 18, 17 |
| 26 to 35 | 2480 | 1240 | 31, 32, 33, 34, 33, 31, 32 | 35, 36, 37, 37, 36, 35, 36 |
| 36 to 45 | 1880 | 940 | 24, 24, 24, 24, 24, 24, 24 | 27, 27, 27, 27, 27, 27, 27 |
| 46 to 55 | 1120 | 476 | 14, 14, 14, 14, 14, 14, 14 | 14, 14, 14, 14, 14, 14, 14 |
| 56+ | 600 | 228 | 8, 8, 8, 8, 8, 8, 8 | 6, 6, 6, 6, 6, 6, 6 |

### Salary view

Salary view: approval rate rises steadily with salary band — from 30.0% below ₹15k to 55.0% at ₹51k–75k.

| Segment | Applications | Approved | Incoming % by day | Approved share % by day |
| --- | --- | --- | --- | --- |
| < ₹15k | 1240 | 372 | 17, 16, 16, 15, 16, 18, 16 | 12, 11, 10, 10, 11, 12, 11 |
| ₹15k to 30k | 2320 | 928 | 30, 30, 30, 30, 30, 29, 30 | 27, 27, 27, 26, 27, 26, 27 |
| ₹31k to 50k | 2080 | 1040 | 27, 27, 27, 27, 27, 26, 27 | 29, 30, 31, 31, 30, 29, 30 |
| ₹51k to 75k | 1280 | 704 | 16, 16, 16, 17, 16, 16, 16 | 20, 20, 20, 20, 20, 20, 20 |
| ₹76k+ | 840 | 428 | 10, 11, 11, 11, 11, 11, 11 | 12, 12, 12, 13, 12, 13, 12 |

### Incoming population distribution

- Changes in incoming population affect approval rate and portfolio performance — a new marketing funnel or sourcing partner can shift it overnight.
- Ideally, a better incoming population results in a higher approval rate. Compare the first and last day below; the table shows every day.

### Approved population distribution

- This highlights the impact of policy: a good policy approves a higher proportion of good customers.
- If the approved population starts deteriorating in quality, it must be highlighted and dealt with appropriately.

### Approval rate by segment

- Segment approval rates show where policy is tight or loose — and which segments actually move the overall rate.
- Always read rate with volume: a high rate on a tiny segment changes little.

## The method, in one view

- Monitor the overall approval rate daily.
- Never conclude from the overall rate alone — split by segment.
- Watch reject reasons for policy, population and system signals.
- Compare incoming vs approved distribution to see what policy is selecting.
- Read every rate with its volume.

[Discuss this in the community](https://chat.whatsapp.com/L8t2NUmdIveDrhwUnQ9xU5)

Note: This is a demo with synthetic numbers. Definitions used here: approval rate = approved ÷ decisioned applications in the sample.
