# A/B Testing Analysis: Cookie Cats — Gate Placement Optimization (`gate_30` vs. `gate_40`)

## Executive Summary
This project evaluates the impact of moving the first progression gate in the mobile puzzle game **Cookie Cats** from **level 30** to **level 40**. Using hypothesis testing on a dataset of **90,189 players**, we measured how this change affects short-term (Day 1) and medium-term (Day 7) player retention.

**Key Recommendation:** **Do not roll out the change.** Moving the gate to level 40 results in a statistically significant drop in Day 7 retention (`-0.82` percentage points, $p = 0.0016$). Keeping the gate at **level 30** better preserves long-term player engagement.

---

## Business Context & Hypothesis
In *Cookie Cats*, players encounter periodic gates that require them to wait or make an in-app purchase to progress. These gates also serve as enforced breaks that prevent player burnout and sustain long-term engagement.

* **Control Group (`gate_30`):** First gate placed at level 30 ($n = 44,700$).
* **Treatment Group (`gate_40`):** First gate placed at level 40 ($n = 45,489$).
* **Null Hypothesis ($H_0$):** Moving the gate from level 30 to level 40 has no effect on player retention.
* **Alternative Hypothesis ($H_1$):** Moving the gate from level 30 to level 40 significantly changes player retention.
* **Significance Level ($\alpha$):** $0.05$

---

## Dataset Overview
The dataset (`cookie_cats.csv`) contains behavioral data for **90,189** players who installed the game during the experiment:

| Column | Description |
| :--- | :--- |
| `userid` | Unique player identifier |
| `version` | Experiment group (`gate_30` or `gate_40`) |
| `sum_gamerounds` | Total game rounds played during the first 14 days after install |
| `retention_1` | Whether the player returned 1 day after installing (`True`/`False`) |
| `retention_7` | Whether the player returned 7 days after installing (`True`/`False`) |

---

## Methodology & Statistical Results
We aggregated group sizes and conversion counts in `pandas` and performed a two-sided **Pearson's Chi-Square test** (`scipy.stats.chi2_contingency`) for both retention metrics.

| Metric | `gate_30` (Control) | `gate_40` (Treatment) | Absolute Diff | $p$-value | Statistical Significance ($\alpha = 0.05$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Day 1 Retention (`retention_1`)** | **44.82%** (20,034 / 44,700) | **44.23%** (20,119 / 45,489) | `-0.59 pp` | `0.075505` | No ($p \ge 0.05$) |
| **Day 7 Retention (`retention_7`)** | **19.02%** (8,502 / 44,700) | **18.20%** (8,279 / 45,489) | `-0.82 pp` | `0.001601` | **Yes ($p < 0.05$)** |

### Key Takeaways
1. **Day 1 Retention ($p = 0.0755$):** The slight dip in Day 1 retention (`-0.59 pp`) does not cross the $0.05$ significance threshold and cannot be reliably distinguished from random noise.
2. **Day 7 Retention ($p = 0.0016$):** By Day 7, the negative impact becomes statistically significant (`-0.82 pp`). Delaying the first gate likely reduces the natural pacing breaks that help prevent early player fatigue.

---

## Tech Stack & Project Structure
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `scipy`

```text
Cookie_Cats_AB_Test/
├── data/
│   └── cookie_cats.csv          # Raw experiment dataset
├── src/
│   └── ab_test_analysis.py      # Data aggregation and Chi-Square hypothesis tests
└── README.md                    # Project documentation and business conclusions
```

---

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Cookie_Cats_AB_Test.git
   cd Cookie_Cats_AB_Test
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy scipy
   ```
3. Run the analysis script:
   ```bash
   python src/ab_test_analysis.py
   ```