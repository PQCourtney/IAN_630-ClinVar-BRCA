# Preserving Classification Context in Genomic Reporting

**Presented by:** Peyton Courtney

**Course:** IAN 630 - Fundamentals of Health Informatics

**Track B - Pathway Systems Project**

## 1. Problem Statement

Genetic variant classifications provide information regarding the potential clinical significance of genetic variants within the human genome. However, the classification label alone may not adequately represent the degree of uncertainty, conflicting interpretations, or review context of each particular variant.

The empirical aspect of this project found 16,068 BRCA1 & BRCA2 records (representing 45.39% of the 35,403 records with usable germline classifications) that had been classified within ClinVar and met at least one of three proposed review criteria: uncertain classification, conflicting classification, or no assertion criteria provided.

Insights from these findings inspired the development of this proposed laboratory-to-EHR reporting workflow which better preserves relevant contextual information alongside such genetic variant classifications in order to allow for a more informed review by genetics professionals.

## 2. Background

ClinVar is a publicly available repository updated and maintained by the "National Center for Biotechnology Information" (NCBI) which aggregates submitted interpretations of genetic variants and their relationships to human health.

Although these aggregated classifications provide a practical and useful summary of the submitted interpretations, it's important not to overlook how additional available information (such as review status, assertion criteria, conflicting interpretations, and other supporting evidence) may be relevant to the interpretation of a genetic variant and its potential clinical significance.

This proposed workflow seeks to explore how this information might be incorporated into a structured genomic reporting process without replacing the original interpretations being provided by the genetic testing laboratories.

## 3. Stakeholders and Responsibilities

The proposed workflow involves multiple stakeholders who are responsible for the production, communication, management, and interpretation of submitted genomic information.

### Genetic Testing Laboratory

Each genetic testing laboratory is responsible for identifying genetic variants, gathering patient-specific testing results, and providing its own clinical interpretations based upon those findings.

### ClinVar and NCBI

ClinVar will serve as an external reference source which contains the aggregated variant classifications, review statuses, and information regarding these submitted interpretations.

### Health Informaticists

Health informaticists would be responsible for handling the integration of the reference information; this could be achieved by ensuring accurate variant matching, maintaining data provenance and fidelity, and facilitating standardized information exchange between the involved systems.

### Genetics Professionals

Genetics professionals would then be able to review the laboratory findings along with any relevant reference information and then determine whether or not an additional investigation or clinical consideration is appropriate.

### Patients

Patients are the intended beneficiaries of this workflow design as the preservation of relevant information provides for a more-informed clinical interpretation to support their care. The proposed system does not directly provide diagnoses or treatment recommendations to patients, but rather seeks to improve access to more contextually relevant information associated with their findings.

## 4. System Requirements

The proposed system requirements were informed by the findings of the empirical analysis.

| Proposed Requirement | Supporting Finding |
|---|---|
| Preserve classification uncertainty | 6,913 classified records met the uncertainty criterion |
| Communicate conflicting interpretations | 8,701 classified records met the conflict criterion |
| Preserve review-status information | 666 records had a review status of "no assertion criteria provided" |
| Support multiple review reasons | 212 records met more than one review criterion |
| Represent unavailable classifications | 2,103 GRCh38 records lacked usable germline classifications |
| Preserve references to detailed source records | VariationID 55548 demonstrated limitations of aggregated information |
| Preserve data provenance | ClinVar classifications and review statuses may change over time |
| Maintain the original laboratory interpretation | ClinVar reference classifications should supplement rather than replace patient-specific laboratory findings |

These proposed requirements are intended to aid in the preservation and communication of relevant contextual information, rather than to establish automated clinical classifications or decision-making processes.

## 5. Interoperability Standards

The proposed workflow is informed by HL7 FHIR R4 and the HL7 FHIR Genomics Reporting Implementation Guide, version 3.0.0 (STU3).

FHIR provides standardized structures for formatting and exchanging healthcare information between different information systems. The Genomics Reporting Implementation Guide provides additional specifications regarding the representation of genomic findings, any associated interpretations, and how to represent the relationships between data elements within a structured genomic report.

The proposed workflow will explore the use of `DiagnosticReport` and `Observation` resources to organize genomic findings and properly associate contextual information in order to support a more informed clinical interpretation.

An important objective is semantic interoperability; the meaning of the information needs to be preserved as it is exchanged between different systems. Transmission of the data alone is not enough.

This design represents a conceptual application of these standards and would require further development, review, and validation before being implemented into a clinical information system or workflow; it would need to conform with the FHIR Genomics Reporting Implementation Guide.

## 6. Data Sources and Data Families

The proposed workflow involves three primary data families: clinical, administrative, and secondary or research data. Clinical data would include laboratory findings and their associated interpretations, administrative data would include patient and report identifiers, and secondary or research data would consist of the publicly available ClinVar reference data. The empirical analysis exclusively utilized secondary or research data.

The proposed workflow would combine information from two primary sources: the first being patient-specific information generated by genetic testing laboratories, and the second being publicly available genomic reference information maintained within ClinVar.

An important consideration is that these two sources provide different types of information and they should remain identifiable throughout the reporting process.

### Patient-Specific Clinical Information

Patient-specific information would originate from the genetic testing labs and their associated electronic health records (EHRs). This information could include key information such as patient identifiers, specimen information, identified genetic variants, associated health conditions, and the interpretations provided by the lab.

The empirical component of this project did not utilize any patient-specific information. Any patient-specific information used to demonstrate the proposed workflow is entirely synthetic.

### Public Genomic Reference Information

The primary source of genomic reference information for this project is the ClinVar `variant_summary.txt.gz` dataset acquired on November 12, 2026. The empirical analysis focused on BRCA1 and BRCA2 records associated with the GRCh38 reference assembly and their available germline classifications.

Relevant data elements include the following:

| Data Element | Proposed Application |
|---|---|
| GeneSymbol | Identify the associated gene |
| Name | Provide a description of the genetic variant |
| VariationID | Identify and reference the ClinVar variation record |
| AlleleID | Identify the individual variant allele |
| Assembly | Establish the genomic reference assembly |
| ClinicalSignificance | Preserve the aggregated germline classification |
| ReviewStatus | Communicate information regarding the review process |
| NumberSubmitters | Provide context regarding submitted interpretations |
| LastEvaluated | Provide information regarding the recency of evaluation |
| PhenotypeList | Identify conditions associated with the ClinVar record |
| OriginSimple | Provide information regarding reported allele origin |

These reference data elements would supplement the original laboratory findings rather than serve as replacements for patient-specific clinical interpretations.

### Derived Information

Additional information would be derived from the available ClinVar data through the application of the three review criteria established within the empirical analysis. These criteria identify uncertain classifications, conflicting classifications, and records with a review status of "no assertion criteria provided."

The resulting flags would serve as indicators of potentially relevant classification context rather than as independent determinations of pathogenicity or clinical risk. Multiple flags could be associated with the same variant record.

### Data Provenance and Traceability

Preserving information regarding the origin and recency of the reference data would be an important component of the proposed workflow. Relevant provenance information could include the source database, dataset acquisition date, available record identifiers and versions, date of last evaluation, and the date on which the reference information was incorporated into the genomic report.

ClinVar also distinguishes between aggregated variation records (VCV), aggregated variation-condition records (RCV), and individual submitted interpretations (SCV). Although the empirical analysis primarily utilized summary-level variation records, access to more detailed source records could provide additional context when investigating uncertain or conflicting classifications.

The preservation of these identifiers and associated source references would support the traceability of information throughout the reporting process.

### Summary of Information Sources

| Information Type | Primary Source |
|---|---|
| Patient administrative information | Electronic health record |
| Laboratory testing information | Genetic testing laboratory |
| Genomic variant information | Genetic testing laboratory and ClinVar |
| Patient-specific clinical interpretations | Genetic testing laboratory |
| Genomic reference classifications | ClinVar |
| Derived review flags | Proposed information enrichment system |
| Data provenance and traceability information | Lab, ClinVar, and proposed information enrichment system |

These types of information would remain distinguishable throughout the proposed workflow in order to preserve their respective sources and intended applications.

## 7. Proposed Laboratory-to-EHR Workflow

The proposed workflow would begin with the identification and interpretation of a genetic variant by a genetic testing laboratory. Before the findings are communicated to the EHR, the relevant reference information from ClinVar could be associated with and linked to the identified variant as supplementary reference information.

The matching process would utilize available variant identifiers, reference genome assembly information, and variant descriptions to establish whether or not a lab finding corresponds to a particular ClinVar record.

If a reliable match cannot be established, then the original laboratory interpretation can still be retained without having it automatically associated with potentially unrelated reference data. The absence of a reliable match would also be communicated within the report.

Following successful identification of the corresponding ClinVar record, the proposed system would preserve the aggregated germline classification, review status, source information, and any applicable review flags (as determined through the empirical analysis).

The resulting information could then be organized into a structured genomic report (informed by HL7 FHIR standards) and communicated to the EHR. The original laboratory interpretation and the supplementary ClinVar classification would remain clearly distinguishable yet transparently accessible to authorized parties.

A genetics professional could then review the lab findings alongside the additional contextual information to better determine whether further investigation is appropriate within the patient's clinical context. The proposed review flags would support this clinical decision, rather than automate it or establish interpretations or classifications of pathogenicity.

```mermaid
flowchart TD
    A["Genetic Testing Laboratory"]
    B["ClinVar Reference Information"]

    A --> C["Variant Matching"]
    B --> C

    C --> D{"Reliable Match?"}

    D -->|Yes| E["Preserve Reference Classification, Review Status, Flags and Provenance"]
    D -->|No| F["Retain Laboratory Findings and Indicate Match Unavailable"]

    E --> G["FHIR-Informed Structured Genomic Report"]
    F --> G

    G --> H["Electronic Health Record"]
    H --> I["Genetics Professional Review"]
```

*Figure 1. Proposed lab-to-EHR genomic reporting workflow.*
(Mermaid diagram generated via ChatGPT)

## 8. Synthetic Genomic Reporting Example

To demonstrate the proposed workflow, a synthetic laboratory result was constructed using a publicly available BRCA1 variant identified within the empirical analysis. The patient identifier, report identifier, and laboratory interpretation are entirely fictional, while the supplementary ClinVar information originates from the dataset utilized in this project.

### Laboratory Report Information

| Data Element | Example Value |
|---|---|
| Patient identifier | SYN-001 |
| Report identifier | GEN-001 |
| Gene | BRCA1 |
| Variant | NM_007294.4(BRCA1):c.1033G>T (p.Asp345Tyr) |
| Reference assembly | GRCh38 |
| Laboratory interpretation | Uncertain significance |
| Interpretation source | Synthetic genetic testing laboratory |

### Supplementary ClinVar Information

| Data Element | Example Value |
|---|---|
| VariationID | 37388 |
| AlleleID | 45944 |
| Aggregated germline classification | Conflicting classifications of pathogenicity |
| Review status | criteria provided, conflicting classifications |
| Number of submitters | 11 |
| Last evaluated | June 5, 2026 |
| Dataset acquisition date | November 12, 2026 |
| Uncertainty flag | False |
| Conflict flag | True |
| No assertion criteria flag | False |

### Proposed Structured Reporting

The HL7 FHIR `DiagnosticReport` resource could serve as the overarching genomic report containing information regarding the patient, testing laboratory, and genetic test performed. 

Associated `Observation` resources could then separately document the identified genetic variant and the lab's clinical interpretation, while maintaining an explicit and transparent relationship between the two. Supplementary ClinVar information could also be linked to the identified variant while preserving its source and distinguishing it from the original laboratory interpretation.

In this example, the conflict flag would inform the reviewing genetics professional that conflicting classifications are present within ClinVar. This additional information could prompt further investigation of the available interpretations and supporting evidence relevant to the patient's identified genetic variant and clinical circumstances.

Importantly, the conflict flag would not indicate that the lab's interpretation is incorrect, nor would it establish the pathogenicity of the variant. The purpose of the proposed workflow is to preserve relevant reference information that could provide additional insights which may otherwise be overlooked when a classification is communicated without its associated context.

This example demonstrates a conceptual reporting structure and represents neither a clinically validated reporting system nor a fully conformant FHIR implementation.

## 9. Risks, Ethics, Privacy, and Limitations

### Variant Matching and Data Integrity

One of the most significant risks associated with the implementation of this proposed workflow would be incorrectly associating a laboratory-identified genetic variant with an unrelated ClinVar record. Depending on the classification of the incorrectly associated record, this could contribute to either a false positive or a false negative clinical interpretation; this could cause unnecessary concern or provide a false sense of reassurance to a patient.

If supplementary reference information cannot be confidently associated with an identified variant then there is little benefit in including it within the report. Providing excessive or potentially unrelated information could introduce unnecessary confusion into the clinical interpretation process. The proposed system should prioritize the accuracy and relevance of the associated information rather than the quantity of information made available.

### Changing Classifications and Data Sustainability

As additional research is conducted and supporting evidence becomes available the classification of a genetic variant may change over time. An implemented system should display the most current available reference classification while simultaneously preserving a record of previous classifications and the dates of any changes. This would allow a genetics professional to consider both the current interpretation and the historical context surrounding the variant.

Maintaining up-to-date information would involve shared responsibilities among ClinVar, submitting organizations, reporting laboratories, and the personnel responsible for maintaining their information systems. 

Significant changes in classifications could also be communicated to the appropriate genetics professionals for clinical consideration, while publicly available updates could inform further investigation by researchers.

Another consideration would be the relevance of older supporting evidence as methodologies for genetic analysis continue to develop. Future research could explore whether classifications supported by potentially outdated methodologies should be subject to periodic reevaluation. This could help identify records for which more investigation may be appropriate without automatically disregarding older evidence that remains valid.

### Privacy, Patient Autonomy, and Ethical Considerations

An important ethical consideration surrounding genetic information is that its implications may extend beyond the individual patient. The identification of certain hereditary genetic variants could also indicate an increased probability of related findings among biological family members.

I believe that patients should retain meaningful autonomy over their genetic information and its disclosure. The potential familial implications of genetic findings should be communicated to patients so that they can make more informed decisions regarding the disclosure of their information.

Patient consent should also inform which systems and parties are authorized to receive genetic information. Once an appropriate exchange has been authorized, the technical process of communicating that information could be managed by the responsible healthcare organizations, provided that the data exchange remains within the authorized scope and applicable privacy requirements and organizational protocols.

The empirical component of this project exclusively utilized publicly available variant-level information from ClinVar and did not incorporate protected health information (PHI). However, implementation within a clinical setting would require appropriate access controls, secure information exchange, and documentation of access to sensitive patient information.

### Limitations of the Empirical Analysis

Although 45.39% of the classified BRCA1 & BRCA2 records met at least one of the proposed review criteria, this percentage should not be interpreted as the proportion of patients requiring additional clinical review. The records represent genetic variants rather than individual patients. Multiple variants may be identified within a single patient's genetic analysis, while the same variant may also be present in numerous individuals.

Additionally, the presence of a pathogenic genetic variant does not necessarily guarantee the development of an associated disease. Genetic predisposition represents one component of a larger clinical picture which may involve numerous genetic, environmental, and other health-related factors.

Differences in the extent to which individual variants have been studied, the frequency of submitted interpretations, and the availability of supporting evidence may influence the classifications and review statuses represented within ClinVar. Further investigation into submission frequency, evaluation dates, and the distribution of supporting evidence could provide additional insights into these potential influences. However, such findings would not necessarily establish the prevalence of particular variants within the larger population.

The use of aggregated ClinVar records also limits the extent to which individual submitted interpretations and related evidence can be examined. The exclusion of 2,103 records without usable germline classifications limits the applicability of the reported percentages to the analytical cohort with usable germline classificaitons.

### Clinical Responsibility and Computational Assistance

The proposed workflow is intended to provide computational assistance to genetics professionals rather than assume responsibility for clinical decision-making. Clinical interpretations and recommendations should ultimately remain the responsibility of qualified healthcare professionals, while patients should retain autonomy over informed decisions regarding their own healthcare.

An excessive reliance on computational review flags could lead to premature, assumed conclusions based upon a limited portion of the available information. For example, the identification of several potentially concerning genetic variants does not establish a formal diagnosis without the consideration of other relevant findings and supporting evidence. Overconfidence in a decision based on limited information is an important clinical safety concern.

Within the proposed review workflow, records that do not meet any of the established flagging criteria could receive a lower initial review priority relative to flagged records. However, the absence of a flag does not establish that a classification is accurate, that a variant is clinically insignificant, or that additional investigation is unnecessary.

This project does not establish determinations of pathogenicity, provide diagnostic or treatment recommendations, or demonstrate improved clinical outcomes. The proposed workflow would require further development and clinical validation before its effectiveness could be established.

## 10. Conclusion and Next Steps

One of the most meaningful takeaways from the empirical analysis is the considerable amount of uncertainty and disagreement that remains surrounding the clinical significance of genetic variants. The finding that 45.39% of the classified BRCA1 & BRCA2 records met at least one of the proposed review criteria highlights the importance of considering information beyond a classification label alone. I believe that future investigations into the interactions between genetic variants could provide additional insights that may not be apparent when examining individual variants in isolation. It would also be interesting to investigate the extent to which differences in analytical methodologies, available evidence, and potential human bias contribute to conflicting interpretations.

The proposed laboratory-to-EHR workflow seeks to improve the accessibility and transparency of relevant contextual information so that genetics professionals can make more informed assessments of their patients' genetic findings. Conceptually, this reminds me of retrieval-augmented generation (RAG), in which relevant external information is retrieved to supplement an existing process. Although the proposed workflow does not utilize generative AI, both approaches recognize the potential value of retrieving pertinent reference information rather than relying exclusively on information that is already present. Ideally, similar reporting workflows could eventually be extended beyond BRCA1 & BRCA2 to encompass a broader range of clinically relevant genes.

From a bioinformatics perspective, I would be particularly interested in extending this research through the application of machine learning to genetic sequence data. Comparing variants classified as pathogenic against those classified as benign could potentially reveal sequence-level patterns associated with alterations in protein structure or function. Further investigations could also explore combinations of variants and their potential interactions, rather than exclusively examining their individual associations with disease. Such investigations would require additional genomic, structural, and functional data beyond the scope of the current analysis.

This project has provided me with a greater appreciation for the relationship between bioinformatics and health informatics, particularly regarding how genomic information is formatted, structured, communicated, and made accessible while maintaining its provenance and clinical context. It has also demonstrated the distinction between the insights gained through descriptive analytics and the additional considerations necessary before those insights can be incorporated into practical or prescriptive clinical applications. The breadth of publicly available genomic information, supported by organizations such as NCBI and standards developed by HL7, presents considerable opportunities for further research. I look forward to potentially pursuing a related capstone project that explores how computational analysis of genetic information could contribute to a better understanding of human health and disease.

## References

### National Center for Biotechnology Information (NCBI)

- ClinVar Database: https://www.ncbi.nlm.nih.gov/clinvar/
- ClinVar Variant Summary Dataset: https://ftp.ncbi.nlm.nih.gov/pub/clinvar/tab_delimited/variant_summary.txt.gz
- ClinVar FTP Primer: https://www.ncbi.nlm.nih.gov/clinvar/docs/ftp_primer/
- ClinVar Data Model: https://www.ncbi.nlm.nih.gov/clinvar/docs/data_model/
- ClinVar Identifiers: https://www.ncbi.nlm.nih.gov/clinvar/docs/identifiers/
- ClinVar Review Status: https://www.ncbi.nlm.nih.gov/clinvar/docs/review_status/
- ClinVar VariationID 55548: https://www.ncbi.nlm.nih.gov/clinvar/variation/55548/
- ClinVar VariationID 37388: https://www.ncbi.nlm.nih.gov/clinvar/variation/37388/

### Health Level Seven International (HL7)

- HL7 FHIR R4: https://hl7.org/fhir/R4/
- HL7 FHIR Genomics Reporting Implementation Guide, Version 3.0.0 (STU3): https://hl7.org/fhir/uv/genomics-reporting/STU3/

## AI Disclosure

ChatGPT (OpenAI) was utilized during the development of this project to assist with project organization, functional Python programming, debugging, and documentation of the empirical analysis. It was also utilized to assist with generating the Mermaid workflow diagram, developing the synthetic reporting example, and refining the technical wording within the documentation.

The project direction, interpretation of findings, proposed ethical considerations, and future research interests were developed through my own consideration of the available information, with AI assistance used to help organize and articulate my ideas.