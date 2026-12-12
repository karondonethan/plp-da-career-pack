
# Mock Interview Reflection



## Interview details

- **Interviewer:** Modercai Mutua a peer  acting as a hiring manager. 

- **Date:** 12 December 2026



- **Questions asked, in order:**

  1. Tell me about yourself and why you want to be a junior data analyst.

  2. Write SQL listing all users and their order counts, including users with zero orders.

  3. 15% of an income column is missing and a manager wants average income by region today. What do you do?

  4. A region has mean income KES 85,000 and median KES 52,000. What does that mean and which do you report?

  5. An A/B test gives p = 0.03 and a colleague says there is a 97% chance B is better. Is that right?

  6. STAR: a time you worked with messy or unreliable data.

  7. STAR: a time something went wrong close to a deadline.

  8. What questions do you have for the interviewer?

  9. Follow-up: why do you want to become a junior data analyst?



## What went well

1. **Technical reasoning.** My SQL was correct (a LEFT JOIN with COUNT of the order ID column, so users with no orders return zero), and my p-value definition was precise, including "assuming there is no difference" and "at least as extreme".

2. **Caution with data.** On the missing-income question I refused to delete rows or fill with zero, and I said I would report the number of valid records per region and flag the limitation to the manager.

3. **Mean versus median.** I led with the conclusion (report the median) and correctly identified right-skew from a few high earners.

4. **Statistical judgement.** On the A/B test I kept statistical significance separate from practical significance and did not recommend rollout on the p-value alone.



## What I will improve

1. **My introduction and "why this role" answers lacked evidence.** I used words like "passionate" and "founder" without a result. Next time I will use: who I am, one result with a number, and why this role.

2. **My answers ran long and skipped the "why".** Several answers were well over the 90 seconds requested. My SQL answer gave code without explaining the reasoning, for example why COUNT of a column differs from COUNT star.

3. **My first STAR answer used placeholders.** I said "[X] issues across [Y] records" because I did not have the figures ready. I need to know the numbers from my own projects.

4. **My deadline story needed my own words and only claims I can support.** I should describe verification only if I actually carried it out.

5. **My questions for the interviewer were long and generic.** I will shorten them and add a follow-up based on what the interviewer says.



## Interviewer feedback (summary)

Overall about 7 out of 10, with scores of 5, 7, 8, 8, 8, 5, 6 and 7 across the first eight questions. Strongest on the technical answers. Weakest on the introduction and the messy-data story. The main advice was to lead with the conclusion, stop at about 90 seconds, say the reasoning aloud, and support every story with a real number.



## Practice plan

| What | How often | Target | By when |

|---|---|---|---|

| Rewrite both STAR stories with real project numbers in the results (done in interview_prep.md on 12 Dec 2026) | Once, then rehearse twice | Each under 2 minutes, in my own words | 14 Dec 2026 |

| Rewrite and record my introduction as who I am / proof with a number / why this role | Once, then 3 repeats | 60 to 75 seconds, one real number | 13 Dec 2026 |

| Build a one-page numbers sheet from my A3, A4 and capstone READMEs and memorise the headline figures | Once, then review daily | Every story and CV bullet has a verified number | 13 Dec 2026 |

| Answer each of the five technical questions aloud with a timer, conclusion first, then the reason | 3 sessions per week | Under 90 seconds each | 19 Dec 2026 |

| Do a second mock interview with a human peer or mentor | Once | No answer over 90 seconds; average at least 8 out of 10 | 20 Dec 2026 |

