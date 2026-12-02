# Chemotherapy Toxicity Prediction via CT & PK Modeling

**Run specification** · Generated on December 2, 2026 by Google Hypothesis Generation. AI can be inaccurate; double check it.

---

## Research Summary

Develop a multimodal predictive modeling framework that integrates image-domain deep translation CT harmonization with pathway-restricted pharmacokinetics to predict severe chemotherapy-induced toxicities in gynecologic cancer patients receiving first-line carboplatin and paclitaxel. The framework targets NCI-CTCAE v5.0 Grade 3 or higher adverse events, specifically severe neutropenia (ANC < 1,000/uL or febrile neutropenia), severe anemia (Hb < 8.0 g/dL or transfusion indicated), severe weakness/fatigue limiting self-care activities of daily living, and severe gastrointestinal toxicities (Grade >= 3 diarrhea, nausea, vomiting). The imaging component utilizes deep translation domain adaptation to standardize multi-center abdominopelvic CT scans, preserving body composition metrics including skeletal muscle index, myosteatosis, and visceral adiposity. The pharmacokinetic component incorporates mechanistic clearance pathway constraints, focusing on paclitaxel disposition mediated by CYP2C8, CYP3A4, and ABCB1, as well as carboplatin elimination governed by glomerular filtration rate and Calvert clearance dynamics. The predictive model must achieve a benchmark of at least 95% sensitivity for identifying patients at risk of Grade 3 or higher toxicities.

## Focus Areas

### Deep Translation Architectures for CT Protocol and Scanner Normalization

Exploration of deep generative models and cycle-consistent domain translation architectures designed to harmonize multi-vendor, multi-slice abdominopelvic CT scans into standardized reference distributions. This encompasses learning transformations across variable slice thicknesses, reconstruction kernels, and tube voltages while preserving quantitative radiomic features and anatomical body composition boundaries, such as skeletal muscle area, attenuation, and visceral adipose tissue compartments.

### Biologically Constrained Pharmacokinetic Clearance and Disposition Networks

Investigation of mechanistic pathway-restricted mathematical and machine learning modeling frameworks encoding specific metabolic and transport routes. This includes defining representations for non-linear hepatic metabolism via CYP2C8 and CYP3A4, cellular transport and biliary clearance via ABCB1, and physiological renal clearance kinetics tailored to dynamic carboplatin and paclitaxel exposure profiles in systemic circulation.

### Asymmetric Cost-Sensitive Multimodal Fusion for Clinical Risk Stratification

Examination of multimodal data fusion paradigms that couple standardized quantitative imaging features with pathway-restricted pharmacokinetic profiles and baseline clinical covariates. This area investigates loss functions, cost-sensitive learning strategies, and probabilistic calibration techniques designed to optimize decision thresholds specifically for high-sensitivity capture (>= 95%) of imbalanced severe toxicity endpoints while controlling false-positive rates.

## Preferences

- Deep translation models for CT harmonization should incorporate cycle-consistency and structural similarity constraints to ensure anatomical fidelity and prevent artificial deformation of skeletal muscle or adipose tissue boundaries.
- Quantitative CT body composition metrics should focus on standardized axial slices at the third lumbar vertebra (L3), deriving skeletal muscle index (SMI), mean muscle attenuation, and visceral-to-subcutaneous adipose tissue ratios.
- Pharmacokinetic feature extraction should prioritize mechanistic modeling (such as semi-mechanistic or physiologically based pharmacokinetic representations) to estimate individual drug exposure metrics (e.g., paclitaxel and carboplatin AUC and clearance) rather than unconstrained black-box feature mapping.
- Pharmacogenomic and clearance features should be restricted to clinically characterized functional variants in CYP2C8, CYP3A4, and ABCB1, integrated with renal function estimates (eGFR) derived from standardized serum creatinine or cystatin C.
- Multimodal integration should utilize cost-sensitive loss formulations and post-hoc threshold calibration designed to meet the pass/fail criterion of at least 95% sensitivity for Grade 3 or higher toxicities while penalizing excessive false positives.
- Evaluation and validation should employ leave-one-center-out or independent multi-cohort cross-validation to verify scanner-invariance and transportability across distinct clinical sites.

