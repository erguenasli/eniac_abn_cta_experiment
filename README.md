# ENIAC Homepage CTA Optimization: A/B/n Experimentation Analysis

A 14-day controlled A/B/n experiment analyzing **100,182 homepage visits** and **1,513 CTA button clicks** (Nov 2 – Nov 16, 2021) to determine whether altering button color (**White** vs. **Red**) or copy (**"SHOP NOW"** vs. **"SEE DEALS"**) lifts top-of-funnel conversion without hurting downstream user retention.

---

## Executive Summary

Evaluating the four homepage Call-to-Action (CTA) variations on raw click volume alone creates a misleading picture:
- **Raw CTR Leader Is Statistically Tied with Control:** **Version C** (White `"SEE DEALS"`) achieved the highest raw CTR at **2.12%** versus Control **A** (White `"SHOP NOW"`) at **2.02%**, but post-hoc pairwise Chi-Square testing with a Bonferroni correction ($\alpha_{\text{adj}} = 0.0083$) confirmed the difference is not statistically significant ($p = 0.4648$).
- **Red Button Variants Severely Depressed Engagement:** Switching the CTA fill from White to Red cut click-through rates nearly in half, dropping **Version B** (`"SHOP NOW"`) to **1.14%** and **Version D** (`"SEE DEALS"`) to **0.76%** ($p < 0.0001$ vs. white buttons).
- **Downstream Drop-Off Broke the Tie in Favor of Control:** **Version C** suffered a **~71%** post-click drop-off rate compared to **~62%** for **Version A**, indicating that `"SEE DEALS"` attracted curiosity clicks from users expecting promotional discounts that were not present on the landing page.

---

## Key Analytical Findings

### 1. Experimental Setup & Variant Matrix
To address a top-of-funnel bottleneck where the primary CTA attracted **< 2.0% CTR** (vs. **3.5%** on the surrounding iPhone 13 hero banner), traffic was split evenly across four variants over two full business cycles (`Baseline CTR = 2.0%`, `Relative MDE = 20%`, `Power = 80%`, `α = 0.05`).

![Homepage CTA Experiment Variants](images/eniac_experiment_variants.png)

### 2. Primary Metric Performance (Click-Through Rate)
While the omnibus Chi-Square test across all four variants is highly significant ($\chi^2 = 224.02, df = 3, p < 0.0001$), that result is driven entirely by the underperformance of the red buttons (`B` and `D`). The **+0.10 percentage-point** gap between finalists `A` and `C` falls well below the experiment's **20% relative MDE** threshold (`2.40%`).

| Variant | Button Styling & Copy | Visits | Button Clicks | No-Click | CTR (%) | Post-Hoc Verdict (α<sub>adj</sub> = 0.0083) |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **Version A (Control)** | White `"SHOP NOW"` | 25,326 | 512 | 24,814 | **2.02%** | **Baseline Benchmark** |
| **Version B** | Red `"SHOP NOW"` | 24,747 | 281 | 24,466 | 1.14% | Significantly worse than A (*p* < 0.0001) |
| **Version C** | White `"SEE DEALS"` | 24,876 | 527 | 24,349 | **2.12%** | **Statistically tied with A (*p* = 0.4648)** |
| **Version D** | Red `"SEE DEALS"` | 25,233 | 193 | 25,040 | 0.76% | Significantly worse than A (*p* < 0.0001) |

### 3. Secondary Behavioral Metrics (Guardrail Tie-Breaker)
Because primary CTR ended in a statistical tie between **Version A** and **Version C**, post-click retention metrics were evaluated to protect downstream funnel quality *(note: Version B lacked secondary telemetry due to a tracking instrumentation gap, though it was already eliminated on CTR)*.

![Drop-Off Rate by Homepage Version](images/eniac_drop-off_rates.png)

- **Drop-Off Rate:** **Version A** retained substantially more visitors post-click (**~62%** drop-off) than **Version C** (**~71%** drop-off) and **Version D** (**~69%** drop-off).
- **Homepage-Return Rate:** **Version A** also led in exploratory homepage returns (**~5.3%**) ahead of **Version C** (**~4.7%**) and **Version D** (**~2.6%**).

![Homepage-Return Rate by Homepage Version](images/eniac_homepage-return_rates.png)

---

## Strategic Recommendations

1. **Retain Version A (Control: White `"SHOP NOW"`):** Do not ship Version C. It delivers no statistically significant CTR gain over Control while increasing post-click bounce by ~9 percentage points and requiring unnecessary front-end engineering deployment.
2. **Eliminate High-Contrast Red CTA Styling on the Hero Banner:** Red button fills created visual friction against ENIAC's dark hero banner, cutting conversion by 44%–62% relative to white variants.
3. **Align Promotional Copy with Landing-Page Merchandising:** Reserve deal-oriented copy (`"SEE DEALS"`) exclusively for dedicated promotional landing pages where discounted inventory is immediately visible above the fold.

---

## Repository Structure

```text
├── README.md                                  # Executive overview & statistical case study
├── ab_testing_eniac_chi_square_test.ipynb     # End-to-end Python pipeline, contingency tables & hypothesis tests
├── data/                                      # Raw variant click-tracking exports
└── images/                                    # Variant mockups & secondary behavioral metric charts
