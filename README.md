# Thai Beetle Metabarcoding Pipeline

Reproducible sequence analysis, Amplicon Sequence Variant (**ASV**) classification, machine-learning verification, and biodiversity statistical pipeline for the **Coleoptera of Thailand** metabarcoding inventory.

**Author:** Sarawut Ounjai, PhD ([ORCID: 0000-0002-9961-8825](https://orcid.org/0000-0002-9961-8825))

---

## Repository Structure

All pipeline scripts, inputs, and analysis outputs are organized under `Metabarcoding/`:

```text
thai-beetle-metabarcoding/
├── CITATION.cff
├── LICENSE
├── README.md
└── Metabarcoding/
    ├── 0_raw_data/               # Raw FASTA sequences and specimen/sample metadata CSV
    ├── 1_sequences_analysis/     # Sequence composition & translated protein profiling outputs
    ├── 2_asv_classification/     # Rule-based & VSEARCH clustering ASV status assignments
    ├── 3_ML_analysis/            # Random Forest verification & hybrid ASV classification tables
    ├── 4_statictic_analysis/     # Statistical summaries, morphological validation & diversity metrics
    ├── 5_figures/                # Publication-ready manuscript figures
    └── script/                   # Numbered Jupyter Notebooks (1–5) executing the full workflow
```

---

## Analysis Pipeline

Execute the notebooks inside `Metabarcoding/script/` in numbered order:

1. **`Metabarcoding/script/1_MBCTH_sequences_analysis.ipynb`**
   - **Purpose:** Comprehensive DNA composition profiling (GC content, positional entropy) and translated mitochondrial protein profiling (GRAVY, pI, instability metrics).
   - **Inputs:** `Metabarcoding/0_raw_data/MBCTH.fasta`, `Metabarcoding/0_raw_data/Metabarcoding_Machine_Learning.csv`
   - **Output:** `Metabarcoding/1_sequences_analysis/ASV_Complete_Analysis.csv`

2. **`Metabarcoding/script/2_MBCTH_classification_analysis.ipynb`**
   - **Purpose:** Initial ASV status classification (Authenticated, Candidate, Artefact) combining global read abundance, local sample dominance, and `VSEARCH` clustering.
   - **Input:** `Metabarcoding/1_sequences_analysis/ASV_Complete_Analysis.csv`
   - **Output:** `Metabarcoding/2_asv_classification/ASV_Sample_Classification.csv`

3. **`Metabarcoding/script/3_MBCTH_ML_analysis.ipynb`**
   - **Purpose:** Supervised Random Forest verification of unverified candidate ASVs, combining rule-based biological gates with ML probability calibration.
   - **Input:** `Metabarcoding/2_asv_classification/ASV_Sample_Classification.csv`
   - **Outputs:** `Metabarcoding/3_ML_analysis/ASV_Sample_Classification_Hybrid.csv`, `Metabarcoding/3_ML_analysis/Unique_ASV_Hybrid_Final.csv`

4. **`Metabarcoding/script/4_MBCTH_statictic_analysis.ipynb`**
   - **Purpose:** Statistical validation against morphological voucher records and biodiversity estimation (species richness, Shannon diversity, site/trap comparisons).
   - **Input:** `Metabarcoding/3_ML_analysis/ASV_Sample_Classification_Hybrid.csv`
   - **Outputs:** Summary CSV reports in `Metabarcoding/4_statictic_analysis/`

5. **`Metabarcoding/script/5_MBCTH_Figures.ipynb`**
   - **Purpose:** Reproduces publication-ready figures from `3_ML_analysis/` and `4_statictic_analysis/`.
   - **Outputs:** Figures in `Metabarcoding/5_figures/`

---

## Requirements

- **Python** ≥ 3.10 & **Jupyter Notebook**
- **Python Packages:** `pandas`, `numpy`, `biopython`, `scikit-learn`, `scipy`, `matplotlib`, `seaborn`
- **External CLI Tool:** `vsearch` (required for clustering in Notebook 2)

---

## Citation

If you use this pipeline or derived analyses, please cite:

> Ounjai, S., Liu, H., Tanasarnpaiboon, S., Buddhachat, K., Phumthum, M., & Vogler, A. P. (2026). *A DNA-based inventory of Coleoptera in Thailand using a phylogenetic framework for biodiversity assessment*. Manuscript submitted to *Insect Systematics and Diversity*.

---

## License

Released under the [MIT License](LICENSE).
