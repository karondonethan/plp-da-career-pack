
# Interview Preparation



Nathan Karondo | Junior Data Analyst candidate



How I answer: conclusion first, then the reason, then a real example from my own projects. Target: about 90 seconds spoken. All project data is simulated.



## Technical questions



### 1. Explain a LEFT JOIN

**Answer:** A LEFT JOIN keeps every row from the left table and adds the matching rows from the right table. Where there is no match, the right-hand columns are NULL. I use it when I must keep every record of the main table, for example all users including those with no orders.



```sql

SELECT u.user_id, u.name, COUNT(o.order_id) AS total_orders

FROM users u

LEFT JOIN orders o ON o.user_id = u.user_id

GROUP BY u.user_id, u.name;

```



**Why COUNT(o.order_id) and not COUNT(*):** for a user with no orders the joined order ID is NULL, so COUNT ignores it and returns 0, whereas COUNT(*) would return 1.



**Pitfall:** filtering the right table in WHERE (for example only completed orders) removes the NULL rows and turns the query back into an inner join. That condition belongs in the ON clause.



**My example:** in my capstone, signups with no activity stayed in the denominator because the transaction filter sat in the ON clause.



### 2. How do you handle missing data?

**Answer:** I investigate before I fix anything. I never delete rows or fill with zero by reflex, because zero claims the value is nothing.

1. **Quantify:** how much is missing, and in which columns, regions or groups?

2. **Ask why it is missing:** completely at random (MCAR), related to other variables (MAR), or related to the value itself (MNAR, for example high earners declining to state income). I check by comparing the missing and complete records on other variables.

3. **Choose and document a treatment:** use complete records and report the count, impute with a stated method, or keep the row with an "Unknown" label. Every rule goes in a log.

4. **Communicate the limit:** report the number of valid records and the percent missing alongside every result.



**Deadline example (15% of income missing, average by region needed today):** I would deliver provisional regional averages and medians from the valid records, with the valid count and percent missing per region, and run a sensitivity check against a simple imputation to see how much the numbers move. Median imputation is not my default, because it shrinks the variance and makes the data look more certain than it is.



**My example:** in my capstone about 4% of counties were missing, so I labelled them "Unknown" rather than guess, and impossible ages became missing and fell into an "Unknown" age band. Both rules are in the cleaning log.



### 3. Mean versus median

**Answer:** I report the median for the typical case and the mean when I need totals. The mean is pulled by extreme values and the median resists them, so for skewed data such as income or transaction amounts the median describes a typical customer better.



**Example:** a region has a mean income of KES 85,000 and a median of KES 52,000. The mean is about 63% higher, which signals right skew from a few high earners. I would confirm it with a histogram or the 90th percentile and check the extreme values are real and not entry errors such as an extra zero. I would report both, labelled clearly: the median for the typical customer, and the mean because mean multiplied by customers gives total income, which matters for market sizing.



**My example:** my capstone transaction amounts were right-skewed, so I plotted them on a log scale and reported the median.



### 4. What does a p-value mean?

**Answer:** A p-value is the probability of seeing a result at least as extreme as the one observed, assuming the null hypothesis is true. It is not the probability that the null is true or that a variant is better, and it says nothing about how big the effect is.



**Example:** an A/B test gives B at 12.4% and A at 11.8% with p = 0.03, and a colleague says there is a 97% chance B is better. That is wrong: the colleague flipped the conditional. Working back from p = 0.03, the 0.6 point lift has a 95% interval of roughly 0.1 to 1.1 points, so the true gain could be tiny. Before rolling out I would check that the test ran its planned length without peeking, that the traffic split matched the plan, and that guardrail metrics such as revenue per visitor did not worsen. If the low end of the interval still covers the cost, I would roll B out gradually.



**My example:** in my capstone the retention gap between Referral and Paid Social was 21.9 percentage points (95% CI 18.3 to 25.5, p < 0.001, Cohen's h = 0.48). I reported the interval and effect size, not only the p-value.



### 5. How would you investigate a sudden drop in sales?

**Answer:** First confirm the drop is real, then find where it is concentrated, then look for causes.

1. **Check the data:** missing days, duplicated or late loads, tracking or pipeline changes.

2. **Define it:** which metric and window, and how big compared with the previous period and the same period last year (seasonality)?

3. **Decompose it:** split by product, region, channel, customer type and device.

4. **Break down the formula:** sales = traffic x conversion x basket size. Which part moved?

5. **Look for causes:** stock-outs, price changes, an ended promotion, an outage, a competitor, a holiday.

6. **Quantify and recommend:** estimate how much each driver explains, propose a fix and set up monitoring.



**My example:** in my Duka Electronics board report, June revenue was 19% lower (KES 10.9M, down from KES 13.5M). Splitting by product and branch showed laptops (21% of items but 58% of income) and the Eldoret (-52%) and Kisumu (-34%) branches drove most of the fall, while Nakuru grew 20%. I recommended three actions to test at small scale, because the data shows what happened, not why.



## Behavioural questions (STAR)



### Story 1: A data-quality judgement call

- **Situation:** In my capstone, a dataset of 71,303 mobile-money transactions fed a budget recommendation, so errors in it could have led to a wrong decision. About 0.5% of transactions had negative amounts.

- **Task:** Decide how to treat them without distorting revenue, and make the decision auditable by others.

- **Action:** I could have flipped the sign or dropped the rows. I checked whether refunds were recorded some other way, and they were, under a "reversed" status. So a negative amount was not a legitimate refund, and I could not prove the sign was a typo. I dropped those rows instead of guessing. I built this as one rule in a reusable cleaning function that writes the rule, the rows affected and the justification to a log, and did the same for duplicates, bad dates, outliers and orphan records.

- **Result:** 71,303 raw transactions became 69,734 clean ones, every change was documented, and the whole pipeline reruns from one command. The lesson: cleaning is a set of judgement calls, and writing the reasoning down is what lets other people trust the result.



### Story 2: A tool failure close to a deadline

- **Situation:** Two days before my capstone presentation, my Looker Studio dashboard, a graded deliverable, would not accept my second CSV. The upload failed with an "invalid column header" error.

- **Task:** Get both datasets into one working dashboard before the presentation, without rebuilding the analysis.

- **Action:** I read the error and found that the upload tool had tied the new file to the first file's columns. My first fix, creating the second data source separately, failed in the same way, so I changed approach: I moved both files into Google Sheets, connected them with the Sheets connector, and rebuilt my calculated fields for retention and revenue per user. Before trusting the dashboard, I checked it against the numbers I had already computed in Python.

- **Result:** The dashboard went live with a public link that I tested in an incognito window, and its figures matched my analysis (overall 30-day retention 68.5%; Referral 79.8% versus Paid Social 57.9%). Since then I test the reporting tool early and keep chart images in the repository as a backup.

