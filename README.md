# Using ClinVar to Explore Uncertain and Conflicting BRCA Variant Classifications

**Author:** Peyton Courtney  
**Course:** IAN 630 - Fundamentals of Health Informatics  
**Track:** B - Pathway Systems Project  
**Institution:** University of North Carolina at Greensboro  
**Semester:** Fall 2026

## Project Overview

This project explores uncertain and conflicting germline classifications among BRCA1 & BRCA2 variant records within ClinVar, along with their associated review statuses and available classification context.

The project consists of two primary components:

1. An empirical analysis of publicly available ClinVar data using Python.
2. A proposed laboratory-to-EHR genomic reporting workflow informed by the empirical findings and HL7 FHIR Genomics Reporting standards.

The proposed workflow seeks to preserve relevant contextual information alongside genetic variant classifications in order to support more informed review by genetics professionals.

## Research Question

Among BRCA1 & BRCA2 variant records within ClinVar, how common are uncertain or conflicting germline classifications, and what review information accompanies them? How could this information be preserved when laboratory findings are communicated to an electronic health record?

## Data Source

The empirical analysis utilizes publicly available variant-level information from the National Center for Biotechnology Information (NCBI) ClinVar database.

| Dataset Attribute | Description |
|---|---|
| Source | NCBI ClinVar |
| Dataset | variant_summary.txt.gz |
| Acquisition date | November 12, 2026 |
| File size | Approximately 458.38 MB |
| Reference assembly | GRCh38 |
| Target genes | BRCA1 & BRCA2 |
| Classification scope | Germline clinical significance |
| Data sensitivity | Public variant-level reference information |

Original NCBI data source (continuously updated): https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz

SHA-256 checksum of the original dataset:

`73b550a4e241d386ac1600b27e01e62badcc5fd6276b94b9d77058b9e90801fe`

ClinVar is continuously updated. The reported findings correspond specifically to the dataset acquired on November 12, 2026. Downloading the current dataset may produce different results.

The original compressed dataset is preserved as a GitHub release asset to ensure reproducibility. Due to its file size, the dataset is excluded from regular Git version control but remains available for download.

- [Download the original ClinVar dataset](https://github.com/PQCourtney/IAN_630-ClinVar-BRCA/releases/download/v1.0-data/variant_summary.txt.gz)
- [Dataset release page](https://github.com/PQCourtney/IAN_630-ClinVar-BRCA/releases/tag/v1.0-data)

The downloaded dataset should be placed within the local `data/` directory without extracting it.

## Empirical Methodology

The empirical analysis was conducted using Python, primarily utilizing pandas and matplotlib.

The analytical process included:

1. Loading the compressed ClinVar dataset in chunks of 100,000 records.
2. Extracting records associated with BRCA1 & BRCA2.
3. Restricting the analysis to the GRCh38 reference assembly.
4. Assessing duplicate records and variant identifiers.
5. Identifying and excluding records without usable germline classifications from the primary analytical cohort.
6. Examining classification distributions and review statuses for each gene.
7. Applying three transparent, rule-based review criteria.
8. Investigating excluded records and available alternative classification information.
9. Conducting cohort validation checks and exporting analytical findings.

### Review Flag Methodology

| Review Flag | Definition |
|---|---|
| Uncertain classification | ClinicalSignificance equals "Uncertain significance", "VUS-high", or "Uncertain significance/VUS-high" |
| Conflicting classification | ClinicalSignificance or ReviewStatus indicates conflicting classifications |
| No assertion criteria provided | ReviewStatus is labeled "no assertion criteria provided" |
| At least one review flag | Boolean OR combination of the three review criteria |

The flags are intended to highlight potentially relevant classification context rather than determine pathogenicity, classification accuracy, or patient-specific clinical risk.

## Key Findings

### Analytical Cohort

| Processing Stage | Record Count |
|---|---:|
| Initial BRCA1 & BRCA2 records | 75,812 |
| GRCh38 records | 37,506 |
| Excluded records without usable germline classifications | 2,103 |
| Final classified analytical cohort | 35,403 |
| Classified BRCA1 records | 13,584 |
| Classified BRCA2 records | 21,819 |

### Classification and Review Findings

| Metric | BRCA1 | BRCA2 | Combined |
|---|---:|---:|---:|
| Classified records | 13,584 | 21,819 | 35,403 |
| Uncertain classification | 18.83% | 19.96% | 19.53% |
| Conflicting classification or review status | 21.58% | 26.44% | 24.58% |
| No assertion criteria provided | 2.82% | 1.30% | 1.88% |
| At least one review flag | 42.34% | 47.28% | 45.39% |
| Reviewed by expert panel | 25.26% | 19.20% | 21.53% |

A total of 16,068 classified records (45.39%) met at least one of the three proposed review criteria. Conflicting classifications or review statuses represented the most prevalent individual review flag.

These percentages represent distributions within the classified ClinVar analytical cohort rather than estimates of disease prevalence, patient risk, or clinical review requirements.

### Visualizations

![Germline classification distributions](outputs/classification_comparison.png)

*Figure 1. Germline classification distributions among classified BRCA1 & BRCA2 records.*

![Review flag distributions](outputs/review_flags.png)

*Figure 2. Proposed review flag distributions among classified BRCA1 & BRCA2 records.*

## Proposed Systems Design

The systems design component explores how ClinVar reference information could be incorporated into a proposed laboratory-to-EHR reporting workflow while preserving the original laboratory interpretation.

The proposed design addresses:

- Variant identification and matching.
- Preservation of classification uncertainty and conflicting interpretations.
- Review status and supporting classification context.
- Data provenance and traceability.
- HL7 FHIR R4 and Genomics Reporting interoperability standards.
- Patient privacy, autonomy, and clinical safety.
- Professional review and limitations of computational assistance.

A workflow diagram and synthetic genomic reporting example demonstrate how these information elements could be organized and communicated.

The complete systems design document is available here:

[Preserving Classification Context in Genomic Reporting](systems_design/Systems_Design.md)

The proposed workflow represents a conceptual systems design rather than an implemented or clinically validated EHR integration.

## Repository Organization

```text
IAN_630-ClinVar-BRCA/
├── ClinVar_Analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── variant_summary.txt.gz
├── outputs/
│   ├── brca1_classifications.csv
│   ├── brca2_classifications.csv
│   ├── brca1_review_status.csv
│   ├── brca2_review_status.csv
│   ├── review_flag_summary.csv
│   ├── cohort_audit.csv
│   ├── key_findings.csv
│   ├── proposed_review_queue.csv
│   ├── classification_comparison.png
│   └── review_flags.png
└── systems_design/
    └── Systems_Design.md
```

The `data/` directory and original dataset must be established locally. The virtual environment is also excluded from Git.

## Reproducibility Instructions

### 1. Clone the repository

```powershell
git clone https://github.com/PQCourtney/IAN_630-ClinVar-BRCA.git
cd IAN_630-ClinVar-BRCA
```

Repository access is required while the repository remains private.

### 2. Establish the Python environment

The analysis was developed using Python 3.12.10. The following setup instructions are intended for Windows PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The `requirements.txt` file contains the recorded Python environment dependencies, including pandas, numpy, matplotlib, and Jupyter. Some dependencies are Windows-specific.

### 3. Download and Verify the Original Dataset

Create the local data directory:

```powershell
New-Item -ItemType Directory -Force -Path data
```

Download the [original ClinVar dataset](https://github.com/PQCourtney/IAN_630-ClinVar-BRCA/releases/download/v1.0-data/variant_summary.txt.gz) preserved through GitHub Releases.

Place `variant_summary.txt.gz` inside the `data/` directory without extracting it.

Verify the dataset's integrity using:

```powershell
Get-FileHash .\data\variant_summary.txt.gz -Algorithm SHA256
```

Expected SHA-256 checksum:

`73b550a4e241d386ac1600b27e01e62badcc5fd6276b94b9d77058b9e90801fe`

Using this archived dataset ensures that the analysis can be reproduced using the same source information, regardless of subsequent ClinVar updates.

### 4. Execute the notebook

Open `ClinVar_Analysis.ipynb` in Visual Studio Code or Jupyter Notebook.

Select the Python interpreter associated with the `.venv` virtual environment, then restart the notebook kernel and execute all cells sequentially.

Alternatively, launch Jupyter Notebook using:

```powershell
python -m notebook
```

The notebook generates analytical summaries, figures, cohort validation results, and the proposed review queue within the `outputs/` directory.

The expected validation message is:

```text
All cohort and review-flag validation checks passed.
```

## Limitations and Ethical Considerations

- ClinVar records are not necessarily representative of all genetic variants or patient populations.
- Aggregated classifications do not fully represent individual submitted interpretations or condition-specific evidence.
- Records without usable germline classifications were excluded from the primary analytical cohort.
- Classification distributions and review statuses may change over time.
- The proposed review flags have not been clinically validated.
- The proposed workflow does not establish pathogenicity, diagnose patients, recommend treatments, or demonstrate improved clinical outcomes.

The empirical analysis exclusively utilized publicly available variant-level reference information. No protected health information (PHI), identifiable patient records, or private laboratory reports were utilized. Patient-specific information within the reporting example is entirely synthetic.

## Future Research

Potential extensions of this research include examining classification changes across successive ClinVar releases, investigating the relationship between submitted interpretations and classification disagreements, and applying machine learning to genomic sequence information to explore patterns associated with pathogenicity and alterations in protein structure or function.

Additional investigations into combinations of genetic variants and their interactions could provide insights beyond the analysis of individual variants in isolation.

## References

### National Center for Biotechnology Information (NCBI)

- [ClinVar Database](https://www.ncbi.nlm.nih.gov/clinvar/)
- [ClinVar Variant Summary Dataset](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz)
- [ClinVar Dataset Documentation](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/README)
- [ClinVar FTP Primer](https://www.ncbi.nlm.nih.gov/clinvar/docs/ftp_primer/)
- [ClinVar Data Model](https://www.ncbi.nlm.nih.gov/clinvar/docs/data_model/)
- [ClinVar Identifiers](https://www.ncbi.nlm.nih.gov/clinvar/docs/identifiers/)
- [ClinVar Review Status](https://www.ncbi.nlm.nih.gov/clinvar/docs/review_status/)
- [ClinVar Classification Terminology](https://www.ncbi.nlm.nih.gov/clinvar/docs/clinsig/)
- [ClinVar VariationID 55548](https://www.ncbi.nlm.nih.gov/clinvar/variation/55548/)
- [ClinVar VariationID 37388](https://www.ncbi.nlm.nih.gov/clinvar/variation/37388/)

### Health Level Seven International (HL7)

- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 FHIR Genomics Reporting Implementation Guide, Version 3.0.0 (STU3)](https://hl7.org/fhir/uv/genomics-reporting/STU3/)

## AI Disclosure

ChatGPT (OpenAI) was utilized during the development of this project to assist with project organization, functional Python programming, debugging, and documentation of the empirical analysis. It was also utilized to assist with generating the Mermaid workflow diagram, developing the synthetic reporting example, and refining the technical wording within the documentation.

The project direction, interpretation of findings, proposed ethical considerations, and future research interests were developed through my own consideration of the available information, with AI assistance used to help organize and articulate my ideas.