# F1 2024 Season — K-Means Race Performance Clustering

Applying unsupervised machine learning to group Formula 1 race performances from the 2024 season, revealing patterns in driver results that go beyond a simple fast/slow split.

**BIS 231 — Applied Linear Algebra for Data Science · University of Washington Bothell**

---

## What This Project Does

Every race weekend produces 20 driver results. With 24 races in 2024, that's ~480 rows of data — each one a snapshot of how a driver performed at a specific track. There are no pre-assigned labels telling us what "type" of result each row is.

K-means clustering groups these results by similarity across five features: finishing position, starting grid position, laps completed, championship points earned, and fastest lap time. The goal is to find out **how many distinct performance profiles exist** and **what distinguishes them** — without being told the answer in advance.

---

## Dataset

**Source:** [toUpperCase78/formula1-datasets](https://github.com/toUpperCase78/formula1-datasets) — compiled from official Formula 1 results.

**Coverage:** All 24 races of the 2024 F1 World Championship  
**Rows after cleaning:** 431 race-driver observations  
**Features used for clustering:**

| Feature | Description |
|---------|-------------|
| `Position` | Finishing position (1–20) |
| `Starting Grid` | Grid position at race start |
| `Laps` | Laps completed |
| `Points` | Championship points earned |
| `Fastest Lap Seconds` | Fastest lap time converted to seconds |

Disqualified (DQ) and non-classified (NC) results were removed. 16 rows missing fastest lap times were also dropped.

---

## Key Findings

The elbow plot suggested **k = 4** clusters. The four groups that emerged were more interesting than a simple "winners vs. losers" split:

| Cluster | Profile | Key pattern |
|---------|---------|-------------|
| 0 | Strong finishers at long/fast tracks | High positions, high points, many laps, fast lap times |
| 1 | Non-scorers at long/fast tracks | Low positions, 0 points, many laps |
| 2 | Strong finishers at shorter/slower tracks | High positions, high points, fewer laps |
| 3 | Non-scorers / DNFs at shorter/slower tracks | Low positions, 0 points, fewest laps |

**The key insight:** K-means didn't find a single performance ladder. It found **performance crossed with track type**. The same driver finishing 12th at Monza and 12th at Monaco lands in different clusters — because the lap count and fastest lap time differ significantly between circuits. This is a pattern that wouldn't be obvious from looking at any single feature.

PCA reduced the 5 features to 2 dimensions, which together explain **87.9% of total variance** — meaning the 2D plot is a reliable summary of the full structure. The cluster boundaries align almost perfectly with the points gradient in the right panel, even though K-means never used points as a direct optimization target.

---

## How to Run

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/f1-kmeans-2024.git
cd f1-kmeans-2024

# Install dependencies
pip install -r requirements.txt

# Option A: download the data manually
# Get Formula1_2024season_raceResults.csv from:
# https://github.com/toUpperCase78/formula1-datasets
# Place it in the data/ folder

# Option B: the notebook will auto-load from the source URL if data/ is empty

# Run the notebook
jupyter notebook f1_2024_kmeans.ipynb
```

---

## Notebook Structure

| Section | Content |
|---------|---------|
| Part 0 | Dataset selection and rationale |
| Part 1 | Load, inspect, and clean the data |
| Part 2 | Exploratory data analysis (histograms, scatter plots, summary stats) |
| Part 3 | Feature scaling with StandardScaler |
| Part 4 | Elbow method — choosing k |
| Part 5 | Fit K-means with k = 4 |
| Part 6 | PCA visualization — clusters vs. points earned |
| Part 7 | Reflection — what the clusters mean and what they can't tell us |

---

## Skills Demonstrated

- **Python:** Pandas, NumPy, Matplotlib, scikit-learn
- **Data cleaning:** handling mixed-type columns, parsing lap times to seconds, dropping invalid rows
- **Unsupervised machine learning:** K-means clustering, elbow method, StandardScaler
- **Dimensionality reduction:** PCA for 2D cluster visualization
- **Exploratory data analysis:** histograms, scatter plots, correlation reasoning
- **Interpretation:** connecting cluster statistics back to real-world domain knowledge

---

## Files

```
f1-kmeans-2024/
├── f1_2024_kmeans.ipynb        # Main analysis notebook
├── requirements.txt
├── README.md
└── data/
    └── Formula1_2024season_raceResults.csv   # Place dataset here
```

---

*Data source: [toUpperCase78/formula1-datasets](https://github.com/toUpperCase78/formula1-datasets) · Official F1 championship results*
