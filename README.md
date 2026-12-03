# A/B Test: New vs Old Landing Page

**Question:** Should an e-commerce company replace its old landing page with a new design?

**Answer: Don't launch.** The new page converted slightly worse (−0.16 pp, p = 0.19), and the 95% confidence interval rules out the +3% relative lift needed to justify the change.

## Data
- Public A/B test dataset from Kaggle: [A/B testing (ab_data.csv)](https://www.kaggle.com/zhangluyuan/ab-testing), ~294K rows, Jan 2017.
- Columns: `user_id`, `timestamp`, `group` (control / treatment), `landing_page` (old_page / new_page), `converted` (0/1).
- After cleaning: **290,584 users** (control 145,274 | treatment 145,310) over ~22 days.

## Method
1. **Test design (before analysis):** primary metric = conversion rate; two-sided test; α = 0.05, power = 0.80; MDE = 3% relative lift (break-even).
2. **Data quality:** removed 3,893 rows where the group and page shown didn't match, removed 1 duplicate user, and ran a sample-ratio-mismatch (SRM) check: p = 0.947, so the 50/50 split held.
3. **Power check:** needed ~129K users per group; had 145K, so **84% power**. Smallest detectable lift: 2.8% relative.
4. **Hypothesis test:** two-proportion z-test, 95% CI for the difference, chi-square cross-check.
5. **Robustness:** daily conversion trend and novelty-effect check.

## Results

| Group | Users | Conversion |
|---|---|---|
| Control (old page) | 145,274 | 12.04% |
| Treatment (new page) | 145,310 | 11.88% |

- **Lift:** −0.16 pp (−1.31% relative)
- **z-test:** z = −1.31, **p = 0.190**, not significant
- **95% CI (treatment − control):** −0.39 pp to +0.08 pp, crossing 0 and well below the +0.36 pp MDE
- **Daily trend:** treatment beat control on only 7 of 23 days; no novelty effect

![Daily conversion rate by group](images/daily_conversion.png)

## Recommendation
Keep the old page. The test was large enough (84% power) to detect a 3% lift, and the confidence interval excludes it, so the new design is very unlikely to pay for itself. Next, test a bolder change (for example a different call to action or layout) rather than extending this test.

## Limitations
- The dataset has no country, device or user-type fields, so no segment analysis was possible. With them, I would check mobile vs desktop and new vs returning users, correcting for multiple comparisons.
- Business figures behind the MDE (traffic, profit per order, build cost) are illustrative assumptions; the dataset has no revenue data.

## How to run
1. Download `ab_data.csv` from the Kaggle link above and put it in `data/`.
2. `pip install -r requirements.txt`
3. Open `ab_test_landing_page.ipynb` and run all cells.

## Tools
Python (pandas, NumPy, SciPy, statsmodels, Matplotlib), Jupyter.
