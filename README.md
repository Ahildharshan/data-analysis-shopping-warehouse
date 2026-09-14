# VelocityMart — Chaos Score & Customer Analytics

Companion code and data for the paper **"The Chaos Score: A Validated Composite Warehouse Risk
Index, with a Benchmarked Customer-Analytics Pipeline as a Secondary Application — Evidence from
the VelocityMart Retail Dataset."**

This repository provides the analysis notebooks and cleaned dataset needed to reproduce the
paper's reported tables and figures.

## Contents

| File | Description |
|---|---|
| `velocitymart_chaos_score_partI.ipynb` | **Part I.** Forensic data cleaning, the Chaos Score composite, the non-compensatory veto rule, AHP weighting, Shannon entropy weighting, Monte Carlo sensitivity analysis, exact variance decomposition, and the baseline benchmark. Reproduces Tables 2–7 and Figure 5. |
| `velocitymart_enhanced-3.ipynb` | **Part II.** Customer-analytics pipeline: EDA, regression (spend estimation), classification (high-risk customer profiling), and clustering (customer segmentation). Reproduces Tables 8–10 and Figures 6–9. |
| `velocitymart_week91_complete.csv` | Cleaned Week-91 warehouse snapshot (800 SKUs × 21–23 columns) used directly by Part I. |
| `final_slotting_plan.csv` / `slotting_current_vs_reslotted.csv` | Reslotting outputs derived from the Chaos Score ranking. |
| `dataanalystreport.twb` | Tableau workbook used for supplementary dashboard visualisation during the original Datathon submission. |
| `VelocityMart Data Forensics & Cleaning Methodology...pdf` | Original internal Datathon team report — the primary source for the forensic-cleaning methodology, cited in the paper's reference list. |

## Running the notebooks

Both notebooks are standard Jupyter notebooks (Python 3.11+). Install dependencies with:

```bash
pip install pandas numpy scipy matplotlib seaborn scikit-learn
```

**Part I** (`velocitymart_chaos_score_partI.ipynb`) looks for four raw input files
(`sku_master.csv`, `order_history.csv`, `warehouse_constraints.csv`, `picker_movement.csv`) in
the working directory. If they are not present, it automatically falls back to a clearly-labelled
**synthetic demo dataset** of the same schema, so the pipeline is still runnable end-to-end for code
review — but its output will not match the paper's reported numbers in that case. Add the real raw
files to reproduce Tables 2–7 exactly.

**Part II** (`velocitymart_enhanced-3.ipynb`) reads directly from
`velocitymart_week91_complete.csv` plus the customer/transaction/repeat-purchase tables described
in the paper's Table 1.

## Citation

If you use this code or dataset, please cite the paper (see the References section of the
manuscript for the full citation, or the corresponding author for a preprint link).

## Data availability note

The underlying VelocityMart dataset is a simulated dataset produced for the Woxsen University
DataVerse Datathon and is not production retailer data. See Section 8 (Limitations) of the paper
for the scope and validity constraints this implies.
