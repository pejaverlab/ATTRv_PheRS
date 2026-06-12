# TTR-PheRS: Phenotype Risk Score Pipeline for ATTRv

## Overview

This repository contains a pipeline to calculate a **Phenotype Risk Score (PheRS)** for hereditary transthyretin amyloidosis (ATTRv) using electronic health record (EHR) diagnosis data.

The workflow:

1. Maps ICD diagnosis codes to ATTRv-related phenotypes.
2. Builds an individual-level phenotype matrix.
3. Applies precomputed phenotype weights.
4. Calculates PheRS scores for all individuals.
5. Evaluates model performance using:

   * AUROC
   * Wilcoxon rank-sum test
   * Precision@k analysis
6. Generates a Precision@k plot.

---

## Repository Structure

```text
ATTRv_PheRS/
└── full_data_analysis/
    ├── README.md
    ├── TTR_phenotype.xlsx
    ├── dummy_dataset_2k.txt
    ├── full_data_phers_pipeline.ipynb
    └── ourphers_ttr_weights.txt
```

---

## Files Included

| File                             | Description                                                          |
| -------------------------------- | -------------------------------------------------------------------- |
| `full_data_phers_pipeline.ipynb` | Jupyter notebook containing the complete PheRS pipeline              |
| `dummy_dataset_2k.txt`          | Example diagnosis dataset demonstrating the expected input format    |
| `TTR_phenotype.xlsx`             | ICD-to-phenotype mapping file used to construct the phenotype matrix |
| `ourphers_ttr_weights.txt`       | Precomputed phenotype weights used for PheRS calculation             |
| `README.md`                      | Documentation describing the pipeline and how to use it              |

---

## Required Input Files

### 1. Diagnosis File

A patient-level diagnosis dataset containing ICD codes, encounter information, and variant status.

Example format:

| MASKED_MRN | DIAGNOSIS_CODE | DIAGNOSIS_TYPE      | ENCOUNTER_DATE | variant |
| ---------- | -------------- | ------------------- | -------------- | ------- |
| 10001      | I509           | Encounter Diagnosis | 2022-03-14     | 1       |
| 10001      | G560           | Encounter Diagnosis | 2022-05-10     | 1       |
| 10002      | I4891          | Billing Diagnosis   | 2021-01-08     | 0       |

Update the notebook to point to your diagnosis file:

```python
diagnosis_file = "your_input_file.txt"
```

---

### 2. Phenotype Mapping File

```python
pheno_file = "TTR_phenotype.xlsx"
```

This file maps ICD diagnosis codes to ATTRv-related phenotypes.

**Do not modify this file.**

Required columns:

* `ICD_CODES`
* `CATEGORY`

---

### 3. Weight File

```python
weight_file = "ourphers_ttr_weights.txt"
```

Contains the phenotype weights used to calculate PheRS scores.

**Do not modify this file.**

Required columns:

* Index column containing phenotype names
* `weight`

---

## User-Specified Parameters

Update these variables according to your diagnosis dataset:

```python
patient_id_col = "MASKED_MRN"
variant_col = "variant"
```

Within the `build_pheno_matrix()` function, modify the following arguments if needed:

```python
diagnosis_sep="\t"
diagnosis_code_col="DIAGNOSIS_CODE"
diagnosis_type_col="DIAGNOSIS_TYPE"
encounter_date_col="ENCOUNTER_DATE"
patient_id_col="MASKED_MRN"
variant_col="variant"
billing_value="Billing Diagnosis"
```

---

## Variant Status Coding

Variant status should be coded as:

| Value | Meaning |
| ----- | ------- |
| 0     | Control |
| 1     | Case    |

Only individuals with variant status 0 or 1 are included in evaluation analyses.

---

## Pipeline Workflow

### Step 1: Build the Phenotype Matrix

The notebook:

* Removes billing diagnoses.
* Maps ICD diagnosis codes to ATTRv phenotypes.
* Collapses repeated phenotype occurrences within the same encounter.
* Creates a binary phenotype matrix.
* Retains individuals even if no phenotype mapping is identified.

Example output:

| MASKED_MRN | variant | Heart Failure | Carpal Tunnel Syndrome | Neuropathy |
| ---------- | ------- | ------------- | ---------------------- | ---------- |
| 10001      | 1       | 1             | 1                      | 0          |
| 10002      | 0       | 0             | 1                      | 0          |

---

### Step 2: Calculate PheRS Scores

PheRS scores are computed using the weighted sum of phenotype features:

```
PheRS = X × W
```

where:

* **X** = binary phenotype matrix,
* **W** = phenotype weights.

Scores are generated for all individuals in the dataset.

---

### Step 3: Evaluate Performance

Performance evaluation is performed only among individuals with known variant status (0 or 1).

The notebook calculates the following metrics:

#### AUROC

Measures the ability of the PheRS to discriminate between cases and controls.

#### Wilcoxon Rank-Sum Test

Compares the distribution of PheRS scores between cases and controls.

Outputs include:

* Test statistic
* P-value

#### Precision@k

Evaluates enrichment of variant-positive individuals among the top-ranked individuals based on PheRS.

Precision is calculated across multiple values of *k*.

---

## Output Files

The notebook automatically creates a `results` directory containing:

| File                           | Description                                                              |
| ------------------------------ | ------------------------------------------------------------------------ |
| `final_pheno_matrix.csv`       | Binary phenotype matrix                                                  |
| `phers_scores_individuals.txt` | PheRS scores for all individuals                                         |
| `summary_results.txt`          | Summary of evaluation metrics, including AUROC and Wilcoxon test results |
| `precision_k.txt`              | Precision@k statistics                                                   |
| `precision_at_k.png`           | Precision@k plot                                                         |

---

## Running the Pipeline

Open the notebook:

```bash
jupyter notebook full_data_phers_pipeline.ipynb
```

Update the input file names and column labels if necessary, then run all notebook cells sequentially.

---

## Example Input Configuration

```python
diagnosis_file = "dummy_dataset_2k.txt"
pheno_file = "TTR_phenotype.xlsx"
weight_file = "ourphers_ttr_weights.txt"

patient_id_col = "MASKED_MRN"
variant_col = "variant"
```

---

## Required Python Packages

Install the required packages using:

```bash
pip install pandas numpy scipy scikit-learn matplotlib openpyxl jupyter
```

---

## Notes

* Billing diagnoses are excluded by default.
* Individuals without mapped phenotypes are retained in the final phenotype matrix.
* Missing phenotype weights are assigned a value of zero.
* The phenotype mapping and weight files should remain unchanged.
* The provided dummy dataset is intended solely to demonstrate the expected input structure.

---

## Citation

If you use this pipeline in your research, please cite the corresponding publication describing the development and validation of the TTR PheRS model.

