# Measurement Heterogeneity Across Behavioral, ERP, and Task-fMRI Measures

*Reproducible analysis accompanying the manuscript "Measurement
Heterogeneity Across Behavioral, ERP, and Task-fMRI Measures:
Implications for Multimodal Individual-Differences Research."*

  ----------------------------- --------------------------------------------------------
  **Dataset**                   OpenNeuro gradCPT (simultaneous behavioral--EEG--fMRI)
  **Dataset version**           ds006040, version 1.0.2
  **Final analytical sample**   28 participants
  **Modalities**                Behavior • EEG/ERP • task-fMRI
  **Platform**                  Python • Jupyter Notebooks
  **License**                   MIT
  ----------------------------- --------------------------------------------------------

## Overview

This repository contains the reproducible statistical workflow for a
measurement-focused secondary analysis of a repeated multimodal Go/NoGo
dataset. Behavioral, EEG, and fMRI measures were obtained from the same
participants performing the same task across three runs.

The analysis addresses three distinct but complementary questions:

1.  Are experimental effects detectable at the group level?
2.  Do the evaluated measures preserve stable between-participant
    differences across repeated runs?
3.  Do participant-level differences covary across behavioral, ERP, and
    task-fMRI measures?

Primary reliability is estimated for behavioral, EEG, and fMRI measures
using a **common restricted maximum-likelihood (REML) variance-component
framework**, with participant random intercepts and categorical run
fixed effects. The workflow estimates single-run and model-implied
three-run-average reliability and evaluates uncertainty and robustness
using 2,000 participant-level bootstrap resamples, leave-one-subject-out
analyses, and convergence/boundary diagnostics. Behavioral
absolute-agreement ICC(A,1) and ICC(A,3) are retained only as
complementary conventional estimates.

Cross-modal associations are evaluated using participant-level averages
and Spearman rank correlations with participant-level bootstrap
confidence intervals and Benjamini--Hochberg FDR correction.
Measurement-error sensitivity analyses use the harmonized model-implied
three-run-average REML reliability estimates.

## Dataset

The source dataset is the publicly available **OpenNeuro ds006040,
version 1.0.2**:

`10.18112/openneuro.ds006040.v1.0.2`

The final analytical sample comprised **28 participants**. Behavioral
data were available for all three runs (**84 participant-run
observations**). EEG and fMRI each comprised **83 usable participant-run
observations across 28 participants**, with one participant contributing
two rather than three valid runs in each modality.

The evaluated measures were:

-   **Behavior:** overall accuracy, mean Go-trial reaction time, and d′.
-   **ERP:** N2 NoGo--Go difference amplitude at Fz (200--350 ms) and P3
    NoGo--Go difference amplitude at Pz (350--600 ms).
-   **Task-fMRI:** NoGo--Go contrast-effect estimates from independently
    defined preSMA and right inferior frontal gyrus (rIFG) ROIs.

The repository begins from validated analytical inputs rather than raw
preprocessing outputs and is intended to reproduce the statistical
analyses reported in the manuscript.

## Repository Structure

``` text
multimodal-measurement-reliability/
├── notebooks/
│   ├── 01_reliability_pipeline.ipynb
│   └── 02_multimodal_results.ipynb
├── data/
│   ├── input/
│   └── output/
│       ├── tables/
│       ├── qc/
│       └── metadata/
├── figures/
├── methods_overview.md
├── results_summary.md
├── environment.yml
├── CITATION.cff
├── LICENSE
└── README.md
```

## Analytical Workflow

### 1. Reliability pipeline

`01_reliability_pipeline.ipynb` implements the harmonized reliability
analysis for behavioral, EEG, and fMRI measures using the common REML
variance-component framework. It includes:

-   single-run reliability;
-   model-implied three-run-average reliability;
-   2,000 participant-level REML bootstrap resamples;
-   leave-one-subject-out sensitivity analyses;
-   convergence and boundary diagnostics;
-   complementary behavioral ICC(A,1) and ICC(A,3).

The implementation internally rescales outcomes before REML optimization
and transforms estimated variance components back to the original units,
making reliability estimation invariant to outcome scale.

### 2. Multimodal results

`02_multimodal_results.ipynb` integrates:

-   behavioral and neural group-level analyses;
-   harmonized reliability results;
-   robustness and sensitivity analyses;
-   16 primary cross-modal Spearman correlations with bootstrap
    confidence intervals and BH-FDR correction;
-   attenuation analyses using model-implied three-run-average REML
    reliability estimates.

## Key Findings

Under the present measurement and analytical conditions:

-   the evaluated behavioral measures showed high participant-level
    reliability, with model-implied three-run-average REML estimates
    ranging from **.928 to .985**;
-   ERP reliability was positive but component-dependent: **N2 = .481**
    and **P3 = .658** for three-run averages;
-   the selected preSMA and rIFG task-fMRI ROI measures showed **no
    detectable stable between-participant variance under the common REML
    framework**;
-   at the group level, the N2 NoGo--Go effect survived correction for
    multiple comparisons, whereas the P3 and primary fMRI effects did
    not;
-   none of the **16 primary cross-modal associations** survived BH-FDR
    correction;
-   attenuation correction was meaningful for behavioral--EEG
    associations but not for associations involving the boundary-level
    fMRI reliability estimates.

These findings characterize the **evaluated measures under the present
measurement and analytical conditions** and should not be interpreted as
evidence of intrinsic reliability differences among behavioral, EEG, and
fMRI modalities. Measurement reliability constrains the interpretation
of cross-modal associations but does not by itself explain the absence
of reproducible associations.

## Repository Outputs

Generated outputs include machine-readable statistical tables,
quality-control and diagnostic outputs, metadata, and publication
figures. Outputs are generated programmatically by the notebooks.

For concise methodological and numerical summaries, see:

-   `methods_overview.md`
-   `results_summary.md`

## Getting Started

### Requirements

-   Python 3.11
-   Conda or Miniconda

Dependencies are specified in `environment.yml`.

### Installation

``` bash
git clone https://github.com/multimodal-review-project/multimodal-measurement-reliability.git
cd multimodal-measurement-reliability

conda env create -f environment.yml
conda activate multimodal-measurement-reliability
```

### Run the analyses

Execute the notebooks in this order:

1.  `01_reliability_pipeline.ipynb`
2.  `02_multimodal_results.ipynb`

## Citation and License

For citation information, see `CITATION.cff`. Licensing information is
provided in `LICENSE`.
