# Cookie Cats A/B Test Analysis

## Project Overview

This project analyzes an A/B test conducted by Tactile Entertainment on their mobile puzzle game, Cookie Cats. Cookie Cats is a mobile puzzle game where gates (barriers that require players to either wait or make an in-app purchase to continue) are strategically placed at certain levels to drive monetization. The test examined the impact of moving the first in-game gate from **level 30** (control) to **level 40** (test) on player retention. The dataset covers 90,189 players who installed the game during the test period.


## Business Question

Does moving the gate from level 30 to level 40 improve or hurt player retention, and is the observed difference statistically significant enough to justify the change?

## Repository Structure

```
cookie-cats/
├── dataset/
│   └── cookie_cats.csv        # Raw dataset
├── cookie-cats.ipynb          # Main analysis notebook
└── README.md
```

## Dataset

| Column | Description |
|--------|-------------|
| `userid` | Unique player identifier |
| `version` | gate_30 (control) or gate_40 (test) |
| `sum_gamerounds` | Game rounds played in first 14 days after install |
| `retention_1` | Whether the player returned 1 day after installing |
| `retention_7` | Whether the player returned 7 days after installing |

**Source:** [Kaggle - Cookie Cats](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) — originally from DataCamp.

## Analysis Summary

The analysis is structured across four stages:

1. **Data exploration** — validate group sizes and data types
2. **Engagement analysis** — compare gameround distributions across groups
3. **Retention rate comparison** — calculate 1-day and 7-day retention by group
4. **Statistical significance testing** — chi-square tests on retention rates

### Key Findings

| Metric | Control (gate_30) | Test (gate_40) | p-value | Significant? |
|--------|-------------------|----------------|---------|--------------|
| 1-day retention | 44.82% | 44.23% | 0.08 | No |
| 7-day retention | 19.02% | 18.20% | ~0.00 | Yes |

- **1-day retention:** No statistically significant difference. Gate placement has no meaningful impact on early return behavior, likely because most players haven't reached level 30 or 40 within their first day.
- **7-day retention:** Statistically significant difference in favor of gate_30. By day 7, players have had more opportunity to reach the gate, and the data suggests earlier placement supports retention.

### Recommendation

**Do not move the gate from level 30 to level 40.** The current placement produces significantly better 7-day retention. With ~45,000 players per group, the 0.82% difference represents approximately 370 additional retained players — meaningful at scale with no offsetting upside from the change.

## How to Run

1. Clone the repository
2. Place `cookie_cats.csv` inside a `dataset/` folder in the project root
3. Open `cookie-cats.ipynb` in Jupyter or VS Code
4. Run all cells in order

## Requirements

```
pandas
numpy
matplotlib
seaborn
scipy
```

Install with:
```bash
pip install pandas numpy matplotlib seaborn scipy
```
