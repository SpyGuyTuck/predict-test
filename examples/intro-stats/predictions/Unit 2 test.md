---
course: "intro-stats"
test: "Unit 2 test"
test_date: 2027-01-05
made: 2026-12-22
status: predicted
---

> [!warning] These are predictions from patterns in your teacher's materials, not the real test.

## Countdown plan

About 15 minutes a day. The test is 14 days away, so there is one row per day.

| Date | Focus (~15 min) |
|---|---|
| 2026-12-22 | Read the topic table. Redo `quiz-2a.md` #1 without looking at your old answer. |
| 2026-12-23 | Mean vs median with skew: Likely #1 and #10. |
| 2026-12-24 | 1.5 × IQR outlier rule: Likely #2 and #8. Write the rule from memory. |
| 2026-12-25 | Light day: write the z-score formula and the outlier fences on a card. Redo `quiz-2a.md` #2. |
| 2026-12-26 | Standard deviation in context: Likely #5 and #7, and `quiz-2a.md` #3. |
| 2026-12-27 | z-scores: Likely #3 and #6, plus the practice in `z-scores.md`. |
| 2026-12-28 | Comparing two groups with z-scores: Likely #4 and `unit-2-review.md` #4. |
| 2026-12-29 | Reading a boxplot: Likely #9. |
| 2026-12-30 | `unit-2-review.md` #1–2, with full "in context" sentences. |
| 2026-12-31 | `unit-2-review.md` #3–4. |
| 2027-01-01 | Redo any 3 Likely questions you missed. |
| 2027-01-02 | Context practice: rewrite 3 of your answers so they use the words of the problem. |
| 2027-01-03 | **Timed mock test** below (about 30 min, calculator on, no notes). |
| 2027-01-04 | Review your mock-test misses only. No new material. |
| 2027-01-05 | Test day. |

## Topic table

| Topic | Evidence (file names) | Files it appears in | Likelihood |
|---|---|---|---|
| Mean vs median, choosing a center for skewed data | `unit-2-topics.md`; `unit-2-review.md` #1; `quiz-2a.md` #1 | 3 | High |
| Outliers with the 1.5 × IQR rule | `unit-2-topics.md`; `unit-2-review.md` #3; `quiz-2a.md` #2 | 3 | High |
| z-scores, explained in context | `unit-2-topics.md`; `unit-2-review.md` #2; `z-scores.md` | 3 | High |
| Comparing values from two groups with z-scores | `unit-2-topics.md`; `unit-2-review.md` #4 | 2 | High |
| Standard deviation: what it means, in context | `unit-2-topics.md`; `quiz-2a.md` #3; `unit-2-review.md` #2 (SD given) | 3 | High |
| Reading a boxplot | `unit-2-topics.md` only | 1 | Med |

## Question format

- **Free response, show your work.** Every question in `quiz-2a.md` and `unit-2-review.md` is free response. `unit-2-review.md` begins: "Show your work."
- **"Explain in context."** Used in `quiz-2a.md` #1, `unit-2-review.md` #1 and #2, and `z-scores.md`. `unit-2-review.md` defines it: "Explain in context means use the words of the problem."
- **"Show the rule."** Outlier questions give only Q1 and Q3 and ask "Is __ an outlier? Show the rule." (`quiz-2a.md` #2, `unit-2-review.md` #3).
- **Small data sets with one large value.** Mean/median questions use 5 numbers with one big value on the right (`quiz-2a.md` #1: 3, 5, 5, 8, 19; `unit-2-review.md` #1: 4, 6, 7, 9, 24).
- **True or false with a reason.** `quiz-2a.md` #3.
- **"Who did better compared with their class?"** for z-score comparisons (`unit-2-review.md` #4).
- **Point weights:** 4 points per question on `quiz-2a.md`. Weights for the unit test: not shown in the materials.
- **Calculator:** allowed on `quiz-2a.md`. Rules for the unit test: not shown in the materials.
- **Length:** `quiz-2a.md` was 3 questions, 12 points, 15 minutes. Length of the unit test: not shown in the materials.
- **Multiple choice:** not shown in the materials.
- **Boxplot question format:** not shown in the materials. The topic list names it, but no worked example exists.

## Most likely 10

**1.** `[High, modeled on unit-2-review.md #1 and quiz-2a.md #1]` Find the mean and median of 10, 12, 13, 15, 40. Which is a better center? Explain in context if these are minutes a student's commute took.

> [!answer]- Answer
> Sum = 10 + 12 + 13 + 15 + 40 = 90, so mean = 90 / 5 = **18 minutes**.
> Sorted, the middle value is **median = 13 minutes**.
> The median is the better center. The 40-minute commute is much larger than the rest and pulls the mean up to 18, which is longer than 4 of the 5 commutes. A typical commute is about 13 minutes.

**2.** `[High, modeled on quiz-2a.md #2 and unit-2-review.md #3]` Q1 = 18 and Q3 = 26. Is 40 an outlier? Show the rule.

> [!answer]- Answer
> IQR = 26 − 18 = 8. 1.5 × 8 = 12.
> Upper fence = 26 + 12 = 38. Lower fence = 18 − 12 = 6.
> 40 > 38, so **yes, 40 is an outlier**.

**3.** `[High, modeled on unit-2-review.md #2 and z-scores.md]` Commute times have mean 25 minutes and standard deviation 4 minutes. Find the z-score for a 31-minute commute and explain it in context.

> [!answer]- Answer
> z = (31 − 25) / 4 = 6 / 4 = **1.5**.
> A 31-minute commute is 1.5 standard deviations longer than the mean commute time.

**4.** `[High, modeled on unit-2-review.md #4]` Sam scored 78 on a test with mean 70 and SD 4. Priya scored 88 on a different test with mean 80 and SD 6. Who did better compared with their class?

> [!answer]- Answer
> Sam: z = (78 − 70) / 4 = 8 / 4 = 2.00.
> Priya: z = (88 − 80) / 6 = 8 / 6 ≈ 1.33.
> **Sam did better** compared with their class: 2 SDs above that class's mean, while Priya is about 1.33 SDs above the mean of theirs.

**5.** `[High, modeled on quiz-2a.md #3]` True or false, and give a reason: if every value in a data set is the same, the standard deviation is 0.

> [!answer]- Answer
> **True.** Standard deviation measures how far values typically are from the mean. If all values are equal, every value equals the mean, so every distance is 0 and SD = 0.

**6.** `[High, modeled on z-scores.md]` Backpack weights have mean 50 N and SD 5 N. Find the z-score for a 42 N backpack and explain it in context.

> [!answer]- Answer
> z = (42 − 50) / 5 = −8 / 5 = **−1.6**.
> A 42 N backpack weighs 1.6 standard deviations less than the mean backpack weight.

**7.** `[High, modeled on unit-2-topics.md and quiz-2a.md #3]` Two classes both have a mean quiz score of 15. Class A has SD 1.5 and Class B has SD 4. Which class's scores are more consistent? Explain in context.

> [!answer]- Answer
> **Class A.** Its smaller SD means Class A's quiz scores are typically about 1.5 points from 15, while Class B's are typically about 4 points from 15. Class A's scores are bunched closer together.

**8.** `[High, modeled on unit-2-review.md #3 and quiz-2a.md #2]` Q1 = 40 and Q3 = 50. Is 22 an outlier? Is 64? Show the rule.

> [!answer]- Answer
> IQR = 50 − 40 = 10. 1.5 × 10 = 15.
> Lower fence = 40 − 15 = 25. Upper fence = 50 + 15 = 65.
> 22 < 25, so **22 is an outlier**. 64 < 65, so **64 is not an outlier**.

**9.** `[Med, modeled on unit-2-topics.md]` A boxplot of wait times (minutes) shows min = 5, Q1 = 12, median = 15, Q3 = 20, max = 38. (a) Find the IQR. (b) Is the maximum an outlier? (c) Is the distribution skewed left or right?

> [!answer]- Answer
> (a) IQR = 20 − 12 = **8 minutes**.
> (b) 1.5 × 8 = 12. Upper fence = 20 + 12 = 32. 38 > 32, so **yes, 38 is an outlier**.
> (c) **Skewed right.** The right whisker (20 to 38) is much longer than the left one (5 to 12), and the median is closer to Q1.

**10.** `[High, modeled on quiz-2a.md #1 and unit-2-review.md #1]` Lunch costs for five days were $6, $7, $8, $9, $10. Then a $40 lunch is added. Find the mean and median before and after. Which one changed more, and why?

> [!answer]- Answer
> Before: mean = 40 / 5 = $8, median = $8.
> After: sum = 80, n = 6, mean = 80 / 6 ≈ **$13.33**. Sorted: 6, 7, 8, 9, 10, 40, so median = (8 + 9) / 2 = **$8.50**.
> The **mean changed more** (+$5.33 vs +$0.50). The mean uses the size of every value, so the $40 lunch pulls it up. The median depends only on the middle values, so it is resistant to the outlier.

## Mock test

**Based on:** the unit test's length is not shown in the materials. This mock copies the format of `quiz-2a.md` (free response, 4 points each, calculator allowed, 15 minutes per 12 points) and has 6 questions so that every topic in `unit-2-topics.md` is covered. That gives **24 points, 30 minutes, calculator allowed**. Show your work, and explain in context.

**1.** (4 pts) Find the mean and median of 1, 2, 2, 3, 12. Which is a better center? Explain in context if these are hours of screen time on a Saturday.

> [!answer]- Answer
> Sum = 20, mean = 20 / 5 = **4 hours**. Median = **2 hours**.
> The median is better. The 12-hour value is far above the others and pulls the mean up to 4 hours, which is more than 4 of the 5 people had. A typical Saturday screen time is about 2 hours.

**2.** (4 pts) Q1 = 55 and Q3 = 67. Is 88 an outlier? Is 40? Show the rule.

> [!answer]- Answer
> IQR = 67 − 55 = 12. 1.5 × 12 = 18.
> Upper fence = 67 + 18 = 85. Lower fence = 55 − 18 = 37.
> 88 > 85, so **88 is an outlier**. 40 > 37, so **40 is not an outlier**.

**3.** (4 pts) Phone battery life has mean 10 hours and SD 1.5 hours. Find the z-score for a battery that lasts 7 hours and explain it in context.

> [!answer]- Answer
> z = (7 − 10) / 1.5 = −3 / 1.5 = **−2**.
> A battery that lasts 7 hours lasts 2 standard deviations less than the mean battery life.

**4.** (4 pts) Jordan long-jumped 5.2 m on a team with mean 4.8 m and SD 0.2 m. Kai long-jumped 6.0 m on a team with mean 5.4 m and SD 0.4 m. Who did better compared with their team?

> [!answer]- Answer
> Jordan: z = (5.2 − 4.8) / 0.2 = 0.4 / 0.2 = 2.0.
> Kai: z = (6.0 − 5.4) / 0.4 = 0.6 / 0.4 = 1.5.
> **Jordan did better** compared with their team (2 SDs above the team mean vs 1.5 for Kai), even though Kai jumped farther.

**5.** (4 pts) True or false, and give a reason: adding one very large value to a data set changes the median more than the mean.

> [!answer]- Answer
> **False.** The mean uses the size of every value, so one very large value pulls it up a lot. The median only depends on the middle position, so it moves very little. Example: 2, 3, 4 has mean 3, median 3. Add 50: mean = 59 / 4 = 14.75, median = 3.5.

**6.** (4 pts) A boxplot of wait times at a clinic (minutes) shows min = 2, Q1 = 6, median = 9, Q3 = 11, max = 25.
(a) Find the IQR. (b) Is 25 an outlier? Show the rule. (c) About what percent of wait times are between 6 and 11 minutes?

> [!answer]- Answer
> (a) IQR = 11 − 6 = **5 minutes**.
> (b) 1.5 × 5 = 7.5. Upper fence = 11 + 7.5 = 18.5. 25 > 18.5, so **yes, 25 is an outlier**.
> (c) Q1 to Q3 holds the middle half, so **about 50%** of wait times are between 6 and 11 minutes.

## Evidence list

- `sources/unit-2-topics.md`: the five Unit 2 test topics.
- `sources/unit-2-review.md`: four review questions; "Show your work" and the definition of "explain in context".
- `my-tests/quiz-2a.md`: returned quiz, 3 questions, 12 points, 15 minutes, calculator allowed.
- `handouts/z-scores.md`: z-score formula, its meaning, and one practice question in context.
