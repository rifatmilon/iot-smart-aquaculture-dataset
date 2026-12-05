# Reproducibility and dataset notes

1. This repository releases the dataset (`data/data.csv`) used in the study. Training scripts, notebooks, and mobile application code from the manuscript are not distributed here.
2. Field collection spanned January 1 to June 15 across 13 ponds in Bangladesh (Botanical Garden in Dhaka, Magura, and Noakhali), yielding approximately 3,553 samples. Water quality readings (`Temp`, `pH`, `TDS`, `Turbidity`, `DO`) were collected twice daily (9 to 10 AM and 5 to 6 PM), while plankton samples were collected fortnightly and quantified in the laboratory using a 25 µm plankton net and Sedgewick-Rafter counting chamber.
3. `Phytoplankton` and `Zooplankton` values were divided into 10 abundance levels according to Table 3 of the manuscript.
4. Model evaluation in the manuscript used Z-score feature scaling, grid-search hyperparameter tuning, and 5-fold cross-validation under a two-stage DO-driven workflow (`y_DO` estimated from `Temp`, `pH`, and `Turbidity`, then used with `Temp`, `pH`, `TDS`, and `Turbidity` to classify plankton levels).
