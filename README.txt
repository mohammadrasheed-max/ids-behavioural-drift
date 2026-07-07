========================================================================
BEHAVIOURAL INSTABILITY IN ANOMALY-BASED IDS UNDER CONCEPT DRIFT
Reproducibility Package
========================================================================

Open in Colab:
https://colab.research.google.com/github/USERNAME/ids-behavioural-drift/blob/main/R1_Experiments_v2_OriginalPipeline.ipynb


Reproducibility package for the paper:

  "Behavioral Instability in Anomaly-Based Intrusion Detection Systems
   under Concept Drift: From Blindness to Sensitivity Inflation"
  M. M. Rasheed and M. M. Alobaedy
  International Journal of Advanced Technology and Engineering
  Exploration (IJATEE), 2026.

This repository contains a single self-contained notebook that
reproduces every table and figure in the paper - the main temporal-
evaluation experiments and all robustness analyses, plus the three
additional analyses added during peer review (statistical significance,
score-distribution analysis, and scalability profiling).


------------------------------------------------------------------------
WHAT THE CODE DOES
------------------------------------------------------------------------

A unified pipeline evaluates three anomaly detectors - Isolation Forest
(IF), Gaussian Mixture Model (GMM), and an Autoencoder (AE) - on three
benchmark datasets (CIC-IoT-2023, Edge-IIoTset, UNSW-NB15) under
controlled concept drift. Each dataset is split into 20 temporal
segments; models are trained on early benign traffic with a fixed 99th-
percentile threshold, and behaviour is tracked over time using Recall,
FPR, and a temporal Discrimination Score (Recall - FPR, equivalent to
Youden's J). The study characterises three recurring failure modes:
immediate blindness, sensitivity inflation, and drift-resistant
detection.


------------------------------------------------------------------------
REQUIREMENTS
------------------------------------------------------------------------

- Google Colab (recommended) or Python 3.10+
- A Kaggle account with an API token (kaggle.json) to download the
  public datasets
- Libraries installed automatically by the first cells: scikit-learn,
  tensorflow, pandas, numpy, scipy, matplotlib, pyarrow


------------------------------------------------------------------------
HOW TO RUN
------------------------------------------------------------------------

1. Open R1_Experiments_v2_OriginalPipeline.ipynb in Google Colab
   (use the Colab link above).

2. Upload your kaggle.json when the first cell requests it
   (Kaggle -> Account -> Create New API Token). The token is used only
   to download the public datasets and is NOT stored in the notebook.

3. Run the cells in order. Approximate total runtime: 40-60 minutes on
   a standard Colab CPU runtime.

4. The final cell packages all outputs - CSV tables, 300-DPI figures,
   and a consolidated ALL_RESULTS.docx - into r1_outputs.zip.

Cell groups:
   Cells 0-4    Setup, Kaggle authentication, helpers, data pipeline
   Cells 5-8    Main experiments: temporal evaluation, alpha=0 baseline,
                five-seed replication, Autoencoder
   Cells 11-18  Peer-review additions - E1 significance (Wilcoxon +
                Cliff's delta), E2 score distributions, E3 scalability
   Cells 20-25  Robustness: segment-count, threshold, drift types,
                imputation, feature correlation, hyperparameters,
                Autoencoder architecture
   Cells 27-29  Consolidated results document and export


------------------------------------------------------------------------
NOTEBOOK -> PAPER MAP
------------------------------------------------------------------------

   Produces                          Paper item
   -------------------------------   ----------------------------------
   Temporal evaluation (cells 5-7)   Tables 2-8, Figures 1-5, 8, 10
   Autoencoder (cell 8)              Table 13
   E1 (cell 14)                      Table 14 - statistical significance
   E2 (cell 16)                      Table 15 + Figure 11 - score dist.
   E3 (cell 18)                      Table 16 + Figure 12 - scalability
   Segment-count (cell 21)           Figure 6
   Threshold (cell 22)               Figure 7
   Drift types (cell 23)             Table 9 + Figure 9
   Preprocessing (cell 24)           Table 10
   Hyperparameters (cell 25)         Table 11


------------------------------------------------------------------------
REPRODUCIBILITY NOTES
------------------------------------------------------------------------

- All random seeds are fixed: {42, 123, 456, 789, 2024}.

- Isolation Forest and GMM are deterministic given a seed; results
  match the values reported in the paper.

- Autoencoder results may differ in the third decimal place across runs
  owing to TensorFlow nondeterminism; this is documented in the paper
  (note to Table 13).

- Every figure is generated programmatically with matplotlib from the
  logged results. NO figure or number in this work is produced by any
  generative-AI tool - the code here allows every value to be
  regenerated and verified independently.


------------------------------------------------------------------------
DATASETS
------------------------------------------------------------------------

The three datasets are publicly available from their original sources:

   CIC-IoT-2023   Canadian Institute for Cybersecurity
   Edge-IIoTset   Ferrag et al., IEEE Access, 2022
   UNSW-NB15      Australian Centre for Cyber Security

The notebook downloads them via the Kaggle API and applies stratified
sampling and temporal ordering identical to the paper.


------------------------------------------------------------------------
CITATION
------------------------------------------------------------------------

@article{rasheed2026behavioural,
  title   = {Behavioral Instability in Anomaly-Based Intrusion
             Detection Systems under Concept Drift: From Blindness to
             Sensitivity Inflation},
  author  = {Rasheed, Mohammad M. and Alobaedy, Mustafa Muwafak},
  journal = {International Journal of Advanced Technology and
             Engineering Exploration (IJATEE)},
  year    = {2026}
}


------------------------------------------------------------------------
CONTACT
------------------------------------------------------------------------

Mohammad M. Rasheed
University of Information Technology and Communications, Baghdad, Iraq
mohammad.rasheed@uoitc.edu.iq


------------------------------------------------------------------------
LICENSE
------------------------------------------------------------------------

Released under the MIT License. See the LICENSE file for details.
