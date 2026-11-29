# Mini-Project #1: From Data Generation to Scientific Analysis

Neuroscience Data Analysis with Python, 2026.

**Students:** Yaheli Avraham (213409626), Omer Afik (213813280)

## Contents

```
MiniProject_1/
├── README.md                    this file
├── requirements.txt             Python dependencies
├── Q1_neural_spikes.ipynb       Q1: simulation and analysis of regular / irregular / bursting neurons
├── Q2_laptop_analysis.ipynb     Q2: exploratory data analysis of the laptop price dataset
├── AI_USAGE.md                  documentation of AI assistance and how we verified it
├── .gitignore                   files that git should not track
├── data/
│   └── laptop_price_dataset.csv the dataset for Q2 (UTF-8)
└── figures/                     all figures, created again every time the notebooks run
```

## How to run

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook                   # then open each notebook and choose Kernel -> Restart & Run All
```

Or run both notebooks from the command line:

```bash
jupyter nbconvert --to notebook --execute --inplace Q1_neural_spikes.ipynb
jupyter nbconvert --to notebook --execute --inplace Q2_laptop_analysis.ipynb
```

Run the notebooks from the main project folder, because the paths are relative (`data/`, `figures/`).
Both notebooks run from start to finish in a new environment. We tested them on Python 3.14 (Windows), and they
were also tested on Python 3.13 with pandas 2.2 and 3.0.

**Reproducibility.** Q1 uses one fixed seed (`MASTER_SEED = 2026`), so every run gives exactly the same spike trains,
figures and numbers. Q2 has no random steps.

## Summary

### Q1: Neural spike patterns
* We built three neurons by drawing the intervals between spikes (ISIs) and adding them up. All three fire at the
  same mean rate (20 Hz): **regular** (Gamma-distributed ISIs, CV ≈ 0.05), **irregular** (Poisson process with a 2 ms
  refractory period, CV ≈ 1) and **bursting** (bursts of about 4 spikes about 5 ms apart, with pauses of about 185 ms).
* The mean rate alone cannot tell the neurons apart. The ISI distribution can: its shape on a log axis, the CV and
  the fraction of ISIs shorter than 10 ms.
* Six checks compare the simulations with values we know from theory: valid and ordered spike times, a regular
  neuron that is really regular, a KS test against the planned distribution, CV vs. 1/√shape, the number of spikes
  per burst, and edge cases (zero rate, very short recordings, longer recordings, impossible parameters, same seed).
* The checks found three problems that we fixed: one in the bursting model (bursts were sometimes split in two) and
  two in the checks themselves (a KS test design that was biased by the short recording, and a threshold that was too
  strict at higher firing rates). See `AI_USAGE.md`.
* Over 200 repeated simulations, the CV and the fraction of short ISIs stay stable and do not overlap between the
  three neurons. A simple rule based only on these observed statistics classified 100% of new simulations correctly,
  also at 5 Hz and 40 Hz.

### Q2: Laptop market
* Data audit: no missing values and no exact duplicates; 24 pairs of laptops (48 rows) are identical except for
  the price (kept). Operating-system names were combined (9 → 7 categories). `Memory` was split into
  `Storage type` and storage sizes, and the result was checked against all 39 original values.
* Price is right-skewed (median 989 €). RAM is strongly related to price (Spearman ρ = 0.76). Each doubling of RAM goes
  with about +90% in price, but only about +42% when the other characteristics, the laptop type and the operating
  system are fixed. This is an association, not proof that RAM causes the price.
* SSD laptops cost 1.3–1.6 times more than HDD laptops with the same RAM. A large part of the price differences
  between operating systems reflects the type of laptop (budget or business).
* Outliers were found with two definitions (Tukey's rule on price, and prices that are unusual for the specs). We did
  not remove any laptop, and the conclusions are the same with or without the outliers. One laptop (Asus G701VO at
  1,279 €, less than half its usual price) may be a data error and should be checked with the data source.
