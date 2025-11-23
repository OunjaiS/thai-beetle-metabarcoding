# Beetles of Thailand Metabarcoding Project

This repository contains the analysis pipeline for the "Beetles of Thailand" metabarcoding manuscript. The project involves sequence analysis, classification, machine learning verification, and statistical analysis of beetle metabarcoding data.

## Project Structure

The project is organized into the following directories:

-   **`0_raw_data/`**: Contains the raw input data (FASTA sequences and metadata CSV).
-   **`1_sequences_analysis/`**: Output directory for sequence analysis (DNA & Protein profiling).
-   **`2_asv_classification/`**: Output directory for ASV classification results.
-   **`3_ML_analysis/`**: Output directory for Machine Learning analysis and hybrid classification.
-   **`4_statictic_analysis/`**: Output directory for statistical reports and biodiversity metrics.
-   **`5_figures/`**: Output directory for generated figures used in the manuscript.
-   **`script/`**: Contains the Jupyter Notebooks for the analysis pipeline.

## Analysis Pipeline

The analysis should be run in the following order:

1.  **`script/1_MBCTH_sequences_analysis.ipynb`**
    *   **Purpose**: Performs comprehensive sequence analysis, including DNA composition metrics (GC content, entropy, etc.) and protein profiling (GRAVY, pI, stability).
    *   **Input**: `0_raw_data/MBCTH.fasta`, `0_raw_data/Metabarcoding_Machine_Learning.csv`
    *   **Output**: `1_sequences_analysis/ASV_Complete_Analysis.csv`

2.  **`script/2_MBCTH_classification_analysis.ipynb`**
    *   **Purpose**: Classifies ASVs based on global abundance, local dominance, and VSEARCH clustering. Assigns initial status (Authenticated, Candidate, Artefact, etc.).
    *   **Input**: `1_sequences_analysis/ASV_Complete_Analysis.csv`
    *   **Output**: `2_asv_classification/ASV_Sample_Classification.csv`

3.  **`script/3_MBCTH_ML_analysis.ipynb`**
    *   **Purpose**: Uses a Random Forest classifier to verify "Unverified Candidates" and refine classifications. Combines rule-based and ML-based decisions.
    *   **Input**: `2_asv_classification/ASV_Sample_Classification.csv`
    *   **Output**: `3_ML_analysis/ASV_Sample_Classification_Hybrid.csv`, `3_ML_analysis/Unique_ASV_Hybrid_Final.csv`

4.  **`script/4_MBCTH_statictic_analysis.ipynb`**
    *   **Purpose**: Generates statistical reports, validates results against morphological data, and calculates biodiversity metrics (Richness, Shannon Index).
    *   **Input**: `3_ML_analysis/ASV_Sample_Classification_Hybrid.csv`
    *   **Output**: Various CSV reports in `4_statictic_analysis/`

5.  **`script/5_MBCTH_Figures.ipynb`**
    *   **Purpose**: Generates publication-ready figures based on the statistical analysis.
    *   **Input**: Data from `3_ML_analysis/` and `4_statictic_analysis/`
    *   **Output**: Figures in `5_figures/`

## Requirements

*   Python 3.x
*   Jupyter Notebook
*   **Libraries**:
    *   `pandas`
    *   `numpy`
    *   `biopython`
    *   `scikit-learn`
    *   `matplotlib`
    *   `seaborn`
    *   `scipy`
*   **External Tools**:
    *   `vsearch` (Required for Script 2 clustering)

## Usage

1.  Ensure all requirements are installed.
2.  Place your raw data in the `0_raw_data/` directory.
3.  Run the notebooks in the numbered order (1 to 5).
4.  Check the respective output directories for results.

## Notes

*   The scripts use relative paths and assume the project root is the working directory (or that they are run from the `script/` folder with knowledge of the parent structure).
*   Large data files and backup directories are excluded from the repository via `.gitignore`.
