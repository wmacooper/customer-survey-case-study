# customer-survey-case-study
Note: To protect employer confidentiality, this portfolio case study uses synthetic, illustrative customer data modeled on real-world subscriber retention and survey research frameworks.

## Customer Intelligence & Retention Analysis (Power BI)

## Executive Overview

An analysis of 401 customers generating $1.94M in total spend ($4.84K average per customer) reveals a critical disconnect between revenue contribution and customer sentiment. While younger cohorts (ages 18–34) and upper-middle earners ($150K–$200K) drive the highest average spend, they report the lowest customer satisfaction (2.8–2.9 out of 5.0) and quality perception scores (61–84).
Furthermore, customer sentiment is driven primarily by engagement depth rather than channel choice: satisfaction scales sharply from 1.5 to 4.6 across engagement tiers, yet 89.3% of customers remain concentrated in mid-range engagement levels (41–80). Although revenue and satisfaction are evenly split between Website ($948.08K; 3.0) and App ($994.63K; 2.9), Website users perceive significantly higher product quality (116 vs. 101), highlighting an opportunity to elevate the mobile app experience and deepen engagement among high-value segments.

## Dashboard Walkthrough & Key Findings

### 1. Spending & Satisfaction

• Business Question: Who are our customers, and how do spending patterns differ?

• Key Finding: While younger demographics drive the highest average spend—led by the 25–34 ($5.40K) and 18–24 ($5.08K) age groups—they report the lowest customer satisfaction (2.8 and 2.9, respectively, against a 3.0 average). Additionally, spending remains relatively consistent across most income brackets, showing that higher income does not linearly translate to higher spend (e.g., customers earning Under 25K spend $4.96K on average, outspending the 100–150K bracket at $4.33K).
<img width="1312" height="725" alt="PowerBI_1" src="https://github.com/user-attachments/assets/65975097-bec1-48bf-8d02-3543d006e2ec" />


### 2. Engagement & Satisfaction

• Business Question: How does customer engagement impact satisfaction and renewal likelihood?

• Key Finding: Customer satisfaction scales sharply with engagement—rising from 1.5 in the lowest active tier (21–40) to 4.6 in the highest tier (81–100)—yet 89.3% of the customer base (358 of 401 customers) sits in the mid-range engagement tiers (41–80) where satisfaction averages only 2.6 to 3.3. Meanwhile, satisfaction remains nearly identical across platforms (3.0 on Website vs. 2.9 on App), indicating that engagement depth—not channel choice—is the primary driver of customer sentiment.
<img width="1327" height="731" alt="PowerBI_2" src="https://github.com/user-attachments/assets/84144bc2-8876-405c-895d-bfbb2a504461" />

### 3. Platform Behavior

• Business Question: How do customer volume, spend, and satisfaction compare across Website and App channels?

• Key Finding: Customer volume and total revenue are closely split between channels, with App-dominant customers accounting for 53.2% of classified users (213 vs. 187) and generating slightly higher total spend ($994.63K vs. $948.08K). However, Website users demonstrate a higher average spend per transaction/period ($111.87 vs. $104.66), while customer satisfaction remains virtually identical across both platforms (3.0 vs. 2.9).
<img width="1322" height="737" alt="PowerBI_3" src="https://github.com/user-attachments/assets/8c473a84-6e5d-4cff-83c4-440152a346a9" />

### 4. Quality & Perception

• Business Question: Where do brand quality perceptions diverge across platforms and customer segments?

• Key Finding: Quality perception diverges sharply across platforms and segments even where overall satisfaction appears flat—Website users rate quality noticeably higher than App users (116 vs. 101), while younger customers report the lowest quality perception (84 for ages 18–24 vs. 126 for ages 65+). Furthermore, the highest-spending income bracket (150–200K) records the lowest quality perception index at 61, highlighting a critical disconnect between revenue contribution and perceived brand quality.
<img width="1322" height="737" alt="PowerBI_4" src="https://github.com/user-attachments/assets/117eddf3-4e02-4f46-b37a-7a7e3d64e5b0" />


## Recommended Next Steps

• Prioritize Retention for High-Spend, Low-Sentiment Cohorts: Launch targeted feedback and loyalty initiatives for customers aged 18–34 ($5.08K–$5.40K avg. spend) and the $150K–$200K income bracket ($5.44K avg. spend) to protect top-tier revenue from churn.
• Move Mid-Tier Users Up the Engagement Curve: Focus lifecycle marketing and onboarding nudges on the 89.3% of customers (358 of 401) currently sitting in the 41–80 engagement score range to lift overall satisfaction and the 3.2 renewal likelihood baseline.
• Audit the Mobile App User Experience: Investigate UX friction, feature parity, and performance on the mobile app, where users report a lower quality perception index (101 vs. 116) and lower average spend ($104.66 vs. $111.87) compared to Website users.
• Investigate Geographic Outliers in Satisfaction: Conduct a localized operational review of City_CBD (2.45) and City_West (2.73) to identify service, fulfillment, or pricing bottlenecks pulling down overall satisfaction below the 3.0 benchmark.


## Technical Implementation & Tools

• Tools Used: Power BI Desktop, Power Query (ETL), DAX
• Data Modeling: [e.g., Star schema connecting customer demographics, transaction history, and survey/engagement tables]
• Key DAX Measures & Techniques:
	• [e.g., Dynamic average reference lines using AVERAGEX / ALLSELECTED]
	• [e.g., Custom engagement score bucketing and platform dominance segmentation]
	• [e.g., Conditional formatting and consistent KPI card design across 4 analytical views]

  
