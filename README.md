# PLP Data Analytics, Week 4 Assignment: Student EDA and Board Report

**Author:** Buhle Pearl Nkosi · 1Million Devs Cohort

Two engagements that show both halves of an analyst's job: finding the story (Engagement 1) and telling it (Engagement 2).

| Engagement | Client | Deliverable | Status |
|---|---|---|---|
| 1. Student-performance EDA | County Director of Education | `student_eda.ipynb`, `figures/` | Complete |
| 2. Duka Electronics H1 review | Duka Electronics board | `board_report.ipynb`, `reports/duka_board_report.png`, `dashboard.md` | Report complete; dashboard link and screenshots still to add |

## How to run

```bash
pip install -r requirements.txt
python generate_data.py          # creates student_performance.csv (seed 55) and duka_sales.csv (seed 2026)
jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace board_report.ipynb
```

Or open each notebook in Google Colab or Jupyter and choose **Restart and run all**. Both notebooks recreate their CSV by running `generate_data.py` if it is missing. The raw CSVs are generated, not committed.

## Repository contents

| Path | What it is |
|---|---|
| `generate_data.py` | Student-performance generator (seed 55) and Duka Electronics generator (seed 2026), both unchanged from the course |
| `student_eda.ipynb` | Engagement 1: Structure, Univariate, Bivariate, Multivariate and Hypotheses, then Findings, Recommendations and Limitations |
| `board_report.ipynb` | Engagement 2: storyboard, chart code, before-and-after makeover, and the one-page report |
| `figures/` | EDA charts for Engagement 1, plus `before.png` and `after.png` from the chart makeover |
| `reports/duka_board_report.png` | The one-page board report (five charts, phone-width) |
| `dashboard.md` | The public Looker Studio link and screenshots |
| `requirements.txt` | Libraries used |

## Engagement 1: County education office

**Question:** which learners are most at risk of poor performance, and what is associated with better results?

**Method:** the five-step EDA framework on 1,200 learners. A derived `average_score` (mean of maths, English and science) is split by `performance_band` into **At Risk** (below 60), **Meeting** (60 to under 75) and **Exceeding** (75 and above). The trend line of `average_score` against `study_hours` is fitted with `np.polyfit`: slope 2.12 marks per weekly study hour, R² = 0.495.

### Five key EDA insights

1. **Study time is the factor most strongly associated with scores.** Correlation with `average_score` is 0.70, and the At Risk rate falls from 21.2% in the lowest study quartile to 0.3% in the highest.
2. **Attendance matters most at the low end.** The At Risk rate is 23.9% for learners attending up to 70% of days, against 6.0% for 70 to 85% and 2.6% above 85%.
3. **Low study time and low attendance compound.** 59.3% of learners with both (35 of 59) are At Risk, against 8.2% overall. Those 59 learners are 4.9% of the sample but 35.4% of all At Risk learners.
4. **Private-school learners score 5.5 marks higher, and attendance and study time do not explain it.** The gap holds in every attendance band (5.0 to 6.6 marks) and study quartile (3.6 to 7.8 marks). 94 of the 99 At Risk learners attend public schools. This is an association, not proof the school is the cause.
5. **Gender and county tell us very little.** Girls and boys average 72.1 and 71.9. Nairobi has the highest At Risk share (9.2%) but a chi-square test (p = 0.92) shows the county differences are consistent with chance.

### Recommendations

1. Target by learner profile in two tiers (lowest study quartile with low attendance first, then either flag) rather than by county or gender.
2. Start in public schools in all counties and build a comparison group into the pilot so the programme's effect can be measured.

The full findings, recommendations and limitations are in `student_eda.ipynb`. The main caveats: the data is synthetic and cross-sectional, so every relationship is an association, and several comparisons rest on small groups.

## Engagement 2: Duka Electronics board report

**Audience and decision:** the board, reading on phones, deciding where to focus second-half marketing.

**Big Idea:** revenue is flat at about KES 36M a quarter, but the branches are moving apart. Nairobi drives 36% of revenue and Eldoret grew 50%, while Mombasa and Nakuru each fell about a quarter. Recover those two first, as a measured pilot.

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

The notebook starts with the storyboard (audience, decision, Big Idea and Situation-Complication-Resolution) before any plotting code. Every chart title is calculated in code and checked with assertions, and a permutation test shows that no single branch change is statistically distinguishable from normal variation, which is why the recommendation is a pilot. The chart makeover (`figures/before.png` and `figures/after.png`) is explained step by step in the notebook.

### Board Summary

> Duka Electronics sold KES 71.8M across 1,000 orders in the first half of 2026. Nairobi is our biggest branch, bringing in 36% of revenue, and laptops make up 58% of total sales value.

> Revenue was flat from the first quarter to the second, at about KES 36M each. Underneath, the branches moved in different directions. Eldoret grew 50%, while Mombasa and Nakuru each fell about a quarter. Both lost orders, and the orders they kept were smaller.

> We recommend that the second-half marketing budget goes first to winning back Mombasa and Nakuru. If both return to their first-quarter sales, revenue rises by about KES 3.9M a quarter. Nairobi and Eldoret should keep their current support.

> One caution: each of these branches makes fewer than 100 orders a quarter, so part of the fall could be chance. Run this as a pilot, and check the results after three months before scaling.

### Dashboard

See [`dashboard.md`](dashboard.md) for the live Looker Studio dashboard and screenshots.
