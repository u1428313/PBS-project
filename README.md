# Finding the Next Major Donors for PBS Utah

**University of Utah MSBA Capstone (IS 6813) · Individual portfolio of Taylor Hatch · R, data.table, XGBoost, ranger**

PBS Utah has a $2 million annual budget gap. Its major donors (people who give $1,200 or more a year) are about 1% of donors but about 19% of revenue, and the Major Gifts team can personally work only about 1,000 prospects a year. I built and tested a way to rank more than 130,000 past donors by their chance of becoming a major donor next year, so officers can spend those 1,000 slots on the right people.

**The short version:**

- A ranked list built from **credited giving** finds about three-quarters of next year's new major donors in its top 1,000. Random picking finds less than one.
- The biggest win was a **data definition, not an algorithm**. About 91% of major-donor years only reach $1,200 because of soft credits (donor-advised-fund and IRA gifts credited to the person). Without them, most major donors look like small donors.
- I tested five model types against a **free rule** ("rank by last year's giving"). My tuned XGBoost model did **not** reliably beat it, and I recommend the free rule. Knowing when *not* to ship a model is part of the result.
- The method is repeatable: PBS can rerun it on its real records each year and adopt a model only if it beats the rule.

> The sponsor provided a **synthetic** teaching version of its donor data, so the value of this work is the method, not the specific numbers. No data is included in this repository.

---

## Contents

- [The business problem](#the-business-problem)
- [My contribution](#my-contribution)
- [Approach](#approach)
- [Results](#results)
- [Business value and recommendations](#business-value-and-recommendations)
- [What changed after review](#what-changed-after-review)
- [Interview talking points](#interview-talking-points)
- [Repository contents](#repository-contents)
- [How to reproduce](#how-to-reproduce)

---

## The business problem

The sponsor's question was: *can the data PBS Utah already has identify prospective major donors at the $1,200 to $15,000 level?* University resources already flag $25,000+ prospects, so this middle tier is where the opportunity is.

Two features make it hard:

1. **It is a rare event.** In any year only about 1 prospect in 2,000 crosses $1,200. A model that says "no" to everyone is 99.95% accurate and useless, so accuracy is the wrong metric.
2. **It is a capacity problem, not a yes/no problem.** Eight officer portfolios of 125 people means about 1,000 slots. So I measure success as *how many real future major donors land in the top 125, 500 and 1,000* of a ranked list.

## My contribution

This was a team project with Heidi Hatch and other classmates. This repository holds **my individual notebooks**:

| Notebook | What I did |
|---|---|
| [`01_eda.Rmd`](notebooks/01_eda.Rmd) | Exploratory analysis of the nine sponsor tables (three too large for Excel): data quality, ID linking, legacy-system double counting, leakage from snapshot fields, and an officer-outreach experiment |
| [`02_major_donor_model.Rmd`](notebooks/02_major_donor_model.Rmd) | Reframed the project around the sponsor's major-donor question; built a leak-free donor-year panel; tested benchmarks, logistic regression, a decision tree, a random forest, XGBoost and an ensemble; ran business validation and pattern analysis; produced an FY2027 prospect list |

Rendered reports (code shown, with charts): [`docs/01_eda.html`](docs/01_eda.html) and [`docs/02_major_donor_model.html`](docs/02_major_donor_model.html).

## Approach

**1. Count soft credits as giving.** When a donor recommends a gift from their donor-advised fund, the check comes from the fund, so the gift is recorded as an organization's payment. The sponsor's data dictionary credits it to the person. I combined current payments, legacy payments (used for history only, never double-counted) and soft credits into one table of credited giving per person per fiscal year.

![Soft credits](images/soft_credits.png)

**2. Build a leak-free panel and test forward in time.** Each row is one prospect in one fiscal year *t* (FY2021–FY2025), with 53 features known by June 30 of year *t*: giving level and history, soft-credit and DAF history, years since a major year, payment behavior, campaigns, Passport viewing, spouse giving and a few demographics. The target is credited giving of $1,200+ in year *t*+1. Snapshot fields updated after the gifts (lifetime giving, major-donor class, sustainer flag) are excluded because they leak the answer.

| Fold | Train on (feature years) | Test on (outcome year) | Used for |
|---|---|---|---|
| CV 1 | FY2021–FY2022 | FY2024 | model choice and tuning |
| CV 2 | FY2021–FY2023 | FY2025 | model choice and tuning |
| Holdout | FY2021–FY2024 | FY2026 | opened **once**, at the end |

**3. Make every model beat a free rule.** Benchmarks: random picking, last year's credited giving, and best of the last three years. Models: logistic regression, a decision tree, a random forest (all positives plus 25 sampled negatives each), XGBoost tuned over depth, leaf size, class weight and rounds, and a rank-average ensemble. Metrics suited to rare events: PR AUC (average precision), ROC AUC, top-k capture, and a paired bootstrap on the holdout.

**4. Validate in business terms.** Results by officer list size, first-time vs returning major donors, higher giving tiers ($2,000 and $5,000), and whether prospects were already in an officer portfolio.

## Results

On the FY2026 holdout, 88 of 135,950 prospects became major donors.

![Top-k results](images/topk_vs_rule.png)

| Holdout (FY2026) | XGBoost | Last year's giving | Random |
|---|---|---|---|
| New major donors in top 125 | 36 | 36 | 0.1 |
| New major donors in top 500 | 59 | 49 | 0.3 |
| New major donors in top 1,000 | 64 | 66 | 0.6 |
| PR AUC | 0.293 | 0.203 | 0.0006 |

XGBoost had the best cross-validated PR AUC, and on the holdout it leads at 500 and trails at 1,000. A bootstrap of the holdout cannot separate it from the free rule. With fewer than 100 events, a swing of 10 people is noise.

![First-time vs returning](images/first_time_vs_returning.png)

Splitting new major donors into **returning** ones (gave $1,200+ before, dipped, came back) and **first-time** ones shows where the real difficulty is:

- Returning donors are easy. A single "ever gave $1,200" flag finds all 41.
- First-time major donors, the sponsor's real target, are hard for every method. The free rule found 30 of 47, the model 24.

**Patterns behind the ranking.** These hold in the pooled FY2021–FY2025 panel:

| Signal | Rate of becoming a major donor next year |
|---|---|
| Gave $501–$1,199 this year | about 1 in 8 (and the source of over half of all new major donors) |
| Former major donor who dipped below $1,200 | about 8% |
| Has ever given through a donor-advised fund | about 7% |
| Typical prospect | about 1 in 2,000 |

## Business value and recommendations

1. **Count soft credits as the donor's giving** in every report and list. This is the highest-value change, and it is a data step, not a model.
2. **Start a "welcome back" list** of former major donors who dipped. One flag finds nearly all of them.
3. **Fill the remaining officer slots by last year's credited giving.** It matched the model and is simple to run and explain.
4. **Measure, don't assume, the effect of a call.** Keep a random holdout in cultivation, and add one for prospects never assigned to an officer. About half of the top 1,000 has never been in a portfolio, but 62 of the 64 true hits had been, so the value of these "whitespace" prospects is untested.
5. **Rerun this evaluation each year on real data**, and adopt a model only when it beats the rule on an unseen year. First-time prospects likely need outside data, such as wealth screening, rather than a better algorithm.

## What changed after review

My first draft overstated the results. A faculty review pointed out three problems, and I revised the notebook to fix them:

| The draft said | The review's point | What I changed |
|---|---|---|
| Fill officer slots from the model's list | On the holdout the model led at 500, trailed at 1,000, and the bootstrap could not tell them apart | The conclusion now recommends the free rule and says the model has not earned its complexity |
| The model finds 24 of 47 first-time donors | No comparison, so no way to tell if that is a gain | Added the same count for both free rules: last year's giving finds 30, so the model adds nothing there |
| Older prospects convert more; consider IRA asks | A one-variable comparison, when giving history explains most of the ranking | Removed the chart and the recommendation |

My EDA also treated soft credits as non-giving and called Passport viewing a dead end from one comparison. I kept those sections as written, with a note at the top explaining how my thinking changed.

## Interview talking points

- **Framing the problem was the most important decision.** The original class framing was "who gives anything next year". Reading the sponsor's deck, I reframed it as major-donor prospecting under a 1,000-slot capacity limit, which changed the target, the population and the metrics.
- **Why soft credits mattered.** My EDA treated them as recognition, not giving. Once I followed the data dictionary, 91% of major-donor years depended on them. A model trained on payments alone would have been precisely wrong.
- **Avoiding leakage.** The constituent file is a 2026 snapshot, so fields like lifetime giving and major-donor class "know the answer". I rebuilt every feature as of June 30 of each year, shifted age back to each year, and validated forward in time, never with random splits.
- **Evaluating a rare event.** With 1 positive in 2,000, I used PR AUC and top-k capture instead of accuracy, and a paired bootstrap to see whether differences were real. I also show in-sample, cross-validated and holdout scores side by side to make the overfitting visible.
- **Handling imbalance.** I downsampled negatives for the random forest, used equal class priors for the tree, and tuned XGBoost's positive-class weight.
- **Recommending against my own model.** XGBoost won cross-validation, but on the holdout it was indistinguishable from a free rule and no better on first-time prospects. I recommended the rule. It is cheaper, easier to explain and just as good, and the evaluation framework is the deliverable PBS can reuse.
- **Correlation vs causation.** The cultivation data included a randomized holdout, the only way to measure whether an officer's call causes giving. I recommend extending that design to unassigned prospects instead of assuming the list creates new donors.
- **What I would do next.** Add wealth-screening data for first-time prospects, test a household-level target, and rerun on PBS's real records.

## Repository contents

```
.
├── README.md
├── notebooks/
│   ├── 01_eda.Rmd                 # individual exploratory analysis
│   └── 02_major_donor_model.Rmd   # individual modeling notebook
├── docs/                          # knitted HTML reports (see "How to reproduce")
└── images/                        # charts used in this README
```

## How to reproduce

The project data belongs to PBS Utah and is **not** included.

1. Install R (4.3 or later) and the packages `data.table`, `ggplot2`, `scales`, `knitr`, `rmarkdown`, `rpart`, `ranger` and `xgboost`.
2. Put the sponsor's data files in a folder called `data/` next to the notebooks. They are git-ignored.
3. Knit each notebook with `rmarkdown::render("notebooks/02_major_donor_model.Rmd", output_dir = "docs")`. The modeling notebook takes about 10 minutes and needs about 6 GB of memory.

**Tools:** R, data.table, ggplot2, rpart, ranger, XGBoost, R Markdown.
