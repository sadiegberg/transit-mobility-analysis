# When Public Transit Exists but Isn't Used
## Identifying Hidden Mobility Gaps in Austin, TX

> *"A city can build a bus stop on every corner. That doesn't mean anyone will use it."*

---

## Project Overview

This project investigates a nuanced problem in urban transit: **neighborhoods that technically have transit access, yet residents behave as if it doesn't exist.**

Most cities measure transit success by ridership counts, on-time performance, and route coverage. This analysis goes further — asking what behavioral and structural factors predict whether people *actually choose* transit when it's available, and who bears the cost when service falls short.

**Tools:** Python · GTFS · Scikit-learn · Pandas · Matplotlib
**Data:** Capital Metro GTFS (Austin, TX) via Texas Open Data Portal
**Methods:** Cluster Analysis (K-Means) · Gradient Boosting · Feature Engineering · Equity Analysis

---

## The Core Question

> Can we identify neighborhoods where transit access appears adequate on paper,
> but behavioral indicators suggest residents are being underserved?

---

## Data Sources

| Dataset | Source | Purpose |
|---------|--------|---------|
| Capital Metro GTFS | Texas Open Data Portal | Routes, stops, schedules, frequencies |
| Demographic proxies | ACS 5-Year Estimates (simulated) | Income, car ownership, poverty rates |
| Ridership simulation | Based on GTFS frequency patterns | Adoption behavior proxy |

---

## Key Metrics Engineered

**Transit Friction Score** — composite of delay, transfer complexity, and walking distance
**Transit Access Score** — composite of stop density and service frequency
**Adoption Gap** — difference between model-predicted ridership and actual ridership

---

## Key Findings

### Top Underperforming Austin Corridors

| Corridor | Adoption Gap | Friction Score | Median Income | % Car-Free |
|----------|-------------|----------------|---------------|------------|
| Pack Saddle Pass | 85.3 | 50.3 (highest) | $77k | 22% |
| Pleasant Valley | 74.3 | 30.1 | $37k | 27% |
| 6th Street | 73.9 | 44.0 | $74k | 22% |
| Kramer | 64.8 | 29.0 | $86k | 35% |
| Northeast | 45.8 | 25.9 | $51k | 34% |

### Neighborhood Clusters

| Cluster | Profile | Key Signal |
|---------|---------|------------|
| A: Busy but Struggling | High access, high friction | Service exists but is hard to use |
| B: Hidden Problem | Low access, highest friction | Worst-served, least visible |
| C: Working Well | Mid access, low friction | Healthy adoption |
| D: Underserved Potential | Mid access, 40% car-free | Highest transit dependency, mid service |

### Predictive Model
- **R² = 0.898** — model explains 90% of variance in ridership
- **MAE = 25.8 boardings/stop**
- Top predictors: friction score, access score, % car-free households

---

## Ethical Layer

### Efficiency vs. Equity
Cities often cut low-ridership routes to optimize spending. But if low ridership is *caused* by poor service quality — high friction, unreliable schedules, excessive transfers — then cutting service punishes the populations cities claim to serve.

**Pleasant Valley** illustrates this: low income ($37k), 27% car-free, strong infrastructure — yet severely under-adopting. A ridership-only metric would flag this as a route to cut. A friction-informed metric would flag it as a community being failed.

### The Measurement Problem

> *"Cities optimize for what they measure. If they measure route coverage, they build routes. If they measured rider experience, they'd build something different."*

Standard ridership metrics make certain riders invisible:
- **Low-income workers** — friction discourages use; never shows in coverage maps
- **Car-free households** — when service is unreliable, they have no alternative
- **Night-shift workers** — off-peak routes underserved and underreported

---

## Strategic Recommendations

1. **Adopt a Transit Friction Index** alongside coverage metrics
2. **Flag adoption gap corridors** — predicted > actual by >15% signals early intervention
3. **Equity-weight route optimization** — weight by pct_no_vehicle x friction_score
4. **Treat 311 complaints as a signal** — leading indicator for service failure

---

## Repository Structure

```
transit-mobility-analysis/
├── notebook.ipynb
├── data/gtfs/
├── figures/
└── README.md
```

---

*Built as a portfolio project demonstrating behavioral analysis, urban equity research, and product strategy thinking applied to public transit data.*