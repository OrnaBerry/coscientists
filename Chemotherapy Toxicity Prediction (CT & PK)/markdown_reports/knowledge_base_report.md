# Chemotherapy Toxicity Prediction via CT & PK Modeling

**Knowledge Base** · Generated on December 2, 2026 by Google Hypothesis Generation. AI can be inaccurate; double check it.

**Sources analyzed:** 1924

## NCI-CTCAE v5.0 Classification and Grading Criteria for Severe Toxicities

The National Cancer Institute Common Terminology Criteria for Adverse Events (CTCAE) provides a descriptive terminology and severity grading scale for reporting adverse events (AEs) resulting from cancer treatments and clinical procedures [1]. Terms are grouped into MedDRA Primary System Organ Classes (SOCs), where each specific term represents a MedDRA Lowest Level Term (LLT) [1]. An adverse event is defined as any unfavorable and unintended sign, symptom, disease, or abnormal laboratory finding temporally associated with medical treatment, regardless of whether it is considered causally related [1].

The general CTCAE grading architecture establishes five distinct severity levels:
* Grade 1: Mild severity; asymptomatic or mild clinical presentations; diagnostic observations only; intervention not indicated [1].
* Grade 2: Moderate severity; minimal, local, or noninvasive interventions indicated; limits age-appropriate instrumental activities of daily living (ADL), which include preparing meals, shopping for groceries or clothes, using telephone communications, and managing financial affairs [1].
* Grade 3: Severe or medically significant toxicity that is disabling, limits self-care ADL, or requires hospitalization or prolongation of existing hospitalization, though not immediately life-threatening [1]. Self-care ADLs encompass bathing, dressing and undressing, feeding oneself, using the toilet, taking prescribed medications, and maintaining a non-bedridden state [1].
* Grade 4: Life-threatening consequences necessitating urgent intervention [1].
* Grade 5: Death directly related to the adverse event [1].

A semicolon within an adverse event description designates an alternative criterion ("or") for grading assignment [1].

### Hematologic Toxicity Grading Criteria

* **Neutrophil Count Decreased (Absolute Neutrophil Count, ANC):** Grade 1 is defined as ANC < lower limit of normal (LLN) to 1,500/µL; Grade 2 is 1,000 to 1,500/µL; Grade 3 is 500 to 1,000/µL; and Grade 4 is < 500/µL [2]. An absolute neutrophil count below 1,000/µL corresponds to Grade 3 or greater neutropenia [3].
* **Febrile Neutropenia:** Classified under Blood and Lymphatic System Disorders, Grade 3 febrile neutropenia is defined as an ANC < 1,000/µL with a single temperature > 38.3 °C (100.4 °F) or a sustained temperature ≥ 38.0 °C (100.0 °F) for more than 1 hour [2]. Grade 4 requires life-threatening consequences with urgent intervention indicated, and Grade 5 denotes death [2].
* **Hemoglobin Decreased / Anemia:** Grade 1 corresponds to < LLN to 10.0 g/dL (< LLN to 6.2 mmol/L; < LLN to 100 g/L); Grade 2 is < 10.0 to 8.0 g/dL (< 6.2 to 4.9 mmol/L; < 100 to 80 g/L); Grade 3 is < 8.0 to 6.5 g/dL (< 4.9 to 4.0 mmol/L; < 80 to 65 g/L), or transfusion indicated [4]. Grade 4 indicates life-threatening consequences with urgent intervention indicated, and Grade 5 denotes death [4].
* **Platelet Count Decreased:** Grade 1 corresponds to < LLN to 75,000/µL; Grade 2 is 50,000 to 75,000/µL; Grade 3 is 25,000 to 50,000/µL; and Grade 4 is < 25,000/µL [2].

### Fatigue and Gastrointestinal Toxicity Grading Criteria

* **Fatigue / Asthenia:** Cataloged under General Disorders and Administration Site Conditions, Grade 1 fatigue is relieved by rest [5]. Grade 2 fatigue is not relieved by rest and limits instrumental ADLs [5]. Grade 3 represents severe fatigue not relieved by rest, limiting self-care ADLs [5]. Neither Grade 4 nor Grade 5 is applicable for fatigue [5].
* **Diarrhea:** Grade 1 is an increase of < 4 stools per day over baseline or mild increase in ostomy output compared to baseline [5]. Grade 2 is an increase of 4 to 6 stools per day over baseline or moderate increase in ostomy output [5]. Grade 3 is defined as an increase of ≥ 7 stools per day over baseline, incontinence, severe increase in ostomy output compared to baseline, limiting self-care ADLs, or hospitalization indicated [5]. Grade 4 indicates life-threatening consequences with urgent intervention indicated, and Grade 5 is death [5].
* **Nausea:** Grade 1 is loss of appetite without alteration in eating habits [5]. Grade 2 is oral intake decreased without significant weight loss, dehydration, or malnutrition [5]. Grade 3 represents inadequate oral caloric or fluid intake where tube feeding, total parenteral nutrition (TPN), or hospitalization is indicated [5]. Grades 4 and 5 are not applicable for nausea [5].
* **Vomiting:** Grade 1 consists of 1 to 2 episodes (separated by 5 minutes) in 24 hours [5]. Grade 2 is 3 to 5 episodes in 24 hours [5]. Grade 3 is defined as ≥ 6 episodes in 24 hours, or where tube feeding, TPN, or hospitalization is indicated [5]. Grade 4 indicates life-threatening consequences with urgent intervention indicated, and Grade 5 is death [5].

---

---

## Clinical Incidence, Kinetics, and Risk Factors for Severe Toxicities

### Severe Neutropenia and Febrile Neutropenia Incidence

In advanced gynecologic cancer treated with carboplatin and paclitaxel:
* In a prospective cohort of 150 gynecologic cancer patients across 793 evaluable cycles, severe neutropenia during nadir periods occurred in 366 cycles (46.2% per cycle) and 111 patients (74.0% per patient) [6]. Febrile neutropenia was observed in 4.7% of patients [6]. Spontaneous hematologic recovery occurred in 80.2% of patients with severe neutropenia without additional treatment, and G-CSF was administered in 2.9% of cycles [6].
* Across 224 cycles in 63 patients treated with paclitaxel (175 mg/m²) and carboplatin (AUC 5) for epithelial gynecologic cancers, Grade 3/4 neutropenia occurred in 37.1% of cycles and 41.3% of patients, with febrile neutropenia observed in 4.8% of patients [7]. Grade 3/4 leukopenia occurred in 8.6% of cycles and 12.6% of patients [7].
* In 323 patients across 441 courses, carboplatin/paclitaxel doublet therapy (198 courses) produced Grade 3 neutropenia in 23% and Grade 4 neutropenia in 6% of courses based on lowest nadirs, alongside a single neutropenia-related death [8]. In comparison, single-agent carboplatin (178 courses) yielded Grade 3 neutropenia in 5% and Grade 4 in < 1% of courses [8]. Intensified combinations produced higher rates: carboplatin/docetaxel yielded 17% Grade 3 and 73% Grade 4 neutropenia; carboplatin/paclitaxel/irinotecan yielded 39% Grade 3 and 61% Grade 4 neutropenia [8].
* In 31 ovarian cancer patients aged ≥ 80 years or with performance status ≥ 3 receiving weekly paclitaxel (60 mg/m²) and carboplatin (AUC 2) on days 1, 8, and 15 of a 28-day cycle, Grade 3/4 neutropenia occurred in 18 patients (58%) [9].
* In 49 patients receiving dose-dense weekly neoadjuvant carboplatin and paclitaxel for stage IB1–IIB cervical cancer, Grade 3–4 neutropenia occurred in 16% of patients, with no febrile neutropenia reported [10].
* In the Phase 3 RUBY Part 1 trial for advanced endometrial carcinoma, the carboplatin and paclitaxel control arm demonstrated decreased white blood cell counts in 58% of patients (11% Grade 3 or 4) [11].

### Severe Anemia and Transfusion Kinetics

Baseline or on-treatment anemia spans 26% to 85% in ovarian cancer cohorts and 67% to 82% in cervical and uterine cancer cohorts [12]. Unlike transient neutropenic nadirs, chemotherapy-induced anemia exhibits cumulative kinetics over successive cycles due to the longer lifespan of mature erythrocytes and progressive suppression of bone marrow erythropoiesis [13,14]:
* In epithelial gynecologic cancer cohorts, Grade 3 anemia was reported in 5.2% of cycles and 9.5% of patients [7].
* In 50 combination chemotherapy patients, any-grade anemia developed in 50%, with Grade ≥ 3 anemia requiring red blood cell transfusion or erythropoiesis-stimulating agents occurring in 8% [15].
* In the Phase 3 RUBY Part 1 trial, decreased hemoglobin occurred in 83% of endometrial cancer patients receiving carboplatin-paclitaxel alone (16% Grade 3 or 4) [11].
* In dose-dense curative chemotherapy regimens, 100% of patients developed treatment-emergent anemia despite baseline presence in only 46.5%; Grade 3 anemia developed in 34.5%, and packed red blood cell transfusions were required in 37.9% [16]. Nearly 25% of patients experienced chemotherapy cycle delays directly attributable to anemia [16]. Multivariable risk factors predisposing to transfusion necessity included a steeper drop in hemoglobin levels across the first two cycles (OR = 1.65, p = 0.02), low-grade tumor biology (OR = 2.48, p = 0.03), and concurrent Grade 3 or 4 thrombocytopenia (OR = 4.35, p = 0.034) [16].
* Platinum-based regimens correlate significantly with restrictive transfusion triggers (OR = 233.33; 95% CI: 33.12–5054.45; p < 0.001) and increased transfused packed red blood cell units (OR = 1.55; 95% CI: 1.18–2.15; p = 0.004) [17].
* Preexisting cardiovascular disease significantly associates with higher red blood cell transfusion frequency (OR = 1.31, p = 0.002) and restrictive transfusion requirements (OR = 2.05, p = 0.009) [17].
* Non-hematologic vascular complications, including diffuse hemorrhagic gastropathy without inflammatory changes, have been reported to cause severe anemia, melena, repeated packed red blood cell transfusions, and premature cessation of therapy [18].

### Severe Fatigue and Gastrointestinal Manifestations

Cancer-related fatigue occurs in 80% to 100% of cancer patients undergoing chemotherapeutic protocols [12,19]. Putative biologic hypotheses governing its progression include systemic pro-inflammatory cytokine elevations, serotonergic central neurotransmission dysregulation, vagal-afferent activation from visceral distress signals, anemia-induced reductions in systemic oxygen delivery, and impairments in skeletal muscle bioenergetics and ATP production [20].
* In GOG-0218, the carboplatin plus paclitaxel with placebo control arm (CP + PBO → PBO) demonstrated an all-grade fatigue incidence of 73% and muscular weakness in 9% [21]. In the concurrent bevacizumab arm (CP + Avastin → PBO), fatigue was 72% and muscular weakness 13% [21]. In the concurrent and maintenance bevacizumab arm (CP + Avastin → Avastin), fatigue was 80% and muscular weakness was 15% [21].
* Physical functioning subscores and fatigue symptom domains of the EORTC QLQ-C30 showed steep declines after two treatment cycles; global health scores dropped from a baseline of 65.2 ± 12.0 to 52.8 ± 14.5 (mean difference -12.4, p < 0.001), and patients experiencing Grade ≥ 3 adverse events had larger overall quality-of-life declines (-18.1 vs. -9.1, p = 0.01) [15].
* In GOG-0218, all-grade nausea was reported in 51% and all-grade diarrhea in 34% of patients in the carboplatin-paclitaxel control arm [21]. In the concurrent and maintenance bevacizumab arm, nausea occurred in 58% and diarrhea in 38% [21].
* In prospective cohorts, all-grade nausea and vomiting occurred in 60%, while Grade ≥ 3 severe vomiting and dehydration occurred in 10% [15].
* In the RUBY Part 1 trial, nausea, constipation, diarrhea, and vomiting occurred in ≥ 20% of patients receiving carboplatin and paclitaxel, with Grade ≥ 3 diarrhea leading to discontinuation in 0.8% of patients [11].

### Landmark Phase 3 Registration Trials in Ovarian Cancer

| Trial / Study | Treatment Regimen | Cohort Size | Grade ≥ 3 Neutropenia | Febrile Neutropenia | Grade ≥ 3 Anemia | Grade ≥ 3 Fatigue | Key Outcomes / Toxicities | Reference |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **GOG-0158** | Carboplatin (AUC 7.5) + Paclitaxel (175 mg/m² over 3h) vs. Cisplatin (75 mg/m²) + Paclitaxel (135 mg/m² over 24h) | 792 eligible patients | Grade 4 leukopenia lower in carboplatin arm | Not detailed separately | Not detailed separately | Non-hematologic lower than cisplatin | Median PFS: 20.7 vs. 19.4 mos; OS: 57.4 vs. 48.7 mos (RR death = 0.84) | [22] |
| **AGO-OVAR 3** | Carboplatin (AUC 5) + Paclitaxel (175 mg/m² over 3h; TC) vs. Cisplatin + Paclitaxel (PT) | 798 randomized patients | Hematologic toxicity higher in TC arm | Low incidence | Not detailed separately | Superior global QoL in TC arm (mean 65.25 vs. 51.97) | Median PFS: 17.2 mos (TC) vs. 19.1 mos (PT); Median OS: 43.3 mos (TC) vs. 44.1 mos (PT) | [23] |
| **GOG-0218** | Carboplatin (AUC 6) + Paclitaxel (175 mg/m²) + Placebo | Advanced ovarian cancer cohort | High myelosuppression | Uncommon | Managed per protocol | All-grade fatigue: 73%; muscular weakness: 9% | All-grade nausea: 51%; all-grade diarrhea: 34% | [21] |
| **Descriptive Gynecologic Cohort** | Carboplatin (AUC 5) + Paclitaxel (175 mg/m²) | 63 patients (224 cycles) | 41.3% of pts (37.1% of cycles) | 4.8% of pts | 9.5% of pts (5.2% of cycles) | Low non-hematologic reporting | Grade 3 thrombocytopenia in 9.6% of pts; Grade 3/4 leukopenia in 12.6% of pts | [7] |
| **Prospective Nadir Cohort** | Carboplatin + Paclitaxel | 150 patients (793 cycles) | 74.0% of pts (46.2% of cycles) | 4.7% of pts | Not reported | Not reported | 80.2% recovered spontaneously without G-CSF; G-CSF used in 2.9% of cycles | [6] |

### Comparison with Dose-Dense Weekly Regimens

* **JGOG 3016:** Randomized 637 stage II–IV ovarian cancer patients to conventional 3-weekly paclitaxel (180 mg/m²) plus carboplatin (AUC 6) versus dose-dense weekly paclitaxel (80 mg/m² on days 1, 8, 15) plus 3-weekly carboplatin (AUC 6) [24,25]. Dose-dense paclitaxel achieved longer median PFS (28.0 vs. 17.2 months; 28.2 vs. 17.5 months at 6.4-year follow-up) and prolonged OS [24].
* **ICON8:** Evaluated 1,566 women randomized 1:1:1 to: Group 1 (3-weekly carboplatin AUC 5/6 + 3-weekly paclitaxel 175 mg/m²); Group 2 (3-weekly carboplatin AUC 5/6 + weekly paclitaxel 80 mg/m²); or Group 3 (weekly carboplatin AUC 2 + weekly paclitaxel 80 mg/m²) [26]. Six planned cycles were completed by 72% in Group 1, 60% in Group 2, and 63% in Group 3 [26]. Neither weekly regimen improved PFS or OS compared to the 3-weekly schedule, while quality-of-life scores favored the 3-weekly arm during the first 9 months [27,28].
* **GOG-0262:** Evaluated 692 patients receiving carboplatin (AUC 6) with 3-weekly paclitaxel (175 mg/m²) or weekly paclitaxel (80 mg/m²), stratified by concurrent bevacizumab (received by 84%) [29]. Weekly paclitaxel did not prolong PFS in the overall population (14.7 vs. 14.0 months; HR = 0.89, 95% CI: 0.74–1.06, p = 0.18) [29]. In patients not receiving bevacizumab (16%), weekly paclitaxel prolonged PFS (14.2 vs. 10.3 months; HR = 0.62, 95% CI: 0.40–0.95, p = 0.03) [29].
* **Meta-Analysis:** A systematic review and meta-analysis of four randomized trials comprising 3,699 ovarian cancer patients demonstrated that dose-dense schedules significantly elevated severe hematologic toxicities relative to conventional 3-weekly regimens: severe anemia risk increased (OR = 1.924, 95% CI: 1.548–2.391, p < 0.001) and severe neutropenia risk increased (OR = 2.372, 95% CI: 1.674–3.361, p < 0.001) [30]. Overall toxicity was higher in Asian cohorts receiving dose-dense treatment (OR = 1.28, 95% CI: 0.877–1.858, p = 0.202) compared to non-Asian cohorts (OR = 1.02, 95% CI: 0.737–1.396, p = 0.929) [30].

### Chronological Kinetics and Biomarkers of Toxicity

Following cytotoxic administration, bone marrow suppression reaches its nadir between 7 and 14 days (typically 10 to 14 days) post-infusion, requiring 2 to 3 weeks for recovery prior to the next cycle [3,19,31].
* **Baseline Counts:** A baseline white blood cell count < 7,000 cells/µL is a significant predictor of severe nadir neutropenia, while a baseline absolute neutrophil count < 5,000 cells/µL independently predicts febrile neutropenia [6]. A baseline neutrophil count cutoff of 2,795 cells/µL represents an independent risk factor for treatment delay or interruption during carboplatin-paclitaxel therapy [32]. Postmenopausal status is an independent clinical risk factor for severe nadir neutropenia (p < 0.05) [6].
* **Day 8 Post-Treatment Dynamic Subsets:** In 242 gynecologic cancer patients receiving carboplatin and paclitaxel, Day 8 absolute monocyte and lymphocyte counts dropped significantly prior to scheduled Day 21 dosing and predicted cycle delay due to prolonged myelosuppression [32]. Decision-tree modeling identified cutoffs of Day 8 monocytes < 51/µL and Day 8 lymphocytes < 994/µL [32]. Incorporating Day 8 metrics with pre-treatment values increased the receiver operating characteristic area under the curve from 0.73 to 0.82 (p = 0.011) [32]. The depth of absolute monocyte count (AMC) nadirs precedes absolute neutrophil count (ANC) nadirs ($r = 0.5000$, $p < 0.0001$) [33].
* **Systemic Inflammatory and Nutritional Indices:** Low baseline Prognostic Nutritional Index (PNI ≤ 34.10) significantly correlated with elevated rates of overall and severe hematologic toxicity, treatment delays, and dose reductions (adjusted OR = 4.69, p < 0.001) [34,35]. Elevated Systemic Immune-Inflammation Index (SII) served as an independent predictor of severe Grade 3/4 chemotherapy toxicities (adjusted OR = 8.56, p < 0.001) [34]. Elevated baseline Neutrophil-to-Lymphocyte Ratio (NLR; 4.09 ± 1.64 vs. 3.02 ± 1.28, p < 0.001) independently predicted early progression (OR = 1.62, p = 0.002) in refractory cervical cancer [36]. Low CALLY index (serum CRP, albumin, lymphocyte count) associated with inferior overall survival (pooled HR = 1.973, p < 0.001) [37]. Baseline serum albumin < 4.0 g/dL along with sarcopenia/cachexia predicted severe treatment toxicity and compromised survival [38].
* **Tumor and Genetic Markers:** Pre-treatment CA125 elevations (median 82.7 vs. 14.2 U/mL, p = 0.02) correlate with early discontinuation [39]. In patients receiving post-platinum therapy, *BRCA* mutations were associated with a higher incidence of Grade ≥ 2 adverse events compared to *BRCA* wild-type patients (62.5% vs. 18.8%; adjusted OR = 8.66, 95% CI: 1.67–44.81) [40]. Serum neurofilament light chain (NfL) and glial fibrillary acidic protein (GFAP) rise in response to taxane exposure and correlate with severe peripheral neuropathy [41,42].

---

---

## Pharmacokinetics and Dosing Dynamics of Carboplatin

### Physicochemical Properties and Disposition Parameters

Carboplatin (cis-diammine[1,1-cyclobutanedicarboxylato]platinum; $\text{C}_6\text{H}_{12}\text{N}_2\text{O}_4\text{Pt}$, MW 371.25) is an inorganic platinum coordination compound [43,44]. The central platinum atom is surrounded in a single plane by two ammonia groups and a cyclobutanedicarboxylate chelate ring [43]. This ring confers increased chemical stability and slower intracellular aquation and hydrolysis rates relative to cisplatin [43,45]. Despite this kinetic disparity, carboplatin produces identical cytotoxic interstrand and intrastrand DNA cross-links and adducts at equitoxic concentrations [43,46]. Aluminum reacts with carboplatin, causing precipitate formation and loss of potency; administration sets containing aluminum components must not be used [47].

Following a 30-minute intravenous infusion of 300 to 500 mg/m², plasma concentrations of intact carboplatin and ultrafilterable platinum decline in a biphasic pattern described by an open two-compartment model [45,48]:
* Initial distribution half-life ($\alpha$): 1.1 to 2.0 hours [44,45].
* Elimination half-life ($\beta$): 2.6 to 5.9 hours in patients with creatinine clearance $\ge 60\text{ mL/min}$ [44,45].
* Total body clearance of carboplatin: 4.4 L/hour [44,45].
* Apparent volume of distribution ($V_d$) of carboplatin: 16 L [44,45].
* Apparent $V_d$ of ultrafilterable platinum: $17 \pm 2\text{ L}/1.73\text{ m}^2$, which correlates directly with extracellular fluid volume [43,48].
* Mean residence time: 3.5 hours [44,45].

Intact parent carboplatin exhibits negligible plasma protein binding during the initial 4 hours (24% to 29% bound) [43,49]. Over time, platinum derived from carboplatin binds irreversibly to plasma proteins, reaching 85% to 89% binding at 24 hours, with a terminal half-life of $5.8 \pm 1.6\text{ days}$ [43,49]. Platinum clearance from erythrocytes exhibits a half-life of 12 days [43].

Renal excretion via glomerular filtration is the primary clearance pathway [43]. In patients with creatinine clearance $\ge 60\text{ mL/min}$, 50% to 60% of the dose is excreted in urine within 6 hours, 65% within 12 hours, and 71% within 24 hours [43,50]. Only 3% to 5% is excreted between 24 and 96 hours [50]. Approximately 32% of the dose is excreted as intact parent compound, and all platinum detected in urine during the first 24 hours is intact carboplatin [44,49]. Systemic clearance of ultrafilterable carboplatin is defined by:
$$\text{Clearance (mL/min)} = \text{GFR} + 25$$
where 25 mL/min represents the constant non-renal clearance [51,52].

### The Calvert Formula and Glomerular Filtration Rate Assessment

To standardize systemic exposure to free ultrafilterable platinum, Calvert et al. derived the dosing equation [53]:
$$\text{Total Dose (mg)} = \text{Target AUC (mg/mL}\cdot\text{min)} \times [\text{GFR (mL/min)} + 25]$$
The Calvert formula calculates an absolute milligram dose rather than a dose normalized to body surface area ($\text{mg/m}^2$) [54,55].

In advanced epithelial ovarian, fallopian tube, or primary peritoneal carcinoma, standard first-line chemotherapy consists of paclitaxel 175 mg/m² followed by carboplatin AUC 5 or 6 every 21 days for 6 cycles [56,57]. Carboplatin is infused in 250 to 500 mL of 5% glucose [57]. Target AUCs exceeding 6 to 7 mg/mL·min increase severe hematologic toxicity without conferring added oncologic efficacy [58,59]. When isotope-measured GFR (e.g., $^{51}\text{Cr}$-EDTA) is utilized, dosing is often targeted at AUC 5, whereas Cockcroft-Gault-derived GFR is dosed at AUC 6 [56,57]. In patients with poor performance status ($\text{PS} \ge 3$) or aged $\ge 80$ years, weekly carboplatin is targeted at AUC 2 on days 1, 8, and 15 of a 28-day cycle [9]. Baseline parameters require ANC $\ge 1,000/\mu\text{L}$ to $1,500/\mu\text{L}$, platelets $\ge 100,000/\mu\text{L}$, creatinine clearance > 30 mL/min, total bilirubin $\le 3 \times\text{ULN}$, and transaminases $\le 5 \times\text{ULN}$ [56,60].

Direct measurement of GFR using exogenous filtration markers ($^{51}\text{Cr}$-EDTA, $^{99\text{m}}\text{Tc}$-DTPA, or urinary iothalamate) represents the reference standard [61,62]. When estimated creatinine clearance (CrCl) derived from the Cockcroft-Gault (CG) formula is substituted for GFR:
$$\text{CrCl}_{\text{male}} = \frac{(140 - \text{Age}) \times \text{Weight (kg)}}{72 \times S_{\text{cr}}\text{ (mg/dL)}} \quad (\times 0.85 \text{ for females})$$
discrepancies arise [63]:
* Across 1,200 solid tumor patients evaluated against $^{51}\text{Cr}$-EDTA clearance, Cockcroft-Gault exhibited a negative bias of $-8.1\text{ mL/min}/1.73\text{ m}^2$ (95% CI: $-9.4$ to $-6.9$) and an inaccuracy rate ($1 - P_{30}$, proportion deviating > 30% from measured GFR) of 24.9% (95% CI: 22.4%–27.3%) [62,64]. Standard creatinine-based CKD-EPI ($\text{eGFR}_{\text{cr}}$) demonstrated an inaccuracy rate of 19.1% (95% CI: 16.8%–21.2%) [62,64].
* Standardized enzymatic assays and IDMS yield lower baseline serum creatinine than older kinetic Jaffé methods, overestimating carboplatin clearance with a mean prediction error (MPE) $\pm\text{ SE}$ of $24.9\% \pm 4.9\%$ and an RMSE of 36.1% [65]. Adding $+0.2\text{ mg/dL}$ to enzymatic serum creatinine eliminated this bias, reducing MPE to $2.9\% \pm 3.4\%$ and RMSE to 24.7% [65].
* The Modification of Diet in Renal Disease (MDRD) and CKD-EPI equations output GFR normalized to body surface area ($\text{mL/min}/1.73\text{ m}^2$) and must be mathematically de-indexed prior to dose calculation [66,67]:
$$\text{Absolute eGFR (mL/min)} = \text{eGFR } (\text{mL/min}/1.73\text{ m}^2) \times \frac{\text{BSA (m}^2)}{1.73}$$
Failing to de-index overcalculates doses in small-body-size patients and undercalculates doses in large-body-size patients [61,68].
* Regulatory labeling and NCCN guidelines recommend capping estimated GFR at 125 mL/min, establishing a maximum carboplatin dose [69,70]:
$$\text{Maximum Dose (mg)} = \text{Target AUC} \times (125 + 25) = \text{Target AUC} \times 150$$
Conversely, the ADDIKD guidelines explicitly advise against capping kidney function at 125 mL/min [71,72].
* Cystatin C is an endogenous 13-kDa protein produced at a constant rate by nucleated cells, undergoing glomerular filtration and proximal tubular degradation without tubular secretion, independent of muscle mass and dietary protein intake [73,74,75]. In 1,200 solid tumor patients, combined creatinine-cystatin C ($\text{eGFR}_{\text{cr-cys}}$) yielded a bias of $-2.0\text{ mL/min}/1.73\text{ m}^2$ (95% CI: $-2.6$ to $-1.1$) and an inaccuracy ($1 - P_{30}$) of 7.8% (95% CI: 6.3%–9.4%) [62,64]. Relying exclusively on $\text{eGFR}_{\text{cr}}$ produces a 10% to 20% carboplatin overdose in cancer patients; utilizing $\text{eGFR}_{\text{cr-cys}}$ reduces the rate of overdosing by 3- to 4-fold [76,77].

---

---

## Pharmacokinetics and Disposition Dynamics of Paclitaxel

### Physicochemical Characteristics and Cremophor EL Micellar Entrapment

Paclitaxel ($\text{C}_{47}\text{H}_{51}\text{NO}_{14}$, MW 853.9 g/mol) is a lipophilic, water-insoluble taxane diterpene (aqueous solubility 0.7 to 2 $\mu\text{g/mL}$) [78,79]. Following a 3-hour infusion of 175 mg/m², plasma disappearance follows a triphasic or biphasic profile with a terminal half-life of 9.9 hours (ranging from 3.0 to 52.7 hours across monotherapy schedules) and total body clearance of 12.0 to 12.4 $\text{L/h/m}^2$ [78,80]. Peak plasma concentration ($C_{\max}$) averages 5.1 $\mu\text{mol/L}$, and duration above 0.05 $\mu\text{mol/L}$ ($T_{C>0.05\,\mu\text{mol/L}}$) averages 23.8 hours [80]. Steady-state volume of distribution spans 198 to 688 $\text{L/m}^2$ (or 67 $\text{L/m}^2$ for 1- to 6-hour infusions) [78,81]. Serum protein binding averages 89% (range 88%–98%) [78,81]. Paclitaxel does not cross the blood-brain barrier [81].

Conventional formulations (Taxol) utilize a vehicle composed of 50:50 (v/v) polyoxyethylated castor oil (Cremophor EL [CrEL]) and dehydrated ethanol USP, supplying approximately 12 mL of CrEL per m² dose (527 mg CrEL and 49.7% v/v dehydrated alcohol per mL) [82,83]. CrEL causes hypersensitivity reactions, leaches plasticizers from PVC bags, and alters systemic disposition [84,85]. 

Above its critical micellar concentration (~0.01%), CrEL forms spherical polar micelles that entrap paclitaxel in their hydrophobic cores [86,87]. The binding affinity of paclitaxel decreases in the order: CrEL > plasma > human serum albumin [87]. Micellar entrapment produces:
* **Erythrocyte Partitioning:** Peak CrEL concentrations (0.50%) reduce the whole blood-to-plasma concentration ratio of paclitaxel from 1.07 ± 0.004 to 0.690 ± 0.005 (p < 0.05) by preventing cellular uptake into red blood cells [87].
* **Free Drug Fraction ($f_u$):** Unbound paclitaxel fraction ranges from 0.036 to 0.079 across 135 to 225 mg/m² doses, fluctuating inversely with CrEL concentrations [88].
* **Pseudo-Non-Linearity:** Micellar sequestration restricts the free fraction accessible for peripheral tissue uptake, hepatic metabolism, and biliary elimination, confining drug to the central compartment [86,89]. This produces supralinear increases in total $C_{\max}$ and AUC alongside apparent decreases in clearance at higher doses [78,89]. Escalating a 3-hour infusion from 135 to 175 mg/m² (a 30% dose increment) results in an 80% increase in $C_{\max}$ (3.3 to 5.9 $\mu\text{M}$) and a 75% increase in AUC (10.4 to 18.0 $\mu\text{M}\cdot\text{h}$) [87].
* **Vehicle-Free Formulations:** In nab-paclitaxel (CrEL-free colloidal suspension with human albumin), unbound fraction is significantly higher ($0.063 \pm 0.021$ vs. $0.024 \pm 0.009$, p < 0.001) than solvent-based paclitaxel, yielding higher systemic clearance and tissue distribution into dorsal root ganglia [90,91]. Albumin-bound paclitaxel is not bioequivalent to, nor interchangeable with, solvent-based paclitaxel on a milligram-per-milligram basis [60,92].

### Hepatic Uptake, Biotransformation, and Canalicular Efflux

Paclitaxel enters hepatocytes via active uptake across the sinusoidal membrane mediated by organic anion transporting polypeptide 1B3 (OATP1B3 / *SLCO1B3*), with an affinity constant ($K_m$) of 6.79 $\mu\text{M}$ [93]. OATP1B1 does not mediate significant uptake [93]. Transport is inhibited 74.4% by Cremophor EL (p < 0.0001) [93].

Paclitaxel is eliminated predominantly via hepatic biotransformation and biliary excretion: 71% of a dose is eliminated in feces (5% as unchanged drug) and 14% in urine (1% to 13% as unchanged drug) [81]:
* **$6\alpha$-Hydroxypaclitaxel ($6\alpha$-OH-P):** Formed via CYP2C8, accounting for 67% to 85% of primary metabolism [81,94]. In cDNA-expressed CYP2C8, apparent $K_m$ and $V_{\max}$ are $5.4 \pm 1.0\ \mu\text{M}$ and $30 \pm 1.5\ \text{nmol/min/nmol P450}$ [95]. In human liver microsomes (HLMs), apparent $K_m$ is $4.0 \pm 1.0\ \mu\text{M}$ and $V_{\max}$ is $0.87 \pm 0.06\ \text{nmol/min/mg protein}$ [95].
* **$3^\prime$-$p$-Hydroxypaclitaxel ($3^\prime$-$p$-OH-P):** Formed via CYP3A4, accounting for 15% to 37% of primary metabolism [95,96].
* **$6\alpha,3^\prime$-$p$-Dihydroxypaclitaxel:** Inactive secondary dihydroxylated metabolite formed when $6\alpha$-OH-P is metabolized by CYP3A4, or when $3^\prime$-$p$-OH-P is metabolized by CYP2C8 [94,96].
* **Biliary Canalicular Efflux:** Unchanged paclitaxel and metabolites are actively secreted into bile via ATP-binding cassette sub-family B member 1 (ABCB1 / P-glycoprotein / MDR1) and MRP2 (ABCC2) [97,98].

### Pharmacogenomics of Paclitaxel Metabolism and Transport

* **CYP2C8 Variants:** *CYP2C8\*3* (c.416G>A / c.1196A>G, p.Arg139Lys / p.Lys399Arg) is associated with increased paclitaxel-induced neurotoxicity (HR = 1.72; 95% CI: 1.05–2.82; p = 0.032), whereas CYP2C8 Haplotype C is protective (HR = 0.55; 95% CI: 0.34–0.89; p = 0.014) [99]. In ovarian cancer patients receiving carboplatin and paclitaxel, *CYP2C8\*3* heterozygotes displayed lower paclitaxel clearance when stratified by *ABCB1* genotype [100]. In 150 breast cancer patients, *CYP2C8* rs10509681 ($T>C$) correlated significantly (p < 0.05) with neutropenia, oral mucositis, and peripheral neuropathy [101]. Conversely, in non-oncologic probe substrates, *CYP2C8\*3* carriers exhibited a 42% decrease in cinitapride AUC and a 45% decrease in repaglinide AUC, consistent with an increased-metabolism phenotype [102,103]. In 340 patients from ECOG-ACRIN E5103, CYP2C8 metabolizer status showed no statistically significant association with Grade 3–4 taxane-induced peripheral neuropathy [104,105].
* **CYP3A4/5 and Cytochrome P450 Oxidoreductase (POR):** *CYP3A4\*22* (rs35599367) causes alternative splicing that reduces mRNA and protein expression [106,107]. Meta-analysis identified no statistically significant association between *CYP3A4\*22* and severe peripheral neuropathy [108]. In ECOG-ACRIN E5103, rare deleterious germline variants in *POR* (minor allele frequency ≤ 3%) were significantly associated with Grade 3–4 peripheral neuropathy ($p = 1.8 \times 10^{-6}$) [104,105]. *CYP3A5\*3* was associated with reduced neurotoxicity risk in a Spanish cohort (HR = 0.51, p = 0.012) [99], but showed no significant association with unbound paclitaxel clearance in other cohorts [109].
* **ABCB1 and ABCC2:** Heterozygosity for *ABCB1* 2677G>T/A (rs2032582) was associated with higher systemic paclitaxel clearance [100]. In 97 cancer patients, *ABCB1* 3435C>T (rs1045642) exhibited no significant correlation with unbound paclitaxel clearance, total clearance, or distribution volumes [109]. In Japanese pancreatic cancer patients receiving nab-paclitaxel, *ABCC2* -24C>T was associated with peripheral neuropathy onset at a lower median cumulative dose (540 mg vs 720 mg, p = 0.0188) [110]. In ovarian cancer, *GSTP1* c.313A>G significantly reduced the risk of anemia (OR = 0.17, p = 0.01) and thrombocytopenia (OR = 0.27, p < 0.01) [111].

---

---

## Pharmacokinetic-Pharmacodynamic Modeling and Polychemotherapy Dynamics

### Exposure-Toxicity Relationships

Paclitaxel binds to the $\beta$-tubulin subunit on the luminal surface of microtubules, stabilizing the polymer against depolymerization and arresting mitosis at the metaphase-anaphase transition [112,113]. Systemic exposure governs acute toxicities:
* **Neutropenia and Threshold Models:** Total plasma paclitaxel duration above 0.05 $\mu\text{mol/L}$ ($T_{C>0.05}$) is the primary empirical predictor of neutropenic depth [80,89]. Patients with severe (WHO grade 3–4) neutropenia had significantly longer mean $T_{C>0.05}$ than those with mild toxicity (74.1 h vs. 50.3 h, p = 0.01) [114]. Individualized PK-guided dosing targeting $T_{C>0.05}$ significantly reduced severe Grade $\ge 2$ peripheral neuropathy (22% vs. 38%, p = 0.001) while maintaining comparable Grade 4 neutropenia (16% vs. 19%) [115]. In advanced ovarian cancer, patients with $T_{C>0.05} \ge 61.4\text{ hours}$ had prolonged time-to-disease-progression compared to those with $T_{C>0.05} < 61.4\text{ hours}$ (89.0 vs. 61.9 weeks, p = 0.05) [114].
* **Peripheral Neuropathy:** Unbound paclitaxel fraction ($f_u$) strongly correlates with clinical neurotoxicity (p < 0.001) [116]. In standard 3-weekly regimens, Grade 3 sensory neuropathy requires holding treatment until resolution to Grade $\le 1$ or 2, followed by mandatory cycle-to-cycle dose de-escalation [3,117].
* **Gastrointestinal Toxicity:** Patients developing Grade $\ge 3$ toxicities (including diarrhea, nausea, and vomiting) exhibited significantly higher AUC ($2231 \pm 1405$ vs. $1011 \pm 830\ \text{ng/mL}\cdot\text{h}$, p < 0.0001) and elevated $C_{\max}$ ($218 \pm 178$ vs. $119 \pm 77\ \text{ng/mL}$, p < 0.0001) compared to those without severe events [118].

### Semi-Mechanistic Friberg Transit-Compartment Model

Chemotherapy-induced myelosuppression is modeled via semi-mechanistic transit compartment frameworks coupling systemic drug exposure to bone marrow precursor dynamics [114,119,120]:
1. Proliferating bone marrow precursor pool ($P$ or $A_1$):
$$\frac{dA_1}{dt} = k_{\text{prol}} \cdot A_1 \cdot (1 - E_{\text{drug}}) \cdot \left(\frac{\text{Circ}_0}{\text{Circ}}\right)^\gamma - k_{\text{tr}} \cdot A_1$$
where drug effect $E_{\text{drug}}$ acts as a linear ($\text{Slope} \cdot C(t)$) or $E_{\max}$ killing function [120,121,122].
2. Sequential transit maturation compartments ($A_2, A_3, A_4$):
$$\frac{dA_2}{dt} = k_{\text{tr}} \cdot A_1 - k_{\text{tr}} \cdot A_2, \quad \frac{dA_3}{dt} = k_{\text{tr}} \cdot A_2 - k_{\text{tr}} \cdot A_3, \quad \frac{dA_4}{dt} = k_{\text{tr}} \cdot A_3 - k_{\text{tr}} \cdot A_4$$
where mean transit time ($\text{MTT}$) dictates the transfer rate: $k_{\text{tr}} = (n + 1) / \text{MTT} = 4 / \text{MTT}$ for $n=3$ transit stages [121,122].
3. Circulating mature effector cells ($\text{Circ}$):
$$\frac{d\text{Circ}}{dt} = k_{\text{tr}} \cdot A_4 - k_{\text{circ}} \cdot \text{Circ}$$
where $k_{\text{prol}} = k_{\text{circ}} = k_{\text{tr}}$ at steady state, and $\gamma$ governs regulatory amplification via endogenous growth factor feedback [119,122].

Mean transit time dictates the temporal lag until the peripheral cell count nadir occurs, typically 14 to 21 days following carboplatin infusion [114,123]. While the threshold model best describes total plasma concentrations, no statistical difference exists between linear AUC, threshold, or sigmoidal $E_{\max}$ models when modeling unbound paclitaxel concentrations directly [89].

### Paclitaxel-Carboplatin Interactions and the Platelet-Sparing Effect

* **Sequence Kinetics:** Paclitaxel is infused prior to carboplatin (e.g., paclitaxel over 3 hours followed by carboplatin over 30 to 60 minutes) [57,124]. Sequencing paclitaxel before the platinum compound optimizes intracellular accumulation and platinum-DNA adduct formation [124]. Carboplatin pretreatment interferes with paclitaxel-induced I$\kappa$B$\alpha$ degradation, Bcl-2 phosphorylation, mitotic arrest, and apoptotic signaling [125,126]. In contrast, cisplatin administered prior to paclitaxel reduces paclitaxel clearance by 25% to 33%, worsening myelosuppression [127,128].
* **The Platelet-Sparing Effect:** When carboplatin is combined with paclitaxel, the depth and incidence of thrombocytopenia are significantly less severe than predicted by single-agent carboplatin sigmoidal $E_{\max}$ models [127,129]. Human megakaryocyte colony-forming units (CFU-Meg) exhibit greater intrinsic resistance to paclitaxel-carboplatin combinations than granulocyte-macrophage progenitors (CFU-GM) or erythroid burst-forming units (BFU-E) [130]. Co-incubation with the P-gp inhibitor verapamil selectively sensitizes CFU-Meg to paclitaxel-carboplatin toxicity, demonstrating that functional P-glycoprotein efflux protects megakaryocytic progenitors from taxane damage [130]. Administering paclitaxel prior to carboplatin modulates cell cycle kinetics, preserving megakaryocyte reserve [129,131]. Platelet nadirs are governed by carboplatin AUC and $C_{\max}$ ($p < 10^{-4}$), whereas paclitaxel exposure metrics do not predict thrombocytopenia [114].

---

---

## CT-Derived Body Composition and Chemotherapy Toxicity

### Body Composition Biomarkers at the L3 Vertebral Level

Axial CT slices at the third lumbar vertebra (L3) delineate whole-body tissue compartments [132,133]:
* **Skeletal Muscle Area (SMA) and Index (SMI):** Sum of voxels within -29 to +150 HU across all trunk muscles (psoas, erector spinae, quadratus lumborum, transversus abdominis, internal oblique, external oblique, rectus abdominis) normalized to height squared ($\text{cm}^2/\text{m}^2$) [134,135,136]. Published sarcopenia cutoffs in gynecologic oncology include $\text{SMI} < 38.7\text{ cm}^2/\text{m}^2$ [132], $< 39.0\text{ cm}^2/\text{m}^2$ [137], and $< 41.0\text{ cm}^2/\text{m}^2$ for BMI < 25 kg/m² [138,139]. Reference values in healthy young adults aged 18 to 45 years show a mean SMI of $42.4\text{ cm}^2/\text{m}^2$ for women, yielding a T-score cutoff of -2 at $27.5\text{ cm}^2/\text{m}^2$ [140].
* **Skeletal Muscle Density (SMD) / Muscle Attenuation:** Mean HU within delineated muscle area [135]. Lower attenuation indicates lipid infiltration (myosteatosis), defined as $< 41\text{ HU}$ for $\text{BMI} < 25\text{ kg/m}^2$ and $< 33\text{ HU}$ for $\text{BMI} \ge 25\text{ kg/m}^2$ [138,139]. Reference female young-adult SMD is $43.6\text{ HU}$ [140]. Skeletal muscle gauge (SMG) is calculated as $\text{SMI} \times \text{SMD}$ [141].
* **Adipose Depots:** Delineated between -190 and -30 HU to quantify Visceral Adipose Tissue (VAT), Subcutaneous Adipose Tissue (SAT), Intermuscular Adipose Tissue (IMAT), Visceral Adipose Tissue Index (VATI), and Visceral-to-Subcutaneous Fat Ratio (VSR = VAT/SAT) [142,143,144,145].
* **Baseline Prevalence in Gynecologic Cancers:** Baseline CT-assessed sarcopenia occurs in 11% to 64% of epithelial ovarian cancers [146], 33.3% to 51.8% of cervical cancers [146], and 33.6% to 50% of endometrial cancers [146].

### Biological and Pharmacokinetic Impact of Muscle Wasting

* **Glomerular Filtration Overestimation:** Serum creatinine is an endogenous breakdown product of skeletal muscle creatine phosphate turnover [147,148]. Sarcopenic patients possess depressed endogenous creatinine turnover, resulting in low baseline serum creatinine concentrations despite impaired true glomerular filtration [147,149]. Substituting low serum creatinine into the Cockcroft-Gault formula produces a median overestimation bias of $-14.4\text{ mL/min}/1.73\text{ m}^2$ [147,150]. When incorporated into the Calvert formula, this overestimation leads directly to calculated carboplatin overdosing and elevated systemic exposure [147,151].
* **Contracted Distribution Volume:** Sarcopenic patients have reduced lean body water compartments, shrinking the central distribution volume for hydrophilic platinum compounds and driving up peak concentrations [43,45]. In sarcopenic obesity, excess adipose tissue inflates total body weight and BSA (escalating calculated absolute doses), while contracted lean mass restricts distribution volume [152].
* **Cytokine-Driven Catabolism and CYP Downregulation:** Peritoneal and visceral adiposity secrets pro-inflammatory IL-1, IL-6, and TNF-$\alpha$ [132,153]. Circulating IL-6 activates the STAT3/MAPK pathway, which induces muscle proteolysis via E3 ubiquitin ligases (Atrogin-1 and Murf1) and simultaneously represses hepatic transcriptional expression of CYP3A4, altering taxane clearance [146,154,155].
* **Cellular Myocyte Toxicity:** Paclitaxel exposure causes mitochondrial homeostatic disruption, reducing citrate synthase by -52.0% ($p = 0.02$), voltage-dependent anion channel (VDAC) by -38.2% ($p = 0.04$), peroxisome proliferator-activated receptor gamma coactivator 1-alpha ($PGC\text{-}1\alpha1$) by -29.5% ($p = 0.04$), and mitofusin-2 (MFN2) by -33.4% ($p = 0.01$), accompanied by elevated reactive oxygen species [156].

### Chemotherapy Toxicities and Treatment Interruptions

* In 173 advanced epithelial ovarian cancer patients receiving adjuvant carboplatin and paclitaxel, sarcopenic patients ($\text{SMI} < 39\text{ cm}^2/\text{m}^2$) completed scheduled therapy ($\ge 6$ cycles) at significantly lower rates (83.9% vs. 95.5%, p = 0.02) and experienced significant reductions in relative dose intensity (RDI) for carboplatin (80.4% vs. 89.4%) [137].
* In 604 patients receiving cisplatin or carboplatin, CT sarcopenia combined with $\text{BMI} \ge 25\text{ kg/m}^2$ significantly elevated Grade $\ge 2$ anemia (sHR = 1.64, p = 0.004), Grade $\ge 2$ thrombocytopenia (sHR = 2.25, p = 0.016), and increased serum creatinine (sHR = 2.72, p = 0.002) on Fine-Gray competing risk models [157,158].
* Sarcopenic patients administered nab-paclitaxel based on BSA received substantially higher doses per kilogram of lean mass (15.18 vs. 12.82 mg/kg LBM), driving significantly higher incidence and severity of peripheral neurotoxicity (p < 0.05) [159]. Docetaxel dose normalized to lean body mass exceeding $2.52\text{ mg/kg LBM}$ yielded an adjusted odds ratio of 3.18 for first-cycle dose-limiting toxicities [160].
* Low skeletal muscle gauge (SMG < 1,475 units) independently predicted Grade 3–4 hematologic toxicities (RR = 2.12, p = 0.02) and Grade 3–4 gastrointestinal toxicities (RR = 6.49, p = 0.02) [141].
* In epithelial ovarian cancer, elevated visceral fat-to-muscle ratio was an independent predictor of worse overall survival (p = 0.014) alongside FIGO stage and chemoresistance [132]. In uterine sarcoma ($n=52$), elevated VSR independently predicted worse overall survival (HR = 9.36, p < 0.001) and cancer-specific survival (HR = 8.22, p < 0.001) [143]. Conversely, a retrospective study of 134 Italian ovarian cancer patients found that baseline L3 SMI and SMRA demonstrated no independent prognostic significance for PFS or OS, with residual disease and treatment response serving as primary prognosticators [138].

---

---

## Deep Translation Domain Adaptation and CT Harmonization

### Technical Heterogeneity Across Multi-Center CT Scans

Quantitative CT features and physical Hounsfield units drift secondary to technical scanner parameters [145,161]:
* **Intravenous Contrast Administration:** Decreases measured adipose cross-sectional area (-0.4% to -9.3%, p < 0.001) and increases adipose mean attenuation (+0.8% to +1.7%, p < 0.05) [145]. In skeletal muscle, contrast media shifts SMA by $2.3 \pm 1.7\text{ cm}^2$ under constant kVp and up to $7.0 \pm 7.5\text{ cm}^2$ across varying tube voltages, while muscle attenuation shifts by $6.7 \pm 3.2\text{ HU}$ to $14.3 \pm 11.3\text{ HU}$ [162]. Geometric muscle cross-sectional area remains comparatively stable relative to attenuation [163].
* **Tube Potential (kVp):** Higher kVp decreases SAT area (-4.2%) and VAT area (-2.8%), increases IMAT area (+5.4%), and alters attenuation by +6.2% to +20.8% (p < 0.001) [145].
* **Reconstruction Slice Thickness:** Comparing 5.0 mm thick slices to 1.25 mm thin slices shows high area correlation ($r^2 = 0.98$ for SMA, $r^2 = 0.98$ for VSR), but thick slices induce partial-volume averaging that systematically suppresses mean muscle attenuation by -5.5% [164].
* **Reconstruction Kernels:** Sharp/hard kernels (e.g., Siemens B50f) provide high spatial resolution with elevated high-frequency noise; soft kernels (e.g., Siemens B30f) exhibit smoothed noise and lower spatial resolution [165,166,167]. These discrepancies induce non-biological shifts in quantitative radiomics and attenuation [161,165].

### Adversarial and Diffusion Harmonization Architectures

* **Paired Kernel Mapping (Residual Pix2Pix):** Uses a U-Net generator predicting an additive residue image summed with the input source slice, evaluated by a PatchGAN discriminator to standardize sharp and soft reconstructions while maintaining baseline attenuation [168]. Dual DNN mapping (truncated -300 to +300 HU combined with full-range -1000 to +1000 HU) reduces conversion errors across the entire HU range [169,170].
* **Anatomy-Guided Multi-Path CycleGAN:** Harmonizes multi-vendor, multi-kernel scans across representative kernels (Siemens hard, GE soft, GE hard translated to Siemens soft B30f) by incorporating multi-region anatomical labels and an explicit tissue statistic loss to penalize HU histogram drift within specific tissues, eliminating quantitative emphysema discrepancies and preserving muscle/fat boundaries ($p < 0.05$) [165].
* **Texture-Aware StarGAN:** Executes one-to-many translations across multiple target kernels within a single network using a multi-scale texture loss that decomposes representations across spatial and angular scales, harmonizing noise without altering low-frequency soft-tissue attenuation [161,171].
* **Contrastive Unpaired Translation (CUT / ChameleonNet):** Replaces cycle-consistency with patch-wise contrastive learning via InfoNCE objectives across intermediate layers, forcing corresponding patches to share maximal mutual information to retain anatomical boundaries [172]. ChameleonNet applies CUT with decoupled contrastive learning loss to synthesize non-contrast CT scans from contrast-enhanced series, achieving DSCs of 0.91 to 0.94 and volume correlations of 0.82 to 0.93 across cardiac chambers [173].
* **Latent and Conditional Diffusion Models:** DiffusionCT standardizes CT scans across multiple vendors in a compressed latent space using a two-phase protocol: an encoder-decoder maps images to latent space, and a latent diffusion model aligns non-standard latent distributions to a target standard [174]. LTDiff++ couples UNet++ with conditional DDPM at the latent bottleneck, achieving superior Concordance Correlation Coefficients (CCC) across CT radiomic textures [175,176]. STF-RUE deploys soft-tissue-focused segmentation priors with conformal prediction bounds to output pixel-wise uncertainty maps identifying where generated HU values risk deviating from tissue physics [177].
* **Positional Harmonization (C-SliceGen):** Maps arbitrary 2D axial abdominal CT slices to a target vertebral level (L3) within a continuous latent space, resolving slice positional variance in visceral fat measurements across 2,608 longitudinal scans [178].

---

---

## Multimodal Fusion and Biology-Informed Neural Architectures

### Fusion Taxonomies and Representation Learning

* **Early Fusion:** Concatenates raw signals or unimodal feature representations into a single composite vector before classification [179]. It captures low-level cross-modal correlations but is vulnerable to the curse of dimensionality and requires aligned representations [179,180].
* **Intermediate (Joint) Fusion:** Integrates intermediate latent representations within hidden neural network layers, allowing joint backpropagation updates [179]. In skin lesion classification, an image-only ResNet18 model reached an AUC of 0.9776, late fusion concatenation dropped performance to 0.9717, while intermediate cross-attention achieved an AUC of 0.9818 and AUPRC of 0.9924 [181].
* **Late Fusion:** Aggregates outputs of independently trained unimodal models via voting, weighted averaging, or meta-classifiers [179,182]. Multi-criteria decision-making (MCDM) hierarchical late fusion assigning closeness coefficients to AUC, accuracy, sensitivity, and specificity achieved an AUC of 0.797 for dementia subtype classification, outperforming early fusion (AUC = 0.782, p < 0.001) [183].
* **Cross-Attention Networks:** Project queries ($Q$) from one modality and match them against keys ($K$) and values ($V$) from another [184,185]. Fusing mammography and categorical clinical features via cross-attention yielded an AUC-ROC of 0.98 and recall of 0.95 [186]. In chest X-ray and structured EHR integration, an Adaptive Attention Fusion module combining Swin Transformer with a Graph Attention Network (GAT) increased AUC by 10% to 15% over static concatenation [187].
* **Missing Modalities:** Modality-Conditioned Conformal Fusion (MCCF) trains bottleneck fusion with modality dropout paired with evidential Dirichlet heads, aggregating available modalities via Dempster-Shafer theory [188]. Omitted modalities contribute vacuous evidence without requiring test-time imputation, while Mondrian conformal calibration guarantees finite-sample coverage across all active modality subsets [188].

### Physics-Informed Neural Networks and Mechanistic PK/PD Integration

Physics-informed neural networks (PINNs) embed governing differential equations into deep neural networks [189,190]. PINNs parameterize dynamic system states $x(t)$ across continuous time $t$, utilizing automatic differentiation to compute time derivatives $\frac{dx}{dt}$ evaluated against the mechanistic operator $f(x, t; \theta)$ [191]. Network training minimizes:
$$\mathcal{L}_{\text{total}} = \lambda_{\text{data}} \mathcal{L}_{\text{data}} + \lambda_{\text{IC}} \mathcal{L}_{\text{IC}} + \lambda_{\text{residual}} \mathcal{L}_{\text{residual}}$$
simultaneously updating network weights and biological parameters $\theta$ [191].

* **PBPK-iPINN:** Recovers unmeasurable in vivo parameters in a four-compartment brain model defined by linear, nonhomogeneous parametric ODEs, estimating constants to predict concentration-time curves, $C_{\max}$, and AUC [192]. PINNs predicting compartmental models (CMT-PINN) outperformed PBPK machine learning and tree-based models predicting discrete intervals (PURE-ML), demonstrating that training directly on continuous concentration-time profiles achieves higher fidelity than training on derived static metrics [193].
* **Hybrid Pharmacological ODE Systems:** A hybrid architecture combining PINNs with mechanistic ODE kinetics of neurotransmitter dynamics achieved an $R^2$ of 0.89 for drug response, outperforming standalone mechanistic models ($R^2 = 0.72$) and unconstrained machine learning ($R^2 = 0.78$) [194].
* **Gray-Box Neural ODEs (PK-MUSE):** Augments a structural two-compartment kinetic ODE model with bounded, state- and time-dependent neural corrections on elimination and intercompartmental distribution rates, reducing exposure-endpoint median fold error across out-of-distribution splits [195]. The Latent Hybridisation Model (LHM) couples expert-designed pharmacological ODE systems with Neural ODEs to link unobserved physiological states with noisy clinical observations [196].
* **Curvature-Aware Optimization:** PINN loss landscapes applied to stiff biological ODEs display non-convexity and ill-conditioning; Natural Gradient optimization, Self-Scaling BFGS, and Broyden quasi-Newton formulations enforce numerical stability where standard Adam optimizers stall [197].
* **Integrated Clinical Outcome Models:** In 235 patients treated with imipenem or meropenem, PK/PD exposure metrics derived via nonlinear mixed-effects modeling combined with baseline clinical features in machine learning classifiers predicted acute kidney injury and mortality [198]. In Phase 3 trial forecasting, a two-stage hybrid framework estimated patient-specific $C_{\text{trough}}$ concentrations and integrated them with baseline covariates in Residual Semi-Recurrent Neural Networks to predict clinical response [199].

### Pathway-Informed Architectures and the Compositional Sparsity Finding

Biologically informed neural networks embed pathway topologies, gene ontologies, or protein interaction networks into intermediate layers [200,201]. 

Systematic benchmarking of pathway-informed neural networks against randomized control counterparts (networks with identical connection sparsity, but with input-to-node annotations randomly permuted) demonstrated that models informed by authentic biological pathways often perform equivalently to models using randomized sparse graphs across standard biomedical tasks [202,203,204]. In 3 out of 15 published architectures, randomized sparse models outperformed the original biologically informed architectures [202,203,204]. Randomized architectures still prioritized true disease biomarkers, revealing that the primary computational advantage in many pathway-informed networks is compositional sparsity—which decomposes complex functions into simpler sub-functions operating over small subsets of inputs—rather than specific biological pathway topology [202,203,204]. Conversely, in specific few-shot and low-sample regimes, networks wired to authentic biological interactomes demonstrated superior sample efficiency over density-matched synthetic graphs (Erdős–Rényi, scale-free, Watts–Strogatz) [205].

---

---

## Machine Learning Frameworks for High Sensitivity Under Class Imbalance

### Cost-Sensitive Learning, Focal Loss, and Probability Calibration

In safety-critical clinical screening where adverse events represent the minority class, models trained under standard cross-entropy bias predictions toward the dominant class [206,207,208]. 

* **Focal Loss and Proper Scoring Rules:** Focal loss modulates cross-entropy via $(1-p_t)^\gamma$ to down-weight well-classified examples [209,210]. However, focal loss is not a strictly proper scoring rule; raw confidence scores from gradient-boosted decision trees (GBDT) trained with focal loss do not represent true posterior probabilities and exhibit poor calibration [209]. Applying a closed-form transformation linking the focal loss minimizer to the true posterior probability yielded an AUROC of 0.700, a Brier score of 0.128, and a calibration slope of 0.968, compared to an uncalibrated Brier score of 0.140 and calibration slope of 1.579 [209].
* **Impact of Imbalance Corrections on Net Benefit:** In a cohort of 1.8 million surgical patients evaluated for mortality and complications, training gradient boosted classifiers on the natural distribution without imbalance corrections yielded high discrimination (AUROC 0.94 for mortality; 0.84 for complications) and well-calibrated probabilities [211]. Applying cost-sensitive learning, random oversampling, random undersampling, or SMOTE failed to improve AUROC or AUPRC; they increased recall solely at the expense of precision while systematically over-predicting absolute risk by up to 62.8% and inflating log loss [211]. In Decision Curve Analysis (DCA), the natural distribution model yielded the highest net clinical benefit, whereas imbalance-corrected models reduced net benefit [211].
* **Post-Hoc Probability Calibration:** Temperature scaling rescales raw logits using a single scalar temperature $T > 0$ preserving ROC-AUC while adjusting confidence dispersion [212,213]. Isotonic regression fits a non-parametric monotonic piecewise-constant function via the pool adjacent violators algorithm, serving as an effective default for tree ensembles though prone to stepped outputs on small samples [214,215,216]. Venn-Abers calibration outputs mathematically valid probability intervals $[p_0, p_1]$ reflecting local data density [217,218].

### Post-Hoc Threshold Moving and Cost-Sensitive Risk Minimization

Moving the decision cutoff adjusts the operating point along the ROC curve without corrupting underlying probability calibrations [206,207,219].
* **Empirical Cost Minimization:** Given misclassification costs $c_{FP}$ and $c_{FN}$, the optimal threshold minimizes expected cost: $\text{Cost}(t) = c_{FP} \cdot FP(t) + c_{FN} \cdot FN(t)$ [220]. When false negatives are penalized at 50:1 ($c_{FP} = 1, c_{FN} = 50$), sweeping an operational benchmark shifted the optimal threshold to $\tau^* \approx 0.0047$, reducing total cost from 660 (at $\tau = 0.5$) to 602 [220]. Elkan's theoretical closed-form threshold rule ($p^* = c_{FP} / [c_{FP} + c_{FN}]$) yielded a sub-optimal cost of 653 because its foundational well-calibrated posterior assumption failed under severe empirical skew [220].
* **Selective Abstention:** Incorporating an uncertainty band $[\tau_{low}, \tau_{high}]$ allows models to classify unambiguous cases autonomously while flagging ambiguous instances for clinician referral, capturing 72.5% of overall model errors while deferring 34.5% of borderline cases [221,222].

### Neyman-Pearson Classification and Constrained Optimization

The Neyman-Pearson (NP) paradigm prioritizes clinical sensitivity by explicitly constraining the false negative rate (bounding Type II error $R_1(h) \le \alpha$, enforcing sensitivity $\ge 1 - \alpha$, such as $\ge 0.95$) while maximizing specificity [223,224].
* **The Under-Control Phenomenon:** Classical Empirical Utility Maximization (EUM) classifiers targeting nominal 95% sensitivity fail to satisfy the control constraint on average in finite samples, exhibiting an "under-control phenomenon" where empirical training sensitivity matches 95% by construction, but out-of-sample test sensitivity drops substantially below the nominal threshold [223].
* **Order-Statistic Certification:** Order-statistic threshold rules derived from Neyman-Pearson umbrella classification leverage the exact finite-sample law of order statistics, reducing target error constraint violations to between 1.0% and 6.8% of test draws, compared to 31% to 54% violations for standard empirical sample quantiles [225,226].
* **Differentiable Constrained Optimization:** Rate-constrained learning formulates sensitivity bounds as functional inequality constraints solved via primal-dual stochastic gradient updates or augmented Lagrangian methods [227,228,229]:
$$\min_{\theta} \max_{\lambda \ge 0} \mathcal{L}(\theta, \lambda) = f(\theta) + \sum_{j=1}^m \lambda_j g_j(\theta)$$
where gradient descent updates model parameters $\theta$ and gradient ascent updates multipliers $\lambda$ according to constraint violations, achieving asymptotic convergence of $\mathcal{O}(1/\sqrt{k})$ [228,230].

### Conformal Risk Control and Distribution-Free Safety Guarantees

Conformal Risk Control (CRC) and Risk-Controlling Prediction Sets (RCPS) calibrate model outputs to guarantee that the expected loss of a prediction set or thresholded decision remains bounded below a user-specified level under data exchangeability [231,232,233]:
$$\mathbb{E}[\ell(C_\lambda(X), Y)] \le \alpha$$
In clinical toxicity screening, setting $\ell$ as the false negative rate enforces a finite-sample guarantee on sensitivity (e.g., $\text{FNR} \le 0.05$, guaranteeing sensitivity $\ge 95\%$) [234,235].
* **Concentration Inequalities:** High-probability bounds (RCPS) invert statistical concentration inequalities to control population-mean risk with confidence $1 - \delta$ [233]. The Waudby-Smith-Ramdas (WSR) betting bound re-certifies risk thresholds with smaller sample sizes than the Hoeffding-Bentkus inequality [233]. Occupancy-based Quantile Risk Control (OQRC) bounds quantile-based risks (Value-at-Risk) with finite-sample validity, achieving an optimal convergence rate of $\mathcal{O}_p(n^{-1/2})$ [231].
* **Site Shift and Breakdown of Exchangeability:** Conformal risk control requires exchangeability between calibration and deployment cohorts [233,236]. Under clinical domain shift, frozen risk thresholds fail: when out-of-fold calibration thresholds from the AMOS dataset were applied to RAOS for CT organ segmentation, 7 of 12 organs violated the target FNR tolerance of $\alpha = 0.10$ [233]. On the FeTS-2022 multi-institutional benchmark (20 institutions), naive pooled CRC protected the marginal average hospital but violated target FNR at 40% of individual sites, with the worst site exceeding the target FNR by 7.8 percentage points [237].

### Evaluation Metrics for High-Sensitivity Operating Windows

* **Partial Area Index ($A_z^{(p)}$):** Global AUROC calculates area across all operating thresholds, averaging over threshold regions that carry no clinical utility; a model with higher global AUROC can possess inferior sensitivity or specificity in the required high-sensitivity regime [238,239,240]. The partial area index integrates only the clinically relevant region of the ROC curve above a pre-specified sensitivity cutoff (e.g., sensitivity $\ge 0.95$) to enable valid hypothesis testing [238].
* **Decision Curve Analysis (DCA):** Evaluates clinical net benefit across decision threshold probabilities $p_t$ [241,242]:
$$\mathrm{NB}(p_t) = \frac{\mathrm{TP}}{n} - \frac{\mathrm{FP}}{n} \cdot \left(\frac{p_t}{1 - p_t}\right)$$
The weight $p_t / (1 - p_t)$ represents the clinical exchange ratio (the cost ratio of false positives to true positives) [239,241]. When screening for severe adverse events, clinicians accept many false alarms to prevent a single missed case, operating at low threshold probabilities ($p_t < 0.10$) [239,243]. At $p_t = 0.05$, the exchange weight is $\approx 0.053$, indicating that approximately 19 false alarms are acceptable to capture one true positive toxicity [239].

---

---

## Validation Protocols and Overfitting Prevention

### Information Leakage and Flat Cross-Validation Pitfalls

In conventional "flat" cross-validation, performing feature selection, missing value imputation, hyperparameter tuning, or decision threshold calibration on data partitions that overlap with test evaluation leaks information and biases performance estimates optimistically by more than 20% in small-sample biomedical regimes [244,245,246]. Tuning thresholds to meet a 95% sensitivity constraint on flat validation folds causes test sensitivity on unseen cohorts to degrade systematically below 95% [223]. Applying synthetic oversampling (SMOTE) globally prior to data splitting leaks target distributions, artificially inflating minority class F1 metrics by 13.1 percentage points [216,247].

### Two-Tiered Hierarchical Nested Cross-Validation Protocol

To guarantee unbiased out-of-sample performance estimation and prevent threshold over-tuning, all model selection and calibration operations must be nested [244,245]:

1. **Outer Loop (Model Evaluation):** The complete dataset $\mathcal{D}$ is partitioned into $K_{\mathrm{out}}$ disjoint folds [244,245]. In each outer iteration $j \in \{1, \dots, K_{\mathrm{out}}\}$, one fold is reserved strictly as the unseen outer test set $\mathcal{D}_{\mathrm{test}}^j$, and the remaining $K_{\mathrm{out}} - 1$ folds form the outer training set $\mathcal{D}_{\mathrm{train}}^j$ [244,245].
2. **Inner Loop (Hyperparameter Tuning and Preprocessing):** Outer training data $\mathcal{D}_{\mathrm{train}}^j$ is independently partitioned into $K_{\mathrm{in}}$ inner folds [244,245]. All data-dependent transformations—including missing value imputation, feature scaling, recursive feature elimination, SMOTE resamplers, and hyperparameter grid searching—are fitted strictly on inner training partitions and applied to inner validation partitions [248,249].
3. **Threshold Selection in the Inner Loop:** The decision threshold required to satisfy the operational sensitivity constraint ($\ge 95\%$) is calibrated exclusively on inner validation folds [246,250].
4. **Outer Assessment:** The full pipeline and calibrated threshold are refitted on the full outer training set $\mathcal{D}_{\mathrm{train}}^j$ and evaluated on the held-out outer test fold $\mathcal{D}_{\mathrm{test}}^j$ [244,245]. Aggregating across all $K_{\mathrm{out}}$ outer folds provides an unbiased, variance-quantified estimate of generalization sensitivity and specificity [244,245,248]. Typical configurations balance bias and variance using 5- or 10-fold inner and outer loops [245,249]. In mortality modeling, an 80/20 train-test split yielded overly optimistic ROC-AUCs up to 0.892 (mean 0.761–0.792), whereas 5-fold outer/5-fold inner nested cross-validation yielded realistic estimates of 0.784–0.788 [251].
5. **Out-of-Fold Calibration:** Probability calibration transformations (Platt scaling, isotonic regression) must be fitted on out-of-fold predictions generated across internal splits rather than on primary training sets [252].

### Sample Size Derivation and Binomial Confidence Intervals

Validating high sensitivity benchmarks ($\ge 95\%$) requires adequate event sample sizes to bound the confidence interval [253,254]:
$$n_{events} = \frac{z_{1-\alpha/2}^2 \cdot S_e(1 - S_e)}{(W/2)^2} \qquad N = \frac{n_{events}}{P}$$
where $S_e$ is target sensitivity, $W$ is confidence interval width, and $P$ is event prevalence [253].

When estimating sensitivity near the parameter boundary ($S_e \ge 0.95$):
* **Wald Interval Failure:** The standard Wald interval ($\hat{p} \pm z_{1-\alpha/2}\sqrt{\hat{p}(1-\hat{p})/n}$) assumes asymptotic normality and displays chaotic, systematically downward-biased coverage probabilities when proportions approach 1.0 or event counts are small [255,256].
* **Clopper-Pearson Exact Interval:** Derived from the incomplete beta function, Clopper-Pearson guarantees that true coverage is strictly $\ge 1 - \alpha$, but frequently over-covers (reaching empirical coverage up to 99% for a nominal 95% interval), inflating required sample sizes [257,258].
* **Wilson Score Interval:** Inverts the score test and incorporates null variance:
$$\frac{\hat{p} + \frac{z^2}{2n} \pm z\sqrt{\frac{\hat{p}(1-\hat{p})}{n} + \frac{z^2}{4n^2}}}{1 + \frac{z^2}{n}}$$
The Wilson interval avoids over-conservatism, maintaining nominal coverage levels without zero-width collapses at extreme boundaries [257,258].

---

---

## Methodological Inconsistencies and Research Gaps

1. **Nadir Assessment versus Routine Schedule:** Prospective studies scheduling complete blood counts specifically during the nadir window (Days 7–14) document severe Grade 3/4 neutropenia in 74.0% of patients and 46.2% of cycles [6]. Conversely, retrospective reviews gathering blood counts primarily on Day 1 of each cycle report Grade 4 neutropenia in only 6% of carboplatin-paclitaxel courses [8].
2. **Severe Neutropenia versus Febrile Neutropenia Discrepancy:** Across gynecologic oncology trials, high rates of Grade 3/4 neutropenia (41.3% to 74.0% of patients) do not produce equivalent rates of febrile neutropenia (4.7% to 4.8%) [6,7]. Over 80% of patients experiencing transient severe neutropenia undergo spontaneous recovery without requiring G-CSF support or developing infectious complications [6].
3. **Objective CTCAE Grading versus Patient-Reported Fatigue:** Cancer-related fatigue affects 56% to 100% of treated patients, but clinical trial listings consistently report Grade ≥ 3 fatigue in only 13% to 16% of patients [12,15,259]. This discrepancy stems from standard CTCAE Grade 3 definitions requiring limitation in self-care ADLs, whereas broader functional and emotional impairments are captured only via dedicated quality-of-life instruments like the EORTC QLQ-C30 [1,15].
4. **Body Composition Prognostic Discordance:** In 134 epithelial ovarian cancer patients, baseline and post-treatment SMI and SMRA did not correlate with progression-free or overall survival on multivariate analysis, with residual disease and age serving as primary independent predictors [138]. In other gynecologic cohorts, baseline SMI below clinical thresholds independently predicted mortality (HR = 1.6 to 2.47), and dynamic muscle loss during treatment compromised survival [139,260,261]. In multivariate survival models, myosteatosis, VAT, SAT, and VAT/SAT ratios showed no statistically significant association with mortality in specific subsets [139]. Furthermore, visceral fat acts as a protective factor for survival in male rectal cancer subsets (HR = 0.31) while conferring increased hazard in female subsets (HR = 4.15) [262].
5. **Pathway Topology versus Compositional Sparsity:** While dense artificial neural networks wired to biological interactomes yield superior sample efficiency over random graphs in specific low-sample regimes [205], systematic evaluations across 15 published architectures demonstrated that randomized sparse networks perform identically to, or outperform (in 3 of 15 cases), authentic pathway-informed architectures on standard prediction tasks [202,203,204].
6. **Multi-Center CT Attenuation Preservation:** While deep translation architectures (Anatomy-Guided Multi-Path CycleGAN, C-SliceGen) document preservation of muscle and fat area metrics, direct end-to-end evidence demonstrating simultaneous preservation of muscle attenuation (mean HU) alongside visceral and subcutaneous fat area specifically during multi-vendor abdominopelvic CT contrast-phase harmonization remains sparse [165,178]. Generative translation models (e.g., ChameleonNet) exhibited mean absolute percentage errors between 9.22% and 20.79% in volume agreement, while virtual non-contrast models (VNC-Net) encounter boundaries in preserving exact CT numbers in minimally perfused soft tissues and bone structures [173,263].
7. **Mechanistic Dosing Gaps:** Despite pharmacokinetic rationale demonstrating that depressed creatinine turnover in sarcopenic patients inflates Cockcroft-Gault estimates and increases free carboplatin exposure, direct prospective pharmacokinetic quantification of unbound platinum AUC in relation to CT-quantified lean mass metrics remains limited [61,148,264].
8. **Subgroup Conformal Calibration Inflation:** While Mondrian conformal calibration reduces forward coverage spread across demographic strata, partitioning calibration datasets into small demographic subsets inflates variance without improving minimum-group coverage guarantees [265]. Under multi-institutional distribution shifts, naive pooled conformal risk control violated target false negative rates at 40% of individual clinical sites [237].

---

## Open Questions and Patterns

### 1. Selected Open Questions (Ranked by Broadness and Relevance to Goal)

1. **Question 1:** *How can multimodal predictive models that integrate quantitative CT imaging features with clinical, laboratory, and pharmacogenomic parameters avoid learning site- or scanner-specific institutional biases while maintaining interpretability for high-stakes clinical decision-making?*
2. **Question 2:** *How can quantitative computed tomography (CT) biomarkers and radiomics pipelines be effectively harmonized across different scanner manufacturers, acquisition parameters (such as tube voltage, current, slice thickness, and contrast phases), and reconstruction kernels so that models trained at one institution generalize reliably to heterogeneous, multi-center clinical imaging?*
3. **Question 3:** *How do CT-derived body composition metrics—such as skeletal muscle index, myosteatosis, and visceral-to-subcutaneous adipose tissue ratios—quantitatively correlate with measured in vivo drug pharmacokinetics (such as volume of distribution and clearance), and how can these imaging biomarkers be translated into validated, decision-grade drug-dosing rules?*
4. **Question 4:** *How does combining both serum creatinine and cystatin C biomarkers into estimated glomerular filtration rate (eGFR) equations perform in predicting carboplatin clearance and area under the concentration-time curve (AUC) when applied to the Calvert formula?*
5. **Question 5:** *To what extent do genetic polymorphisms in CYP2C8 (such as CYP2C8\*3) and ABCB1 cause clinically relevant variations in the clearance of unbound and total paclitaxel, and how do these genotypes interact?*
6. **Question 6:** *How can adversarial CT kernel harmonization models that utilize a shared latent space prevent anatomical hallucinations—such as misclassifying or altering skeletal muscle and subcutaneous adipose tissue into lung tissue—so that reliable quantitative body composition measurements can be extracted?*
7. **Question 7:** *How can probability calibration methods (such as Platt scaling or isotonic regression), cost-sensitive modeling, and threshold adjustments resolve systematic probability overestimation and improve net clinical benefit in the high-risk threshold range (0.6 to 0.8) for combined clinical-radiomics prediction models?*
8. **Question 8:** *How can hybrid predictive models in oncology combine deep learning and radiomics with mechanistic biological and physical constraints to provide causal, interpretable rationales rather than purely statistical associations for clinical treatment modifications?*
9. **Question 9:** *What are the standardized cut-off values for computed tomography-assessed skeletal muscle index (SMI) and skeletal muscle radiation attenuation (SMRA) at the third lumbar vertebra, and what is their true prognostic relevance for progression-free and overall survival in patients with epithelial ovarian cancer?*
10. **Question 10:** *Can deep learning-based body composition analysis of clinically acquired CT scans—specifically utilizing the cross-sectional skeletal muscle area at the third lumbar vertebra (L3) to estimate creatinine excretion—be effectively used to predict creatinine clearance and systemic carboplatin exposure in cancer patients?*

---

### 2. Analysis of Selected Questions: Knowns, Unknowns, and Directions

#### Question 1: Multimodal Integration, Generalizability, and Bias Avoidance
* **What is known:** Multimodal fusion combining CT radiomics/body composition, clinical labs, and genomics outperforms single-modality metrics for predicting severe chemotherapy toxicities and outcomes. Models trained on single-center datasets suffer from domain shift, institutional bias, and hidden stratification, leading to external test failure.
* **What is not known:** How to enforce transportability across independent institutions without losing feature attribution; and how to balance predictive power with transparent explanations for complex interactions across image, genetic, and pharmacokinetic domains.
* **Direction 1 (Cross-Center Multimodal Calibration via Leave-One-Center-Out Validation):** Train multimodal architectures using leave-one-center-out cross-validation while embedding feature selection inside the resampling loops to prevent data leakage and decouple predictions from site-specific scanner artifacts. *Claims support:* Retrospective studies frequently overestimate performance unless models are evaluated on completely distinct centers; leave-one-center-out CV estimates true transportability and prevents leakage from multi-site feature selection.
* **Direction 2 (Explainable Mechanistic Fusion with Feature Attribution):** Integrate image-extracted L3 body composition metrics with semi-mechanistic clearance parameters using SHAP value attribution or transparent fusion layers (e.g., penalized regression) to ensure every risk prediction is tied to physiological features (e.g., clearance, muscle surface area). *Claims support:* Black-box AI models fail in high-stakes clinical translation; hybrid models combining radiomics with mechanistic constraints provide interpretable rationales and prevent opacity.
* **Unexpected Direction (Dynamic Missingness-Pattern Profiling as a Biological Signal):** Exploit patterns of missing multimodal data as informative physiological covariates rather than imputing them away as random noise. *Claims support:* Missing-data studies demonstrate that incomplete modality patterns reflect disease heterogeneity and cohort composition rather than random omissions.

---

#### Question 2: Deep Translation CT Harmonization Across Multi-Center Protocols
* **What is known:** Variations in scanner makes, tube current, slice thickness, and reconstruction kernels systematically alter Hounsfield units (HU) and radiomic texture features, destabilizing downstream models. Feature-level ComBat and deep learning-based image translations (CycleGAN, StarGAN) have been proposed to align image distributions.
* **What is not known:** How to standardize multi-center CT scans to a canonical reference without smoothing out critical biological extremes or altering non-targeted anatomical structures.
* **Direction 1 (Anatomically Constrained Cycle-Consistent Generative Translation):** Deploy cycle-consistent generative architectures (e.g., StarGAN or multi-path CycleGAN) constrained by structural similarity (SSIM) and L1/L2 identity losses to standardize reconstruction kernels and voxel noise across vendors. *Claims support:* Hard-to-soft kernel translation using pix2pix or CycleGAN improves PSNR (up to 48 dB) and SSIM (up to 0.99), reducing measurement bias across scanning protocols while preserving tissue metrics.
* **Direction 2 (Physics-Informed Preprocessing and MTF Matching):** Pre-filter raw volumetric data with 2D adaptive Wiener filtering and standardized Hounsfield unit clipping (-30 to +150 HU) matched to modulation transfer function (MTF) references before downstream translation. *Claims support:* Modular CT harmonizers combining physics-based metrics (MTF, global noise index) and HU clipping standardize spatial resolution and pixel noise, eliminating acquisition outliers.
* **Unexpected Direction (Soft-Approximation Differentiable Texture Alignment):** Incorporate soft approximations of Gray-Level Co-occurrence Matrix (GLCM) loss into generative adversarial pipelines to explicitly harmonize multi-scale textural patterns across hard/soft kernels. *Claims support:* Soft differentiable GLCM texture loss dynamically penalizes textural shifts, enhancing radiomic feature alignment across diverse reconstruction kernels without altering deep structural anatomy.

---

#### Question 3: Correlating L3 Body Composition with Drug Exposure (Vd and Clearance)
* **What is known:** Skeletal muscle index (SMI) and myosteatosis (SMRA) at L3 correlate with lean body mass (LBM) and drug distribution volume. Sarcopenic patients receiving taxane/platinum regimens receive higher doses per unit of LBM under BSA dosing, experiencing significantly higher $C_{\max}$ and severe Grade 3/4 toxicities.
* **What is not known:** The exact mathematical formulation linking multi-compartment adipose/muscle ratios directly to paclitaxel $V_d$ and elimination rate constants to derive safe, prospective individual dose limits.
* **Direction 1 (Semi-Mechanistic Body Composition-Adjusted Volume of Distribution Modeling):** Formulate a two-compartment pharmacokinetic model that directly incorporates CT-derived L3 skeletal muscle area and visceral fat area as scaling covariates on paclitaxel volume of distribution ($V_d$). *Claims support:* PK modeling confirms that incorporating skeletal muscle area and visceral fat area into $V_d$ significantly lowers AIC and standard errors of random effects, explaining why low muscle mass yields supratherapeutic $C_{\max}$.
* **Direction 2 (Morphomic Dose-per-Lean-Body-Mass Normalization):** Establish individualized dose caps based on CT-derived lean body mass ($0.3 \times \text{L3 muscle area} + 6.06$) to eliminate the 4- to 10-fold pharmacokinetic clearance variation caused by BSA-based formulas. *Claims support:* High docetaxel/paclitaxel dose per kg of LBM is a significant independent predictor of dose-limiting toxicities, whereas BSA correlates poorly with physiological clearance and true lean mass.
* **Unexpected Direction (Intramuscular Adipose Infiltration as an Oxygen Diffusion and Disposition Barrier):** Incorporate myosteatosis (mean muscle HU attenuation) as an independent covariate modeling impaired microvascular perfusion and drug uptake. *Claims support:* Cancer therapy-associated myosteatosis impedes oxygen and capillary nutrient diffusion, correlating with excessive myelosuppression and treatment-limiting events beyond muscle area alone.

---

#### Question 4: Combined Creatinine and Cystatin C eGFR in Calvert Clearance Dynamics
* **What is known:** Carboplatin is cleared primarily by glomerular filtration; the Calvert formula models total clearance as $\text{GFR} + 25$. Serum creatinine is heavily dependent on skeletal muscle mass, causing creatinine-based eGFR to overestimate GFR and overdose sarcopenic cancer patients.
* **What is not known:** How combined CKD-EPI creatinine-cystatin C ($e\text{GFR}_{\text{cr-cys}}$) equations perform across high-BMI cohorts, and whether capping kidney function at 125 mL/min compromises efficacy.
* **Direction 1 (Dual-Marker CKD-EPI eGFR Implementation in Calvert Modeling):** Implement standardized $e\text{GFR}_{\text{cr-cys}}$ within the Calvert equation ($\text{Dose} = \text{AUC} \times [\text{GFR} + 25]$) to eliminate the 10%–20% overdosing error typical of creatinine-only estimations. *Claims support:* In solid tumors, combined CKD-EPIcr-cys exhibits the lowest bias ($-2.0$ mL/min) and reduces severe dosing discordance 3- to 4-fold across all BMI subgroups compared to creatinine or cystatin C alone.
* **Direction 2 (Sarcopenia-Corrected Renal Clearance Indexing):** Formulate an eGFR adjustment that incorporates CT-derived L3 cross-sectional muscle area to correct creatinine excretion dynamics, avoiding artificial overestimations of clearance in sarcopenic women. *Claims support:* Low muscle mass is the primary non-GFR determinant of serum creatinine; CT-defined sarcopenia doubles the odds of severe eGFR discordance, triggering carboplatin-induced hematologic toxicities.
* **Unexpected Direction (Non-GFR Cystatin C Inflammatory Shift Deconvolution):** Integrate markers of adiposity and systemic inflammation to deconvolve non-GFR cystatin C fluctuations from true filtration rates. *Claims support:* While cystatin C is independent of muscle mass, high adiposity and systemic inflammation alter baseline cystatin C levels, occasionally producing BMI-dependent underestimations of exposure.

---

#### Question 5: Functional Polymorphisms in CYP2C8, ABCB1, and Paclitaxel Disposition
* **What is known:** Paclitaxel is metabolized primarily by CYP2C8 (to $6\alpha$-hydroxypaclitaxel) and CYP3A4 (to $p\text{-}3^\prime$-hydroxypaclitaxel), and transported via ABCB1 (P-glycoprotein). Genetic variants like CYP2C8\*3 reduce metabolic activity in vitro, and ABCB1 variants alter P-glycoprotein transport.
* **What is not known:** Why patients with the same CYP2C8\*3 heterozygous genotype display starkly divergent toxicities (from Grade 0 to Grade 4 neutropenia), and how CYP3A4 compensatory flux interacts with ABCB1 transport in vivo.
* **Direction 1 (Gene-Gene Interaction Modeling of CYP2C8 and ABCB1 Haplotypes):** Model the synergistic clearance reductions between CYP2C8\*3 and specific ABCB1 haplotypes (e.g., G2677T/A and C3435T) within population pharmacokinetic structures. *Claims support:* Patients carrying both ABCB1 2677G/T and CYP2C8\*1/\*3 show significantly decreased paclitaxel clearance (median 14.7 L/h vs 22.8 L/h) and experience heightened myelosuppression compared to wild-type carriers.
* **Direction 2 (Compensatory CYP3A4-CYP2C8 Metabolic Flux Routing):** Quantify secondary metabolic redirection by incorporating CYP3A4 activity into pharmacokinetic disposition models when CYP2C8 activity is impaired. *Claims support:* Low in vivo CYP3A4 activity strongly correlates with elevated AUC of $6\alpha$-hydroxypaclitaxel ($R = 0.671$), demonstrating that metabolic clearance is dynamically redistributed between CYP3A4 and CYP2C8.
* **Unexpected Direction (Vehicle-Transporter Interaction Shielding):** Explicitly model Cremophor EL-mediated transient ABCB1 inhibition to explain non-linear disposition during short infusions. *Claims support:* Cremophor EL inhibits ABCB1 function and binds 90% of circulating paclitaxel, causing non-linear kinetics at short infusion lengths and confounding standard pharmacogenomic predictions.

---

#### Question 6: Prevention of Anatomical Hallucinations in Latent-Space CT Harmonization
* **What is known:** Distribution-matching adversarial losses in CycleGAN and multipath architectures can cause anatomical hallucinations, inadvertently inverting tissue intensities or altering muscle and subcutaneous adipose tissue into lung-like densities.
* **What is not known:** How to completely constrain shared latent spaces in multi-center harmonizers to guarantee boundary preservation across complex soft-tissue abdominal structures without paired ground-truth scans.
* **Direction 1 (Tissue Statistic Loss with Precomputed Anatomical Guidance):** Integrate precomputed multi-label segmentation masks (e.g., via TotalSegmentator) into the generator loss function to penalize regional mean intensity differences of muscle and adipose tissue. *Claims support:* Incorporating a tissue statistic loss regularizes the latent space, eliminates muscle/fat tissue inversions, and significantly increases segmentation Dice scores across CT reconstruction domains.
* **Direction 2 (Multi-Scale Structural Similarity and Outline Fidelity Regularization):** Augment adversarial objectives with combined SSIM, L1 content consistency, and body outline penalties to prevent boundary displacement. *Claims support:* Adding identity L2, gradient consistency, and SSIM to CycleGAN objectives stabilizes the patient outline and prevents artificial shifts in CT radio-opacity.
* **Unexpected Direction (Downsampled Polyphase Decomposition Skip-Connections):** Enforce skip-connection routing via polyphase decomposition U-Net generators within switchable CycleGANs to structurally bypass latent hallucination manifolds. *Claims support:* Polyphase decomposition generators with frozen encoders maintain anatomical consistency across unpaired kernels, preventing catastrophic forgetting and tissue misclassification.

---

#### Question 7: Cost-Sensitive Learning, Probability Calibration, and Decision Thresholds
* **What is known:** Severe chemotherapy toxicities represent imbalanced outcomes. Unweighted models maximize aggregate accuracy by defaulting to the majority class. Resampling (SMOTE) and aggressive class-weighting shift predicted probabilities, causing systematic overestimation and severe miscalibration.
* **What is not known:** How to simultaneously achieve $\ge 95\%$ sensitivity for Grade $\ge 3$ toxicities while penalizing excessive false positives and preserving well-calibrated probabilities in the high-risk range.
* **Direction 1 (Asymmetric Cost-Sensitive Loss Coupled with Post-Hoc Recalibration):** Train models using asymmetric cost-sensitive loss (penalizing false negatives 8-fold over false positives) followed by Platt scaling or isotonic regression to restore baseline probability distributions. *Claims support:* Cost-sensitive learning maintains natural data distribution while elevating minority recall; post-hoc calibration restores probability alignment required for clinical decision thresholds.
* **Direction 2 (Youden-Calibrated Out-of-Fold Threshold Optimization):** Optimize operational decision thresholds out-of-fold across cross-validation splits to satisfy the $\ge 95\%$ sensitivity constraint while maximizing specificity, then fix these thresholds for external validation. *Claims support:* Selecting classification thresholds from training folds to match a target sensitivity cut-off while optimizing specificity prevents data leakage and ensures transportable clinical operating points.
* **Unexpected Direction (Decision Curve Net-Benefit Optimization Over Metric Tuning):** Calibrate models using Decision Curve Analysis (DCA) to maximize clinical net benefit across the threshold range of 0.6 to 0.8, directly penalizing overconfident false alerts. *Claims support:* DCA accounts for the relative trade-off between true-positive identification and false-positive burdens, outperforming raw AUROC/AUPRC tuning in high-risk medical alerts.

---

#### Question 8: Hybrid Neural-Mechanistic Modeling for Oncology Pharmacokinetics
* **What is known:** Purely statistical deep learning models frequently achieve high internal AUCs but fail externally due to data distribution shifts and biological opacity. Compartmental pharmacometrics (e.g., Friberg models) encode biological first principles but struggle with complex multi-cycle cumulative toxicities and sparse sampling.
* **What is not known:** How to seamlessly interface Universal Differential Equations (UDEs) and neural ordinary differential equations with physiological transit compartments to track acute and cumulative myelosuppression.
* **Direction 1 (Universal Differential Equations for Hematopoiesis and Chemotoxicity):** Combine Friberg maturation transit compartments with neural ordinary differential equations (UDEs) to model non-linear peripheral cell declines, nadirs, and rebound kinetics. *Claims support:* UDE frameworks combine mechanistic compartmental models with neural networks, outperforming traditional Bayesian methods in sparse data while guaranteeing biological plausibility.
* **Direction 2 (Mechanistically Constrained Physiologically Based PK Fusion):** Embed physiologically based clearance pathway equations directly into deep neural network architectures as structural inductive biases. *Claims support:* Integrating deep learning with mechanistic compartmental PK models implicitly enforces mass balance and physiological constraints, drastically reducing curve-fitting and out-of-distribution estimation errors.
* **Unexpected Direction (Dynamic Peripheral Immune-Transit Feedback Modeling):** Incorporate early post-treatment white blood cell ratios (Day 8 monocytes and lymphocytes) as feedback terms in stem cell transit models to capture hematopoietic reserve. *Claims support:* Day 8 monocyte counts ($< 51/\mu\text{L}$) and lymphocyte counts ($< 994/\mu\text{L}$) independently discriminate failure of bone marrow recovery and treatment suspension, serving as dynamic clinical proxies for hematological resilience.

---

#### Question 9: Standardized L3 CT Body Composition Metrics and Sarcopenic Thresholds
* **What is known:** Skeletal muscle index ($\text{SMI} = \text{area} / \text{height}^2$) and mean attenuation at L3 are standard surrogates for whole-body muscularity and myosteatosis. Diagnostic cut-offs (e.g., Prado criteria: SMI $< 38.5 \text{ cm}^2/\text{m}^2$ for women) predict severe toxicity and poor survival in ovarian and breast cancers.
* **What is not known:** The exact normative and sex/BMI-specific thresholds in gynecologic cancer patients receiving taxane/platinum regimens that trigger Grade $\ge 3$ toxicities.
* **Direction 1 (Stratified Multi-Metric Body Composition Phenotyping):** Establish combined thresholds incorporating both SMI ($< 38.5 \text{ cm}^2/\text{m}^2$) and muscle attenuation ($< 41 \text{ HU}$ for $\text{BMI} < 25$; $< 33 \text{ HU}$ for $\text{BMI} \ge 25$) to define high-risk "sarcopenic myosteatosis." *Claims support:* Sarcopenia and myosteatosis independently increase chemotherapy-induced toxicity and hospitalizations; low skeletal muscle density is an even stronger predictor of adverse events than muscle mass alone.
* **Direction 2 (Automated 3D Deep U-Net L3 Segmentation and Attenuation Profiling):** Deploy validated 3D U-Net pipelines on standardized axial L3 slices utilizing -29 to +150 HU ranges to automate high-throughput SMI and visceral fat area extraction. *Claims support:* Automated 3D CNNs segment L3 muscle with Dice coefficients $> 0.95$ within seconds, reliably extracting SMI and muscle attenuation across heterogeneous retrospective oncology cohorts.
* **Unexpected Direction (Visceral-to-Subcutaneous Adipose Ratio as a Drug Disposition Modifier):** Include the visceral-to-subcutaneous fat area ratio and visceral fat area ($> 100 \text{ cm}^2$) alongside SMI to model lipophilic taxane sequestration and altered clearance. *Claims support:* High visceral fat alters drug distribution and blood flow, with visceral fat area and fat-to-lean mass ratios strongly correlating with severe dose-limiting toxicities in solid tumors.

---

#### Question 10: L3 CT Muscle Cross-Sectional Area to Predict Creatinine Excretion and Carboplatin Exposure
* **What is known:** Endogenous creatinine production is directly proportional to total skeletal muscle mass. In sarcopenic patients, low muscle mass leads to spuriously low or "normal" serum creatinine, causing standard formulas (e.g., Cockcroft-Gault) to overestimate GFR and overdose carboplatin.
* **What is not known:** How to formally replace body weight descriptors in GFR formulas with direct CT-derived L3 skeletal muscle cross-sectional area to predict carboplatin AUC and avoid severe myelosuppression.
* **Direction 1 (CT-Muscle-Derived Creatinine Generation Modeling):** Predict 24-hour baseline creatinine excretion rate directly from L3 cross-sectional muscle area using deep learning, substituting it into clearance equations to compute true carboplatin elimination. *Claims support:* Cross-sectional muscle area at L3 correlates strongly with total muscle mass and creatinine excretion ($R^2 = 0.86$); deep learning body composition models reliably predict creatinine excretion from L3 scans.
* **Direction 2 (Combined Morphometric-Pharmacokinetic Dosing Models):** Integrate L3 muscle area into the non-renal and renal clearance components of the Calvert formula to eliminate weight-based biases in overweight and cachectic patients. *Claims support:* Discrepancies between total weight and lean mass heavily bias Cockcroft-Gault estimations; using true CT muscle area prevents carboplatin overexposure and subsequent severe thrombocytopenia and neutropenia.
* **Unexpected Direction (Discordance-Triggered Renal Dosing Safeguard):** Implement an automated flagging mechanism when CT-derived muscle mass is discordant with serum creatinine levels to force the clinical inclusion of cystatin C in the Calvert calculation. *Claims support:* CT-defined sarcopenia produces a $> 30\%$ discordance between creatinine- and cystatin C-based eGFR (OR 1.90), directly identifying patients at high risk for toxic overexposure if dosed via creatinine alone.

---

### 3. Patterns in the Research Directions

#### Clear and Systematic Patterns:
1. **Convergence on Mechanistic Hybridization Over Pure Deep Learning:** Across almost all domains (imaging, pharmacokinetics, and clinical prediction), purely statistical or unconstrained black-box models consistently show high risk of failure under out-of-distribution testing. The universal pattern is to constrain neural architectures with physiological, physical, or anatomical first principles (e.g., Friberg hematopoiesis transit compartments, PBPK clearance pathways, and mass-balance equations).
2. **Body Composition as the Critical Latent Driver of Pharmacokinetic Variability:** Standard BSA- and total-weight-based dosing formulas uniformly fail in sarcopenic and obese patients. CT-derived L3 metrics (SMI, myosteatosis, visceral-to-subcutaneous fat ratio) repeatedly emerge as the mechanistic bridge explaining why identical drug doses cause divergent systemic exposures ($C_{\max}$, AUC, $T_{C > 0.05}$) and Grade $\ge 3$ myelosuppression.
3. **Rigorous Anatomical and Statistical Constraints in Image Harmonization:** Data harmonization across multi-center scanners cannot rely on unguided adversarial translation. A prominent pattern is the enforcement of structural identity: precomputed anatomical segmentations, tissue statistic losses, differentiable texture constraints, and cycle-consistency are required to prevent generative hallucinations of soft tissues.
4. **Separation of Discriminative Learning and Probability Calibration:** In severe toxicity prediction, cost-sensitive learning or asymmetric weighting is systematically required to drive sensitivity above 95%, but this invariably distorts predicted probability distributions. The universal methodological pattern is to decouple feature learning from decision calibration using post-hoc methods (Platt scaling, isotonic regression, out-of-fold threshold tuning, and Decision Curve Analysis).
5. **Strict Multi-Center Validation to Avoid Optimistic Overfitting:** Across radiomics, genomics, and clinical tabular data, leak-free validation architectures—specifically leave-one-center-out cross-validation where all preprocessing, threshold selection, and feature selection occur strictly within the training loop—are essential for establishing transportability.

#### Unexpected and Cross-Cutting Patterns:
1. **The Dynamic Informational Value of Early Post-Treatment Biomarkers:** While baseline genomics and static body composition predict initial disposition, early post-treatment hematological dynamics (specifically Day 8 monocyte and lymphocyte counts) serve as potent dynamic readouts of bone marrow reserve, capturing non-linear patient trajectories that static models miss.
2. **Dual-Marker Renal Compensation and Discordance:** Creatinine and cystatin C exhibit inverse biases: creatinine overestimates GFR in low-muscle-mass patients, while cystatin C is susceptible to distortion by high adiposity and systemic inflammation. Combining them within CKD-EPI equations, especially when guided by CT-derived body composition discordance flags, creates a self-correcting biomarker system.
3. **Vehicle/Transporter Confounding in Taxane PK:** Paclitaxel pharmacokinetics cannot be predicted by metabolic enzymes alone. The solvent vehicle (Cremophor EL) actively inhibits efflux transporters (ABCB1) and micellar-binds unbound drug, masking underlying genetic differences except when long infusions, low doses, or specific haplotype combinations are accounted for.

---

### 4. Reasoning About the Most Promising Directions

To achieve the defined goal—predicting Grade $\ge 3$ toxicities (neutropenia, anemia, severe fatigue, GI adverse events) with $\ge 95\%$ sensitivity in gynecologic cancer patients receiving first-line carboplatin and paclitaxel—the framework must eliminate systematic biases at every tier of the multimodal pipeline. 

The imaging module must extract highly reliable, scanner-invariant quantitative metrics from routine abdominopelvic CT scans. Because standard CycleGANs risk hallucinating boundary shifts between muscle, fat, and visceral compartments, applying anatomical segmentation-guided tissue statistic losses combined with SSIM and differentiable texture regularization represents the most robust path. These harmonized axial L3 scans can then yield uncorrupted skeletal muscle index (SMI), mean muscle attenuation (myosteatosis), and visceral-to-subcutaneous fat ratios.

On the pharmacokinetic front, purely data-driven mapping cannot account for drug disposition across variable patient bodies. Carboplatin toxicity is directly governed by renal overestimation; integrating CT-measured muscle cross-sectional area with combined CKD-EPI creatinine-cystatin C equations within the Calvert formula mechanistically prevents carboplatin overdose in sarcopenic women. Simultaneously, paclitaxel disposition is heavily non-linear and lipophilic: feeding CT-derived muscle and adipose metrics into semi-mechanistic volume of distribution ($V_d$) and clearance equations—while constraining metabolic pathways to functional CYP2C8, CYP3A4, and ABCB1 variants—accurately forecasts supratherapeutic $C_{\max}$ and extended time above toxic thresholds ($T_{C > 0.05}$).

Finally, to guarantee the benchmark of $\ge 95\%$ sensitivity without inundating clinicians with false-positive alerts, multimodal integration must rely on an asymmetric cost-sensitive loss function combined with post-hoc probability recalibration and out-of-fold threshold selection. Evaluating this unified architecture via leave-one-center-out cross-validation ensures scanner-invariance, mechanistic explainability, and multi-center transportability.

---

### 5. Summary of Promising Directions

1. **Anatomy-Guided Generative CT Harmonization with Tissue-Specific Loss Constraints**  
   Harmonizing multi-center abdominopelvic CT scans across heterogeneous scanner vendors, slice thicknesses, and reconstruction kernels is essential to avoid corrupting downstream body composition extraction. Standard CycleGANs often suffer from distribution matching errors that invert tissue intensities or shift anatomical margins. The most promising approach is to employ an image-domain cycle-consistent deep translation network (e.g., switchable CycleGAN or StarGAN) augmented with precomputed anatomical segmentation guidance (using tools like TotalSegmentator) and a regional tissue statistic loss. This penalizes mean intensity deviations within skeletal muscle, subcutaneous fat, and visceral adipose tissue compartments while enforcing structural similarity (SSIM). This ensures scanner-invariance, eliminates anatomical hallucinations, and preserves precise L3 boundaries for quantitative feature extraction.

2. **Dual-Marker (Creatinine + Cystatin C) CKD-EPI Clearance Dynamics in the Calvert Formula**  
   Carboplatin toxicity, particularly severe thrombocytopenia and neutropenia, is mechanistically driven by renal drug elimination. In gynecologic cancer patients, muscle wasting frequently lowers baseline creatinine production, causing creatinine-only formulas (like Cockcroft-Gault) to overestimate GFR and overdose 10%–20% of patients. Implementing the 2021 race-free CKD-EPI combined creatinine-cystatin C equation within the Calvert formula ($\text{Dose} = \text{AUC} \times [\text{eGFR}_{\text{cr-cys}} + 25]$) provides the most unbiased estimate of carboplatin clearance across all body mass index categories. Cystatin C is freely filtered and independent of muscle mass, while creatinine moderates non-renal fluctuations, yielding an accurate, standardized clearance metric that directly lowers severe hematotoxicity risks.

3. **Semi-Mechanistic Pharmacokinetic Modeling Scaling Volume of Distribution by CT Body Composition**  
   Standard body surface area (BSA) formulas fail to explain the 4- to 10-fold variation observed in paclitaxel disposition. Because paclitaxel is a lipophilic, highly protein-bound drug, its distribution volume ($V_d$) depends heavily on the ratio of lean muscle mass to adipose tissue. Incorporating CT-derived L3 skeletal muscle area and visceral fat area directly as scaling covariates on $V_d$ within a two-compartment semi-mechanistic pharmacokinetic model provides an accurate estimation of individual drug exposure. This architecture directly captures how low skeletal muscle mass decreases $V_d$, causing supratherapeutic peak concentrations ($C_{\max}$) and prolonged duration above the $0.05\ \mu\text{mol/L}$ toxicity threshold.

4. **CT-Derived Muscle Mass Adjustment of Endogenous Creatinine Excretion**  
   To resolve the fundamental failure of serum creatinine as a filtration marker in cachectic or sarcopenic cancer patients, deep learning segmentation can be used to extract the exact cross-sectional muscle area at the L3 vertebral level to estimate true 24-hour creatinine excretion. Muscle area at L3 correlates strongly with total muscle mass ($R^2 = 0.86$) and physiological creatinine production. Integrating CT-derived muscle mass into the renal clearance component of the Calvert formula prevents the spuriously normal creatinine values of sarcopenic women from masking renal impairment. This directly circumvents severe carboplatin overexposure without requiring cumbersome 24-hour urine collections.

5. **Gene-Gene Pathway Interaction Modeling Restricting CYP2C8, CYP3A4, and ABCB1 Variants**  
   Paclitaxel elimination is governed by hepatic biotransformation (primarily via CYP2C8 to $6\alpha$-hydroxypaclitaxel and secondarily via CYP3A4) and biliary export via ABCB1. While single-variant analyses show conflicting clinical significance, multi-locus gene-gene modeling demonstrates that compound genotypes—specifically the co-inheritance of reduced-function CYP2C8\*3 with specific ABCB1 variants (such as 2677G/T)—lead to severe reductions in paclitaxel clearance (dropping from 22.8 to 14.7 L/h). Constraining pharmacogenomic feature inputs strictly to functional, characterized alleles across this metabolic-transporter axis captures compounding genetic liabilities and explains severe myelosuppression and neuropathy in specific patient subsets.

6. **Decoupled Asymmetric Cost-Sensitive Learning with Post-Hoc Probability Recalibration**  
   To guarantee the mandatory target of $\ge 95\%$ sensitivity for Grade $\ge 3$ toxicities without triggering an unmanageable rate of false-positive alerts, classification loss formulations must assign asymmetric penalties to false negatives (e.g., an 8:1 penalty relative to false positives). Because aggressive weighting systematically miscalibrates predicted probability outputs, the learning pipeline must decouple discriminative loss optimization from probability calibration. Applying post-hoc recalibration (such as Platt scaling or isotonic regression) and out-of-fold Youden-based threshold calibration on validation splits ensures that the model operates at $\ge 95\%$ sensitivity while restoring reliable probability calibration for clinical decision-making.

7. **Universal Differential Equations (UDE) for Hybrid Neural-Mechanistic Hematopoiesis Modeling**  
   Baseline static models cannot accurately track non-linear hematopoietic decline, nadir depth, and subsequent rebound. Implementing Universal Differential Equations (UDEs) that fuse the classical Friberg semi-mechanistic maturation transit compartment model with neural ordinary differential equations enables the system to capture dynamic cell turnover. By embedding physiological mass-balance and maturation transit steps as structural inductive biases, the neural component learns complex, multi-cycle myelosuppressive and cumulative fatigue trajectories from sparse blood counts, preventing unconstrained black-box overfitting while outperforming standard Bayesian population approaches.

8. **Dynamic Integration of Early Post-Treatment Hematological Resiliency Biomarkers**  
   Static pre-treatment predictors miss individual host susceptibility and dynamic hematopoietic reserve. Incorporating intermediate post-treatment laboratory values—specifically Day 8 monocyte counts ($< 51/\mu\text{L}$) and lymphocyte counts ($< 994/\mu\text{L}$) alongside pre-treatment baseline neutrophil counts—significantly improves predictive performance (AUROC increasing from 0.73 to 0.82). These Day 8 indices act as sensitive phenotypic readouts of bone marrow suppression and microenvironmental shock, providing an early dynamic warning signal to forecast treatment delays, febrile neutropenia, and severe adverse events before Cycle 2.

9. **Multi-Parametric CT Phenotyping of Sarcopenic Myosteatosis and Adipose Partitioning**  
   Relying solely on skeletal muscle index (SMI) misses critical qualitative tissue alterations that govern drug disposition and toxicity. Incorporating both quantitative muscle mass (SMI, $< 38.5\ \text{cm}^2/\text{m}^2$) and skeletal muscle attenuation (SMRA, reflecting myosteatosis via mean Hounsfield units $< 41\ \text{HU}$ in normal weight or $< 33\ \text{HU}$ in overweight individuals), along with the visceral-to-subcutaneous adipose tissue ratio, provides a comprehensive host phenotype. Myosteatosis acts as a physical barrier to capillary perfusion and oxygen diffusion, directly predisposing patients to severe functional fatigue, prolonged systemic drug exposure, and heightened hematologic toxicities.

10. **Strict Leave-One-Center-Out (LOCO) External Transportability Validation**  
    To ensure that the multimodal predictive framework is truly generalizable across distinct clinical institutions, model training and validation must utilize a leave-one-center-out cross-validation framework. Predictive pipelines must strictly embed all image harmonization parameters, feature selection steps, and decision threshold calibrations inside the cross-validation resampling loops. Isolating each medical center entirely as an external holdout verifies scanner-invariance, guards against hidden stratification, and proves that the multimodal framework can maintain its $\ge 95\%$ sensitivity benchmark when deployed across diverse clinical environments.

---

## Unexpected Connections

Unexpected connection 1:
* Claims: 
  * After adjustment for potential confounders, computed tomography (CT)-defined sarcopenia and high adiposity were both associated with a greater than 30% discordance in estimated glomerular filtration rate (eGFR on the basis of the serum level of cystatin C minus creatinine-based eGFR [eGFRcr]), with odds ratios of 1.90 (1.12–3.24) and 2.01 (1.15–3.52), respectively.
  * Studies report that low muscle mass is the most important non-glomerular filtration rate (non-GFR) determinant of serum creatinine in patients with cancer, whereas high adiposity significantly affects cystatin C.
  * In a pharmacokinetic evaluation of carboplatin dosing, the CKD-EPI (creatinine-cystatin C) estimator underestimated carboplatin exposure in a body mass index (BMI)-dependent manner, ranging from +0.4% in normal-weight patients to −7.0% in overweight patients and −17.8% in patients with obesity.
  * When estimating glomerular filtration rate (GFR) for carboplatin dosing, recommendations advise using body surface area (BSA)-adjusted estimated GFR (in mL/min) derived from validated equations such as the Chronic Kidney Disease Epidemiology Collaboration (CKD-EPI) 2021 or European Kidney Function Consortium (EKFC) equations, utilizing combined creatinine-cystatin C equations whenever possible, and avoiding both the Cockcroft-Gault (CG) equation and race-based adjustments.
  * An explainable artificial intelligence (XAI) predictive system should not blindly accept baseline glomerular filtration rate (GFR) values in electronic health records (EHRs) derived from the Cockcroft-Gault formula, but should instead prioritize and assign the highest weight to true GFR calculated using the Chronic Kidney Disease Epidemiology Collaboration (CKD-EPI) 2021 combined equation.
* Reasoning: Clinical oncology dosing paradigms and AI decision-support systems favor the combined creatinine–cystatin C equation ($\text{eGFR}_{\text{cr-cys}}$) under the mathematical assumption that single-marker non-renal biases cancel out. However, in sarcopenic obesity, muscle depletion and adipose expansion introduce opposing, non-canceling non-GFR confounders: sarcopenia suppresses serum creatinine (falsely elevating $\text{eGFR}_{\text{cr}}$), whereas adipose excess elevates cystatin C (falsely depressing $\text{eGFR}_{\text{cys}}$). This dual discordance ($>30\%$ discrepancy) distorts the combined estimate, producing a systematic underestimation of carboplatin exposure that scales with adiposity (up to $-17.8\%$ in obesity). Blindly integrating standard $\text{eGFR}_{\text{cr-cys}}$ into Calvert clearance equations introduces systematic body-composition-dependent error.
* Novelty: Known: Sarcopenia artificially lowers serum creatinine, and high adiposity affects cystatin C. Not known: Current oncology dosing guidelines recommend combined $\text{eGFR}_{\text{cr-cys}}$ as an unreserved gold standard; the failure mode where CT-defined sarcopenic obesity induces significant equation discordance that directly skews carboplatin Calvert exposure dynamics is unrecognized in clinical practice. Strict novelty judgment: Partially known in isolated nephrology and pharmacokinetic cohorts, but novel as an unrecognized failure mode in oncology toxicity modeling.
* Relevance: Instead of feeding raw $\text{eGFR}_{\text{cr-cys}}$ into Calvert clearance formulas, harmonized CT body composition metrics (L3 skeletal muscle index and visceral adipose tissue area) should serve as explicit physiological de-biasing covariates in a pre-clearance neural module. This module reconciles discordant serum creatinine and cystatin C values to infer a de-confounded GFR prior to Calvert exposure calculation, preventing carboplatin underestimation and false-negative toxicity predictions in sarcopenic obese patients.

Unexpected connection 2:
* Claims:
  * When GE BONE reconstruction kernels were harmonized to a reference Siemens B30f reconstruction kernel, intensities in certain regions of the skeletal muscle and subcutaneous adipose tissue (SAT) were inverted, producing anatomical hallucinations.
  * In cycleGAN and multipath cycleGAN models, skeletal muscle and subcutaneous adipose tissue (SAT) intensities are inverted, resulting in anatomical hallucinations, whereas using anatomical guidance as a regularization constraint causes hallucinations in the regions of interest to disappear.
  * Studies report that lower Hounsfield units (HU) of skeletal muscle tissue reflect myosteatosis, whereas increased HU of adipose tissue has been suggested to reflect reduced triglyceride content, inflammation, edema, or fibrosis.
  * In body composition segmentation, the algorithm uses standardized Hounsfield unit (HU) ranges of -29 to +150 HU for skeletal muscle (SM), -150 to -50 HU for visceral adipose tissue (VAT), and -190 to -30 HU for subcutaneous adipose tissue (SAT)...
* Reasoning: Cycle-consistent deep generative models (e.g., CycleGAN) trained to standardize sharp or bone reconstruction kernels to reference soft kernels minimize distribution-matching losses by suppressing high-frequency noise. In boundary interfaces between skeletal muscle and adipose tissue, this translation can cause local intensity inversions: skeletal muscle attenuation is artificially lowered, while subcutaneous adipose attenuation is artificially raised. Because radiological definitions rely on exact Hounsfield unit (HU) thresholds ($-29$ to $+150\text{ HU}$ for muscle; $-190$ to $-30\text{ HU}$ for adipose), these generative artifacts directly mimic true biological myosteatosis and adipose inflammation. Unconstrained deep translation models can thus synthesize false-positive image biomarkers of cachexia, degrading the specificity of downstream toxicity models.
* Novelty: Known: CycleGAN architectures can produce intensity inversion artifacts during CT kernel translation; low muscle HU and elevated adipose HU are established imaging biomarkers of myosteatosis and tissue inflammation. Not known: The cross-disciplinary insight that deep translation kernel harmonization directly acts as a generator of synthetic myosteatosis and inflammation artifacts—confounding downstream radiomic and pharmacodynamic toxicity predictions—is unrecognized in predictive oncology. Strict novelty judgment: Novel cross-domain connection bridging deep generative translation mechanics with clinical radiomic biomarker validity.
* Relevance: To ensure anatomical and radiomic fidelity, the CT deep translation loss function must incorporate an anatomically gated Hounsfield preservation constraint. By conditioning translation on frozen segmentation masks, the loss explicitly penalizes intensity transitions that artificially cross physiological biomarker thresholds (specifically penalizing drops below $+30\text{ HU}$ in muscle voxels and increases above $-50\text{ HU}$ in adipose voxels). This harmonizes high-frequency kernel noise while preventing the generation of synthetic myosteatosis.

Unexpected connection 3:
* Claims:
  * A recent analysis in 184 patients with esophageal cancer reported that skeletal muscle or adipose tissue measures were not superior to BSA in explaining paclitaxel PK, specifically the paclitaxel metabolic elimination rate (VM EL ).
  * Pharmacokinetic analysis results indicate that muscle mass affects paclitaxel volume of distribution, and consequently maximum concentration, but not clearance.
  * Because studies report that paclitaxel is described by complex 3-compartment, non-linear pharmacokinetics (PK), relationships with treatment outcomes cannot be explained using simple PK metrics such as clearance.
  * The duration of time for which plasma concentrations of the anticancer drug paclitaxel remain above a threshold concentration of 0.05 μmol/L is an important determinant of both the therapeutic efficacy and the toxicity of the drug.
  * Low muscle mass increases paclitaxel maximum concentration by decreasing volume of distribution, which likely explains the higher incidence of paclitaxel toxicity.
  * Based on the simulation threshold, patients with SMA >7,080 mm 2 should receive the standard 1-hour paclitaxel infusion, patients with SMA 4,907–7,080 mm 2 should receive a 2-hour infusion, and patients with SMA <4,907 mm 2 should receive a 3-hour infusion.
* Reasoning: Linear pharmacokinetic studies often dismiss CT-derived skeletal muscle metrics because muscle mass does not correlate with paclitaxel metabolic clearance ($VM_{EL}$) better than body surface area (BSA). However, paclitaxel disposition is non-linear and saturable (Michaelis–Menten kinetics), with severe hematologic toxicity and fatigue driven by peak concentration ($C_{\max}$) and time above the threshold concentration ($T_{C > 0.05\ \mu\text{mol/L}}$). Muscle mass scales the central and peripheral volume of distribution ($V_d$). In sarcopenic patients, a contracted $V_d$ spikes $C_{\max}$ well above the Michaelis constant ($K_m$), saturating hepatic elimination pathways into zero-order dynamics. This saturation prolongs $T_{C > 0.05\ \mu\text{mol/L}}$ without altering the underlying baseline metabolic clearance rate. Dismissing muscle metrics based on clearance models is therefore an artifact of applying linear pharmacokinetic assumptions to a saturable system.
* Novelty: Known: Paclitaxel exhibits saturable elimination where $T_{C > 0.05\ \mu\text{mol/L}}$ predicts severe toxicities; low muscle mass correlates with reduced distribution volume. Not known: The formal resolution of the clinical "clearance invariance" paradox—explaining why linear population PK models fail to identify muscle mass as a significant covariate while muscle-driven $V_d$ contraction drives non-linear metabolic saturation and toxicity—has not been utilized to structure pathway-restricted pharmacokinetic modeling pipelines. Strict novelty judgment: Partially known mechanistically, but novel as a structured formulation for multimodal toxicity modeling.
* Relevance: In the mechanistic pharmacokinetic component, paclitaxel disposition should be structured as a non-linear, multi-compartment model where CT-derived L3 skeletal muscle area is assigned strictly as a scaling covariate on volume of distribution ($V_d$), while genomic variants (CYP2C8/CYP3A4) govern maximum elimination capacity ($V_{\max}$). The resulting simulated non-linear exposure parameters ($C_{\max}$ and $T_{C > 0.05\ \mu\text{mol/L}}$), rather than clearance or linear AUC, should be extracted as the primary drivers for Grade $\ge 3$ neutropenia and severe fatigue.

Unexpected connection 4:
* Claims:
  * In population pharmacokinetic analyses of paclitaxel, Henningsson and colleagues concluded that the CYP2C8 genotype did not impact the clearance of unbound paclitaxel, whereas Bergmann and colleagues reported a small effect of the CYP2C8*3 variant on paclitaxel clearance that may depend on the ABCB1 genotype.
  * According to a published study, even when a pharmacogenetic difference in the pharmacokinetics of the anticancer agent paclitaxel has been demonstrated, such as for the cytochrome P450 variants CYP2C8*3 and CYP2C8*4, its clinical relevance is limited because the effect size is small.
  * Patients carrying the 2677G/T and CYP2C8*1/*3 alleles have a significantly lower clearance of paclitaxel (median 14.7 l/hr, 95% CI 8.4–17.8) compared to patients carrying the 2677G/T and CYP2C8*1/*1 alleles (median 22.8 l/hr, 95% CI 19.3–25.5).
  * Patients who are heterozygous for the G/A alleles at position 2677 of the ABCB1 gene exhibit a significantly higher paclitaxel clearance compared to those with most other ABCB1 variants. Furthermore, when stratified by the ABCB1 G2677T/A genotype, patients who are heterozygous for the CYP2C8*3 variant show a lower clearance of paclitaxel.
  * Preclinical observations report that Cremophor EL inhibits ABCB1 function, and previous studies also report that metabolism rather than transport serves as the primary elimination pathway for paclitaxel.
  * The transporter proteins OATP1B1 (encoded by SLCO1B1) and OATP1B3 (encoded by SLCO1B3) mediate the uptake of paclitaxel from the blood into hepatocytes for metabolism, while ABCB1 expels paclitaxel through the bile; all three proteins are associated with paclitaxel-induced neuropathy.
* Reasoning: Pharmacogenomic literature contains contradictory findings regarding whether CYP2C8 loss-of-function variants (*3 or *4) meaningfully alter paclitaxel clearance. ABCB1-mediated biliary excretion and CYP2C8/CYP3A4 hepatic oxidation function as parallel, mutually buffering elimination routes. When ABCB1 efflux activity is normal, biliary excretion buffers paclitaxel elimination, masking CYP2C8 deficiencies and causing single-gene pharmacogenetic studies to report negligible effect sizes. However, when ABCB1 function is compromised—either genetically (e.g., in ABCB1 2677G/T carriers) or pharmacologically via Cremophor EL vehicle inhibition—biliary transport is restricted, shunting paclitaxel elimination entirely toward CYP2C8. Under this restricted state, CYP2C8*3 alleles cause paclitaxel clearance to collapse (from $22.8$ to $14.7\text{ L/h}$). ABCB1 thus acts as an epistatic, permissive gate that determines the phenotypic penetrance of CYP2C8 mutations.
* Novelty: Known: Functional polymorphisms in CYP2C8 and ABCB1 exist, and Cremophor EL can inhibit ABCB1 in vitro. Not known: The clinical significance of CYP2C8 loss-of-function variants is conditional on ABCB1 transport capacity. Treating CYP2C8 and ABCB1 as independent additive features overlooks this epistatic gating mechanism, which explains why single-gene analyses frequently dismiss CYP2C8 variants as clinically irrelevant. Strict novelty judgment: Partially known in isolated pharmacogenetic subsets, but novel as a formal non-linear epistatic constraint for predictive machine learning models.
* Relevance: Within the pathway-restricted pharmacogenomic component, CYP2C8, CYP3A4, and ABCB1 should not be represented as independent, additive tabular features. Instead, they should be parameterized as a coupled metabolic-efflux interaction block. In this block, ABCB1 genotype and Cremophor EL exposure govern hepatic retention time, which dynamically scales the effect of CYP2C8*3 and CYP3A4 variants on simulated paclitaxel clearance and toxicity risk.

---

## References

[1] **[Common Terminology Criteria for Adverse Events (CTCAE) v5.0](https://dctd.cancer.gov/research/ctep-trials/for-sites/adverse-events/ctcae-v5-8x11.pdf)**  
cancer.gov

[2] **[NCI CTCAE v5 hematologic toxicity](https://doctorabad.com/uptodate/d/image.htm?imageKey=HEME/64984)**  
doctorabad.com

[3] **[Abraxane, INN-paclitaxel](https://www.ema.europa.eu/en/documents/product-information/abraxane-epar-product-information_en.pdf)**  
europa.eu

[4] **[Common Terminology Criteria for Adverse Events (CTCAE) | NCI EVS](https://evs.nci.nih.gov/ftp1/CTCAE/CTCAE_4.03/Archive/CTCAE_4.0_2009-05-29_QuickReference_8.5x11.pdf)**  
nih.gov

[5] **[Criteria for Adverse Events (CTCAE) Version 4.03፡ for safety/toxicity Supplementary material 1](https://www.dovepress.com/get_supplementary_file.php?f=289014.pdf)**  
dovepress.com

[6] **[Incidence of Chemotherapy-induced Severe Neutropenia in Nadir Period in Gynecologic Cancer Patients Receiving Carboplatin and Paclitaxel](https://he02.tci-thaijo.org/index.php/tjog/article/download/271421/186159/1222858)**  
tci-thaijo.org

[7] **[Adverse affects of Paclitaxel and Carboplatin Combination Chemotherapy in Epithelial Gynecologic Cancer](https://w1.med.cmu.ac.th/obgyn/files/2022/01/29-Kietpeerakool-2005-3.pdf)**  
cmu.ac.th

[8] **[Experience With the Management of Neutropenia in Gynecologic Cancer Patients Receiving Carboplatin-Based Chemotherapy](https://pubmed.ncbi.nlm.nih.gov/14766252/)**  
nih.gov

[9] **[Response to and toxicity of weekly paclitaxel and carboplatin in patients with stage IIIC‐IV ovarian cancer and poor general](https://www.spandidos-publications.com/10.3892/mco.2021.2449/download)**  
spandidos-publications.com

[10] **[Dose-dense Neoadjuvant Chemotherapy With Paclitaxel and Carboplatin in Cervical Cancer: Efficacy on Pathological Response](https://ar.iiarjournals.org/content/anticanres/41/1/497.full-text.pdf)**  
iiarjournals.org

[11] **[RUBY Part 1 Safety Profile | JEMPERLI (dostarlimab-gxly)](https://www.jemperlihcp.com/safety-profile/ruby-trial/)**  
jemperlihcp.com

[12] **[Chemotherapy-Induced Anemia | Oncohema Key](https://oncohemakey.com/chemotherapy-induced-anemia/)**  
oncohemakey.com

[13] **[Hematological Side Effects Management of Paclitaxel - Carboplatin Chemotherapy in Lung Cancer](https://jurnal.unimus.ac.id/index.php/APKKM/article/download/11745/pdf)**  
unimus.ac.id

[14] **[Principles of chemotherapy Chemotherapy first coined by Paul Ehrlich Aim to selectively destroy cancer cells whilst relatively s](https://www.baus.org.uk/_userfiles/pages/files/professionals/bsot/TJW-Chemotherapy-and-Radiotherapy.pdf)**  
baus.org.uk

[15] **[Assessment of Chemotherapy-Related Toxicities and Quality of Life Among Cancer Patients Receiving Combination Regimens](https://www.cmhrj.com/index.php/cmhrj/article/download/539/337)**  
cmhrj.com

[16] **[Anemia requiring transfusion in breast cancer patients on dose-dense chemotherapy: Prevalence, risk factors, cost and effect on disease outcome](https://search.proquest.com/openview/d4e1aa7e70701f1f30789974d780fdbf/1?pq-origsite=gscholar&cbl=326297)**  
proquest.com

[17] **[Transfusion Practice Patterns in Cancer Patients with Anemia: A Retrospective Study from a Single Oncology Center in Najran, Sau](http://waocp.com/journal/index.php/apjcc/article/view/1536/2786)**  
waocp.com

[18] **[Hemorrhagic Gastropathy From Paclitaxel-Carboplatin Combination Chemotherapy](https://journals.lww.com/acgcr/fulltext/2025/08000/hemorrhagic_gastropathy_from.8.aspx)**  
lww.com

[19] **[Fatigue and cancer drugs](https://www.cancerresearchuk.org/about-cancer/treatment/cancer-drugs/side-effects/fatigue)**  
cancerresearchuk.org

[20] **[Pathophysiology of Cancer-Related Fatigue - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3281752/)**  
nih.gov

[21] **[Avastin® (bevacizumab) Adverse Events | Ovarian Cancer](https://www.avastin.com/hcp/ovar/safety.html)**  
avastin.com

[22] **[Phase III Trial of Carboplatin and Paclitaxel... : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/00005083-200309010-00005~phase-iii-trial-of-carboplatin-and-paclitaxel-compared-with)**  
ovid.com

[23] **[A Randomized Clinical Trial of Cisplatin/Paclitaxel Versus Carboplatin/Paclitaxel as First-Line Treatment of Ovarian Cancer](https://academic.oup.com/jnci/article-pdf/95/17/1320/9835523/1320.pdf)**  
oup.com

[24] **[Slayt 1](https://www.kanser.org/saglik/upload/malign_pdf2/Gynecologic_Cancers%23NILUFER_GULER.pdf)**  
kanser.org

[25] **[Dose-dense paclitaxel once a week in combination with carboplatin every 3 weeks for advanced ovarian cancer: a phase 3, open-label, randomised controlled trial - PubMed](https://pubmed.ncbi.nlm.nih.gov/19767092/)**  
nih.gov

[26] **[Weekly dose-dense chemotherapy in first-line epithelial ovarian, fallopian tube, or primary peritoneal carcinoma](https://www.repository.cam.ac.uk/bitstreams/ebb810fc-5d6a-486f-9ac6-e5dd507184c5/download)**  
cam.ac.uk

[27] **[Ovarian Cancer First-Line Every-3-Week Carboplatin/Paclitaxel vs Weekly Dose-Dense Regimens - The ASCO Post](https://ascopost.com/news/june-2022/ovarian-cancer-first-line-every-3-week-carboplatinpaclitaxel-vs-weekly-dose-dense-regimens/)**  
ascopost.com

[28] **[1897-Ovarian advanced cARBOplatin and PACLitaxel weekly | eviQ](https://www.eviq.org.au/getmedia/2f9252e9-fee2-4d8a-ad29-5de6e09871ec/ID-1897-Ovarian-advanced-cARBOplatin-and-PACLitaxel-weekly-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[29] **[Weekly vs. Every-3-Week Paclitaxel and Carboplatin for Ovarian Cancer](https://scholarworks.indianapolis.iu.edu/bitstream/1805/11130/1/chan_2016_weekly.pdf)**  
iu.edu

[30] **[Dose-dense regimen versus conventional three-weekly paclitaxel combination with carboplatin chemotherapy in first-line ovarian cancer treatment: a systematic review and meta-analysis](https://search.proquest.com/openview/17d4e352913e6869a9e2e333975aa9f2/1?pq-origsite=gscholar&cbl=54971)**  
proquest.com

[31] **[Symptom Management Myelosuppression Grading Leukopenia and Neutropenia](https://my.methodistcollege.edu/ICS/icsfs/mm/cameron%2C_kathy_presentation_slides_pdf.pdf?target=b7279b4a-3799-4217-8779-64783f191052)**  
methodistcollege.edu

[32] **[Day 8 monocyte and lymphocyte counts as a novel and early predictor for discontinuation in gynecologic cancer patients receiving paclitaxel and carboplatin therapy: a retrospective observational study](https://search.proquest.com/openview/848cc2073c2c16ab52221b10497ef5e0/1?pq-origsite=gscholar&cbl=2040213)**  
proquest.com

[33] **[Dosimetric parameters and absolute monocyte count can predict the prognosis of acute hematologic toxicity in cervical cancer patients undergoing](https://d-nb.info/1258946106/34)**  
d-nb.info

[34] **[Development and validation of a pre-chemotherapy nomogram integrating systemic immune- inflammation index and prognostic nutritional](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1799706/pdf)**  
frontiersin.org

[35] **[Utilizing the Prognostic Nutritional Index to Predict Chemotherapy Toxicities in Ovarian Cancer Patients: Long-Term Tertiary](https://www.gorm.com.tr/index.php/GORM/article/download/1645/1152)**  
gorm.com.tr

[36] **[Baseline inflammatory and metabolic indicators associated with early PD-1 inhibitor resistance in advanced cervical cancer: a re](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2026.1779898/pdf)**  
frontiersin.org

[37] **[The CALLY index in cancer research: a comprehensive review](https://www.frontiersin.org/journals/oncology-reviews/articles/10.3389/or.2026.1737805/pdf)**  
frontiersin.org

[38] **[Clinical Impact of Cachexia in Head and Neck Cancer Patients Who Received Chemoradiotherapy](https://search.proquest.com/openview/c4c05f3a3899d4612b85646ded0a52b5/1?pq-origsite=gscholar&cbl=3933196)**  
proquest.com

[39] **[Clinical Impact of Olaparib for Platinum-Sensitive Recurrent Ovarian Cancer](https://pdfs.semanticscholar.org/ddbf/d1866c551396809708db48a480f5aa58091b.pdf)**  
semanticscholar.org

[40] **[BRCA mutation status and olaparib-related toxicity during maintenance therapy: a real](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1789787/pdf)**  
frontiersin.org

[41] **[Blood biomarkers for neuroaxonal injury and astrocytic activation in chemotherapy- induced peripheral neuropathy](https://medicaljournalssweden.se/actaoncologica/article/download/39895/46819/119133)**  
medicaljournalssweden.se

[42] **[Neurofilament light as a predictive biomarker of unresolved chemotherapy-induced peripheral neuropathy in subjects receiving paclitaxel and carboplatin - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9481642/)**  
nih.gov

[43] **[DRUG NAME: Carboplatin](https://www.bccancer.bc.ca/drug-database-site/Drug%20Index/Carboplatin_monograph.pdf)**  
bccancer.bc.ca

[44] **[CARBOPLATIN- carboplatin injection, solution](https://dailymed.nlm.nih.gov/dailymed/getFile.cfm?setid=f4baa639-287b-4d97-923f-ce5c6add531c&type=pdf)**  
nih.gov

[45] **[pfizer.com](https://labeling.pfizer.com/showlabeling.aspx?id=4379)**  
pfizer.com

[46] **[Carboplatin Injection](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=47677091-fd20-49af-933c-c9dd2be21de9&type=display)**  
nih.gov

[47] **[Carboplatin (carboplatin) - Dosing, Coverage & Info (2026)](https://prescriberpoint.com/therapies/carboplatin-9eb057e)**  
prescriberpoint.com

[48] **[Clinical Pharmacokinetics and Dose Optimisation of Carboplatin](https://pubmed.ncbi.nlm.nih.gov/9314610/)**  
nih.gov

[49] **[Carboplatin Pharmacology](https://www.news-medical.net/health/Carboplatin-Pharmacology.aspx)**  
news-medical.net

[50] **[CARBOplatin Injection, USP](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=48aa7ef3-9f44-2a08-e054-00144ff88e88&type=display)**  
nih.gov

[51] **[Carboplatin dosing: the importance of creatinine](https://medcraveonline.com/PPIJ/PPIJ-13-00463.pdf)**  
medcraveonline.com

[52] **[Carboplatin AUC Calculator [Updated Version] - GlobalRPH](https://globalrph.com/medcalcs/carboplatin-auc-calculator-updated-version-2017/)**  
globalrph.com

[53] **[Carboplatin dosage: prospective evaluation of a simple formula based on renal function - PubMed](https://pubmed.ncbi.nlm.nih.gov/2681557/)**  
nih.gov

[54] **[Summary of Product Characteristics](https://assets.hpra.ie/products/Human/20850/Licence_PA0749-004-001_25032026161545.pdf)**  
hpra.ie

[55] **[Carboplatin Dosage Guide + Max Dose, Adjustments - Drugs.com](https://www.drugs.com/dosage/carboplatin.html)**  
drugs.com

[56] **[Carboplatin (gynae)](https://www.swagcanceralliance.nhs.uk/wp-content/uploads/2020/09/Carbo-single_agent-v2.pdf)**  
swagcanceralliance.nhs.uk

[57] **[Carboplatin and Paclitaxel (Gynae/CUP)](https://www.swagcanceralliance.nhs.uk/wp-content/uploads/2020/09/Carbo-Taxolgynae-v2.pdf)**  
swagcanceralliance.nhs.uk

[58] **[Carboplatin AUC, French Formula - Calculateur Médical - Vera](https://verahealth.ai/fr/calculate/aucc)**  
verahealth.ai

[59] **[Flashback Foreword: Carboplatin Dosage Based on... : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco.22.02865~flashback-foreword-carboplatin-dosage-based-on-renal)**  
ovid.com

[60] **[ABRAXANE (paclitaxel) Label](https://www.accessdata.fda.gov/drugsatfda_docs/label/2020/021660s047lbl.pdf)**  
fda.gov

[61] **[Equations used for calculation of eGFR and carboplatin dosing | Download Table](https://www.researchgate.net/figure/Equations-used-for-calculation-of-eGFR-and-carboplatin-dosing_tbl2_230768370)**  
researchgate.net

[62] **[Assessment of Glomerular Filtration Rate in Cancer Patients](https://search.proquest.com/openview/d78c3af49dbb84f5c6fc8517b5dee855/1?pq-origsite=gscholar&cbl=18750&diss=y)**  
proquest.com

[63] **[Calvert Formula, Jelliffe - Medical Calculator - Vera](https://verahealth.ai/calculate/aucd)**  
verahealth.ai

[64] **[Assessment of glomerular filtration rate in cancer patients](https://search.proquest.com/openview/d78c3af49dbb84f5c6fc8517b5dee855/1.pdf?pq-origsite=gscholar&cbl=18750&diss=y)**  
proquest.com

[65] **[Multi-institutional validation study of carboplatin dosing formula using adjusted serum creatinine level - PubMed](https://pubmed.ncbi.nlm.nih.gov/11156227/)**  
nih.gov

[66] **[The estimation of the kidney function and calculation of the... | Download Scientific Diagram](https://www.researchgate.net/figure/The-estimation-of-the-kidney-function-and-calculation-of-the-carboplatin-doses-in-the_fig1_362363292)**  
researchgate.net

[67] **[GFR Measurement and Chemotherapy Dosing in Patients with Kidney Disease and Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8809099/)**  
nih.gov

[68] **[Assessment of GFR in Patients with Cancer: A Statement from the American Society of Onco-Nephrology - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11321742/)**  
nih.gov

[69] **[Pharmacokinetic Study of Carboplatin Using... : Therapeutic Drug Monitoring](https://www.ovid.com/jnls/drug-monitoring/fulltext/10.1097/ftd.0000000000001328~pharmacokinetic-study-of-carboplatin-using-various)**  
ovid.com

[70] **[Analysis of Carboplatin Dosing in Patients With a Glomerular Filtration Rate Greater Than 125 mL/min: To Cap or Not to Cap? A Retrospective Analysis and Review - PubMed](https://pubmed.ncbi.nlm.nih.gov/30336729/)**  
nih.gov

[71] **[1680-Ovarian recurrent cARBOplatin and gemcitabine (day 1 cARBOplatin) | eviQ](https://www.eviq.org.au/getmedia/efe21e81-e67a-4998-8c5a-8dba39768e72/ID-1680-Ovarian-recurrent-cARBOplatin-and-gemcitabine-day-1-cARBOplatin-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[72] **[1324-Breast metastatic cARBOplatin and gemcitabine | eviQ](https://www.eviq.org.au/getmedia/268ff66a-a2e9-40b0-9dbe-af56f4017db7/ID-1324-Breast-metastatic-cARBOplatin-and-gemcitabine-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[73] **[Accuracy of glomerular filtration rate estimates among patients with cancer](https://livrepository.liverpool.ac.uk/3203047/1/982186.pdf)**  
liverpool.ac.uk

[74] **[Use of Cystatin C in Tandem with Creatinine to Improve GFR Estimation and Clinical Decision Making](https://journals.lww.com/jasn/fulltext/10.1681/asn.0000001201~use-of-cystatin-c-in-tandem-with-creatinine-to-improve-gfr)**  
lww.com

[75] **[Traditions and innovations in assessment of glomerular filtration rate using creatinine to cystatin C](https://www.ovid.com/jnls/co-nephrolhypertens/fulltext/10.1097/mnh.0000000000000854~traditions-and-innovations-in-assessment-of-glomerular)**  
ovid.com

[76] **[Calvert Formula, Traub - Medical Calculator - Vera](https://verahealth.ai/calculate/aucm)**  
verahealth.ai

[77] **[Calvert Formula, Mawer (m) - 医学计算器](https://verahealth.ai/zh/calculate/aucp)**  
verahealth.ai

[78] **[TAXOL Injection](https://www1.ndmctsgh.edu.tw/pharm/pic/medinsert/005TAX01E.pdf)**  
ndmctsgh.edu.tw

[79] **[Review Shows Paclitaxel Formulations Expand Therapeutic Index Though Toxicities Persist](https://bioengineer.org/review-shows-paclitaxel-formulations-expand-therapeutic-index-though-toxicities-persist/)**  
bioengineer.org

[80] **[Clinical Pharmacokinetics of Paclitaxel Monotherapy: An Updated Literature Review](https://search.proquest.com/openview/d0ca83aef4d99f75b2bf71c1f9df9a55/1.pdf?pq-origsite=gscholar&cbl=32335)**  
proquest.com

[81] **[DRUG NAME: Paclitaxel](https://www.bccancer.bc.ca/drug-database-site/Drug%20Index/Paclitaxel_monograph.pdf)**  
bccancer.bc.ca

[82] **[Role of formulation vehicles in taxane pharmacology](https://search.proquest.com/openview/d08370994c9997df52090d3f1cad0129/1?pq-origsite=gscholar&cbl=37283)**  
proquest.com

[83] **[Paclitaxel Injection Label](https://www.accessdata.fda.gov/drugsatfda_docs/label/2013/076131s022lbl.pdf)**  
fda.gov

[84] **[Nanomicellar Prodrug Delivery of Glucose-Paclitaxel: A Strategy to Mitigate Paclitaxel Toxicity](https://search.proquest.com/openview/f4ecff96344b5156a9470793bf60635c/1?pq-origsite=gscholar&cbl=3933144)**  
proquest.com

[85] **[Nanoparticle albumin-bound paclitaxel: a novel Cremphor-EL](https://www.tandfonline.com/doi/pdf/10.2217/17435889.2.4.415)**  
tandfonline.com

[86] **[Pharmacological Effects of Formulation Vehicles : Clinical Pharmacokinetics](https://www.ovid.com/journals/clpha/fulltext/00003088-200342070-00005~pharmacological-effects-of-formulation-vehicles-implications)**  
ovid.com

[87] **[Cremophor EL-mediated Alteration of Paclitaxel Distribution in Human Blood: Clinical Pharmacokinetic Implications](https://aacrjournals.org/cancerres/article-pdf/59/7/1454/3246913/ch079901454o.pdf)**  
aacrjournals.org

[88] **[Measurement of fraction unbound paclitaxel in human plasma - PubMed](https://pubmed.ncbi.nlm.nih.gov/10997930/)**  
nih.gov

[89] **[Mechanism-Based Pharmacokinetic Model for Paclitaxel](https://www.ovid.com/jnls/ascojco/fulltext/00005083-200110150-00010~mechanism-based-pharmacokinetic-model-for-paclitaxel)**  
ovid.com

[90] **[Formulation-dependent differences in paclitaxel distribution to anatomical sites relevant to chemotherapy-induced peripheral neuropathy](https://uu.diva-portal.org/smash/get/diva2:1917421/FULLTEXT01.pdf)**  
diva-portal.org

[91] **[Randomized Crossover Pharmacokinetic Study of Solvent-Based Paclitaxel and nab-Paclitaxel](https://aacrjournals.org/clincancerres/article-pdf/14/13/4200/2296256/4200.pdf)**  
aacrjournals.org

[92] **[Paclitaxel (Paclitaxel Protein-Bound Particles for Injectable Suspension (Albumin-Bound)) Lyophilized powder for](https://registrasiobat.pom.go.id/files/assesment-reports/01739428055.pdf)**  
pom.go.id

[93] **[Identification of OATP1B3 as a high-affinity hepatocellular transporter of paclitaxel](https://www.tandfonline.com/doi/pdf/10.4161/cbt.4.8.1867)**  
tandfonline.com

[94] **[Metabolism of paclitaxel. | Download Scientific Diagram](https://www.researchgate.net/figure/Metabolism-of-paclitaxel_fig6_283521791)**  
researchgate.net

[95] **[Selective biotransformation of taxol to 6 alpha-hydroxytaxol by human cytochrome P450 2C8 - PubMed](https://pubmed.ncbi.nlm.nih.gov/7923194/)**  
nih.gov

[96] **[Variability in human cytochrome P450 paclitaxel metabolism - PubMed](https://pubmed.ncbi.nlm.nih.gov/7473140/)**  
nih.gov

[97] **[1244 - Gene ResultABCC2 ATP binding cassette subfamily C member 2 [ (human)]](https://www.ncbi.nlm.nih.gov/gene/1244)**  
nih.gov

[98] **[The Complexities of Hepatic Drug Transport: Current Knowledge and Emerging Concepts](https://search.proquest.com/openview/7f72bdb818917298d7988db2fcbab5bd/1?pq-origsite=gscholar&cbl=37334)**  
proquest.com

[99] **[Polymorphisms in cytochromes P450 2C8 and 3A5 are associated with paclitaxel neurotoxicity](https://search.proquest.com/openview/fbd95071c2f12bc1291ad5aada65fe4e/1.pdf?pq-origsite=gscholar&cbl=27990)**  
proquest.com

[100] **[Pharmacogenetic Studies of Paclitaxel in the Treatment of Ovarian Cancer](https://www.ovid.com/journals/phtox/fulltext/00152251-200902000-00008~pharmacogenetic-studies-of-paclitaxel-in-the-treatment-of)**  
ovid.com

[101] **[Impact of CYP2C8 T>C rs10509681 Genetic Variation on Efficacy and Safety of Paclitaxel in Iraqi Women with Breast Cancer](https://archbreastcancer.com/index.php/abc/article/view/1198)**  
archbreastcancer.com

[102] **[CYP2C8*3 and *4 define CYP2C8 phenotype: An approach with the substrate cinitapride](https://search.proquest.com/openview/073d05ad70a381c0e6090208dced069d/1?pq-origsite=gscholar&cbl=2029979)**  
proquest.com

[103] **[Polymorphism in CYP2C8 is associated with reduced plasma concentrations of repaglinide](https://www.ovid.com/journals/cpth/fulltext/00003098-200310000-00010~polymorphism-in-cyp2c8-is-associated-with-reduced-plasma)**  
ovid.com

[104] **[Cytochrome P450 Oxidoreductase (POR) Associated with Severe Paclitaxel-Induced Peripheral Neuropathy in Patients of European Anc](https://aacrjournals.org/clincancerres/article-pdf/doi/10.1158/1078-0432.CCR-22-2431/3331272/ccr-22-2431.pdf)**  
aacrjournals.org

[105] **[Cytochrome P450 oxidoreductase, POR, associated with severe paclitaxel-induced peripheral neuropathy in patients of European](https://scholarworks.indianapolis.iu.edu/bitstreams/4b477a91-6483-4763-8b78-76c61a503e8d/download)**  
iu.edu

[106] **[CYP3A4 and CYP3A5 Genotyping Recommendations: A Joint Consensus Recommendation of the Association for Molecular Pathology, Clinical Pharmacogenetics Implementation Consortium, College of American Pathologists, Dutch Pharmacogenetics Working Group of the Royal Dutch Pharmacists Association, European Society for Pharmacogenomics and Personalized Therapy, and Pharmacogenomics Knowledgebase - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10565868/)**  
nih.gov

[107] **[Frontiers | CYP3A4∗22 Genotyping in Clinical Practice: Ready for Implementation?](https://www.frontiersin.org/journals/genetics/articles/10.3389/fgene.2021.711943/full)**  
frontiersin.org

[108] **[CYP3A genetic variation and taxane-induced peripheral neuropathy: a systematic review, meta-analysis, and candidate gene study](https://pharmrxiv.de/servlets/MCRFileNodeServlet/pharmrxiv_derivate_00004956/fphar-14-1178421.pdf)**  
pharmrxiv.de

[109] **[Association of CYP2C8, CYP3A4, CYP3A5, and ABCB1 Polymorphisms with the Pharmacokinetics of Paclitaxel](https://aacrjournals.org/clincancerres/article-pdf/11/22/8097/1960597/8097-8104.pdf)**  
aacrjournals.org

[110] **[Association Between ABCC2 −24C>T and Nab-Paclitaxel-induced Peripheral Neuropathy in Japanese Patients With Pancreatic Cancer](https://search.proquest.com/openview/fd9cc7f39d4159bacf50d9df01530e26/1?pq-origsite=gscholar&cbl=2049060)**  
proquest.com

[111] **[GSTP1 and ABCB1 Polymorphisms Predicting Toxicities and Clinical Management on Carboplatin and Paclitaxel-Based Chemotherapy in Ovarian Cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/33326171/)**  
nih.gov

[112] **[Paclitaxel : Drugs](https://www.ovid.com/journals/drugs/abstract/00003495-199448050-00009~paclitaxel-a-review-of-its-pharmacodynamic-and)**  
ovid.com

[113] **[Advanced Paclitaxel Delivery Systems in Oncology and Cardiovascular Medicine: Current Formulations and Emerging Technologies](https://search.proquest.com/openview/511b69a9ad78fd7313b89f5b24e2869b/1?pq-origsite=gscholar&cbl=2032355)**  
proquest.com

[114] **[Population PKPD of paclitaxel and carboplatin in ovarian cancer patients: A study by the EORTC-PAMM-NDDG](https://cris.uni-muenster.de/portal/de/publication/18307944)**  
uni-muenster.de

[115] **[Open-label, randomized study of individualized, pharmacokinetically (PK)-guided dosing of paclitaxel combined with carboplatin or cisplatin in patients with advanced non-small-cell lung cancer (NSCLC)](https://www.ovid.com/journals/anonc/fulltext/10.1093/annonc/mdw290~open-label-randomized-study-of-individualized)**  
ovid.com

[116] **[Efficacy and safety evaluation of albumin-bound paclitaxel chemotherapy in East Asian patients with gynecological tumors based on](https://journals.lww.com/anti-cancerdrugs/_layouts/15/oaks.journals/downloadpdf.aspx?an=00001813-202308000-00004)**  
lww.com

[117] **[ANNEX I SUMMARY OF PRODUCT CHARACTERISTICS](https://ec.europa.eu/health/documents/community-register/1999/199907193332/anx_3332_en.pdf)**  
europa.eu

[118] **[Pharmacokinetics and Toxicities of Oral Docetaxel Formulations Co-Administered with Ritonavir in Phase I Trials](https://search.proquest.com/openview/141c09643e8abd05c751214e8b490b03/1?pq-origsite=gscholar&cbl=3933181)**  
proquest.com

[119] **[Mechanism of action of palbociclib incorporated in the cell cycle...](https://www.researchgate.net/figure/Mechanism-of-action-of-palbociclib-incorporated-in-the-cell-cycle-model-Minus-sign_fig3_339871186)**  
researchgate.net

[120] **[Model of Chemotherapy-Induced Myelosuppression With Parameter Consistency Across Drugs](https://www.diva-portal.org/smash/record.jsf?pid=diva2:166314)**  
diva-portal.org

[121] **[Model-based approach to identify predictors of paclitaxel-induced myelosuppression in “real-world” administration](https://search.proquest.com/openview/c60211b42dec4083d0fa40637e5127c0/1?pq-origsite=gscholar&cbl=4368367)**  
proquest.com

[122] **[Model of Chemotherapy-Induced Myelosuppression... : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/00005083-200212150-00019~model-of-chemotherapy-induced-myelosuppression-with)**  
ovid.com

[123] **[Relationships between carboplatin exposure and tumor response and toxicity in patients with ovarian cancer.](https://ascopubs.org/doi/pdf/10.1200/jco.1992.10.4.520)**  
ascopubs.org

[124] **[Paclitaxel and Carboplatin Interaction: Safety and Clinical Considerations | empathia.ai](https://www.empathia.ai/drug/obstetrics-gynecology-obgyn/paclitaxel-carboplatin-drug-interaction)**  
empathia.ai

[125] **[BEVACIZUMAB (AVASTIN®), CARBOPLATIN & PACLITAXEL for Ovarian Cancer](https://www.northerncanceralliance.nhs.uk/wp-content/uploads/2018/11/Bevacizumab-carboplatin-paclitaxel-for-ovarian-CRP14-GY016-v1-4.pdf)**  
northerncanceralliance.nhs.uk

[126] **[Dostarlimab, Carboplatin & Paclitaxel (Endometrial)](https://www.swagcanceralliance.nhs.uk/wp-content/uploads/2024/05/Dostarlimab-Paclitaxel-Carboplatin-v1.pdf)**  
swagcanceralliance.nhs.uk

[127] **[Drug interactions with the taxanes - PubMed](https://pubmed.ncbi.nlm.nih.gov/9322879/)**  
nih.gov

[128] **[Drug interactions with the taxanes: clinical implications - PubMed](https://pubmed.ncbi.nlm.nih.gov/11545542/)**  
nih.gov

[129] **[Phase I and pharmacologic study of the combination paclitaxel and carboplatin as first-line chemotherapy in stage III and IV ovarian cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/9164207/)**  
nih.gov

[130] **[Investigating the platelet-sparing mechanism of paclitaxel/carboplatin combination chemotherapy - PubMed](https://pubmed.ncbi.nlm.nih.gov/11157479/)**  
nih.gov

[131] **[Sustained platelet-sparing effect of weekly low dose paclitaxel allows effective, tolerable delivery of extended dose dense weekly carboplatin in platinum resistant/refractory epithelial ovarian cancer](https://pmc.ncbi.nlm.nih.gov/articles/PMC3146942/)**  
nih.gov

[132] **[High visceral fat-to-muscle ratio is an independent factor that predicts worse overall survival in patients with primary epithelial ovarian, fallopian tube, and peritoneal cancer](https://search.proquest.com/openview/d66435557df1c8b124363f1ab8eacce0/1?pq-origsite=gscholar&cbl=54971)**  
proquest.com

[133] **[ECR 2026 session coverage on body composition imaging in radiology | AuntMinnieEurope](https://www.auntminnieeurope.com/clinical-news/ct/article/15820375/ecr-2026-session-coverage-on-body-composition-imaging-in-radiology)**  
auntminnieeurope.com

[134] **[CT-Derived L3 Skeletal Muscle Index, Handgrip Strength,and Nutritional Behavior as Complementary Dimensions of Frailty in Older](https://www.mdpi.com/2072-6643/18/21/3550/pdf)**  
mdpi.com

[135] **[Deep learning-based computed tomography (CT) derived body composition classifier for colorectal cancer patients. Eve Ha](https://arxiv.org/pdf/2608.15712)**  
arxiv.org

[136] **[Based on CT at the third lumbar spine level, the skeletal muscle index and psoas muscle index can predict osteoporosis](https://d-nb.info/1277505837/34)**  
d-nb.info

[137] **[Re-Evaluating Chemotherapy Dosing Strategies for Ovarian Cancer: Impact of Sarcopenia](https://pdfs.semanticscholar.org/531e/0c126acd24e4a26ef1acb604a009a48dda0f.pdf)**  
semanticscholar.org

[138] **[Computed Tomography-assessed Skeletal Muscle Index and Skeletal Muscle Radiation Attenuation in Patients With Ovarian Cancer Treated With Primary Surgery Followed by Platinum-based Chemotherapy](https://search.proquest.com/openview/bb647037846e89f6327979770839eba2/1?pq-origsite=gscholar&cbl=2049060)**  
proquest.com

[139] **[Association between Abdominal CT Measurements of Body Composition before Deceased Donor Liver Transplant with Posttransplant Outcomes](https://pubs.rsna.org/doi/pdf/10.1148/radiol.212403)**  
rsna.org

[140] **[Defining Reference Values for Skeletal Muscle Metrics on Abdominal CT Using Data From Healthy Young Adult Populations: A Systematic Review and Meta-Analysis | AJR](https://ajronline.org/doi/10.2214/AJR.25.32781)**  
ajronline.org

[141] **[Body Composition as a Predictor of Toxicity in Patients Receiving Anthracycline and Taxane Based Chemotherapy for](https://cdr.lib.unc.edu/downloads/9c67ws279)**  
unc.edu

[142] **[URO-GAN: An untrustworthy region optimization approach for adipose tissue segmentation based on adversarial learning](https://search.proquest.com/openview/099f073e65526dc4e6520fc2b7de5802/1?pq-origsite=gscholar&cbl=326365)**  
proquest.com

[143] **[High visceral-to-subcutaneous fat area ratio is an unfavorable prognostic indicator in patients with uterine sarcoma](https://d-nb.info/1374070785/34)**  
d-nb.info

[144] **[Muscle-lipid system (MLS) of the thigh Cross section of the femur... | Download Scientific Diagram](https://www.researchgate.net/figure/Muscle-lipid-system-MLS-of-the-thigh-Cross-section-of-the-femur-left-and-schematic_fig1_316942862)**  
researchgate.net

[145] **[Significance of Acquisition Parameters for Adipose Tissue Segmentation on CT Images](https://ajronline.org/doi/pdf/10.2214/AJR.20.23280)**  
ajronline.org

[146] **[The Prognostic Relevance of Computed Tomography-assessed Skeletal Muscle Index and Skeletal Muscle Radiation Attenuation in Pati](https://search.proquest.com/openview/d74244c7ab0e179dffa14b40acfba0c7/1.pdf?pq-origsite=gscholar&cbl=2049060)**  
proquest.com

[147] **[Editorial Beyond Creatinine](https://journals.lww.com/cjasn/_layouts/15/oaks.journals/downloadpdf.aspx?an=01277230-202602000-00002)**  
lww.com

[148] **[GFR Evaluation Among Patients with Cancer: Insights and Clinical Implications - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12897142/)**  
nih.gov

[149] **[Update on the Assessment of GFR in Patients with Cancer](https://journals.lww.com/kidney360/fulltext/10.34067/kid.0000000736~update-on-the-assessment-of-gfr-in-patients-with-cancer)**  
lww.com

[150] **[Beyond Creatinine : Clinical Journal of the American Society of Nephrology](https://www.ovid.com/jnls/cjasn/fulltext/10.2215/cjn.0000000985~beyond-creatinine-a-new-era-of-gfr-assessment-in-patients)**  
ovid.com

[151] **[Beyond Creatinine : Clinical Journal of the American Society of Nephrology](https://journals.lww.com/cjasn/fulltext/10.2215/cjn.0000000985~beyond-creatinine-a-new-era-of-gfr-assessment-in-patients)**  
lww.com

[152] **[ADME processes in cachexia. | Download Scientific Diagram](https://www.researchgate.net/figure/ADME-processes-in-cachexia_fig2_258956237)**  
researchgate.net

[153] **[Pancreatic Cancer Cachexia: Biology and Clinical Management | Omnicuris](https://www.omnicuris.com/medshots/daily_updates/pancreatic-cancer-cachexia-clinical-management_03-Oct-26_04-18)**  
omnicuris.com

[154] **[Illustration of intestinal CYP3A4 regulation and the effect of its...](https://www.researchgate.net/figure/Illustration-of-intestinal-CYP3A4-regulation-and-the-effect-of-its-content-and-activity_fig1_353948159)**  
researchgate.net

[155] **[Inflammation and CYP3A4-mediated drug metabolism in advanced cancer: impact and implications for chemotherapeutic drug dosing](https://www.tandfonline.com/doi/pdf/10.1517/17425255.4.2.137)**  
tandfonline.com

[156] **[Chemotherapy impairs skeletal muscle mitochondrial homeostasis in early breast cancer patients](https://search.proquest.com/openview/13590df0ad6a9d300bfee062579c1e18/1?pq-origsite=gscholar&cbl=4370305)**  
proquest.com

[157] **[Sarcopenia, Elevated Body Mass Index, and Platinum-Associated Adverse Events in Patients With Lung Cancer](https://jnccn.org/view/journals/jnccn/aop/article-10.6004-jnccn.2025.7048/article-10.6004-jnccn.2025.7048.pdf)**  
jnccn.org

[158] **[Sarcopenia, Elevated Body Mass Index, and Platinum-Associated Adverse Events in Patients With Lung Cancer](https://jnccn.org/downloadpdf/view/journals/jnccn/23/9/article-p393.pdf)**  
jnccn.org

[159] **[Association between Body Composition and Peripheral Neurotoxicity in Cancer Patients from North China Taking Nab-Paclitaxel](https://www.tandfonline.com/doi/pdf/10.1080/01635581.2022.2156552)**  
tandfonline.com

[160] **[Chemotherapy dose per kilogram lean body mass increased dose-limiting toxicity event in male head and neck cancer with taxane and platinum-based induction therapy](https://search.proquest.com/openview/0826f6193b76507e89fc90499759b529/1?pq-origsite=gscholar&cbl=44074)**  
proquest.com

[161] **[Texture-Aware StarGAN for CT data harmonization](https://arxiv.org/pdf/2503.15058?)**  
arxiv.org

[162] **[Amsterdam UMC Skeletal muscle analyses van der Werf, Anne](https://pure.amsterdamumc.nl/ws/files/158542483/Skeletal-muscle-analyses.pdf)**  
amsterdamumc.nl

[163] **[Intravenous contrast medium impairs CT-based muscle quality but not quantity assessment: a translational study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13195011/)**  
nih.gov

[164] **[Comparing fully automated AI body composition measures derived from thin and thick slice CT image data](https://search.proquest.com/openview/9e588c44e8041067355d73c3b2bda62d/1.pdf?pq-origsite=gscholar&cbl=31175)**  
proquest.com

[165] **[Anatomy-Guided Multi-Path CycleGAN for Lung CT Kernel Harmonization](https://raw.githubusercontent.com/mlresearch/v301/main/assets/krishnan26a/krishnan26a.pdf)**  
githubusercontent.com

[166] **[The reconstruction kernel determines the texture appearance of a CT...](https://www.researchgate.net/figure/The-reconstruction-kernel-determines-the-texture-appearance-of-a-CT-image-in-a-given_fig1_379307649)**  
researchgate.net

[167] **[CT Scan Transformation from a Sharp to a Soft Reconstruction Kernel Using Filtering Techniques](https://www.researchgate.net/publication/350391254_CT_Scan_Transformation_from_a_Sharp_to_a_Soft_Reconstruction_Kernel_Using_Filtering_Techniques)**  
researchgate.net

[168] **[We perform kernel conversion on paired hard and soft CT kernel images...](https://www.researchgate.net/figure/We-perform-kernel-conversion-on-paired-hard-and-soft-CT-kernel-images-using-a-pix2pix_fig3_379307649)**  
researchgate.net

[169] **[| Differences in CT values between deep learning-based kernel-converted... | Download Scientific Diagram](https://www.researchgate.net/figure/Differences-in-CT-values-between-deep-learning-based-kernel-converted-soft-to-sharp_fig4_357897132)**  
researchgate.net

[170] **[| Protocol for the present sharp to soft kernel image conversions using... | Download Scientific Diagram](https://www.researchgate.net/figure/Protocol-for-the-present-sharp-to-soft-kernel-image-conversions-using-full-and-partial_fig1_357897132)**  
researchgate.net

[171] **[Texture-Aware StarGAN for CT data harmonization](https://arxiv.org/pdf/2503.15058)**  
arxiv.org

[172] **[Skin tissue dataset. Row 1 shows three whole slide tissue sample pairs... | Download Scientific Diagram](https://www.researchgate.net/figure/Skin-tissue-dataset-Row-1-shows-three-whole-slide-tissue-sample-pairs-unstained-and_fig2_377763894)**  
researchgate.net

[173] **[Tong Yu's research while affiliated with University of Pittsburgh and other places](https://www.researchgate.net/scientific-contributions/Tong-Yu-2270167432)**  
researchgate.net

[174] **[arXiv:2301.08815v2 [eess.IV] 25 Mar 2023](https://arxiv.org/pdf/2301.08815)**  
arxiv.org

[175] **[Multiscale Latent Diffusion Model for Enhanced Feature Extraction from Medical Images](https://arxiv.org/pdf/2410.04000)**  
arxiv.org

[176] **[Multiscale Latent Diffusion Model for Enhanced Feature Extraction from Medical Images](https://arxiv.org/pdf/2410.04000?)**  
arxiv.org

[177] **[arXiv:2503.08515v1 [cs.CV] 11 Mar 2025](https://arxiv.org/pdf/2503.08515)**  
arxiv.org

[178] **[Deep conditional generative model for longitudinal single-slice abdominal computed tomography harmonization](https://www.spiedigitallibrary.org/journals/journal-of-medical-imaging/volume-11/issue-2/024008/Deep-conditional-generative-model-for-longitudinal-single-slice-abdominal-computed/10.1117/1.JMI.11.2.024008.pdf)**  
spiedigitallibrary.org

[179] **[Fusion strategies using deep learning. Model architecture for different... | Download Scientific Diagram](https://www.researchgate.net/figure/Fusion-strategies-using-deep-learning-Model-architecture-for-different-fusion_fig2_346295743)**  
researchgate.net

[180] **[Multimodal Machine Learning in Healthcare: A Tutorial and Review[v2] | Preprints.org](https://www.preprints.org/manuscript/202512.1445)**  
preprints.org

[181] **[Cross-Attention Enables Context-Aware Multimodal Skin Lesion Diagnosis | medRxiv](https://www.medrxiv.org/content/10.64898/2026.03.10.26348046v1.full-text)**  
medrxiv.org

[182] **[A review of deep learning-based information fusion techniques for multimodal medical image classification](https://arxiv.org/html/2404.15022v1)**  
arxiv.org

[183] **[Hairong Zheng's research while affiliated with Nanjing University and other places](https://www.researchgate.net/scientific-contributions/Hairong-Zheng-2004326145)**  
researchgate.net

[184] **[ViT-BiLSTM Multimodal Learning for Paediatric ADHD Recognition: Integrating Wearable Sensor Data with Clinical Profiles](https://ora.ox.ac.uk/objects/uuid:6cd764b8-d1ea-43b5-b8eb-72f4ea5bd454/files/r5999n545m)**  
ox.ac.uk

[185] **[MULTI-MODAL MEDICAL IMAGE FUSION LEVERAGING TRANSFORMER-BASED CROSS-ATTENTION NETWORKS IN CLINICAL APPLICATIONS](https://ictactjournals.in/paper/IJIVP_Vol_16_Iss_2_Paper_8_3758_3764.pdf)**  
ictactjournals.in

[186] **[Cross-Attention Multimodal Fusion for Breast Cancer Diagnosis: Integrating Mammography and Clinical Data with Explainability](https://arxiv.org/pdf/2508.16000)**  
arxiv.org

[187] **[Adaptive glass-box multimodal diagnosis via transformer–GNN fusion for context-aware chest X-ray interpretation](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1812626/pdf)**  
frontiersin.org

[188] **[Conformal Fusion Under Missing Modalities](https://arxiv.org/pdf/2608.07183)**  
arxiv.org

[189] **[Physics-Informed Machine Learning in Biomedical Science and Engineering](https://pdfs.semanticscholar.org/970b/2ccd0c918be3d9147f05dbcd57a50c9d96b7.pdf)**  
semanticscholar.org

[190] **[Physics-Informed Machine Learning in Biomedical Science and Engineering](https://arxiv.org/pdf/2510.05433?)**  
arxiv.org

[191] **[CPT: Pharmacometrics & Systems Pharmacology](https://www.researchgate.net/journal/CPT-Pharmacometrics-Systems-Pharmacology-2163-8306)**  
researchgate.net

[192] **[PBPK-iPINNs : Inverse Physics-Informed Neural Networks for Physiologically Based Pharmacokinetic Brain Models](https://arxiv.org/pdf/2509.12666)**  
arxiv.org

[193] **[Machine Learning Meets Pharmacokinetics: A Comparative Analysis of Predictive Models for Plasma Concentration-Time Profiles](https://www.biorxiv.org/content/biorxiv/early/2025/05/09/2025.05.05.652167.full.pdf)**  
biorxiv.org

[194] **[Hybrid Mechanistic-Machine Learning Models of Neurotransmitter Dynamics: Integrating Biological Knowledge with Deep Learning for Drug Response Prediction and Disease Mechanism Discovery](https://www.scirp.org/journal/paperinformation?paperid=151502)**  
scirp.org

[195] **[Hybrid Mechanistic–Neural Modeling of Concentration-Time Dynamics Generalizes Human Pharmacokinetics Prediction Across Unseen](https://www.biorxiv.org/content/10.64898/2026.10.01.756018.full.pdf)**  
biorxiv.org

[196] **[Integrating Expert ODEs into Neural ODEs: Pharmacology and Disease Progression](https://papers.neurips.cc/paper_files/paper/2021/file/5ea1649a31336092c05438df996a3e59-Paper.pdf)**  
neurips.cc

[197] **[Curvature-Aware Optimization for High-Accuracy Physics-Informed Neural Networks](https://arxiv.org/pdf/2604.05230)**  
arxiv.org

[198] **[Prediction of the clinical outcomes of imipenem and meropenem in patients with treatment-associated AKI and death via machine learning models combined with pharmacokinetic parameters: A retrospective cohort study - PubMed](https://pubmed.ncbi.nlm.nih.gov/42711757/)**  
nih.gov

[199] **[Predicting Phase 3 Clinical Trial Results by Modeling Phase 2 Clinical Trial Subject Level Data Using Deep Learning](http://proceedings.mlr.press/v106/qi19a/qi19a.pdf)**  
mlr.press

[200] **[Pharmacogenomic Knowledge Graph Augmentation for Graph Neural Network-Based Drug-Drug Interaction Prediction](https://arxiv.org/pdf/2606.07698)**  
arxiv.org

[201] **[Deep Learning Architectures for Multi-Omics Data Integration: Bridging Biomarker Discovery and Clinical Translation[v1] | Preprints.org](https://www.preprints.org/manuscript/202601.1884)**  
preprints.org

[202] **[Sparsity is All You Need: Rethinking Biological Pathway-Informed Approaches in Deep Learning](https://arxiv.org/html/2505.04300v1)**  
arxiv.org

[203] **[Sparsity is All You Need: Rethinking Biological Pathway-Informed Approaches in Deep Learning](https://arxiv.org/pdf/2505.04300?)**  
arxiv.org

[204] **[Sparsity is All You Need: Rethinking Biological Pathway-Informed Approaches in Deep Learning arXiv:2505.04300v1 [q-bio.QM] 7 M](https://iris.unito.it/retrieve/25436d33-1443-442a-85b5-95e99e9e3abd/2505.04300v1.pdf)**  
unito.it

[205] **[Biological network topology is a structural prior for data-efficient sparse learning](https://www.biorxiv.org/content/10.64898/2026.03.12.711455v2.full.pdf)**  
biorxiv.org

[206] **[Optimizing decision thresholds and model selection for imbalanced clinical risk prediction](https://www.spiedigitallibrary.org/proceedings/Download?urlId=10.1117%2F12.3101077)**  
spiedigitallibrary.org

[207] **[Reviving Threshold-Moving: a Simple Plug-in Bagging Ensemble for Binary and Multiclass Imbalanced Data](https://arxiv.org/pdf/1606.08698)**  
arxiv.org

[208] **[Automating the Expert Eye: A System-Agnostic Deep Learning Framework for Rare Event Discovery in Imbalanced Force Spectroscopy](https://arxiv.org/pdf/2606.09541)**  
arxiv.org

[209] **[Estimating Calibrated Risks Using Focal Loss and Gradient-Boosted Trees for Clinical Risk Prediction](https://search.proquest.com/openview/658291a85c6375a32694cd46ec1bdeda/1.pdf?pq-origsite=gscholar&cbl=2032404)**  
proquest.com

[210] **[Weighted Score-Oriented Losses for Temporally Localized Event Prediction](https://arxiv.org/pdf/2606.23145)**  
arxiv.org

[211] **[Class imbalance correction in artificial intelligence models leads to miscalibrated clinical predictions](https://www.medrxiv.org/content/10.64898/2026.03.04.26347634.full.pdf)**  
medrxiv.org

[212] **[ICML Poster On Temperature Scaling and Conformal Prediction of Deep Classifiers](https://icml.cc/virtual/2025/poster/44049)**  
icml.cc

[213] **[On Calibration of Modern Neural Networks | Request PDF](https://www.researchgate.net/publication/317591245_On_Calibration_of_Modern_Neural_Networks)**  
researchgate.net

[214] **[Protected Probabilistic Classification Library](https://arxiv.org/pdf/2509.11267?)**  
arxiv.org

[215] **[Beta vs Platt vs Isotonic Calibration | MetricGate](https://metricgate.com/blogs/beta-calibration-vs-platt-vs-isotonic/)**  
metricgate.com

[216] **[The Hidden Costs of 99% Accuracy: A Trustworthiness Audit of the Telco Customer Churn Benchmark](https://arxiv.org/html/2610.00118v1)**  
arxiv.org

[217] **[arXiv:2306.06642v1 [cs.LG] 11 Jun 2023](https://arxiv.org/pdf/2306.06642)**  
arxiv.org

[218] **[How to calibrate your classifier in an intelligent way using Venn-Abers Conformal Prediction | by Valeriy Manokhin, PhD, MBA, CQF](https://valeman.medium.com/how-to-calibrate-your-classifier-in-an-intelligent-way-a996a2faf718)**  
medium.com

[219] **[Assess model fit conceptually (classification, ROC intro)](https://www.varsitytutors.com/practice/subjects/isee-lower-level-quantitative-reasoning/lessons/assessing-model-fit)**  
varsitytutors.com

[220] **[Type of the Paper (Article](https://www.mdpi.com/2413-4155/8/11/319/pdf)**  
mdpi.com

[221] **[Abstention and Threshold Identification for Uncertainty Management in Clinical Decision Tools: A Case Study using Human-In-The-Loop Pediatric Autism Classifiers - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13363080/)**  
nih.gov

[222] **[Geometric Calibration and Neutral Zones for Uncertainty-Aware Multi-Class Classification](https://arxiv.org/pdf/2511.20960)**  
arxiv.org

[223] **[Tightening Control in Neyman–Pearson Linear Classification](https://arxiv.org/pdf/2607.03590)**  
arxiv.org

[224] **[A Plug-in Approach to Neyman-Pearson Classification](https://jmlr.org/papers/volume14/tong13a/tong13a.pdf)**  
jmlr.org

[225] **[Finite-Sample False-Alarm Control and Precision Guarantees Under Base](https://www.mdpi.com/2227-7390/14/23/4321/pdf)**  
mdpi.com

[226] **[Certified Operating Points for Deep Network Intrusion Detectors: Finite-Sample False-Alarm Control and Precision Guarantees Under Base-Rate Uncertainty](https://www.researchgate.net/publication/418291967_Certified_Operating_Points_for_Deep_Network_Intrusion_Detectors_Finite-Sample_False-Alarm_Control_and_Precision_Guarantees_Under_Base-Rate_Uncertainty)**  
researchgate.net

[227] **[Primal–Dual Alternating Neural Learning for Timely Classification with Performance Guarantees](https://arxiv.org/pdf/2608.23480)**  
arxiv.org

[228] **[Adaptive primal-dual stochastic gradient method for expectation-constrained convex stochastic programs](https://par.nsf.gov/servlets/purl/10320514)**  
nsf.gov

[229] **[AL-CoLe: Augmented Lagrangian for Constrained Learning](https://arxiv.org/pdf/2510.20995)**  
arxiv.org

[230] **[Analysis of Kernel Mirror Prox for Measure Optimization](https://proceedings.mlr.press/v238/dvurechensky24a/dvurechensky24a.pdf)**  
mlr.press

[231] **[Occupancy-based Quantile Risk Control](https://arxiv.org/pdf/2609.03104)**  
arxiv.org

[232] **[Conformal Prediction for Risk-Controlled Medical Entity Extraction Across Clinical Domains](https://arxiv.org/pdf/2603.00924)**  
arxiv.org

[233] **[Bound-Aware Per-Organ Recall Risk Control for Multi-Organ CT Segmentation under Clinical Domain Shift](https://arxiv.org/pdf/2608.18193)**  
arxiv.org

[234] **[Error Reduction in Leukemia Machine Learning Classification With Conformal Prediction](https://www.ovid.com/jnls/ascocci/abstract/10.1200/cci-24-00324~error-reduction-in-leukemia-machine-learning-classification)**  
ovid.com

[235] **[Conformal 3D Lesion Segmentation with Balanced Risk Control | MICCAI 2026 - Open Access](https://papers.miccai.org/miccai-2026/0194-Paper2825.html)**  
miccai.org

[236] **[Conformal Prediction at Performative Equilibrium: The Price of Performativity](https://arxiv.org/pdf/2611.05277)**  
arxiv.org

[237] **[When Average Calibration Fails: Site-Conditional Federated Conformal Risk Control](https://arxiv.org/pdf/2606.20115)**  
arxiv.org

[238] **[A receiver operating characteristic partial area index for highly sensitive diagnostic tests. | Radiology](https://pubs.rsna.org/doi/10.1148/radiology.201.3.8939225)**  
rsna.org

[239] **[Decision Curve Analysis vs ROC: Clinical Utility](https://metricgate.com/blogs/decision-curve-vs-roc-clinical-utility/)**  
metricgate.com

[240] **[Deep ROC Analysis and AUC as Balanced Average Accuracy to Improve Model Selection, Understanding and Interpretation](https://arxiv.org/html/2103.11357v1)**  
arxiv.org

[241] **[Decision Curve Analysis Explained | medRxiv](https://www.medrxiv.org/content/10.1101/2025.08.16.25333820v1.full-text)**  
medrxiv.org

[242] **[Net benefit approaches to the evaluation of prediction models, molecular markers, and diagnostic tests](https://www.bmj.com/content/bmj/352/bmj.i6.full.pdf)**  
bmj.com

[243] **[Decision Curve Analysis of In-Hospital Mortality... : Anesthesia & Analgesia](https://journals.lww.com/anesthesia-analgesia/fulltext/2024/09000/decision_curve_analysis_of_in_hospital_mortality.19.aspx)**  
lww.com

[244] **[Nested Cross-Validation in Machine Learning](https://www.emergentmind.com/topics/nested-cross-validation)**  
emergentmind.com

[245] **[Nested Cross-Validation Methods](https://www.emergentmind.com/topics/nested-cross-validation-methods)**  
emergentmind.com

[246] **[A Reproducible Framework for Bias-Resistant Machine Learning on Small-Sample Neuroimaging Data](https://arxiv.org/pdf/2602.02920)**  
arxiv.org

[247] **[Feature Attribution Dynamics Under Imbalanced Learning Algorithms: An Explainable Machine Learning Framework for Burnout Risk Prediction](https://search.proquest.com/openview/fa7aee61c067cc26a7ffa52f9d1eb47c/1?pq-origsite=gscholar&cbl=2032439)**  
proquest.com

[248] **[Machine learning prediction of physician-assigned treatment categories from pre-procedural electronic medical record data in cardiac patients: A multiclass classification study | PLOS Digital Health](https://journals.plos.org/digitalhealth/article?id=10.1371/journal.pdig.0001149)**  
plos.org

[249] **[A Machine Learning Approach to Predicting Diabetes Using Healthcare Data](https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.174495548.80448888)**  
techrxiv.org

[250] **[Symptom-Based Lung Cancer Prediction Using Ensemble Learning with Threshold Optimization and Interpretability](https://search.proquest.com/openview/7b2640783a525e15d332bc71fc18e9ed/1?pq-origsite=gscholar&cbl=2032384)**  
proquest.com

[251] **[Type of the Paper (Article](https://www.mdpi.com/2077-0383/15/20/7899/pdf)**  
mdpi.com

[252] **[A Calibrated Multi-Task Ensemble Architecture for Biomedical Risk Prediction](https://search.proquest.com/openview/3f69b9a18fda82eda64269cd5531ebd9/1?pq-origsite=gscholar&cbl=2032413)**  
proquest.com

[253] **[Confidence Intervals for One-Sample Sensitivity and Specificity](https://www.ncss.com/wp-content/themes/ncss/pdf/Procedures/PASS/Confidence_Intervals_for_One-Sample_Sensitivity_and_Specificity.pdf)**  
ncss.com

[254] **[Sample Size Calculation for Clinical Trials of Medical Decision Support Systems with Binary Outcome - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10090914/)**  
nih.gov

[255] **[Interval Estimation for a Binomial Proportion | Request PDF](https://www.researchgate.net/publication/258237345_Interval_Estimation_for_a_Binomial_Proportion)**  
researchgate.net

[256] **[Poisson Rate Confidence Interval Calculator | MetricGate](https://metricgate.com/docs/poisson-rate-confidence-interval/)**  
metricgate.com

[257] **[Better Binomial Confidence Intervals](https://digitalcommons.wayne.edu/cgi/viewcontent.cgi?article=1132&context=jmasm)**  
wayne.edu

[258] **[Confidence Interval Calculation for Binomial Proportions](https://www.mwsug.org/proceedings/2008/pharma/MWSUG-2008-P08.pdf)**  
mwsug.org

[259] **[Avastin® (bevacizumab) Adverse Events | NSCLC Treatment](https://www.avastin.com/hcp/nsclc/safety.html)**  
avastin.com

[260] **[Low skeletal muscle mass predicts poor prognosis for patients with stage III cervical cancer on concurrent chemoradiotherapy](https://search.proquest.com/openview/9bfd4bba4197d0d7a7a0a32155854d93/1?pq-origsite=gscholar&cbl=105601)**  
proquest.com

[261] **[Extreme leanness, lower skeletal muscle quality, and loss of muscle mass during treatment are predictors of poor prognosis in cervical cancer treated with concurrent chemoradiation therapy](https://search.proquest.com/openview/15f5ab60640141c265050784dc8e46f6/1?pq-origsite=gscholar&cbl=43390)**  
proquest.com

[262] **[Computed tomography-measured body composition and survival in rectal cancer patients](https://d-nb.info/1280065494/34)**  
d-nb.info

[263] **[Generation of deep learning based virtual non-contrast CT using dual-layer dual-energy CT and its application to planning CT for radiotherapy | PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0316099)**  
plos.org

[264] **[GFR Evaluation Among Patients with Cancer: Insights and Clinical Implications](https://search.proquest.com/openview/79425b3bf3619fd785f7cdb43aec6091/1.pdf?pq-origsite=gscholar&cbl=2032421)**  
proquest.com

[265] **[Subgroup Calibration of HbA1c Predictions Across NHANES Cycles: Partition Choice and Temporal Transport | Request PDF](https://www.researchgate.net/publication/418057522_Subgroup_Calibration_of_HbA1c_Predictions_Across_NHANES_Cycles_Partition_Choice_and_Temporal_Transport)**  
researchgate.net

[266] **[The Treatment Landscape in Ovarian Cancer: A Focus on PARP Inhibitors - Oncology Practice Management](https://www.oncpracticemanagement.com/articles/the-treatment-landscape-in-ovarian-cancer-a-focus-on-parp-inhibitors)**  
oncpracticemanagement.com

[267] **[Phase I/II Trial of Carboplatin and Paclitaxel Chemotherapy in Combination with Intravenous Oncolytic Reovirus in Patients with Advanced Malignancies - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5553618/)**  
nih.gov

[268] **[This label may not be the latest approved by FDA. For current labeling information, please visit https://www.fda.gov/drugsatfda](https://www.accessdata.fda.gov/drugsatfda_docs/label/2024/207793s016lbl.pdf)**  
fda.gov

[269] **[CTCAE and AE Reporting - NCI](https://dctd.cancer.gov/research/ctep-trials/for-sites/adverse-events)**  
cancer.gov

[270] **[Carboplatin and paclitaxel in ovarian carcinoma: a phase I study of the Gynecologic Oncology Group.](https://ascopubs.org/doi/pdf/10.1200/JCO.1996.14.6.1895)**  
ascopubs.org

[271] **[Avastin® (bevacizumab) Dosage & Dosing in Approved Cancer Types](https://www.avastin.com/hcp/dosing.html)**  
avastin.com

[272] **[Neoadjuvant therapy for stage II‑III triple‑negative breast cancer](https://pdfs.semanticscholar.org/5455/39e24055c1ef93fc43e5f97f9c3e300f0664.pdf)**  
semanticscholar.org

[273] **[The Treatment Landscape in Ovarian Cancer: A Focus on PARP Inhibitors](https://www.jhoponline.com/evolving-guidelines-sept-2020-top/the-treatment-landscape-in-ovarian-cancer-a-focus-on-parp-inhibitors)**  
jhoponline.com

[274] **[Factors associated with peripheral neuropathy development during gemcitabine plus albumin-bound paclitaxel therapy as first-line treatment for unresectable pancreatic cancer: a retrospective evaluation - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13188612/)**  
nih.gov

[275] **[Common Terminology Criteria for Adverse Events (CTCAE) Version 6.0 - Myeloma UK](https://hcp.myeloma.org.uk/library/common-terminology-criteria-for-adverse-events-ctcae-version-6/)**  
myeloma.org.uk

[276] **[HIGHLIGHTS OF PRESCRIBING INFORMATION These highlights do not include all the information needed to use GEMCITABINE FOR INJECTIO](https://labeling.pfizer.com/ShowLabeling.aspx?format=PDF&id=4466)**  
pfizer.com

[277] **[Hemorrhagic Gastropathy From Paclitaxel-Carboplatin Combination Chemotherapy](https://digitalcommons.library.tmc.edu/cgi/viewcontent.cgi?article=5483&context=baylor_docs)**  
tmc.edu

[278] **[IMFINZI® (durvalumab) plus chemotherapy approved in the US for mismatch repair deficient advanced or recurrent endometrial cancer](https://www.astrazeneca-us.com/media/press-releases/2024/imfinzi-durvalumab-plus-chemotherapy-approved-in-the-us-for-mismatch-repair-deficient-advanced-or-recurrent-endometrial-cancer.html)**  
astrazeneca-us.com

[279] **[Day 8 monocyte and lymphocyte counts as a novel and early predictor for discontinuation in gynecologic cancer patients receiving paclitaxel and carboplatin therapy: a retrospective observational study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12964638/)**  
nih.gov

[280] **[The Treatment Landscape in Ovarian Cancer: A Focus on PARP Inhibitors - The Oncology Pharmacist](https://www.theoncologypharmacist.com/special-issues/evolving-guidelines/the-treatment-landscape-in-ovarian-cancer-a-focus-on-parp-inhibitors)**  
theoncologypharmacist.com

[281] **[A phase II trial of nab-paclitaxel (ABI-007) and carboplatin in patients with unresectable stage IV melanoma- A North Central Cancer Treatment Group Study, N057E - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3116030/)**  
nih.gov

[282] **[Safety Profile | ZEPZELCA® (lurbinectedin) HCP](https://www.zepzelcapro.com/safety)**  
zepzelcapro.com

[283] **[Common Terminology Criteria for Adverse Events (CTCAE) Calculator](https://www.mdcalc.com/calc/10547/common-terminology-criteria-adverse-events-ctcae)**  
mdcalc.com

[284] **[gemcitabine injection](https://www.accessdata.fda.gov/drugsatfda_docs/label/2024/209604s011lbl.pdf)**  
fda.gov

[285] **[Efficacy and safety analyses of bevacizumab in neoadjuvant chemotherapy for ovarian cancer: a systematic review and meta-analysi](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1566604/pdf)**  
frontiersin.org

[286] **[Comparison of Neoadjuvant Chemotherapy Efficiency in Advanced Ovarian Cancer Patients Treated With Paclitaxel Plus Carboplatin and Intraperitoneal Bevacizumab vs. Paclitaxel With Carboplatin - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8959569/)**  
nih.gov

[287] **[CTEP Trial Development and Conduct - NCI](https://dctd.cancer.gov/research/ctep-trials/trial-development)**  
cancer.gov

[288] **[pfizer.com](https://labeling.pfizer.com/ShowLabeling.aspx?id=4465)**  
pfizer.com

[289] **[Merck Announces Phase 3 KEYLYNK-001 Trial Met Primary Endpoint of Progression-Free Survival (PFS) in Patients With Advanced Epithelial Ovarian Cancer](https://www.merck.com/news/merck-announces-phase-3-keylynk-001-trial-met-primary-endpoint-of-progression-free-survival-pfs-in-patients-with-advanced-epithelial-ovarian-cancer/)**  
merck.com

[290] **[FDA Approves Merck’s KEYTRUDA® (pembrolizumab) Plus Carboplatin and Paclitaxel as Treatment for Adult Patients With Primary Advanced or Recurrent Endometrial Carcinoma](https://www.merck.com/news/fda-approves-mercks-keytruda-pembrolizumab-plus-carboplatin-and-paclitaxel-as-treatment-for-adult-patients-with-primary-advanced-or-recurrent-endometrial-carcinoma/)**  
merck.com

[291] **[A phase I dose-escalation study of Lobaplatin combined with paclitaxel in platinum-sensitive recurrent ovarian epithelial carcinoma: preliminary safety and tolerability supporting clinical trial dosing - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12930065/)**  
nih.gov

[292] **[Exploiting the Vulnerabilities of High-Grade Serous Ovarian Cancer Through WEE1 Inhibition | OncLive](https://www.onclive.com/view/exploiting-the-vulnerabilities-of-high-grade-serous-ovarian-cancer-through-wee1-inhibition)**  
onclive.com

[293] **[A Treatment Option for Patients With Primary Advanced or Recurrent Endometrial Cancer](https://www.consultant360.com/videos/treatment-option-patients-primary-advanced-or-recurrent-endometrial-cancer)**  
consultant360.com

[294] **[Examining the impact of age on chemotherapy completion in epithelial ovarian, fallopian tube and primary peritoneal cancer: a retrospective cohort study in Thailand | BMJ Open](https://bmjopen.bmj.com/content/14/7/e083270)**  
bmj.com

[295] **[First-Line Tislelizumab Plus Chemotherapy for Advanced or Metastatic Squamous Non-Small Cell Lung Cancer: 4-Year Long-Term Follow-Up from RATIONALE-307 - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13305093/)**  
nih.gov

[296] **[Safety and quality of life with maintenance olaparib plus bevacizumab in older patients with ovarian cancer: subgroup analysis of PAOLA‑1/ENGOT-ov25](https://pmc.ncbi.nlm.nih.gov/articles/PMC12311279/)**  
nih.gov

[297] **[This label may not be the latest approved by FDA. For current labeling information, please visit https://www.fda.gov/drugsatfda](https://www.accessdata.fda.gov/drugsatfda_docs/label/2019/022453s011lbl.pdf)**  
fda.gov

[298] **[The multifactorial effect of obesity on the effectiveness and outcomes of cancer therapies](https://search.proquest.com/openview/90ff902344f8380120ee3f067bcd4bf3/1?pq-origsite=gscholar&cbl=2041936)**  
proquest.com

[299] **[Patient-recorded indexing measurements (PRIMS) – study protocol of a prospective observational cohort study to improve the accuracy of the diagnosis of cancer cachexia - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12523185/)**  
nih.gov

[300] **[Genetic landscape and therapeutic evolution of cyclophosphamide: spotlight on breast cancer](https://www.tandfonline.com/doi/pdf/10.1080/1120009X.2025.2583541)**  
tandfonline.com

[301] **[UK national observational cohort study investigating Tolerance of Anti-cancer Systemic Therapy in the Elderly: the TOASTIE study | BMJ Oncology](https://bmjoncology.bmj.com/content/3/1/e000459)**  
bmj.com

[302] **[Survival Predictors Before Preoperative Adjuvant Chemotherapy in Patients With Locally Advanced Esophageal Squamous Cell Carcinoma](https://search.proquest.com/openview/37c24c61d96c1973e31f5b8e5127f6b5/1?pq-origsite=gscholar&cbl=7212310)**  
proquest.com

[303] **[These highlights do not include all the information needed to use TOPOTECAN HYDROCHLORIDE FOR INJECTION safely and effectively. See full prescribing information for TOPOTECAN HYDROCHLORIDE FOR INJECTION. TOPOTECAN HYDROCHLORIDE for injection, for intravenous use Initial U.S. Approval: 1996](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=996430c0-ee26-4ed9-82b8-a8b645becba6&type=display)**  
nih.gov

[304] **[KEYNOTE-B96 - Clinical Findings & Study Design](https://www.keytrudahcp.com/efficacy/ovarian-cancer-keynote-b96/)**  
keytrudahcp.com

[305] **[Colitis Adverse Reactions | Opdualag® (nivolumab and relatlimab-rmbw) for HCPs](https://www.opdualaghcp.com/dosing/treatment-modifications/colitis)**  
opdualaghcp.com

[306] **[Lipegfilgrastim for primary prophylaxis of febrile neutropenia in patients treated for advanced-stage classical hodgkin lymphoma](https://art.torvergata.it/retrieve/73023b3f-1594-4d0e-a2ef-2919bb74b21f/s00277-026-06911-7.pdf)**  
torvergata.it

[307] **[Common Terminology Criteria for Adverse Events (CTCAE)](https://dctd.cancer.gov/research/ctep-trials/for-sites/adverse-events/ctcae-v5-5x7.pdf)**  
cancer.gov

[308] **[Body composition as a predictor of chemotherapy-related toxicity in ovarian cancer patients: A systematic review](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2022.1057631/full)**  
frontiersin.org

[309] **[Genetic determinants of paclitaxel-induced peripheral neuropathy: a review of current literature](https://www.tandfonline.com/doi/pdf/10.1080/03602532.2025.2485055)**  
tandfonline.com

[310] **[CYP3A4*20, CYP3A4*22, CYP2C8*3 and SLCO1B1 as genetic biomarkers to predict peripheral neuropathy induced by paclitaxel and doce](https://jppres.com/jppres/pdf/vol13/jppres24.2125_13.3.955.pdf)**  
jppres.com

[311] **[Carboplatin dose calculations for patients with lung cancer: significant dose differences found depending on dosing equation choice](https://search.proquest.com/openview/91f031add16b0fd3f9e0c166469b4f92/1?pq-origsite=gscholar&cbl=44074)**  
proquest.com

[312] **[Carboplatin AUC, French Formula - 의학 계산기 - Vera](https://verahealth.ai/ko/calculate/aucc)**  
verahealth.ai

[313] **[Assessment of Frailty and Risk of Chemotherapy Toxicity at a Geriatric-Oncology Multidisciplinary Clinic](http://www.rimed.org/rimedicaljournal/2023/05/2023-05-13-geriatrics-raza.pdf)**  
rimed.org

[314] **[Association between malnutrition diagnosed by different screening and assessment tools and clinical outcomes: an umbrella review](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2025.1676201/pdf)**  
frontiersin.org

[315] **[Treatment-related adverse events of combination chemoimmunotherapy versus chemotherapy alone in first-line treatment for non-small cell lung cancer: a systematic review and meta-analysis of randomized clinical trials](https://jtd.amegroups.org/article/view/82118/html)**  
amegroups.org

[316] **[CTCAE v6.0 Lookup: Grades, Terms and v5.0 Changes | WeGuide](https://www.weguide.health/tools/ctcae-lookup)**  
weguide.health

[317] **[Graphic summary of the complex changes induced by obesity in all...](https://www.researchgate.net/figure/Graphic-summary-of-the-complex-changes-induced-by-obesity-in-all-pharmacokinetic-PK_fig1_351481186)**  
researchgate.net

[318] **[Body composition as a predictor of chemotherapy-related toxicity in ovarian cancer patients: A systematic review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9667042/)**  
nih.gov

[319] **[Pharmacogenetic Studies of Paclitaxel in the Treatment of Ovarian Cancer](https://www.ovid.com/journals/phtox/pdf/00152251-200902000-00008~pharmacogenetic-studies-of-paclitaxel-in-the-treatment-of)**  
ovid.com

[320] **[Anticancer Drugs Pharmacogenomics in African Populations: A Scoping Review of Clinico-Molecular Data and Involvement in](https://www.tandfonline.com/doi/pdf/10.2147/PGPM.S629435)**  
tandfonline.com

[321] **[Carboplatin AUC Calculator - GlobalRPH Multiple Clearance Analysis](https://globalrph.com/medcalcs/carboplatin-auc-calculator/)**  
globalrph.com

[322] **[External Validity of Two Scores for Predicting the Risk of Chemotherapy Toxicity Among Older Patients With Solid Tumors](https://academic.oup.com/oncolo/article-pdf/28/6/e341/50514454/oyad050.pdf)**  
oup.com

[323] **[Quality of Life Measurement in PARP Inhibitor Trials of Epithelial Ovarian Cancer – What Do We Know?](https://pdfs.semanticscholar.org/3636/5a8b0e5379b11b1d36db6bad7a9baccc101e.pdf)**  
semanticscholar.org

[324] **[Lipegfilgrastim for primary prophylaxis of febrile neutropenia in patients treated for advanced-stage classical hodgkin lymphoma: successful outcomes from a multicenter cohort study](https://search.proquest.com/openview/98545d8ed06ccd5f8e9372315efce9ce/1?pq-origsite=gscholar&cbl=54039)**  
proquest.com

[325] **[Modifications, occurring in adipose tissue in cancer cachexia. Cancer...](https://www.researchgate.net/figure/Modifications-occurring-in-adipose-tissue-in-cancer-cachexia-Cancer-cachexia-provokes_fig2_342855288)**  
researchgate.net

[326] **[RESEARCH ARTICLE Dynamic Changes in Body Composition and Protein Intake in Epithelial Ovarian Cancer Patients Undergoing Chemotherapy: A Preliminary Study](https://journal.waocp.org/article_91015_792464bad8a8f022f6617efa8558d863.pdf)**  
waocp.org

[327] **[Polymorphism of CYP3A4 and ABCB1 genes increase the risk of neuropathy in breast cancer patients treated with paclitaxel and docetaxel - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4990373/)**  
nih.gov

[328] **[Evaluation of carboplatin dosing in non-small cell lung carcinoma patients using Calvert formula and Cockroft and Gault equation for glomerular filtration rate estimation - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3499615/)**  
nih.gov

[329] **[Cancer Aging Research Group (CARG) score in older adults undergoing curative intent chemotherapy: a prospective cohort study | BMJ Open](https://bmjopen.bmj.com/content/11/6/e047376)**  
bmj.com

[330] **[Value of prognostic nutritional index and controlling nutritional status score for advanced non-small cell lung cancer patients receiving PD-1 inhibitors](https://pmc.ncbi.nlm.nih.gov/articles/PMC11236768/)**  
nih.gov

[331] **[These highlights do not include all the information needed to use TOPOTECAN HYDROCHLORIDE FOR INJECTION safely and effectively. See full prescribing information for TOPOTECAN HYDROCHLORIDE FOR INJECTION. TOPOTECAN HYDROCHLORIDE for injection, for intravenous use Initial U.S. Approval: 1996](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=207ee628-1a7a-4949-bab2-07b9d79b72a3&type=display)**  
nih.gov

[332] **[A Phase II Evaluation of Temsirolimus with Carboplatin and Paclitaxel Followed by Temsirolimus Consolidation in Clear Cell Ovarian Cancer: an NRG Oncology Trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC9789681/)**  
nih.gov

[333] **[These highlights do not include all the information needed to use ONIVYDE safely and effectively. See full prescribing informati](https://dailymed.nlm.nih.gov/dailymed/getFile.cfm?setid=c8b58efa-1820-48a4-b70d-62918fc4abfc&type=pdf)**  
nih.gov

[334] **[Prognostic impact of CT-derived muscle-adipose index change in patients with inoperable esophageal squamous cell carcinoma undergoing chemoradiotherapy](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2025.1652384/full)**  
frontiersin.org

[335] **[Novel progressive deep learning algorithm for uncovering multiple single nucleotide polymorphism interactions to predict paclitaxel clearance in patients with nonsmall cell lung cancer](https://pmc.ncbi.nlm.nih.gov/articles/PMC11212318/)**  
nih.gov

[336] **[External Validity of Two Scores for Predicting the Risk of Chemotherapy Toxicity Among Older Patients With Solid Tumors: Results From the ELCAPA Prospective Cohort | The Oncologist | Oxford Academic](https://academic.oup.com/oncolo/article/28/6/e341/7110929)**  
oup.com

[337] **[Progress in Applicability of Scoring Systems Based on Nutritional and Inflammatory Parameters for Ovarian Cancer](https://pmc.ncbi.nlm.nih.gov/articles/PMC9024308/)**  
nih.gov

[338] **[Robert Wenham | Moffitt](https://www.moffitt.org/providers/robert-wenham/)**  
moffitt.org

[339] **[A multicenter retrospective study to assess feasibility, safety and efficacy of first-line carboplatin-paclitaxel versus carboplatin monotherapy in a frail, elderly epithelial ovarian cancer population](https://search.proquest.com/openview/7369c01b8b0e3968bbf24d71077ab99c/1?pq-origsite=gscholar&cbl=5161120)**  
proquest.com

[340] **[Article: Intraperitoneal treatment for advanced ovarian cancer, the Dutch experience. What did we learn? (full text) - December 2020 - NJM](https://www.njmonline.nl/article_ft.php?a=2266&d=1478&i=237)**  
njmonline.nl

[341] **[Appendix 3. EAU Guidelines on Testicular Cancer: Chemotherapy Protocols](https://d56bochluxqnz.cloudfront.net/documents/Appendix-3_-Chemo-protocols_active.pdf)**  
cloudfront.net

[342] **[Carboplatin: Package Insert / Prescribing Information](https://www.drugs.com/pro/carboplatin.html)**  
drugs.com

[343] **[Combined activity of oridonin and wogonin in advanced-stage ovarian cancer cells](https://search.proquest.com/openview/084627b2811a8717558c2a32a8eb7178/1.pdf?pq-origsite=gscholar&cbl=54105)**  
proquest.com

[344] **[Highly variable timing renders immunotherapy efficacy and toxicity impractical biomarkers of one another in clinical practice](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2024.1351739/pdf)**  
frontiersin.org

[345] **[Phase II Clinical Trial of Bevacizumab and Low-Dose Metronomic Oral Cyclophosphamide in Recurrent Ovarian Cancer: A Trial of the California, Chicago, and Princess Margaret Hospital Phase II Consortia](https://ascopubs.org/doi/10.1200/JCO.2007.12.1939)**  
ascopubs.org

[346] **[Review - Current and future potential roles of the platinum drugs in the treatment of ovarian cancer](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.890.3078&rep=rep1&type=pdf)**  
psu.edu

[347] **[Comparing Paclitaxel–Carboplatin with Paclitaxel–Cisplatin as the Front-Line Chemotherapy for Patients with FIGO IIIC Serous-Type Tubo-Ovarian Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7177627/)**  
nih.gov

[348] **[carboplatin injection, USP solution Rx only](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=5484d2f0-0cc2-4bba-8f26-c7f6539a9606&type=display)**  
nih.gov

[349] **[Peripheral neuropathies from chemotherapeutics and targeted agents: diagnosis, treatment, and prevention | Neuro-Oncology | Oxford Academic](https://academic.oup.com/neuro-oncology/article/14/suppl_4/iv45/1046884)**  
oup.com

[350] **[Low-Dose Multi-Drug Chemotherapy and Its Role in Reducing Myelosuppression](https://honcology.com/blog/low-dose-multi-drug-chemotherapy-and-its-role-in-reducing-myelosuppression)**  
honcology.com

[351] **[Development and validation of a pre-chemotherapy nomogram integrating systemic immune-inflammation index and prognostic nutritional index to predict severe adjuvant toxicity in colorectal cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13198996/)**  
nih.gov

[352] **[Phase angle is a predictor for postoperative complications in colorectal cancer](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2024.1446660/pdf)**  
frontiersin.org

[353] **[Robert Wenham | Research Profile | Moffitt](https://www.moffitt.org/research-science/researchers/robert-wenham/)**  
moffitt.org

[354] **[Carboplatin/Paclitaxel Induction in Ovarian Cancer: The Finer Points | CancerNetwork](https://www.cancernetwork.com/view/carboplatinpaclitaxel-induction-ovarian-cancer-finer-points)**  
cancernetwork.com

[355] **[Real-world management of ovarian cancer in women living with HIV](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1942370/pdf)**  
frontiersin.org

[356] **[[PDF] Weekly versus 3-weekly paclitaxel in combination with carboplatin in advanced ovarian cancer: which is the optimal adjuvant chemotherapy regimen? | Semantic Scholar](https://www.semanticscholar.org/paper/Weekly-versus-3-weekly-paclitaxel-in-combination-in-Lee-Tan/a07bf16f893e2a494c4e08c22f707caf52aba5b3)**  
semanticscholar.org

[357] **[Weekly vs. Every-3-Week Paclitaxel and Carboplatin for Ovarian Cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/26933849/)**  
nih.gov

[358] **[Pretreatment prediction of early severe treatment-related toxicity in older patients with lung adenocarcinoma: same-center temporal validation of a risk model - Sun - Journal of Thoracic Disease](https://jtd.amegroups.org/article/view/124072/html)**  
amegroups.org

[359] **[Phase II Clinical Trial of Bevacizumab and Low-Dose Metronomic Oral Cyclophosphamide in Recurrent Ovarian Cancer](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco.2007.12.1939~phase-ii-clinical-trial-of-bevacizumab-and-low-dose)**  
ovid.com

[360] **[Tumor Infiltrating Lymphocyte Therapy Combined With PD‐1/LAG‐3 Inhibition in Patients With Recurrent Platinum‐Resistant Ovarian Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13432351/)**  
nih.gov

[361] **[ABRAXANE® for Advanced Non-Small Cell Lung Cancer | for HCPs](https://www.abraxanepro.com/advanced-non-small-cell-lung-cancer)**  
abraxanepro.com

[362] **[Carboplatin Monograph for Professionals - Drugs.com](https://www.drugs.com/monograph/carboplatin.html)**  
drugs.com

[363] **[Carboplatin May Be an Effective and Tolerable Treatment Option for Platinum-Sensitive Pancreatic Cancer Patients With Pre-existing Neuropathy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13321691/)**  
nih.gov

[364] **[Taxane Toxicity - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK589655/)**  
nih.gov

[365] **[Dose-dense regimen versus conventional three-weekly paclitaxel combination with carboplatin chemotherapy in first-line ovarian cancer treatment: a systematic review and meta-analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC10331960/)**  
nih.gov

[366] **[Paclitaxel (intravenous route) - Side effects & uses - Mayo Clinic](https://www.mayoclinic.org/drugs-supplements/paclitaxel-intravenous-route/description/drg-20065247)**  
mayoclinic.org

[367] **[Controlling treatment toxicity in ovarian cancer to prime the patient for tumor extinction therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12338546/)**  
nih.gov

[368] **[Is Computed-Tomography-Based Body Composition a Reliable Predictor of Chemotherapy-Related Toxicity in Pancreatic Cancer Patients? - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10486498/)**  
nih.gov

[369] **[Body composition and inflammation variables as the potential prognostic factors in epithelial ovarian cancer treated with Olaparib - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11079183/)**  
nih.gov

[370] **[Evaluation of New Platinum-Based Treatment Regimens in Advanced-Stage Ovarian Cancer: A Phase III Trial of the Gynecologic Cancer InterGroup - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2668552/)**  
nih.gov

[371] **[CRBP Regimen](https://www.cancercareontario.ca/en/system/files_force/CRBP_GY_SITES_P.pdf?download=1)**  
cancercareontario.ca

[372] **[Comparative analysis of carboplatin and paclitaxel combination chemotherapy schedules in previously untreated patients with advanced non-small cell lung cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3576211/)**  
nih.gov

[373] **[Carboplatin - wikidoc](https://www.wikidoc.org/index.php/Carboplatin)**  
wikidoc.org

[374] **[Mirvetuximab soravtansine for the treatment of epithelial ovarian, fallopian tube, or primary peritoneal cancer](https://www.tandfonline.com/doi/pdf/10.1080/14796694.2025.2513848)**  
tandfonline.com

[375] **[The power of immunotherapy plus platinum–based chemotherapy for locally advanced or early stage non-small cell lung cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7154477/)**  
nih.gov

[376] **[A retrospective study of dose-dense paclitaxel and carboplatin plus bevacizumab as first-line treatment of advanced epithelial ovarian cancer - :: JGO :: Journal of Gynecologic Oncology](https://ejgo.org/search.php?where=aview&id=10.3802/jgo.2024.35.e76&code=1114JGO&vmode=FULL)**  
ejgo.org

[377] **[Two cases of pancytopenia characterized by severe neutropenia induced by anti-PD-1 tislelizumab combined with chemotherapy in non-small cell lung cancer patients and a literature review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13381682/)**  
nih.gov

[378] **[CT-Derived Body Composition and Early Changes Predict Outcomes - of First-Line Chemo-Immunotherapy in Recurrent/Metastatic](https://academic.oup.com/oncolo/advance-article-pdf/doi/10.1093/oncolo/oyag355/70948262/oyag355.pdf)**  
oup.com

[379] **[Association of sarcopenia with severe chemotherapy toxicities and survival in patients with advanced gastric cancer | The Oncologist | Oxford Academic](https://academic.oup.com/oncolo/article/29/10/e1272/7695231)**  
oup.com

[380] **[pfizer.com](https://labeling.pfizer.com/ShowLabeling.aspx?id=4466)**  
pfizer.com

[381] **[Weekly dose-dense chemotherapy in first-line epithelial ovarian, fallopian tube, or primary peritoneal cancer treatment (ICON8): overall survival results from an open-label, randomised, controlled, phase 3 trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC9630160/)**  
nih.gov

[382] **[SALVOVAR: a pragmatic randomized phase III trial comparing the SALVage weekly dose-dense regimen to the standard 3](https://christie.openrepository.com/bitstreams/49cc371a-1e92-4470-a159-4c87821f56cb/download)**  
openrepository.com

[383] **[Three versus six cycles of adjuvant platinum-based chemotherapy in early stage clear cell ovarian carcinoma – a multi-institutional cohort - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5530591/)**  
nih.gov

[384] **[Platinum rechallenge treatment using gemcitabine plus carboplatin with or without bevacizumab for platinum-resistant ovarian cancer](https://search.proquest.com/openview/07aed634626a3ce8506f3e1a658867d3/1?pq-origsite=gscholar&cbl=43390)**  
proquest.com

[385] **[Results of a Randomized Phase II Trial of Paclitaxel and Carboplatin Versus Bleomycin, Etoposide and Cisplatin for Newly Diagnos](https://digitalcommons.library.tmc.edu/cgi/viewcontent.cgi?article=7406&context=uthgsbs_docs)**  
tmc.edu

[386] **[NCCP Regimen 391 DOXOrubicin 60 and Ifosfamide](https://healthservice.hse.ie/documents/6730/391_DOXOrubicin_60_and_Ifosfamide.pdf)**  
hse.ie

[387] **[Relacorilant + Nab-Paclitaxel in Patients With Recurrent, Platinum-Resistant Ovarian Cancer: A Three-Arm, Randomized, Controlled, Open-Label Phase II Study](https://pmc.ncbi.nlm.nih.gov/articles/PMC10602497/)**  
nih.gov

[388] **[Can Artificial Intelligence Optimize the Early Diagnosis of Invasive Candidiasis? A Systematic Review and Meta-Analysis](https://search.proquest.com/openview/e81e2e6a8aa43c31aa1f160072871aab/1?pq-origsite=gscholar&cbl=2059559)**  
proquest.com

[389] **[Systematic Evaluation of Transfer Learning Strategies for Clinical Chemotherapy Response Prediction](https://www.biorxiv.org/content/10.64898/2026.02.16.706121.full.pdf)**  
biorxiv.org

[390] **[Foundation model-enhanced multimodal radiomics for predicting response to chemo-immunotherapy in advanced lung squamous cell carcinoma - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13429756/)**  
nih.gov

[391] **[Common Terminology Criteria for Adverse Events (CTCAE)](https://www.eortc.be/services/doc/ctc/ctcae_4.03_2010-06-14_quickreference_5x7.pdf)**  
eortc.be

[392] **[Efficacy and Safety of Platinum-based Chemotherapy With Bevacizumab Followed by Bevacizumab Maintenance for Recurrent Ovarian, F](https://search.proquest.com/openview/b9e59486e8f9dcf503cc9f3ef4e0c59e/1.pdf?pq-origsite=gscholar&cbl=2049060)**  
proquest.com

[393] **[A phase II trial of oxaliplatin, docetaxel, and bevacizumab as first-line therapy of advanced cancer of the ovary, peritoneum, and fallopian tube - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5718618/)**  
nih.gov

[394] **[Single-Arm Combined Phase I/II Study Evaluating... : JCO Oncology Advances](https://journals.lww.com/02275438-202610000-00116)**  
lww.com

[395] **[Paclitaxel: Understanding Its Mechanism, Dosing, and Clinical Role in Cancer - Oncology News, Insights, Stories by OncoDaily](https://oncodaily.com/drug/paclitaxel-chemotherapy-2026)**  
oncodaily.com

[396] **[Relacorilant + Nab-Paclitaxel in Patients With... : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco.22.02624~relacorilant-nab-paclitaxel-in-patients-with-recurrent)**  
ovid.com

[397] **[A Phase II Study of Outpatient First-Line Paclitaxel, Carboplatin, and Bevacizumab for Advanced-Stage Epithelial Ovarian, Peritoneal, and Fallopian Tube Cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/17343605/)**  
nih.gov

[398] **[Sensitivity, specificity, positive predictive value, and negative... | Download Scientific Diagram](https://www.researchgate.net/figure/Sensitivity-specificity-positive-predictive-value-and-negative-predictive-value-A_fig3_344419928)**  
researchgate.net

[399] **[Machine learning and AI for cancer research and care: a review of applications, limitations, and future directions - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13476218/)**  
nih.gov

[400] **[Foundation model-enhanced multimodal radiomics for predicting response to chemo-immunotherapy in advanced lung squamous cell carcinoma](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1863080/full)**  
frontiersin.org

[401] **[An update of predictive biomarkers related to WEE1 inhibition in cancer therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10794259/)**  
nih.gov

[402] **[Addition of Epirubicin As a Third Drug to Carboplatin-Paclitaxel in First-Line Treatment of Advanced Ovarian Cancer](https://ascopubs.org/doi/pdf/10.1200/JCO.2005.03.2938)**  
ascopubs.org

[403] **[Durvalumab with carboplatin/paclitaxel and bevacizumab followed by durvalumab and bevacizumab with or without olaparib maintenan](https://lirias.kuleuven.be/retrieve/cefb3cbe-29cf-4f2b-93c3-9025290a8301)**  
kuleuven.be

[404] **[Cisplatin - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK547695/)**  
nih.gov

[405] **[Pazenir, INN-paclitaxel](https://ec.europa.eu/health/documents/community-register/2019/20190708145372/anx_145372_en.pdf)**  
europa.eu

[406] **[Drug-induced gastrointestinal toxicity and barrier integrity: cytoskeleton-mediated impairment in a clinically relevant human intestinal epithelium model - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12992830/)**  
nih.gov

[407] **[Dynamic fall risk prediction in hospitalized cancer patients: development and validation of a machine learning model using multidimensional clinical data to overcome over-sensitivity in traditional scales](https://pmc.ncbi.nlm.nih.gov/articles/PMC12522375/)**  
nih.gov

[408] **[Machine learning-based prediction and external validation of treatment-related myelosuppression in patients with non-small cell lung cancer receiving PD-1 inhibitors plus platinum-doublet chemotherapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13559460/)**  
nih.gov

[409] **[Approach for Classification and Severity Grading of Long-term and Late-Onset Health Events among Childhood Cancer Survivors in t](https://aacrjournals.org/cebp/article-pdf/26/5/666/2282717/666.pdf)**  
aacrjournals.org

[410] **[Carboplatin Plus Mirvetuximab Soravtansine In Platinum-Sensitive Ovarian Cancer: A Phase 2 Nonrandomized Clinical Trial Running](https://aacrjournals.org/clincancerres/article-pdf/doi/10.1158/1078-0432.CCR-26-0238/3840674/ccr-26-0238.pdf)**  
aacrjournals.org

[411] **[Preclinical Characterization of G1T28: A Novel CDK4/6 Inhibitor for Reduction of Chemotherapy-Induced Myelosuppression](https://aacrjournals.org/mct/article-pdf/15/5/783/1851267/783.pdf)**  
aacrjournals.org

[412] **[P | Nurse Key](https://nursekey.com/p-12/)**  
nursekey.com

[413] **[Predicting cardiovascular toxicity in anti-PD-1/PD-L1 therapy: a risk factor analysis and model development - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12992018/)**  
nih.gov

[414] **[Comparative neurologic toxicity profiles of chemotherapy versus immune checkpoint inhibitors in melanoma: a propensity score-matched analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13176077/)**  
nih.gov

[415] **[Toward genomic personalization of breast cancer radiotherapy: foundations, challenges, and a roadmap for clinical integration - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12925504/)**  
nih.gov

[416] **[Grading of neurological toxicity in patients treated with tisagenlecleucel in the JULIET trial | Blood Advances | American Society of Hematology](https://ashpublications.org/bloodadvances/article/4/7/1440/454295/Grading-of-neurological-toxicity-in-patients)**  
ashpublications.org

[417] **[Common Terminology Criteria for Adverse Events (CTCAE) Version 5.0](https://www.researchgate.net/figure/Common-Terminology-Criteria-for-Adverse-Events-CTCAE-Version-50_tbl1_383243985)**  
researchgate.net

[418] **[Anti-Cancer Mechanism of Carboplatin and Paclitaxel in Ovarian Epithelial Cancer Cells](https://search.proquest.com/openview/c5cfb27bbcd31b6b2261c474eaa48ff2/1?pq-origsite=gscholar&cbl=7553290)**  
proquest.com

[419] **[Effect of bevacizumab plus paclitaxel and carboplatin regimen on prognostic survival of ovarian cancer patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9827324/)**  
nih.gov

[420] **[Paclitaxel 6 mg/ml concentrate for solution for infusion - Summary of Product Characteristics (SmPC) - (emc)](https://www.medicines.org.uk/emc/product/3891/smpc)**  
medicines.org.uk

[421] **[Preoperative prediction of lymphatic metastasis in rectal cancer using a fusion model based on multiparameter magnetic resonance imaging: a retrospective validation study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13236564/)**  
nih.gov

[422] **[Transformer-based prediction of radiotherapy couch shift risk in prostate cancer based on rectal volume - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13121726/)**  
nih.gov

[423] **[Use of Pretreatment Perfusion MRI–based Intratumoral Heterogeneity to Predict Pathologic Response of Triple-Negative Breast Cancer to Neoadjuvant Chemoimmunotherapy](https://pubs.rsna.org/doi/pdf/10.1148/radiol.240575)**  
rsna.org

[424] **[New QI Initiative Boosts Oncology Nurse Confidence in Triage of N/V/D](https://www.oncnursingnews.com/view/new-qi-initiative-boosts-oncology-nurse-confidence-in-triage-of-n-v-d)**  
oncnursingnews.com

[425] **[CTCAE v6.0: What Changed, Grades 1-5, Download — CASRAI](https://casrai.org/dictionary/term/common-terminology-criteria-for-adverse-events-ctcae)**  
casrai.org

[426] **[Emerging Therapeutic Strategies in Prostate Cancer: Targeted Approaches Using PARP Inhibition, PSMA-Directed Therapy, and Androgen Receptor Blockade with Olaparib, Lutetium (177Lu)Vipivotide Tetraxetan, and Abiraterone - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12842584/)**  
nih.gov

[427] **[CT and MR Correlation and Agreement for Foot Muscle and Adipose Tissue Measurements - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9231651/)**  
nih.gov

[428] **[Methodology for a fully automated pipeline of AI-based body composition tools for abdominal CT](https://d-nb.info/137055477X/34)**  
d-nb.info

[429] **[Assessment of clinical feasibility:offline adaptive radiotherapy for lung cancer utilizing kV iCBCT and UNet++ based deep learning model - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11799926/)**  
nih.gov

[430] **[An Interpretable Machine Learning Framework for Non-Small Cell Lung Cancer Drug Response Analysis](https://arxiv.org/pdf/2603.16330)**  
arxiv.org

[431] **[CT-based deep foundation model for predicting immune checkpoint inhibitor-induced pneumonitis risk in lung cancer | Journal for ImmunoTherapy of Cancer](https://jitc.bmj.com/content/14/9/e015014)**  
bmj.com

[432] **[A novel biomarker-based machine learning model in chemotherapy-induced cardiotoxicity risk prediction](https://www.ovid.com/jnls/jcardiooncol/fulltext/10.1097/co9.0000000000000010~a-novel-biomarker-based-machine-learning-model-in)**  
ovid.com

[433] **[ENHERTU® (Trastuzumab Deruxtecan) DESTINY-Endometrial01 Phase 3 Trial Initiation in patients with HER2 expressing advanced endo](https://www.daiichisankyo.com/files/news/pressrelease/pdf/202506/20250609_E.pdf)**  
daiichisankyo.com

[434] **[Tafamidis in Cardiac Amyloidosis: Mechanism, Efficacy & Clinical Insights | Kauvery Hospital](https://www.kauveryhospital.com/nightingale/advances-in-cardiac-amyloidosis-treatment-a-review-on-tafamidis/)**  
kauveryhospital.com

[435] **[Effect of Intravenous Contrast on CT Body Composition Measurements in Patients with Intraductal Papillary Mucinous Neoplasm - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11592622/)**  
nih.gov

[436] **[Computed tomography-based muscle and fat composition in a Dutch population: a cross-sectional study](https://d-nb.info/1387715976/34)**  
d-nb.info

[437] **[A representative case of measurements of SAT (yellow), VAT (blue), IMAT... | Download Scientific Diagram](https://www.researchgate.net/figure/A-representative-case-of-measurements-of-SAT-yellow-VAT-blue-IMAT-red-and-SMA_fig1_352275488)**  
researchgate.net

[438] **[Development and validation of an interpretable machine learning model for predicting chemotherapy-induced neutropenia in small c](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1939436/pdf)**  
frontiersin.org

[439] **[Development and validation of a machine learning model to identify individuals at high risk for psychotic disorders using medical record data - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12964962/)**  
nih.gov

[440] **[A time-adapted risk stratification framework guided by longitudinal post-radiotherapy EBV DNA clearance for high-risk nasopharyngeal carcinoma patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13130722/)**  
nih.gov

[441] **[Digital Twins in Oncology: From Multimodal Data Integration to Precision Clinical Practice](https://www.thieme-connect.com/products/ejournals/pdf/10.1055/s-0046-1827804.pdf)**  
thieme-connect.com

[442] **[Machine Learning-based Prediction of Mean Heart Dose and Deep Inspiration Breath-hold Selection in Left-sided Breast Cancer Volumetric Modulated Arc Therapy Radiotherapy Planning - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13105376/)**  
nih.gov

[443] **[Construction and validation of explainable machine learning models to predict in-hospital mortality for patients with acute type A aortic dissection surgery - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13553377/)**  
nih.gov

[444] **[HistoNav: AI-Based H&E Histopathology Predicts Disease-Specific Survival and Guides Adjuvant Chemotherapy Decisions in Stage II/IIIA Colorectal Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13564889/)**  
nih.gov

[445] **[Biochemistry, Lactate Dehydrogenase - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK557536/)**  
nih.gov

[446] **[The effect of computed tomography parameters on sarcopenia and myosteatosis assessment: a scoping review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9745495/)**  
nih.gov

[447] **[CT-Derived Body Composition Assessment as a Prognostic Tool in Oncologic Patients: From Opportunistic Research to Artificial Intelligence–Based Clinical Implementation | AJR](https://ajronline.org/doi/10.2214/AJR.22.27749)**  
ajronline.org

[448] **[Machine Learning-based Prediction of Unplanned Acute Care in Outpatients Receiving S-1 Chemotherapy | In Vivo](https://iv.iiarjournals.org/content/40/4/2157)**  
iiarjournals.org

[449] **[Improving Type 2 Diabetes Prediction: Comparative Evaluation of Machine Learning Classifiers Using Balanced Data from the AWI-Gen Cohort - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12637827/)**  
nih.gov

[450] **[Toward Optimized Platinum Therapy: A Risk Prediction Model for Toxicity Based on Platinum Accumulation and Its Impact on Treatment Outcomes - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13265008/)**  
nih.gov

[451] **[Randomized Phase III Trial of Gemcitabine... : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco.2006.09.6735~randomized-phase-iii-trial-of-gemcitabine-compared-with)**  
ovid.com

[452] **[Phase II Evaluation of Paclitaxel and Carboplatin in the Treatment of Carcinosarcoma of the Uterus: A Gynecologic Oncology Group Study](https://pmc.ncbi.nlm.nih.gov/articles/PMC2881851/)**  
nih.gov

[453] **[Loratadine 10 mg --- 300 Count Bottle --- Generic For Claritin --- Major / Rugby --- Over The Counter](https://pillpals.co/pharmacy-products/loratadine-10-mg-generic-for-claritin/)**  
pillpals.co

[454] **[Influence of CT parameters upon the quantification of sarcopenia and myosteatosis: a study with human bodies - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12856011/)**  
nih.gov

[455] **[Association between Abdominal CT Measurements of Body Composition before Deceased Donor Liver Transplant with Posttransplant Outcomes | Radiology](https://pubs.rsna.org/doi/10.1148/radiol.212403)**  
rsna.org

[456] **[Advancing patient care: Machine learning models for predicting grade 3+ toxicities in gynecologic cancer patients treated with HDR brachytherapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12077677/)**  
nih.gov

[457] **[Development and validation of a multidimensional machine-learning model to predict clinically significant immune-related adverse events in advanced non-small cell lung cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13275820/)**  
nih.gov

[458] **[Predictive value of serial dynamic lipid monitoring for pathologic complete response to neoadjuvant chemotherapy in luminal breast cancer: a retrospective study integrating metabolic and clinical indicators - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13217903/)**  
nih.gov

[459] **[Flat dosing of carboplatin is justified in adult patients with normal renal function - PubMed](https://pubmed.ncbi.nlm.nih.gov/17085665/)**  
nih.gov

[460] **[The impact of hydronephrosis on renal function in patients treated with cisplatin-based chemotherapy for metastatic nonseminomatous germ cell tumors - PubMed](https://pubmed.ncbi.nlm.nih.gov/3138021/)**  
nih.gov

[461] **[Calvert Formula, Counahan Barratt - Medical Calculator - Vera](https://verahealth.ai/calculate/auce)**  
verahealth.ai

[462] **[Estimated GFR Equation Matters When Dosing Chemotherapy in Cancer Patients | MedPage Today](https://www.medpagetoday.com/meetingcoverage/nkf/115097)**  
medpagetoday.com

[463] **[Carboplatin dosing in obese patients - PubMed](https://pubmed.ncbi.nlm.nih.gov/39497478/)**  
nih.gov

[464] **[INVESTIGATING CURRENT PRACTICES IN RENAL FUNCTION MEASUREMENT AND CARBOPLATIN DOSING IN CHILDREN WITH CANCER – A UK PERSPECTIV](https://childprotection.rcpch.ac.uk/wp-content/uploads/sites/7/2020/09/GFR-estimation-for-carboplatin-dosing-ERoberts-RCPCH-poster-2020.pdf)**  
rcpch.ac.uk

[465] **[Summary of Product Characteristics](https://assets.hpra.ie/products/Human/28088/Licence_PA2059-032-001_02072024153224.pdf)**  
hpra.ie

[466] **[Carboplatin Area Under the Curve dosing in pediatric patients: influence of glomerular filtration rate measurement](https://ilaphar.org/wp-content/uploads/2021/03/ORG-Carboplatin.pdf)**  
ilaphar.org

[467] **[Carboplatin dosage: prospective evaluation of a simple formula based on renal function - PubMed](https://pubmed.ncbi.nlm.nih.gov/37757592/)**  
nih.gov

[468] **[Calvert Formula, MDRD without urine - Medical Calculator - Vera](https://verahealth.ai/calculate/aumn)**  
verahealth.ai

[469] **[Anticancer Drug Dosing in Kidney Dysfunction](https://www.eviq.org.au/getmedia/05897208-5d79-4677-96e2-2c9795561c57/SCTASK2319247-eviQ-ADDIKD-factsheet-v2.pdf.aspx?ext=.pdf)**  
eviq.org.au

[470] **[Carboplatin dosing in overweight and obese patients with normal renal function, does weight matter? - PubMed](https://pubmed.ncbi.nlm.nih.gov/18989671/)**  
nih.gov

[471] **[4171-Carboplatin Dose Calculator | eviQ](https://www.eviq.org.au/clinical-resources/eviq-calculators/4171-carboplatin-dose-calculator)**  
eviq.org.au

[472] **[Preservation of muscle mass as a strategy to reduce the toxic effects of cancer chemotherapy on body composition - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6221433/)**  
nih.gov

[473] **[Weekly low-dose paclitaxel and carboplatin in the treatment of advanced or recurrent cervical and endometrial cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/17380438/)**  
nih.gov

[474] **[Carboplatin and Paclitaxel in Ovarian Carcinoma: A Phase I Study of the Gynecologic Oncology Group](https://www.ovid.com/jnls/ascojco/pdf/10.1200/jco.1996.14.6.1895~carboplatin-and-paclitaxel-in-ovarian-carcinoma-a-phase-i)**  
ovid.com

[475] **[NIH Public Access](https://scholarworks.indianapolis.iu.edu/bitstreams/ebac5c75-0181-482d-b937-a13da608e014/download)**  
iu.edu

[476] **[Carboplatin pharmacokinetics in children: the development of a pediatric dosing formula. The United Kingdom Children's Cancer Study Group - PubMed](https://pubmed.ncbi.nlm.nih.gov/8246021/)**  
nih.gov

[477] **[INVESTIGATING CURRENT PRACTICES IN RENAL FUNCTION MEASUREMENT AND CARBOPLATIN DOSING IN CHILDREN WITH CANCER – A UK PERSPECTIV](https://childprotection.rcpch.ac.uk/wp-content/uploads/sites/7/2020/09/GFR-estimation-for-carboplatin-dosing-ERoberts-RCPCH-poster-20201.pdf)**  
rcpch.ac.uk

[478] **[Combination strategies of platinum-based drugs (cisplatin or...](https://www.researchgate.net/figure/Combination-strategies-of-platinum-based-drugs-cisplatin-or-carboplatin-with-various_fig2_392729363)**  
researchgate.net

[479] **[Loss of Skeletal Muscle Mass During Neoadjuvant Chemotherapy for Pancreatic Cancer Is Related to the Continuation of S-1 Adjuvan](https://ar.iiarjournals.org/content/anticanres/44/10/4569.full-text.pdf)**  
iiarjournals.org

[480] **[Gemcitabine plus carboplatin combination therapy as second-line treatment in patients with relapsed breast cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/15245614/)**  
nih.gov

[481] **[Carboplatin and Paclitaxel in Ovarian Carcinoma: A Phase I Study of the Gynecologic Oncology Group - PubMed](https://pubmed.ncbi.nlm.nih.gov/8656258/)**  
nih.gov

[482] **[Elective Pegfilgrastim Versus On-Demand Filgrastim During Docetaxel and Carboplatin Chemotherapy in Early-Stage Triple-Negative Breast Cancer | IJMPR](https://ijmpr.in/article/elective-pegfilgrastim-versus-on-demand-filgrastim-during-docetaxel-and-carboplatin-chemotherapy-in-early-stage-triple-negative-breast-cancer-2564/)**  
ijmpr.in

[483] **[Carboplatin Area Under the Curve dosing in pediatric patients: influence of glomerular filtration rate measurement](https://scielo.isciii.es/pdf/ofil/v32n2/1699-714X-ofil-32-02-179.pdf)**  
isciii.es

[484] **[Calvert Formula, Jelliffe - Medizinischer Rechner - Vera](https://verahealth.ai/de/calculate/aucd)**  
verahealth.ai

[485] **[Carboplatin Dose Calculation in Lung Cancer Patients With Low Serum Creatinine Concentrations Using CKD-EPI and Cockcroft-Gault With Different Weight Descriptors - PubMed](https://pubmed.ncbi.nlm.nih.gov/23131495/)**  
nih.gov

[486] **[Pharmacokinetic of carboplatin -Estimation of carboplatin dose, carboplatin clearance, carboplatin AUC, BSA and estimation of renal function](https://www.researchgate.net/figure/Pharmacokinetic-of-carboplatin-Estimation-of-carboplatin-dose-carboplatin-clearance_tbl1_49662521)**  
researchgate.net

[487] **[What weight (actual, adjusted, ideal) is generally recommended for chemotherapy dosing?](https://inpharmd.com/inquiries/d35d447523fb9d6b72a5452b0689a1df2964696e355d2d75cbdda6935f3b28c2)**  
inpharmd.com

[488] **[Carboplatin dosing: the importance of creatinine - MedCrave online](https://medcraveonline.com/PPIJ/carboplatin-dosing-the-importance-of-creatinine.html)**  
medcraveonline.com

[489] **[Pharmacokinetic stud of carboplatin using arious o er eight-correcting dosing algorithms and biomarkers in patients ith ar ing](https://scholarlypublications.universiteitleiden.nl/access/item%3A4298723/download)**  
universiteitleiden.nl

[490] **[Renal Function Tests](https://www.bccancer.bc.ca/pharmacy-site/Documents/Clinical_Pharmacy_Guide/cpg3d-renal-function-tests.pdf)**  
bccancer.bc.ca

[491] **[Gemcitabine and low dose carboplatin in the treatment of elderly patients with advanced non-small cell lung cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/14644523/)**  
nih.gov

[492] **[Hematologic Toxicity Profiles and the Impact of Hemoglobin Nadir and Transfusion on Oncologic Outcome in Definitive Radiochemotherapy for Cervical Cancer](https://search.proquest.com/openview/80f9d82e8f41e249c1be975de19433f9/1?pq-origsite=gscholar&cbl=2032421)**  
proquest.com

[493] **[Carboplatin and short-infusion paclitaxel in high-risk and advanced-stage ovarian carcinoma - PubMed](https://pubmed.ncbi.nlm.nih.gov/9263631/)**  
nih.gov

[494] **[Combined Active Bone Marrow‐Sparing Radiotherapy and Prophylactic PEG‐rhG‐CSF to Reduce Severe Neutropenia During Platinum‐Doublet Concurrent Chemoradiotherapy for Locally Advanced Cervical Cancer: A Phase II Trial](https://search.proquest.com/openview/a51b127e05bf2b3430c5b9f8410e7c57/1?pq-origsite=gscholar&cbl=2032540)**  
proquest.com

[495] **[SUMMARY OF PRODUCT CHARACTERISTICS 1. NAME OF THE MEDICINAL PRODUCT Carbomedac 10 mg/ml concentrate for solution for infusion 2.](https://www.medac.eu/fileadmin/user_upload/medac-eu/SPCs/common_SPCs/Carbomedac-spc-common.pdf)**  
medac.eu

[496] **[The use of the Calvert formula to determine the optimal carboplatin dosage - PubMed](https://pubmed.ncbi.nlm.nih.gov/7642691/)**  
nih.gov

[497] **[Calvert Formula, Measured - Calcolatore medico - Vera](https://verahealth.ai/it/calculate/aucz)**  
verahealth.ai

[498] **[Chemotherapy regimen, infusion duration, sampling time points, administered carboplatin dose and measured](https://www.researchgate.net/figure/Chemotherapy-regimen-infusion-duration-sampling-time-points-administered-carboplatin_tbl2_49662521)**  
researchgate.net

[499] **[Optimizing carboplatin dosing by an improved prediction of carboplatin clearance using a CT‐enhanced estimate of renal functio](https://dspace.library.uu.nl/bitstreams/80abc0da-38ce-4d23-b9c1-c28507233d33/download)**  
uu.nl

[500] **[Loss of Skeletal Muscle Mass During Neoadjuvant Chemotherapy for Pancreatic Cancer Is Related to the Continuation of S-1 Adjuvant Chemotherapy After Pancreatectomy | Anticancer Research](https://ar.iiarjournals.org/content/44/10/4569)**  
iiarjournals.org

[501] **[Analysis of short-term clinical efficacy of trilaciclib in patients with advanced lung neuroendocrine carcinoma undergoing chemotherapy](https://pdfs.semanticscholar.org/294b/69f81e72519457bd26c942ed9417b9a0860f.pdf)**  
semanticscholar.org

[502] **[Phase II evaluation of paclitaxel and carboplatin in the treatment of carcinosarcoma of the uterus: a Gynecologic Oncology Group study - PubMed](https://pubmed.ncbi.nlm.nih.gov/20421537/)**  
nih.gov

[503] **[Carboplatin–paclitaxel-induced leukopenia and neuropathy predict progression-free survival in recurrent ovarian cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3172911/)**  
nih.gov

[504] **[CARBOplatin Injection Rx Only](https://www.apotex.com/products/us/downloads/pre/carb_inj_ins.pdf)**  
apotex.com

[505] **[Influence of Kidney Function Estimation Methods on Carboplatin Dosing and Clinical Outcomes - PubMed](https://pubmed.ncbi.nlm.nih.gov/41930732/)**  
nih.gov

[506] **[A Universal Formula Based on Cystatin C to Perform Individual Dosing of Carboplatin in Normal Weight, Underweight, and Obese Patients | Clinical Cancer Research](https://aacrjournals.org/clincancerres/article/15/10/3633/73480/A-Universal-Formula-Based-on-Cystatin-C-to-Perform)**  
aacrjournals.org

[507] **[A comparison of the renal function biomarkers serum creatinine, pro-enkephalin and cystatin C to predict clearance of pemetrexed](https://d-nb.info/1355314348/34)**  
d-nb.info

[508] **[Association between Area under the Curve Estimated from Carboplatin Dose and Incidence of Severe Thrombocytopenia in Patients with Non-Hodgkin’s Lymphoma on DeVIC Therapy](https://pmc.ncbi.nlm.nih.gov/articles/PMC10505877/)**  
nih.gov

[509] **[Pharmaceutical Science Committee Meeting Conference call  Date:  March 17, 2020; 12 noon – 1 pm PST  Purpose:](https://www.swog.org/media/9432)**  
swog.org

[510] **[Comparison of methods for the estimation of carboplatin pharmacokinetics in paediatric cancer patients - PubMed](https://pubmed.ncbi.nlm.nih.gov/8541105/)**  
nih.gov

[511] **[What is the recommended dosage of carboplatin for dogs - search latest evidence | PrimVeterinary Research](https://www.primveterinary.com/ask/dosage-carboplatin-dog)**  
primveterinary.com

[512] **[Generation of evidence-based carboplatin dosing guidelines for neonates and infants](https://christie.openrepository.com/bitstreams/609d9d57-ed73-4ef9-9aa7-df2bb8bfce84/download)**  
openrepository.com

[513] **[Population pharmacokinetics modelling for clinical dose adjustment of carboplatin in dogs](https://search.proquest.com/openview/e5597218065f434cf8d210662f2b5df1/1?pq-origsite=gscholar&cbl=55144)**  
proquest.com

[514] **[4080-Urothelial upper tract adjuvant cARBOplatin and gemcitabine | eviQ](https://www.eviq.org.au/getmedia/61764478-8337-4094-8c47-c18b39513c2c/ID-4080-Urothelial-upper-tract-adjuvant-carboplatin-and-gemcitabine-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[515] **[FA-MA203 Research Internship – Report](https://studenttheses.uu.nl/bitstreams/7a1b10a3-5532-4ddc-be44-939bebf4a87c/download)**  
uu.nl

[516] **[Precision Oncology: PrecisePK Introduces Bayesian Therapeutic Drug Monitoring for Carboplatin](https://www.precisepk.com/blogs/precision-oncology)**  
precisepk.com

[517] **[Population pharmacokinetics of high-dose carboplatin in children and adults - PubMed](https://pubmed.ncbi.nlm.nih.gov/20110851/)**  
nih.gov

[518] **[Oncology Dosing | DoseMeRx](https://doseme-rx.com/why-dosemerx/oncology)**  
doseme-rx.com

[519] **[251-Ovarian high risk stage 1 adjuvant cARBOplatin and PACLitaxel | eviQ](https://www.eviq.org.au/getmedia/03c40dcf-fe45-4b68-ab1d-c35318c7e86c/ID-251-Ovarian-high-risk-stage-1-adjuvant-cARBOplatin-and-PACLitaxel-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[520] **[A universal formula based on cystatin C to perform individual dosing of carboplatin in normal weight, underweight, and obese patients - PubMed](https://pubmed.ncbi.nlm.nih.gov/19401344/)**  
nih.gov

[521] **[[Pharmacokinetic properties of platinium derivatives] - PubMed](https://pubmed.ncbi.nlm.nih.gov/11567909/)**  
nih.gov

[522] **[374-SCLC limited disease cARBOplatin and etoposide | eviQ](https://www.eviq.org.au/getmedia/bbef5949-b2a9-45a8-94e7-0c7432b5bbd3/ID-374-Respiratory-Small-Cell-Lung-Cancer-limited-disease-Carboplatin-and-Etoposide-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[523] **[Cystatin C as a new covariate to predict renal elimination of drugs: application to carboplatin - PubMed](https://pubmed.ncbi.nlm.nih.gov/16372828/)**  
nih.gov

[524] **[Advances in Pediatric Therapeutic Drug Monitoring](https://publications.aap.org/pediatrics/article/157/1/e2025073013/205886/Advances-in-Pediatric-Therapeutic-Drug-Monitoring)**  
aap.org

[525] **[Population pharmacokinetic and limited sampling models for carboplatin administered in high-dose combination regimens with peripheral blood stem cell support - PubMed](https://pubmed.ncbi.nlm.nih.gov/12203107/)**  
nih.gov

[526] **[Testing for 5-Fluorouracil Use in Cancer Patients AHS - M2067 | Blue Cross NC](https://www.bcbsnc.com/providers/policies-guidelines-codes/commercial/laboratory/updates/testing-for-5-fluorouracil-use-in-cancer-patients)**  
bcbsnc.com

[527] **[Population pharmacokinetic model of high-dose methotrexate in Chinese patients with intracranial germ cell tumors](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1548203/pdf)**  
frontiersin.org

[528] **[Phase I and Pharmacokinetic Study of Vorinostat, A Histone Deacetylase Inhibitor, in Combination with Carboplatin and Paclitaxel](https://aacrjournals.org/clincancerres/article-pdf/13/12/3605/1969333/3605.pdf)**  
aacrjournals.org

[529] **[Clinical Pharmacodynamics: Principles of Drug Response and Alterations in Kidney Disease - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6140566/)**  
nih.gov

[530] **[Dosage Adjustment for Cytotoxics in Renal Impairment | Stony Brook Medicine](https://www.stonybrookmedicine.edu/sites/default/files/renal-impairment-dosage-adjustment-for-cytotoxics.pdf)**  
stonybrookmedicine.edu

[531] **[Systemic Treatment for Gynecological Cancer Patients Undergoing Hemodialysis](https://www.tandfonline.com/doi/pdf/10.2147/OTT.S419445)**  
tandfonline.com

[532] **[Body composition and chemotherapy- related toxicities in early-stage breast cancer](https://search.proquest.com/openview/6a452491389a0853331947cb7f459858/1.pdf?pq-origsite=gscholar&cbl=5642740)**  
proquest.com

[533] **[Epic Beacon Oncology: Chemotherapy Treatment Plans, Order Sets, and Implementation - TechFitFlow](https://techfitflow.com/epic-beacon-oncology-chemotherapy-treatment-plans-order-sets-and-implementation/)**  
techfitflow.com

[534] **[Clinical Pharmacodynamics : Clinical Journal of the American Society of Nephrology](https://journals.lww.com/cjasn/fulltext/10.2215/cjn.10960917~clinical-pharmacodynamics-principles-of-drug-response-and)**  
lww.com

[535] **[Rethinking the Application of Pemetrexed for Patients with Renal Impairment: A Pharmacokinetic Analysis](https://www.diva-portal.org/smash/get/diva2:1584234/FULLTEXT01.pdf)**  
diva-portal.org

[536] **[Systemic Treatment for Gynecological Cancer Patients Undergoing Hemodialysis](https://www.dovepress.com/article/download/85012)**  
dovepress.com

[537] **[Lea Mantz's research while affiliated with Johannes Gutenberg University Mainz and other places](https://www.researchgate.net/scientific-contributions/Lea-Mantz-2243955111)**  
researchgate.net

[538] **[Calvert Formula, Bjornsson (m) - Calculadora Médica - Vera](https://verahealth.ai/es/calculate/auci)**  
verahealth.ai

[539] **[Trilaciclib dose selection: an integrated pharmacokinetic and pharmacodynamic analysis of preclinical data and Phase Ib/IIa studies in patients with extensive-stage small cell lung cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8026479/)**  
nih.gov

[540] **[Review on Pharmacokinetics and Pharmacodynamics and the Aging Kidney](https://journals.lww.com/cjasn/fulltext/10.2215/cjn.03960609~review-on-pharmacokinetics-and-pharmacodynamics-and-the)**  
lww.com

[541] **[Calvert Formula Modification for Optimized Carboplatin Dosing in Breast Cancer with Preserved Renal Function - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13118422/)**  
nih.gov

[542] **[Pharmacokinetics of Doxorubicin in Pregnant Women - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3982413/)**  
nih.gov

[543] **[Introduction to Chemotherapy](https://www.roswellpark.org/sites/default/files/3.2.18_przespolewski.pdf)**  
roswellpark.org

[544] **[Assessment of GFR in Patients with Cancer : Clinical Journal of the American Society of Nephrology](https://journals.lww.com/cjasn/fulltext/10.2215/cjn.0000000000000508~assessment-of-gfr-in-patients-with-cancer-a-statement-from)**  
lww.com

[545] **[Flat Dosing of Carboplatin Is Justified in Adult Patients with Normal Renal Function | Clinical Cancer Research](https://aacrjournals.org/clincancerres/article/12/21/6502/191370/Flat-Dosing-of-Carboplatin-Is-Justified-in-Adult)**  
aacrjournals.org

[546] **[Critical considerations in the administration of antineoplastic therapy for patients with malignant solid tumors undergoing hemodialysis](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1777042/full)**  
frontiersin.org

[547] **[Drug sequence with gemcitabine - Oncology Nurse Advisor](https://www.oncologynurseadvisor.com/features/drug-sequence-with-gemcitabine/)**  
oncologynurseadvisor.com

[548] **[Trilaciclib dose selection: an integrated pharmacokinetic and pharmacodynamic analysis of preclinical data and Phase Ib/IIa studies in patients with extensive-stage small cell lung cancer](https://search.proquest.com/openview/2f30c99ec68d5f70e65e6b12532b4c5f/1?pq-origsite=gscholar&cbl=48447)**  
proquest.com

[549] **[HDMTX concentration-time profile (median-range). | Download Scientific Diagram](https://www.researchgate.net/figure/HDMTX-concentration-time-profile-median-range_fig1_7639265)**  
researchgate.net

[550] **[Systemic Treatment for Gynecological Cancer Patients Undergoing Hemodialysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10337679/)**  
nih.gov

[551] **[Calvert Formula, Cockcroft - Medizinischer Rechner - Vera](https://verahealth.ai/de/calculate/auco)**  
verahealth.ai

[552] **[Abraxane, INN-paclitaxel](https://ec.europa.eu/health/documents/community-register/2022/20220602155918/anx_155918_en.pdf)**  
europa.eu

[553] **[A phase I trial of dasatinib, a Src-family kinase Inhibitor, in combination with paclitaxel and carboplatin in patients with advanced or recurrent ovarian cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3463759/)**  
nih.gov

[554] **[International Consensus Guideline for Anticancer Drug Dosing in Kidney Dysfunction | eviQ](https://www.eviq.org.au/pages/international-consensus-guideline-for-anticancer-d)**  
eviq.org.au

[555] **[Population Pharmacokinetics and Pharmacodynamics of Paclitaxel and Carboplatin in Ovarian Cancer Patients: A Study by the European Organization for Research and Treatment of Cancer-Pharmacology and Molecular Mechanisms Group and New Drug Development Group](https://aacrjournals.org/clincancerres/article/13/21/6410/13067/Population-Pharmacokinetics-and-Pharmacodynamics)**  
aacrjournals.org

[556] **[Influence of [99mTc]Tc-DTPA extravasation on Gates GFR and the effect of antecubital ROI-based dose correction in renal dynamic scintigraphy | Asif | Nuclear Medicine Review](https://journals.viamedica.pl/nuclear_medicine_review/article/view/111657)**  
viamedica.pl

[557] **[removal of oncology drugs by hemodialysis 1-9](https://hemonc.medicine.ufl.edu/files/2013/07/DialysisRemoval.pdf)**  
ufl.edu

[558] **[Body weight equations incorporated as terms in Cl cr estimations. | Download Scientific Diagram](https://www.researchgate.net/figure/Body-weight-equations-incorporated-as-terms-in-Cl-cr-estimations_tbl2_221829493)**  
researchgate.net

[559] **[Analysis of Risk Factors for Febrile Neutropenia in Patients with Small-Cell Lung Cancer Receiving Carboplatin Plus Etoposide Therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11216354/)**  
nih.gov

[560] **[Development of a simplified population pharmacokinetic–pharmacodynamic framework for exposure-informed risk stratification of neutropenia during amrubicin treatment - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13415490/)**  
nih.gov

[561] **[Pharmacokinetics and toxicity of carboplatin used for hyperthermic intraperitoneal chemotherapy (HIPEC) in treatment of epithelial ovarian cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7829861/)**  
nih.gov

[562] **[Impact of cyclophosphamide on relationships between carboplatin exposure and response or toxicity when used in the treatment of advanced ovarian cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/8501502/)**  
nih.gov

[563] **[Table 6 from Evaluation of glomerular filtration rate estimation by Cockcroft-Gault, Jelliffe, Wright and Modification of Diet in Renal Disease (MDRD) formulae in oncology patients. | Semantic Scholar](https://www.semanticscholar.org/paper/Evaluation-of-glomerular-filtration-rate-estimation-Ainsworth-Marshall/9a730bf4f8057e38960cd1a07169530ea793887b/figure/9)**  
semanticscholar.org

[564] **[Influence of [99mTc]Tc-DTPA extravasation on Gates GFR and the effect of antecubital ROI](https://journals.viamedica.pl/nuclear_medicine_review/article/download/111657/90622)**  
viamedica.pl

[565] **[Background and Controversies in Dosing and Adjustment of Chemotherapy Agents - SlideServe](https://www.slideserve.com/jacob/background-and-controversies-in-dosing-and-adjustment-of-chemotherapy-agents)**  
slideserve.com

[566] **[Carboplatin dosage formulae can generate inaccurate predictions of Carboplatin exposure in carboplatin/paclitaxel combination regimens - PubMed](https://pubmed.ncbi.nlm.nih.gov/18370488/)**  
nih.gov

[567] **[An analysis of measured and estimated creatinine clearance rates in normal weight, overweight, and obese patients with gynecologic cancers | Semantic Scholar](https://www.semanticscholar.org/paper/An-analysis-of-measured-and-estimated-creatinine-in-Nelson-Formica/05d681075e80f84ad55457b61fd6f6948355a524)**  
semanticscholar.org

[568] **[Chemotherapy dose per kilogram lean body mass increased dose-limiting toxicity event in male head and neck cancer with taxane an](https://d-nb.info/1277460566/34)**  
d-nb.info

[569] **[A Phase I and Pharmocokinetic Study of Exatecan Mesylate Administered as a Protracted 21-Day Infusion in Patients with Advanced Solid Malignancies1 | Clinical Cancer Research](https://aacrjournals.org/clincancerres/article/9/7/2527/203565/A-Phase-I-and-Pharmocokinetic-Study-of-Exatecan)**  
aacrjournals.org

[570] **[Model-Informed Precision Dosing to Reduce Vincristine-Induced Peripheral Neuropathy in Pediatric Patients: A Pharmacokinetic and Pharmacodynamic Modeling and Simulation Analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10847206/)**  
nih.gov

[571] **[Figure 1 from Evaluation of glomerular filtration rate estimation by Cockcroft-Gault, Jelliffe, Wright and Modification of Diet in Renal Disease (MDRD) formulae in oncology patients. | Semantic Scholar](https://www.semanticscholar.org/paper/Evaluation-of-glomerular-filtration-rate-estimation-Ainsworth-Marshall/9a730bf4f8057e38960cd1a07169530ea793887b/figure/0)**  
semanticscholar.org

[572] **[Influence of [99mTc]Tc-DTPA extravasation on Gates GFR and the effect of antecubital ROI-based dose correction in renal dynamic scintigraphy | Asif | Nuclear Medicine Review](https://journals.viamedica.pl/nuclear_medicine_review/article/view/111657/90680)**  
viamedica.pl

[573] **[CARBOPLATIN DOSING FOR ADULT JAPANESE PATIENTS - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4345715/)**  
nih.gov

[574] **[Model equations for estimation of Cl cr in women. | Download Table](https://www.researchgate.net/figure/Model-equations-for-estimation-of-Cl-cr-in-women_tbl1_221829493)**  
researchgate.net

[575] **[Chemotherapy dose per kilogram lean body mass increased dose-limiting toxicity event in male head and neck cancer with taxane an](https://search.proquest.com/openview/0826f6193b76507e89fc90499759b529/1.pdf?pq-origsite=gscholar&cbl=44074)**  
proquest.com

[576] **[Continuous multidimensional physiological monitoring redefines early warning and preemptive treatment for neutropenic sepsis following cisplatin chemotherapy in non-small cell lung cancer](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1861637/full)**  
frontiersin.org

[577] **[Phase I and Pharmacological Study of a New Camptothecin Derivative, Exatecan Mesylate (DX-8951f), Infused Over 30 Minutes Every Three Weeks1 | Clinical Cancer Research](https://aacrjournals.org/clincancerres/article/7/10/3056/288670/Phase-I-and-Pharmacological-Study-of-a-New)**  
aacrjournals.org

[578] **[Safety and Efficacy of Gemcitabine Plus Cisplatin Against Recurrent/Metastatic Nasopharyngeal Carcinoma: A Retrospective Study](https://ar.iiarjournals.org/content/anticanres/44/3/1227.full-text.pdf)**  
iiarjournals.org

[579] **[Body Surface Area (BSA): Formulas, Clinical Uses & What Your Result Means | CalcVita](https://calcvita.com/en/guides/body-surface-area-bsa-clinical-uses)**  
calcvita.com

[580] **[Table 2 from Evaluation of glomerular filtration rate estimation by Cockcroft-Gault, Jelliffe, Wright and Modification of Diet in Renal Disease (MDRD) formulae in oncology patients. | Semantic Scholar](https://www.semanticscholar.org/paper/Evaluation-of-glomerular-filtration-rate-estimation-Ainsworth-Marshall/9a730bf4f8057e38960cd1a07169530ea793887b/figure/2)**  
semanticscholar.org

[581] **[Image-based analysis of skeletal muscle mass predicts cisplatin dose-limiting toxicity in patients with locally advanced](https://researchinformation.umcutrecht.nl/files/183712013/s00405_021_07229_y.pdf)**  
umcutrecht.nl

[582] **[Phase I and Pharmacokinetic Study of XRP6258 (RPR 116258A), a Novel Taxane, Administered as a 1-Hour Infusion Every 3 Weeks in Patients with Advanced Solid Tumors | Clinical Cancer Research](https://aacrjournals.org/clincancerres/article/15/2/723/73836)**  
aacrjournals.org

[583] **[A Quantitative Model-Based Approach for Adavosertib Dose Selection in Uterine Serous Carcinoma Patients | Authorea](https://www.authorea.com/doi/10.22541/au.172675400.01540723)**  
authorea.com

[584] **[Kyxata (Carboplatin Injection): Side Effects, Uses, Dosage, Interactions, Warnings](https://www.rxlist.com/kyxata-drug.htm)**  
rxlist.com

[585] **[Pharmacokinetic Considerations in Oncology | Basicmedical Key](https://basicmedicalkey.com/pharmacokinetic-considerations-in-oncology/)**  
basicmedicalkey.com

[586] **[Measured versus estimated glomerular filtration rate in the Calvert equation: influence on carboplatin dosing - PubMed](https://pubmed.ncbi.nlm.nih.gov/11391850/)**  
nih.gov

[587] **[Doxorubicin - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK459232/)**  
nih.gov

[588] **[Full article: Evaluation of Sarcopenia As A Prognostic Biomarker in Locally Advanced Head and Neck Squamous Cell Carcinoma](https://www.tandfonline.com/doi/full/10.2217/bmm-2022-0748)**  
tandfonline.com

[589] **[GFR Evaluation Among Patients with Cancer: Insights and Clinical Implications](https://www.mdpi.com/2072-6694/18/3/351)**  
mdpi.com

[590] **[Phase I study of metformin in combination with carboplatin/paclitaxel chemotherapy in patients with advanced epithelial ovarian cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7497683/)**  
nih.gov

[591] **[Paclitaxel Plus Carboplatin in Advanced Non–Small-Cell Lung Cancer | CancerNetwork](https://www.cancernetwork.com/view/paclitaxel-plus-carboplatin-advanced-nonsmall-cell-lung-cancer)**  
cancernetwork.com

[592] **[Renal Function Equations and Medication dosing: The Daily Clinical Dilemma](https://scholarlycommons.gbmc.org/cgi/viewcontent.cgi?article=1592&context=jchimp)**  
gbmc.org

[593] **[Evaluation of the Modified Diet in Renal Disease Equation for Calculation of Carboplatin Dose | Semantic Scholar](https://www.semanticscholar.org/paper/Evaluation-of-the-Modified-Diet-in-Renal-Disease-of-Shord-Bressler/cda54e825ed293da72a425da0cc2a5562bc7c428)**  
semanticscholar.org

[594] **[Carboplatin Dosing in the Treatment of Ovarian Cancer: An NRG Oncology Group Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10330633/)**  
nih.gov

[595] **[Obesity, Underweight, and Accuracy of eGFR Using Cystatin C and Creatinine in a Northern European Population](https://journals.lww.com/jasn/fulltext/10.1681/asn.0000000760~obesity-underweight-and-accuracy-of-egfr-using-cystatin-c)**  
lww.com

[596] **[Si xian formula (SXF) alleviates carboplatin-induced bone marrow microenvironment damage and promotes thrombocytopenia recovery by regulating gut microbiota and bone marrow metabolites: a correlative study](https://search.proquest.com/openview/e2f7b2982e2f73daf21a227b6560af11/1?pq-origsite=gscholar&cbl=7426808)**  
proquest.com

[597] **[Phase I trial, including pharmacokinetic and pharmacodynamic correlations, of combination paclitaxel and carboplatin in patients with metastatic non-small-cell lung cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/10080614/)**  
nih.gov

[598] **[Obesity, Underweight, and Accuracy of eGFR Using Cystatin C and Creatinine in a Northern European Population - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12591688/)**  
nih.gov

[599] **[The Role of Platelets in the Tumor-Microenvironment and the Drug Resistance of Cancer Cells](https://pdfs.semanticscholar.org/2c38/0f937f4f651693a4e7f00286940acb407b85.pdf)**  
semanticscholar.org

[600] **[Persistent severe thrombocytopenia after adjuvant ado-trastuzumab emtansine with sequential bone marrow findings and romiplostim support](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1859304/pdf)**  
frontiersin.org

[601] **[Cockcroft-Gault Equation for Estimating Creatinine Clearance | National Kidney Foundation](https://www.kidney.org/professionals/kdoqi/cockcroft-gault-equation-estimating-creatinine-clearance)**  
kidney.org

[602] **[Chemotherapy-induced thrombocytopenia: literature review](https://search.proquest.com/openview/e3bc3de089420a7b3040e398739da175/1.pdf?pq-origsite=gscholar&cbl=5642930)**  
proquest.com

[603] **[Review](https://search.proquest.com/openview/84003c62392fddb5731186c5dc62e19f/1.pdf?pq-origsite=gscholar&cbl=46089)**  
proquest.com

[604] **[Assessment of kidney function: clinical indications for measured GFR - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8323140/)**  
nih.gov

[605] **[Bridging the Gap: Clinical Integration of Thrombopoietin Receptor Agonists in GI Cancer–Associated Chemotherapy-Induced Thrombocytopenia](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco-26-01447~bridging-the-gap-clinical-integration-of-thrombopoietin)**  
ovid.com

[606] **[Chemotherapy-induced thrombocytopenia: literature review](https://search.proquest.com/openview/e3bc3de089420a7b3040e398739da175/1?pq-origsite=gscholar&cbl=5642930)**  
proquest.com

[607] **[Estimating kidney function in patients with cancer: A narrative review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11839183/)**  
nih.gov

[608] **[Medication Classes by Therapeutic Area | Anatomy Nexus](https://anatomynexus.com/medications/classes/)**  
anatomynexus.com

[609] **[Si xian formula (SXF) alleviates carboplatin-induced bone marrow microenvironment damage and promotes thrombocytopenia recovery by regulating gut microbiota and bone marrow metabolites: a correlative study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13105887/)**  
nih.gov

[610] **[Muscle radiodensity loss during cancer therapy is...](https://www.ovid.com/jnls/jcsm/fulltext/10.1002/jcsm.12440~muscle-radiodensity-loss-during-cancer-therapy-is-predictive)**  
ovid.com

[611] **[Host obesity alters the ovarian tumor immune microenvironment and impacts response to standard of care chemotherapy](https://search.proquest.com/openview/57bec426253c3d0e965400b1f9e0bf56/1?pq-origsite=gscholar&cbl=105475)**  
proquest.com

[612] **[Nate Parker | Research Profile | Moffitt](https://www.moffitt.org/research-science/researchers/nate-parker/)**  
moffitt.org

[613] **[Serum osmolality & osmolar gap calculator | miniNephron](https://mininephron.com/tools/osm)**  
mininephron.com

[614] **[Etoposide dosing challenges in a testicular cancer patient with hepatic impairment and drug-drug interactions–a case report](https://repository.ubn.ru.nl/bitstream/handle/2066/329190/329190.pdf?sequence=1)**  
ru.nl

[615] **[Incidence and correlates of high-grade chemotherapy-induced peripheral neuropathy in patients with lung cancer](https://academic.oup.com/oncolo/article-pdf/doi/10.1093/oncolo/oyaf036/62785518/oyaf036.pdf)**  
oup.com

[616] **[Model‐Based Approach to Identify Predictors of Paclitaxel‐Induced Myelosuppression in Real‐World Administration](https://search.proquest.com/openview/c60211b42dec4083d0fa40637e5127c0/1.pdf?pq-origsite=gscholar&cbl=4368367)**  
proquest.com

[617] **[MEASUREMENT OF BODY COMPOSITION AND ITS SIGNIFICANCE IN TREATMENT OF ONCOLOGICAL PATIENTS](https://hrcak.srce.hr/file/454031)**  
srce.hr

[618] **[Sodium corrected for glucose calculator | miniNephron](https://mininephron.com/tools/corrna)**  
mininephron.com

[619] **[Etoposide dosing challenges in a testicular cancer patient with hepatic impairment and drug-drug interactions–a case report - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12868044/)**  
nih.gov

[620] **[Dose Modifications for Adverse Reactions for KEYTRUDA® (pembrolizumab) | HCP](https://www.keytrudahcp.com/dosing/dose-modifications/)**  
keytrudahcp.com

[621] **[Quick Reference Guide - MRSA Topical Eradication](https://www.swagcanceralliance.nhs.uk/wp-content/uploads/2020/09/Carbo-Taxol-Pembro-v1.2.pdf)**  
swagcanceralliance.nhs.uk

[622] **[Safety and pharmacology of paclitaxel in patients with impaired liver function: a population pharmacokinetic–pharmacodynamic study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2203269/)**  
nih.gov

[623] **[Carboplatin Injection](https://dailymed.nlm.nih.gov/dailymed/getFile.cfm?setid=47677091-fd20-49af-933c-c9dd2be21de9&type=pdf)**  
nih.gov

[624] **[The Impact of Clinical and Morphometric Parameters on Hematopoietic Engraftment Following High-Dose Chemotherapy and Autologous Stem Cell Transplantation in Germ Cell Tumors](https://www.mdpi.com/1648-9144/61/9/1655)**  
mdpi.com

[625] **[Clinical Implications of Sarcopenic Obesity in Cancer](https://search.proquest.com/openview/ef84fbbe43478c4caa69c05a3e6f20bb/1?pq-origsite=gscholar&cbl=2034517)**  
proquest.com

[626] **[Body Surface Area (BSA) Calculator](https://creatinineclearancecalculator.net/bsa/)**  
creatinineclearancecalculator.net

[627] **[DRUG NAME: Oxaliplatin](https://www.bccancer.bc.ca/drug-database-site/Drug%20Index/Oxaliplatin_monograph.pdf)**  
bccancer.bc.ca

[628] **[Short-Time Infusion of Oxaliplatin (Eloxatin ) in Combination with Capecitabine (Xeloda ) in Patients with Advanced Colorectal C](https://medicaljournalssweden.se/actaoncologica/article/download/26853/31580/79467)**  
medicaljournalssweden.se

[629] **[Phase Ib Dose-Finding Study of Varlitinib Combined with Weekly Paclitaxel With or Without Carboplatin ± Trastuzumab in Advanced](https://d-nb.info/1260936295/34)**  
d-nb.info

[630] **[Factors for Hematopoietic Toxicity of Carboplatin: Refining the Targeting of Carboplatin Systemic Exposure | Journal of Clinical Oncology](https://ascopubs.org/doi/10.1200/JCO.2010.29.3597)**  
ascopubs.org

[631] **[Optimization of G-CSF dosing schedule in patients treated with eribulin: a modeling approach](https://search.proquest.com/openview/61f2ac9c152d4e86713e9cb826b79c1b/1.pdf?pq-origsite=gscholar&cbl=48447)**  
proquest.com

[632] **[Carboplatin Injection](https://dailymed.nlm.nih.gov/dailymed/getFile.cfm?setid=c3ae9880-44bb-4f4e-93d8-8a5e21708a30&type=pdf)**  
nih.gov

[633] **[Addressing Post-Acute COVID-19 Syndrome in Cancer Patients, from Visceral Obesity and Myosteatosis to Systemic Inflammation](https://iris.unica.it/retrieve/446eaf87-86f4-470b-980a-20789a3d705b/biomedicines-12-01650.pdf)**  
unica.it

[634] **[Fractional excretion (Na, urea, uric acid, Mg, PO4, K) calculator | miniNephron](https://mininephron.com/tools/fe)**  
mininephron.com

[635] **[SORAFENIB TABLETS. These highlights do not include all the information needed to use SORAFENIB TABLETS safely and effectively. See full prescribing information for SORAFENIB TABLETS. Sorafenib tablets, for oral use Initial U.S. Approval: 2005](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=faa9d847-2cd5-6538-e053-6394a90aa92b&type=display)**  
nih.gov

[636] **[Reference ID: 3320960 This label may not be the latest approved by FDA. For current labeling information, please visit https://](https://www.accessdata.fda.gov/drugsatfda_docs/label/2013/021660s036lbl.pdf)**  
fda.gov

[637] **[Relationship between radiation LD50 and dose rate. BIR Report, British...](https://www.researchgate.net/figure/Relationship-between-radiation-LD50-and-dose-rate-BIR-Report-British-Working-Party_fig2_339590345)**  
researchgate.net

[638] **[pfizer.com](https://labeling.pfizer.com/ShowLabeling.aspx?id=17160)**  
pfizer.com

[639] **[Sarcopenia associated with chemotherapy and targeted agents for cancer therapy - Davis - Annals of Palliative Medicine](https://apm.amegroups.org/article/view/21149/html)**  
amegroups.org

[640] **[Dynamic Changes in Body Composition and Protein Intake in Epithelial Ovarian Cancer Patients Undergoing Chemotherapy: A Preliminary Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11077131/)**  
nih.gov

[641] **[Multimodal prerehabilitation for elderly patients with sarcopenia in colorectal surgery](https://coloproctol.org/upload/pdf/ac-2022-01207-0172.pdf)**  
coloproctol.org

[642] **[Paraplatin: Uses, Side Effects & Dosage | Healio](https://www.healio.com/clinical-guidance/drugs/paraplatin)**  
healio.com

[643] **[These highlights do not include all the information needed to use SORAFENIB TABLETS safely and effectively. See full prescribing](https://dailymed.nlm.nih.gov/dailymed/getFile.cfm?setid=06f442d6-071e-4081-b7f7-40f3b803ab3f&type=pdf)**  
nih.gov

[644] **[Nedaplatin: a cisplatin derivative in cancer chemotherapy](https://www.tandfonline.com/doi/pdf/10.2147/cmar.s35785)**  
tandfonline.com

[645] **[A phase 1 study of veliparib (ABT-888) plus weekly carboplatin and paclitaxel in advanced solid malignancies, with an expansion cohort in triple negative breast cancer (TNBC) (ETCTN 8620) - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10710035/)**  
nih.gov

[646] **[Model‐based approach to identify predictors of paclitaxel‐induced myelosuppression in “real‐world” administration](https://pmc.ncbi.nlm.nih.gov/articles/PMC10349185/)**  
nih.gov

[647] **[Onco‑nephrology in clinical practice: pharmacokinetics, monitoring, and treatment strategies for patients with cancer and impaired renal function](https://d-nb.info/1379843022/34)**  
d-nb.info

[648] **[Phase II Trial of the Pegylated Liposomal Doxorubicin in Previously Treated Metastatic Endometrial Cancer: A Gynecologic Oncolog](https://ascopubs.org/doi/pdf/10.1200/JCO.2002.08.171)**  
ascopubs.org

[649] **[Paclitaxel Plus Carboplatin Versus Gemcitabine Plus Paclitaxel in Advanced Non–Small-Cell Lung Cancer: A Phase III Randomized](https://ascopubs.org/doi/pdf/10.1200/JCO.2002.12.112)**  
ascopubs.org

[650] **[Safety, Pharmacokinetics, and Pharmacodynamics of the Insulin-Like Growth Factor Type 1 Receptor Inhibitor Figitumumab (CP-751,871) in Combination with Paclitaxel and Carboplatin - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2941876/)**  
nih.gov

[651] **[PRINCIPLES OF ANTINEOPLASTIC THERAPY](https://hemonc.medicine.ufl.edu/files/2013/07/PlatinumDrugs.pdf)**  
ufl.edu

[652] **[Pharmacology of Anticancer Drugs | Oncohema Key](https://oncohemakey.com/pharmacology-of-anticancer-drugs/)**  
oncohemakey.com

[653] **[DISPOSITION OF [G-3H]PACLITAXEL AND CREMOPHOR EL IN A PATIENT WITH SEVERELY IMPAIRED RENAL FUNCTION](https://repub.eur.nl/pub/9184/10534315.pdf)**  
eur.nl

[654] **[Artificial intelligence standardizes CT-based body composition analysis in breast cacer to address methodological heterogeneity](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1891251/pdf)**  
frontiersin.org

[655] **[Re-Evaluating Chemotherapy Dosing Strategies for Ovarian Cancer: Impact of Sarcopenia - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10670337/)**  
nih.gov

[656] **[Update on the Assessment of GFR in Patients with Cancer](https://www.ovid.com/jnls/kidney360/fulltext/10.34067/kid.0000000736~update-on-the-assessment-of-gfr-in-patients-with-cancer)**  
ovid.com

[657] **[Incidence and Risk Factors for Neutropenia After Intra-Arterial Chemotherapy for Retinoblastoma](https://digitalcommons.library.tmc.edu/cgi/viewcontent.cgi?article=4758&context=uthmed_docs)**  
tmc.edu

[658] **[Phase Ib/II Trial of NC-6004 (Nanoparticle Cisplatin) Plus Gemcitabine in Patients with Advanced Solid Tumors](https://aacrjournals.org/clincancerres/article-pdf/doi/10.1158/1078-0432.CCR-17-1114/2156182/1078-0432_ccr-17-1114v2.pdf)**  
aacrjournals.org

[659] **[CISplatin Injection DESCRIPTION CLINICAL PHARMACOLOGY](https://www.accessdata.fda.gov/drugsatfda_docs/label/2015/018057s083lbl.pdf)**  
fda.gov

[660] **[Theranostic biodegradable particles for image-guided intraperitoneal drug delivery: from synthesis to preclinical validation](https://kups.ub.uni-koeln.de/80971/2/2025_08_20Template_Dissertation_XK_Veroeffentlichung.pdf)**  
uni-koeln.de

[661] **[Nedaplatin: a cisplatin derivative in cancer chemotherapy](https://search.proquest.com/openview/063ea4daa3d97ad71306792fe46937f2/1?pq-origsite=gscholar&cbl=3933196)**  
proquest.com

[662] **[Journal of Pharmacokinetics & Experimental Therapeutics - Excretion Routes in Pharmacokinetics](https://www.omicsonline.org/open-access/excretion-routes-in-pharmacokinetics-jpet-1000259-135445.html)**  
omicsonline.org

[663] **[CUAJ – Original Research MacDonald et al Effects of NAC on body composition & AEs](https://cuaj.ca/index.php/journal/article/download/8542/5993/47856)**  
cuaj.ca

[664] **[4124-Estimated Glomerular Filtration Rate (eGFR) Calculator | eviQ](https://www.eviq.org.au/clinical-resources/eviq-calculators/4124-estimated-glomerular-filtration-rate-egfr-c)**  
eviq.org.au

[665] **[Carboplatin Injection](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=2ccca2f5-518d-438c-8e62-5b1bcf2005b7)**  
nih.gov

[666] **[Folinic Acid Prophylaxis and Dose Adjustments Enable Safe Treatment with Pemetrexed in Patients with Renal Impairment - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12355014/)**  
nih.gov

[667] **[PLATINOL](https://www.e-lactancia.org/media/papers/Cisplatin-DS-Bristol-Myers_Squibb2010.pdf)**  
e-lactancia.org

[668] **[Peritoneal carcinosis of ovarian origin - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2999166/)**  
nih.gov

[669] **[Head and neck squamous cell carcinoma locally advanced cARBOplatin (weekly) chemoradiation (part 2 of TPF)](https://www.eviq.org.au/medical-oncology/head-and-neck/definitive-chemoradiation/732-head-and-neck-scc-locally-advanced-carboplatin)**  
eviq.org.au

[670] **[Sarcopenic Obesity in Cancer Patients: A Comprehensive Review of Prevalence, Clinical Impact, and Therapeutic Implications](https://wjarr.com/sites/default/files/fulltext_pdf/WJARR-2025-4322.pdf)**  
wjarr.com

[671] **[Performance of Creatinine and Cystatin-Based... : Clinical Journal of the American Society of Nephrology](https://journals.lww.com/cjasn/fulltext/10.2215/cjn.0000000616~performance-of-creatinine-and-cystatin-based-equations-on)**  
lww.com

[672] **[Abbreviated MDRD equation in SI units: GFR (mL min-1 1.73 m-2 ) = 186.3...](https://www.researchgate.net/figure/Abbreviated-MDRD-equation-in-SI-units-GFR-mL-min-1-173-m-2-1863-x_fig1_228383593)**  
researchgate.net

[673] **[A Phase II Study of Paclitaxel and Cisplatin Combination Chemotherapy in Advanced Non-small-cell Lung Cancer](https://www.e-crt.org/upload/pdf/crt-35-3-239.pdf)**  
e-crt.org

[674] **[carboplatin injection, solution](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=f4baa639-287b-4d97-923f-ce5c6add531c)**  
nih.gov

[675] **[A phase 3 trial of GB-K02 pegfilgrastim biosimilar for preventing chemotherapy-induced neutropenia in breast cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13677192/)**  
nih.gov

[676] **[OCULAR COMPLICATIONS OF ANTI-CANCER DRUGS “Doctor-Does my chemotherapy affect my eyes?”](http://associationdatabase.com/aws/OOA/asset_manager/get_file/110424?ver=2)**  
associationdatabase.com

[677] **[Cancer Chemotherapy and Treatment - Disorders of Organ Systems - Pharmacotherapy Principles and Practice, Second Edition (Chisholm-Burns, Pharmacotherapy), 2nd Ed.](https://doctorlib.org/therapy/pharmacotherapy-principles-practice/91.html)**  
doctorlib.org

[678] **[Dosage Adjustment for Cytotoxics in Hepatic Impairment | Stony Brook Medicine](https://www.stonybrookmedicine.edu/sites/default/files/Hepatic%20impairment%20-%20Dosage%20adjustment%20for%20cytotoxics.pdf)**  
stonybrookmedicine.edu

[679] **[Body composition and chemotherapy toxicity in women with early breast cancer (CANDO- 3)](https://eprints.soton.ac.uk/id/eprint/456307/1/e054412.full.pdf)**  
soton.ac.uk

[680] **[Antivascular cancer treatments: functional assessments by dynamic contrast-enhanced magnetic resonance imaging](http://search.proquest.com/openview/14d0861cce4d4ec6460f143c8434e386/1?pq-origsite=gscholar&cbl=31175)**  
proquest.com

[681] **[The efficacy and safety of the prophylactic application of PEG-rhG-CSF in radiotherapy with weekly concurrent chemotherapy for cervical cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11566116/)**  
nih.gov

[682] **[Mirvetuximab Soravtansine/Carboplatin Improves ORR But Fails to Extend PFS in FRα-High Recurrent Ovarian Cancer | OncLive](https://www.onclive.com/view/mirvetuximab-soravtansine-carboplatin-improves-orr-but-fails-to-extend-pfs-in-fr--high-recurrent-ovarian-cancer)**  
onclive.com

[683] **[ENDOLUNG trial, part II. A phase II study of the Akt/mTOR inhibitor and autophagy inducer ibrilatazar (ABTL0812) in combination](https://diposit.ub.edu/bitstreams/6ddbe12a-3833-415d-8048-b500dda7171c/download)**  
ub.edu

[684] **[Hypomagnesemia: a potential underlooked cause of persistent vitamin D deficiency in chronic kidney disease](https://academic.oup.com/ckj/article/16/11/1776/7188306)**  
oup.com

[685] **[View of Systemic treatment-induced gastrointestinal toxicity: incidence, clinical presentation and management | Annals of Gastroenterology](http://www.annalsgastro.gr/index.php/annalsgastro/article/view/1074/824)**  
annalsgastro.gr

[686] **[Rapid and selective generation of H2S within mitochondria protects against cardiac ischemia-reperfusion injury - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9382561/)**  
nih.gov

[687] **[The role of body composition in neurological and hematologic toxicity in a retrospective analysis of 120 breast cancer patients undergoing neoadjuvant chemotherapy: the COMBOTOX study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11787179/)**  
nih.gov

[688] **[Use of Cystatin C in Tandem with Creatinine to Improve GFR Estimation and Clinical Decision Making - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13567858/)**  
nih.gov

[689] **[Assessment of GFR in Patients with Cancer : Clinical Journal of the American Society of Nephrology](https://www.ovid.com/jnls/cjasn/fulltext/10.2215/cjn.0000000000000508~assessment-of-gfr-in-patients-with-cancer-a-statement-from)**  
ovid.com

[690] **[A comparison of the renal function biomarkers serum creatinine, pro-enkephalin and cystatin C to predict clearance of pemetrexed - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11573856/)**  
nih.gov

[691] **[Prevention and Management of Carboplatin Nephrotoxicity - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13564699/)**  
nih.gov

[692] **[Resource-Aware Conditional Diffusion for CT-to-PET Translation Supporting Rural Oncology Imaging](https://www.medrxiv.org/content/10.64898/2026.03.09.26347907v1.full.pdf)**  
medrxiv.org

[693] **[CSAFusion: a convolutional neural network... : Quantitative Imaging in Medicine and Surgery](https://www.ovid.com/jnls/qims/fulltext/10.21037/qims-2025-1659~csafusion-a-convolutional-neural-network-cnn-based-and-swin)**  
ovid.com

[694] **[Unsupervised Bidirectional Cross-Modality Adaptation via Deeply Synergistic Image and Feature Alignment for Medical Image Segmentation](https://arxiv.org/pdf/2002.02255)**  
arxiv.org

[695] **[Post-contrast CT liver attenuation alone is superior to the liver–spleen difference for identifying moderate hepatic steatosis](https://search.proquest.com/openview/1d0395b69095cae46488d9f30a46f848/1?pq-origsite=gscholar&cbl=54162)**  
proquest.com

[696] **[CBCT-to-CT Translation Using Registration-Based Generative Adversarial Networks in Patients with Head and Neck Cancer](https://search.proquest.com/openview/8df8a34be475250a136bae5827a5d25f/1?pq-origsite=gscholar&cbl=2032421)**  
proquest.com

[697] **[SCITEPRESS - SCIENCE AND TECHNOLOGY PUBLICATIONS](https://www.scitepress.org/PublishedPapers/2021)**  
scitepress.org

[698] **[Motion artefact reduction in coronary CT angiography images with a deep learning method](https://d-nb.info/1278132902/34)**  
d-nb.info

[699] **[Harmonization in Magnetic Resonance Imaging: A Survey of Acquisition, Image-level, and Feature-level Methods](https://arxiv.org/html/2507.16962v1)**  
arxiv.org

[700] **[Resource-Aware Conditional Diffusion for CT-to-PET Translation Supporting Rural Oncology Imaging](https://www.medrxiv.org/content/10.64898/2026.03.09.26347907.full.pdf)**  
medrxiv.org

[701] **[Advanced Image Domain Adaptation and Multi-Angle Reconstruction in Medical Imaging Using Deep Neural Models](https://search.proquest.com/openview/f03e003cb43f18769aa43daef5ecd6cb/1?pq-origsite=gscholar&cbl=2069443)**  
proquest.com

[702] **[Pooled two-cohort MRI body composition phenotyping with open-source deep learning](https://edoc.mdc-berlin.de/id/eprint/26878/1/26878oa.pdf)**  
mdc-berlin.de

[703] **[Generating Synthesized Computed Tomography (CT) from Cone-Beam Computed Tomography (CBCT) using CycleGAN for Adaptive Radiation](https://arxiv.org/pdf/1810.13350)**  
arxiv.org

[704] **[Comparison of CT derived body composition at the thoracic T4 and T12 with lumbar L3 vertebral levels and their utility in patients with rectal cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9843961/)**  
nih.gov

[705] **[Quantification of PET activation in adipose tissue from non-contrast CT scans](https://search.proquest.com/openview/759b984f4be901db0f3002d91d896962/1?pq-origsite=gscholar&cbl=5061815)**  
proquest.com

[706] **[Multipath cycleGAN for harmonization of paired and unpaired low‐dose lung computed tomography reconstruction kernels - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12596234/)**  
nih.gov

[707] **[Motion artefact reduction in coronary CT angiography images with a deep learning method](https://search.proquest.com/openview/2651f72a0d149c18d803ff1903d67dec/1.pdf?pq-origsite=gscholar&cbl=44833)**  
proquest.com

[708] **[Advanced Image Domain Adaptation and Multi-Angle Reconstruction in Medical Imaging Using Deep Neural Models Traitement du Signal](https://search.proquest.com/openview/f03e003cb43f18769aa43daef5ecd6cb/1.pdf?pq-origsite=gscholar&cbl=2069443)**  
proquest.com

[709] **[Pooled two-cohort MRI body composition phenotyping with open-source deep learning](https://search.proquest.com/openview/9c144f4d5e2ce84ca97f7b572d244f62/1?pq-origsite=gscholar&cbl=5642959)**  
proquest.com

[710] **[Developing a Radiomics Atlas Dataset of Normal Abdominal and Pelvic Computed Tomography (RADAPT)](https://d-nb.info/1327860627/34)**  
d-nb.info

[711] **[A privacy-preserving federated learning framework for generalizable CBCT to synthetic CT translation in head and neck](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2026.1812254/pdf)**  
frontiersin.org

[712] **[The correlation of sarcopenia based on skeletal muscle index and major adverse cardiovascular events: A systematic review and meta-analysis | Radiology Science](https://mednexus.org/doi/full/10.15212/RADSCI-25-003)**  
mednexus.org

[713] **[Impact of CT Intensity and Contrast Variability on Deep-Learning-Based Lung-Nodule Detection: A Systematic Review of Preprocessing and Harmonization Strategies (2020–2025) - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12839842/)**  
nih.gov

[714] **[Impact of deep learning image reconstruction on volumetric accuracy and image quality of pulmonary nodules with different morphologies in low-dose CT](https://pmc.ncbi.nlm.nih.gov/articles/PMC11080267/)**  
nih.gov

[715] **[Harmonization in Magnetic Resonance Imaging: A Survey of Acquisition, Image-level, and Feature-level Methods](https://arxiv.org/html/2507.16962v2)**  
arxiv.org

[716] **[ABDCTBENCH: LEARNING CLINICAL BIOMARKER REPRESENTATIONS FROM ABDOMINAL SURFACE GE- OMETRY](https://proceedings.iclr.cc/paper_files/paper/2026/file/815f32ac9fe6ae84c23028ab3068c151-Paper-Conference.pdf)**  
iclr.cc

[717] **[Random Window Augmentations for Deep Learning Robustness in CT and Liver Tumor Segmentation](https://arxiv.org/pdf/2510.08116?)**  
arxiv.org

[718] **[Low Skeletal Muscle Mass as a Key Predictor of Postoperative Diet Outcomes in Circumferential Hypopharyngeal Cancer Reconstruction - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13110921/)**  
nih.gov

[719] **[Beyond BMI: An opinion on the clinical value of AI-powered CT body composition analysis](https://www.bjbms.org/ojs/index.php/bjbms/article/download/12774/3955/106138)**  
bjbms.org

[720] **[Investigating the impact of kernel harmonization and deformable registration on inspiratory and expiratory chest CT images for p](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13410/1341020/Investigating-the-impact-of-kernel-harmonization-and-deformable-registration-on/10.1117/12.3048827.pdf)**  
spiedigitallibrary.org

[721] **[Alteration of Subchondral Bone Density Distribution Across the Knee Joint Before and After Anterior Cruciate Ligament Reconstruction - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13554617/)**  
nih.gov

[722] **[arXiv:2307.09769v1 [cs.CV] 19 Jul 2023](https://arxiv.org/pdf/2307.09769)**  
arxiv.org

[723] **[Axial true non-contrast (A) and axial virtual unenhanced (B), generated...](https://www.researchgate.net/figure/Axial-true-non-contrast-A-and-axial-virtual-unenhanced-B-generated-from-venous-phase_fig6_310589495)**  
researchgate.net

[724] **[Handgrip strength and diameter–product–derived psoas area estimate in end–stage liver cirrhosis: an exploratory single–center analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13421185/)**  
nih.gov

[725] **[Improved subcutaneous edema segmentation on abdominal CT using a generated adipose tissue density prior](https://search.proquest.com/openview/453bd5327d55dd61c0b3d0a2cff4f789/1?pq-origsite=gscholar&cbl=2043910)**  
proquest.com

[726] **[Sequence models for continuous cell cycle stage prediction from brightfield images | OpenReview](https://openreview.net/forum?id=npYk02a6Qj)**  
openreview.net

[727] **[Harmonizing the National Lung Screening Trial: Kernel resolution and field of view compensation - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13637926/)**  
nih.gov

[728] **[Impact of Deep Learning-Based Image Reconstruction on Tumor Visibility and Diagnostic Confidence in Computed Tomography](https://www.mdpi.com/2306-5354/11/12/1285)**  
mdpi.com

[729] **[Venn diagram visualizing the hierarchical and overlapping relationships...](https://www.researchgate.net/figure/Venn-diagram-visualizing-the-hierarchical-and-overlapping-relationships-between-AI-ML_fig1_396732838)**  
researchgate.net

[730] **[Semi-Supervised Deformation-Free Image-to-Image Translation for Realistic CT Synthesis from CBCT](https://papers.miccai.org/miccai-2025/paper/2727_paper.pdf)**  
miccai.org

[731] **[The reconstructions for the hard and soft kernel are obtained from the... | Download Scientific Diagram](https://www.researchgate.net/figure/The-reconstructions-for-the-hard-and-soft-kernel-are-obtained-from-the-same-projection_fig2_379307649)**  
researchgate.net

[732] **[A privacy-preserving federated learning framework for generalizable CBCT to synthetic CT translation in head and neck - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13310887/)**  
nih.gov

[733] **[Motion Artefacts in MRI: a Complex Problem with Many Partial Solutions | Request PDF](https://www.researchgate.net/publication/271597522_Motion_Artefacts_in_MRI_a_Complex_Problem_with_Many_Partial_Solutions)**  
researchgate.net

[734] **[Fully Automated Deep Learning Tool for Sarcopenia Assessment on CT: L1 Versus L3 Vertebral Level Muscle Measurements for Opportu](https://www.ajronline.org/doi/pdf/10.2214/AJR.21.26486)**  
ajronline.org

[735] **[GAN-Based Architecture for Low-dose Computed Tomography Imaging Denoising](https://arxiv.org/pdf/2411.09512)**  
arxiv.org

[736] **[Anatomy-Informed Neural Networks: Encoding Anatomic Priors in Loss and Architecture, with an SE(3) Formulation of Guidewire-Indu](https://arxiv.org/pdf/2608.21332)**  
arxiv.org

[737] **[Unsupervised Domain Adaptation for Medical Image Segmentation by Selective Entropy Constraints and Adaptive Semantic Alignment](https://ojs.aaai.org/index.php/AAAI/article/view/25138/24910)**  
aaai.org

[738] **[CVPR 2026 Papers](https://cvpr.thecvf.com/virtual/2026/papers.html)**  
thecvf.com

[739] **[CT Meeting 2026](https://www.ct-meeting.org/?p=papers)**  
ct-meeting.org

[740] **[MAISI: Medical AI for Synthetic Imaging](https://openaccess.thecvf.com/content/WACV2025/papers/Guo_MAISI_Medical_AI_for_Synthetic_Imaging_WACV_2025_paper.pdf)**  
thecvf.com

[741] **[Sex Addicts Anonymous](https://saa-recovery.org/)**  
saa-recovery.org

[742] **[Label-Efficient Cross-Modality Generalization for Liver Segmentation in Multi-Phase MRI](https://arxiv.org/pdf/2510.04705)**  
arxiv.org

[743] **[A deep learning model based on the attention mechanism for automatic segmentation of abdominal muscle and fat for body composition assessment - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10006126/)**  
nih.gov

[744] **[A Fully Automated Deep Learning Pipeline for Multi–Vertebral Level Quantification and Characterization of Muscle and Adipose Tissue on Chest CT Scans | Radiology: Artificial Intelligence](https://pubs.rsna.org/doi/10.1148/ryai.210080)**  
rsna.org

[745] **[A comparative analysis of image harmonization techniques in mitigating differences in CT acquisition and reconstruction](https://pmc.ncbi.nlm.nih.gov/articles/PMC11866762/)**  
nih.gov

[746] **[NeurIPS Poster Towards Prospective Medical Image Reconstruction via Knowledge-Informed Dynamic Optimal Transport](https://neurips.cc/virtual/2025/poster/115475)**  
neurips.cc

[747] **[On-the-Fly Test-time Adaptation for Medical Image Segmentation](https://proceedings.mlr.press/v227/valanarasu24a/valanarasu24a.pdf)**  
mlr.press

[748] **[Adipose Tissue Segmentation in Unlabeled Abdomen MRI using Cross Modality Domain Adaptation - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8972795/)**  
nih.gov

[749] **[Exploring Foundation Models for Multi-Class Muscle Segmentation in MR Images of Neuromuscular Disorders: a Comparative Analysis](https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.173385931.13240833)**  
techrxiv.org

[750] **[U.S. State Department reveals status of Maryland man mistakenly deported to El Salvador - CBS News](https://www.cbsnews.com/news/state-department-status-kilmar-abrego-garcia-el-salvador-deported-prison/)**  
cbsnews.com

[751] **[Self-supervised Video-CT Domain Adaptation for Vertebral Fracture Diagnosis](https://raw.githubusercontent.com/mlresearch/v250/main/assets/buess24a/buess24a.pdf)**  
githubusercontent.com

[752] **[Beyond MELD Score: Association of Machine Learning-derived CT Body Composition with 90-Day Mortality Post Transjugular Intrahepa](https://d-nb.info/1353736849/34)**  
d-nb.info

[753] **[External validation of a deep learning model for automatic segmentation of skeletal muscle and adipose tissue on abdominal CT images | British Journal of Radiology | Oxford Academic](https://academic.oup.com/bjr/article/97/1164/2015/7759015)**  
oup.com

[754] **[Simulating dynamic tumor contrast enhancement in breast MRI using conditional generative adversarial networks](https://www.spiedigitallibrary.org/journals/journal-of-medical-imaging/volume-12/issue-S2/S22014/Simulating-dynamic-tumor-contrast-enhancement-in-breast-MRI-using-conditional/10.1117/1.JMI.12.S2.S22014.pdf)**  
spiedigitallibrary.org

[755] **[A comparative analysis of image harmonization techniques in mitigating differences in CT acquisition and reconstruction](https://escholarship.org/content/qt0x41r424/qt0x41r424.pdf)**  
escholarship.org

[756] **[High-resolution X-ray computed tomography in geosciences: A review of the current technology and applications | Request PDF](https://www.researchgate.net/publication/256695820_High-resolution_X-ray_computed_tomography_in_geosciences_A_review_of_the_current_technology_and_applications)**  
researchgate.net

[757] **[Using Unsupervised Domain Adaptation Semantic Segmentation for Pulmonary Embolism Detection in Computed Tomography Pulmonary Ang](https://arxiv.org/pdf/2602.19891)**  
arxiv.org

[758] **[Feasibility Study of a Diffusion-Based Model for Cross-Modal Generation of Knee MRI From X-Ray](https://ieeexplore.ieee.org/iel8/6221020/11372623/11098903.pdf)**  
ieee.org

[759] **[CT-Derived Body Composition Assessment as a Prognostic Tool in Oncologic Patients](https://ajronline.org/doi/pdf/10.2214/AJR.22.27749)**  
ajronline.org

[760] **[External validation of a deep learning model for automatic segmentation of skeletal muscle and adipose tissue on abdominal CT images - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11573127/)**  
nih.gov

[761] **[(IUCr) Air artifact suppression in phase contrast micro-CT using conditional generative adversarial networks](https://journals.iucr.org/paper?mo5297)**  
iucr.org

[762] **[Cross-Vendor CT Image Data Harmonization Using CVH-CT - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8861670/)**  
nih.gov

[763] **[New paradigms for optimal transport](https://www.ias.tum.de/ias/news-events-insights/annual-report-2023/scientific-reports/new-paradigms-for-optimal-transport/)**  
tum.de

[764] **[arXiv:2503.00802v1 [cs.CV] 2 Mar 2025](https://arxiv.org/pdf/2503.00802)**  
arxiv.org

[765] **[News | Machine Learning in Medical Imaging and Diagnostics](https://www.ucd-ml-mi.com/news)**  
ucd-ml-mi.com

[766] **[Score-based generative diffusion models to synthesize full-dose FDG brain PET from MRI in epilepsy patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13316877/)**  
nih.gov

[767] **[SMoFFI-SegFormer: a novel approach for ovarian tumor segmentation based on an improved SegFormer architecture](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2025.1555585/full)**  
frontiersin.org

[768] **[One Step Forward in Opportunistic Screening for Body Composition](https://pubs.rsna.org/doi/pdf/10.1148/radiol.231003)**  
rsna.org

[769] **[Fully Automated Deep Learning Tool for Sarcopenia Assessment on CT: L1 Versus L3 Vertebral Level Muscle Measurements for Opportunistic Prediction of Adverse Clinical Outcomes - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9028606/)**  
nih.gov

[770] **[Air artifact suppression in phase contrast micro-CT using conditional generative adversarial networks - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12067328/)**  
nih.gov

[771] **[Harmonizing CT scanner acquisition variability in an anthropomorphic phantom: A comparative study of image-level and feature-level harmonization using GAN, ComBat, and their combination](https://pmc.ncbi.nlm.nih.gov/articles/PMC12063804/)**  
nih.gov

[772] **[List of Accepted Papers](https://cmsworkshops.com/EUSIPCO2026/papers/accepted_papers.php)**  
cmsworkshops.com

[773] **[Unsupervised Domain Adaptation for Low-dose CT Reconstruction via Bayesian Uncertainty Alignment](https://arxiv.org/html/2302.13251v2)**  
arxiv.org

[774] **[3D image reconstruction with ultra-sparse projection-view data a, A... | Download Scientific Diagram](https://www.researchgate.net/figure/3D-image-reconstruction-with-ultra-sparse-projection-view-data-a-A-geometric-view-of-an_fig1_336863895)**  
researchgate.net

[775] **[Images of commercially available hybrid imaging systems for clinical...](https://www.researchgate.net/figure/Images-of-commercially-available-hybrid-imaging-systems-for-clinical-use-The-figure_fig1_325222298)**  
researchgate.net

[776] **[Review of the AI-Based Analysis of Abdominal Organs from Routine CT Scans](https://www.mdpi.com/2076-3417/15/5/2516/pdf?version=1740568393)**  
mdpi.com

[777] **[The evaluation of agreement between the measurement methods used in the diagnosis of prostate cancer with the statistical method](https://medicinescience.org/article/4270/full-text.pdf)**  
medicinescience.org

[778] **[Subcutaneous fat, visceral fat and skeletal muscle as depicted on an axial CT image at the level of L3 vertebral body](https://www.researchgate.net/figure/Subcutaneous-fat-visceral-fat-and-skeletal-muscle-as-depicted-on-an-axial-CT-image-at_fig2_278159595)**  
researchgate.net

[779] **[Agreement and correlation of abdominal skeletal muscle area measured by CT and MR imaging in cirrhotic patients](https://d-nb.info/1280118482/34)**  
d-nb.info

[780] **[Influence of body composition on the efficacy of nivolumab plus ipilimumab for metastatic clear cell renal cell carcinoma](https://search.proquest.com/openview/b567904e04d498da402644cc68944ff0/1?pq-origsite=gscholar&cbl=2040222)**  
proquest.com

[781] **[Newly developed sarcopenia after liver transplantation, determined by a fully automated 3D muscle volume estimation on abdominal](https://d-nb.info/1308154615/34)**  
d-nb.info

[782] **[Quantitative imaging analysis in hypertrophic cardiomyopathy: phenotypic differentiation to prognostic stratification](https://academic.oup.com/ehjimp/article-pdf/4/3/qyag162/71045280/qyag162.pdf)**  
oup.com

[783] **[Robust Cross-Domain Generalization Using Unlabeled Target Data with Source-Domain Supervision](https://arxiv.org/pdf/2605.29122)**  
arxiv.org

[784] **[Simulation Analysis of SUV Normalization Methods in Clinical PET: A PRISMA-Compliant Evaluation with Bias Assessment](https://ampasjournal.com/index.php/pub/article/download/40/23/640)**  
ampasjournal.com

[785] **[T1-weighted axial DIXON MRI images highlighting (a) fat and (b) water signals at the level of the L3 vertebral body](https://www.researchgate.net/figure/T1-weighted-axial-DIXON-MRI-images-highlighting-a-fat-and-b-water-signals-at-the_fig1_278159595)**  
researchgate.net

[786] **[Body composition analysis by radiological imaging – methods, applications, and prospects](https://www.thieme-connect.com/products/ejournals/abstract/10.1055/a-2263-1501)**  
thieme-connect.com

[787] **[Agreement and correlation of abdominal skeletal muscle area measured by CT and MR imaging in cirrhotic patients](https://search.proquest.com/openview/bfd83003db8c1868f1b0a1c97ed5cf6c/1.pdf?pq-origsite=gscholar&cbl=44833)**  
proquest.com

[788] **[Brands of MRIs - Questions and Answers ​in MRI](https://mriquestions.com/brands-of-scanners.html)**  
mriquestions.com

[789] **[Machine Learning-Driven Body Composition Analysis for Predicting Clinical Outcomes](https://jklst.org/index.php/home/article/download/343/298)**  
jklst.org

[790] **[Domain Shift-Robust Tumor Segmentation Across Hospitals[v1] | Preprints.org](https://www.preprints.org/manuscript/202603.1153)**  
preprints.org

[791] **[Automated Body Composition Analysis Using DAFS Express on 2D MRI Slices at L3 Vertebral Level - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12920845/)**  
nih.gov

[792] **[Association of frailty and sarcopenia with short-term mortality in older critically ill patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12878622/)**  
nih.gov

[793] **[Body composition analysis by radiological imaging – methods, applications, and prospects](https://www.thieme-connect.com/products/ejournals/pdf/10.1055/a-2263-1501.pdf)**  
thieme-connect.com

[794] **[Agreement and correlation of abdominal skeletal muscle area measured by CT and MR imaging in cirrhotic patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9694820/)**  
nih.gov

[795] **[Adipose tissue is a predictor of 30-days mortality in patients with bloodstream infection caused by carbapenem-resistant](https://d-nb.info/1258239760/34)**  
d-nb.info

[796] **[Newly developed sarcopenia after liver transplantation, determined by a fully automated 3D muscle volume estimation on abdominal CT, can predict post-transplant diabetes mellitus and poor survival outcomes - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10394977/)**  
nih.gov

[797] **[ICML Poster LangDAug: Langevin Data Augmentation for Multi-Source Domain Generalization in Medical Image Segmentation](https://icml.cc/virtual/2025/poster/45607)**  
icml.cc

[798] **[Kidney adiposity in obesity and chronic kidney disease: mechanisms, measurement, and clinical implications](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2026.1967640/full)**  
frontiersin.org

[799] **[Can visceral adipose tissue and skeletal muscle predict recurrence of newly diagnosed Crohn’s disease in different treatments](https://d-nb.info/1263452876/34)**  
d-nb.info

[800] **[Deep learning for the harmonization of structural MRI scans: a survey - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11365220/)**  
nih.gov

[801] **[Exerkine dysregulation links visceral adiposity to skeletal muscle impairment in end-stage heart failure with reduced ejection fraction](https://pmc.ncbi.nlm.nih.gov/articles/PMC13393631/)**  
nih.gov

[802] **[Unsupervised Domain Adaptation in Medical Image Analysis - DLMA: Deep Learning for Medical Applications - BayernCollab](https://collab.dvb.bayern/spaces/TUMdlma/pages/73379898/Unsupervised+Domain+Adaptation+in+Medical+Image+Analysis)**  
dvb.bayern

[803] **[Screen, Sample, Stratify: Biomarkers and Machine Learning Compress Dementia Pathways - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12839027/)**  
nih.gov

[804] **[Body Composition Analysis on Chest CT Scans: A Value Proposition for Lung Cancer Care](https://pubs.rsna.org/doi/pdf/10.1148/radiol.231205)**  
rsna.org

[805] **[The Simulation Analysis of SUV Normalization Methods in Clinical PET: A PRISMA-Compliant Evaluation with Bias Assessment](https://ampasjournal.com/index.php/pub/article/view/40)**  
ampasjournal.com

[806] **[Utilizing Opportunistic Computed Tomography Imaging to Refine Lean Body Weight Estimates in Patients with Obesity - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12185603/)**  
nih.gov

[807] **[A reliable and robust method for the upper thigh muscle quantification on computed tomography: toward a quantitative biomarker for sarcopenia - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8796642/)**  
nih.gov

[808] **[A Practical Weakly Supervised Framework for Dose-Up Translation of Low-Enhanced CT Under Clinical Acquisition Variability](https://search.proquest.com/openview/ddedb70598d745491cfa93a131171270/1?pq-origsite=gscholar&cbl=2059558)**  
proquest.com

[809] **[Finance-Grounded Optimization For Algorithmic Trading](https://arxiv.org/pdf/2509.04541)**  
arxiv.org

[810] **[A deep learning framework for lesion-level treatment response prediction in hodgkin lymphoma using PET/CT tensor radiomics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13269603/)**  
nih.gov

[811] **[From Pixels to Prediction: Reviewing the Role of Artificial Intelligence in Body Composition Analysis](https://search.proquest.com/openview/369552d3456e8fdb81b6ef5a399260fb/1?pq-origsite=gscholar&cbl=4370305)**  
proquest.com

[812] **[CT-Derived Body Composition Phenotypes and Disease Severity in Acute Left-Sided Colonic Diverticulitis](https://www.mdpi.com/1648-9144/62/11/2178/pdf)**  
mdpi.com

[813] **[A Practical Weakly Supervised Framework for Dose-Up Translation of Low-Enhanced CT Under Clinical Acquisition Variability](https://search.proquest.com/openview/ddedb70598d745491cfa93a131171270/1.pdf?pq-origsite=gscholar&cbl=2059558)**  
proquest.com

[814] **[Advances in Medical Imaging Technology: Unlocking the Mysteries of the Human Body](https://openmedscience.com/advances-in-medical-imaging-technology-unlocking-the-mysteries-of-the-human-body/)**  
openmedscience.com

[815] **[ds-skills — Data Science Skills Distilled from Kaggle](https://ds-skills.com/browse)**  
ds-skills.com

[816] **[A Physics-informed Deep Neural Network for Harmonization of CT Images - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11735689/)**  
nih.gov

[817] **[CT Data Harmonization via Learned Virtual Monoenergetic Imaging for Cross-kV Scan Translation and Radiomics Reproducibility - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13037684/)**  
nih.gov

[818] **[From Pixels to Prediction: Reviewing the Role of Artificial Intelligence in Body Composition Analysis](https://www.ovid.com/jnls/jcsm/fulltext/10.1002/jcsm.70218~from-pixels-to-prediction-reviewing-the-role-of-artificial)**  
ovid.com

[819] **[A 57-year-old man with a hypovascular, hyperintense nodule on...](https://www.researchgate.net/figure/A-57-year-old-man-with-a-hypovascular-hyperintense-nodule-on-hepatocyte-imaging-of_fig5_263295450)**  
researchgate.net

[820] **[Development and validation of a CT-based predictive model for new vertebral compression fractures: the role of vertebral CT attenuation and paraspinal muscle - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13437277/)**  
nih.gov

[821] **[Browse Papers - glucose.ai](https://glucose.ai/papers?method=Support%20Vector%20Machine)**  
glucose.ai

[822] **[The 7 Vs of Big Data: Volume relates to the data size, with more data,...](https://www.researchgate.net/figure/The-7-Vs-of-Big-Data-Volume-relates-to-the-data-size-with-more-data-the-models-can_fig3_378730626)**  
researchgate.net

[823] **[St. George's University](https://www.researchgate.net/institution/St_Georges_University2)**  
researchgate.net

[824] **[Browse Papers - glucose.ai](https://glucose.ai/papers?method=Extreme%20Learning%20Machine)**  
glucose.ai

[825] **[Uncertainty‐guided test‐time optimization for personalizing segmentation models in longitudinal medical imaging - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12719378/)**  
nih.gov

[826] **[Relationship between body composition and bone mineral density in postmenopausal women with type 2 diabetes mellitus](https://d-nb.info/1276315821/34)**  
d-nb.info

[827] **[Anatomy- and Site-Guided 3D Patch Diffusion for Robust MRI Harmonization | MICCAI 2026](https://papers.miccai.org/miccai-2026/0052-Paper3157.html)**  
miccai.org

[828] **[Image-domain deep learning denoising for low-dose chest CT on a single 128-slice CT platform: a retrospective image-quality assessment - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13407374/)**  
nih.gov

[829] **[Example of healthy 36 y/o male non-contrast (left) and contrast (right)...](https://www.researchgate.net/figure/Example-of-healthy-36-y-o-male-non-contrast-left-and-contrast-right-CT-axial-slices_fig2_358532479)**  
researchgate.net

[830] **[Illustration of the PET/CT scanner operational principles. The...](https://www.researchgate.net/figure/llustration-of-the-PET-CT-scanner-operational-principles-The-continuous-rotation-of-the_fig1_13485230)**  
researchgate.net

[831] **[Browse Papers - glucose.ai](https://glucose.ai/papers?method=ROC%20curve%20analysis)**  
glucose.ai

[832] **[Radiomics‐based kidney lesion classification: Mitigating batch effect with nested combat harmonization - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12402680/)**  
nih.gov

[833] **[EchoMimicV2: Towards Striking, Simplified, and Semi-Body Human Animation](https://openaccess.thecvf.com/content/CVPR2025/papers/Meng_EchoMimicV2_Towards_Striking_Simplified_and_Semi-Body_Human_Animation_CVPR_2025_paper.pdf)**  
thecvf.com

[834] **[Deep learning auto-segmentation of cervical skeletal muscle for sarcopenia analysis in patients with head and neck cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2022.930432/full)**  
frontiersin.org

[835] **[DXA-Derived Sarcopenia Indices vs CT Muscle Measurements at L3 in Older Adults: A Cross-Sectional Agreement Study | European Journal of Cardiovascular Medicine](https://healthcare-bulletin.co.uk/article/dxa-derived-sarcopenia-indices-vs-ct-muscle-measurements-at-l3-in-older-adults-a-cross-sectional-agreement-study-4442/)**  
healthcare-bulletin.co.uk

[836] **[Predictive value of multimodal models combining CT body composition and clinical variables for short-term postoperative complications in colorectal cancer: a systematic review and meta-analysis](https://search.proquest.com/openview/cbc9181d879f1ff733e4f9208c84799d/1?pq-origsite=gscholar&cbl=7666879)**  
proquest.com

[837] **[An Interpretable Multimodal Model Integrating Multiparametric MRI Radiomics and Body Composition for Preoperative Risk Stratific](https://www.mdpi.com/2227-9032/14/21/3596/pdf)**  
mdpi.com

[838] **[A Systematic Benchmark of GAN Architectures for MRI-to-CT Synthesis](https://www.computer.org/csdl/proceedings-article/cbms/2026/499900a429/2krycxYm0W4)**  
computer.org

[839] **[Quantitative CT imaging: where are we, and what is missing?](https://academic.oup.com/bjr/article-pdf/98/1175/1834/62884305/tqaf075.pdf)**  
oup.com

[840] **[AdvLIF: An Adversarially and Physics-Inspired Framework for Virtual Staining and Nucleus Segmentation | Request PDF](https://www.researchgate.net/publication/414625266_AdvLIF_An_Adversarially_and_Physics-Inspired_Framework_for_Virtual_Staining_and_Nucleus_Segmentation)**  
researchgate.net

[841] **[Improved accuracy of relative electron density and proton stopping power ratio through CycleGAN machine learning](https://escholarship.org/content/qt6g3555vz/qt6g3555vz.pdf?v=lg)**  
escholarship.org

[842] **[Opportunistic CT Screening: Clinical Applications, Technical Foundations, and Best Practices | RadioGraphics](https://pubs.rsna.org/doi/10.1148/rg.260009)**  
rsna.org

[843] **[Automated Deep Learning Artificial Intelligence Tool for Spleen Segmentation on CT: Defining Volume-Based Thresholds for Splenomegaly | AJR](https://ajronline.org/doi/10.2214/AJR.23.29478)**  
ajronline.org

[844] **[Computed Tomography-Derived Sarcopenia and Two- Versus Three-Dimensional Body Composition for Prognostication in Colorectal Cancer Patients Receiving Chemoradiotherapy: An Automated Deep Learning Segmentation Study with External Reproducibility Assessment](https://www.mdpi.com/2227-9032/14/17/2846)**  
mdpi.com

[845] **[Extending TotalSegmentator: Predicting Patient and Acquisition Characteristics from CT and MR Images](https://arxiv.org/pdf/2608.29348)**  
arxiv.org

[846] **[SCITEPRESS - SCIENCE AND TECHNOLOGY PUBLICATIONS](https://www.scitepress.org/PublishedPapers/2026)**  
scitepress.org

[847] **[Congressionally Directed Medical Research Programs](https://cdmrp.health.mil/)**  
health.mil

[848] **[MRI annotation using an inversion-based preprocessing for CT model adaptation](https://search.proquest.com/openview/caabdcb6496287712ec560a7e6232e11/1.pdf?pq-origsite=gscholar&cbl=4402887)**  
proquest.com

[849] **[An Interpretable Multimodal Model Integrating Multiparametric MRI Radiomics and Body Composition for Preoperative Risk Stratification of Malignant Transformation in Rectal Adenomas: A Two-Center Study](https://www.mdpi.com/2227-9032/14/21/3596)**  
mdpi.com

[850] **[Potential of Image2Image translation in reducing AI bias attributed to differences in CT reconstruction methods: proof-of-concept study on a paired dataset - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13375877/)**  
nih.gov

[851] **[Comparative Assessment of Proximal Humeral Bone Density Using CT Osteoabsorptiometry, Bone Microarchitecture Analysis, and a HU-Based Calibration Method: A CT and Micro-CT Study in Elderly Body Donors (65–86 Years)](https://www.mdpi.com/2075-4418/16/5/756)**  
mdpi.com

[852] **[Medical Image Synthesis; Methods and Clinical Applications](https://s3-euw1-ap-pe-df-pch-content-store-p.s3.eu-west-1.amazonaws.com/9781003243458/e7bfa007-6193-4d09-be44-23934cc8e111/chapters/chapter7.pdf)**  
amazonaws.com

[853] **[Swecris - Physics Informed Neural Networks for predicting temperature and loss distribution in power assets](https://www.vr.se/swecris.html?project=2023-00241_Vinnova)**  
vr.se

[854] **[Hypoglycemia in Neonates, Infants, and Children - Endotext - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK594592/)**  
nih.gov

[855] **[Slice sensitivity profiles (normalized) of images before and after PKAID denoising. (a)](https://www.researchgate.net/figure/Slice-sensitivity-profiles-normalized-of-images-before-and-after-PKAID-denoising-a_fig4_344713733)**  
researchgate.net

[856] **[El Salvador's President Bukele says he won't return Kilmar Abrego Garcia to U.S. - CBS News](https://www.cbsnews.com/news/el-salvador-nayib-bukele-meeting-trump-white-house/)**  
cbsnews.com

[857] **[MRI annotation using an inversion-based preprocessing for CT model adaptation - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12449280/)**  
nih.gov

[858] **[seg2med: a segmentation-based medical image generation framework using denoising diffusion probabilistic models](https://arxiv.org/html/2504.09182v1)**  
arxiv.org

[859] **[A new hybrid model for enhancing low-dose CT images using EfficientNetV2 and WGAN-GP: a multi-loss approach](https://pmc.ncbi.nlm.nih.gov/articles/PMC12802201/)**  
nih.gov

[860] **[Optimized generative adversarial network for efficient resolution enhancement of 3D segmented rock tomography - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12559726/)**  
nih.gov

[861] **[Swecris - NSF CA: HEADLINE - Hälsodiagnostisk elektronisk näsa](https://www.vr.se/swecris.html?project=2023-04186_Vinnova)**  
vr.se

[862] **[Cervical Spondylosis - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK551557/)**  
nih.gov

[863] **[Improved accuracy of relative electron density and proton stopping power ratio through CycleGAN machine learning - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9121765/)**  
nih.gov

[864] **[Diagnosis and Pathogenesis of Sarcopenia in Chronic Liver Disease Using Liver Magnetic Resonance Imaging](https://pdfs.semanticscholar.org/c1b4/91e74fd17de83ae9abb44098a1f284f81c62.pdf)**  
semanticscholar.org

[865] **[Clinical applications of generative adversarial networks in medical image to image translation](https://search.proquest.com/openview/9150d939930f87825c9a47f50d44ed9d/1?pq-origsite=gscholar&cbl=105760)**  
proquest.com

[866] **[Effect of Intradialytic Oral Nutritional Supplementation with or without Exercise Improves Muscle Mass Quality and Physical Function in Hemodialysis Patients: A Pilot Study](https://www.mdpi.com/2072-6643/14/14/2946)**  
mdpi.com

[867] **[The Potential for Use of Artificial Intelligence in Radiation Health Fields - Gilbert W. Beebe Symposium](https://www.ncbi.nlm.nih.gov/books/NBK619317/)**  
nih.gov

[868] **[Categories | MICCAI 2024 - Open Access](https://papers.miccai.org/miccai-2024/categories/)**  
miccai.org

[869] **[Centre National de la Recherche Scientifique: robotics papers, labs and ranking](https://www.roboticscenter.ai/institutions/universities/centre-national-de-la-recherche-scientifique)**  
roboticscenter.ai

[870] **[ICLR 2025 Papers](https://iclr.cc/virtual/2025/papers.html)**  
iclr.cc

[871] **[From mouth to muscle: mechanistic and interventional perspectives on the tongue-coating microbiome in sarcopenia](https://search.proquest.com/openview/e0df4adb3563eef5d12c5183e04e8d38/1.pdf?pq-origsite=gscholar&cbl=43076)**  
proquest.com

[872] **[Vision and Multimodal Foundation Models in Medical Imaging: A Comprehensive Review of Architectures, Clinical Trends, and Future](https://pdfs.semanticscholar.org/cea2/52e74e052d1eebfa7cf3bbbfc3f2fa284769.pdf)**  
semanticscholar.org

[873] **[Improved subcutaneous edema segmentation on abdominal CT using a generated adipose tissue density prior - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10881596/)**  
nih.gov

[874] **[Categories | MICCAI 2026 Satellite Events - Open Access](https://papers.miccai.org/miccai-2026-sat/categories/)**  
miccai.org

[875] **[From mouth to muscle: mechanistic and interventional perspectives on the tongue-coating microbiome in sarcopenia](https://search.proquest.com/openview/e0df4adb3563eef5d12c5183e04e8d38/1?pq-origsite=gscholar&cbl=43076)**  
proquest.com

[876] **[Computed tomography enterography-based deep learning radiomics models of intestinal lesions and perienteric fat for predicting Crohn’s disease activity: a multicenter cohort study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13247955/)**  
nih.gov

[877] **[Longitudinal variability analysis on low-dose abdominal CT with deep learning-based segmentation](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/12464/1246423/Longitudinal-variability-analysis-on-low-dose-abdominal-CT-with-deep/10.1117/12.2653762.full)**  
spiedigitallibrary.org

[878] **[Notebook for the CS$_$Morgan Lab at ImageCLEF at CLEF 2026](https://ceur-ws.org/Vol-4283/paper287.pdf)**  
ceur-ws.org

[879] **[Detailed overview of the Umamba deep learning architecture. This figure... | Download Scientific Diagram](https://www.researchgate.net/figure/Detailed-overview-of-the-Umamba-deep-learning-architecture-This-figure-illustrates-the_fig2_397510180)**  
researchgate.net

[880] **[Body composition radiomics combined with machine learning for early recurrence prediction in intrahepatic cholangiocarcinoma fol](https://d-nb.info/1385205598/34)**  
d-nb.info

[881] **[Radiomics and deep learning for immune checkpoint inhibitor outcomes: imaging-derived immune phenotyping and clinical translation across solid tumors - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13635888/)**  
nih.gov

[882] **[Methodology for a fully automated pipeline of AI-based body composition tools for abdominal CT - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12568892/)**  
nih.gov

[883] **[IEEE Transactions on Medical Imaging](https://read.qxmd.com/journal/28689)**  
qxmd.com

[884] **[Body composition radiomics combined with machine learning for early recurrence prediction in intrahepatic cholangiocarcinoma following curative surgery: A Multi-Center study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12920340/)**  
nih.gov

[885] **[Fully-automated sarcopenia assessment in head and neck cancer: development and external validation of a deep learning pipeline](https://pmc.ncbi.nlm.nih.gov/articles/PMC10029039/)**  
nih.gov

[886] **[Artificial intelligence-driven assessment of sarcopenia in orthopedic geriatrics: technical progress and clinical implications](https://www.frontiersin.org/journals/endocrinology/articles/10.3389/fendo.2026.1779448/full)**  
frontiersin.org

[887] **[Learning from B Cell Evolution: Adaptive Multi-Expert Diffusion for Antibody Design via Online Optimization | bioRxiv](https://www.biorxiv.org/content/10.1101/2025.08.02.668313v1.full-text)**  
biorxiv.org

[888] **[Radiomics analysis of dual-energy CT-derived iodine maps for predicting histopathologic grading of pancreatic ductal adenocarcinoma: a two-center study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13035504/)**  
nih.gov

[889] **[Low-Dose CT in the Age of Artificial Intelligence: Techniques, Evidence, and Clinical Impact](https://www.mdpi.com/2379-139x/12/10/139)**  
mdpi.com

[890] **[Harmonizing CT scanner acquisition variability in an anthropomorphic phantom: A comparative study of image-level and feature-lev](https://journals.plos.org/plosone/article/file?type=printable&id=10.1371/journal.pone.0322365)**  
plos.org

[891] **[Adrenomedullin from spinal cord injury drives heterotopic ossification in skeletal muscle via a neuro–immune–bone axis](https://search.proquest.com/openview/c9faef2bd58a8b4753954d26555a0e55/1.pdf?pq-origsite=gscholar&cbl=2041975)**  
proquest.com

[892] **[Deep learning-based synthetic CT generation from MR images](https://www.sid.ir/fileserver/je/92620220119.pdf)**  
sid.ir

[893] **[Equivariant Physics Consistent Conditional 3D Latent Diffusion for CBCT to CT Synthesis](https://arxiv.org/pdf/2605.20470)**  
arxiv.org

[894] **[Material-specific iodine images in head DE CT. A, Non-contrast-enhanced...](https://www.researchgate.net/figure/Material-specific-iodine-images-in-head-DE-CT-A-Non-contrast-enhanced-CT-image_fig1_305212203)**  
researchgate.net

[895] **[November 2026 Imaging Pearls - Educational Tools | CT Scanning](https://ctisus.com/learning/pearls)**  
ctisus.com

[896] **[Gadolinium on CT - Questions and Answers ​in MRI](https://mriquestions.com/gadolinium-on-ct.html)**  
mriquestions.com

[897] **[Anatomy-Conserving Unpaired CBCT-to-CT Translation via Schrödinger Bridge](https://papers.miccai.org/miccai-2025/paper/5303_paper.pdf)**  
miccai.org

[898] **[Comparison of Quadratus Lumborum Block (QLB) versus Thoracic Paravertebral Block for analgesia in patients of Laparoscopic Nephrectomy: A Prospective Randomized Controlled Trial | European Journal of Cardiovascular Medicine](https://healthcare-bulletin.co.uk/article/comparison-of-quadratus-lumborum-block-qlb-versus-thoracic-paravertebral-block-for-analgesia-in-patients-of-laparoscopic-nephrectomy-a-prospective-randomized-controlled-trial-2744/)**  
healthcare-bulletin.co.uk

[899] **[Byte Latent Transformer: Patches Scale Better Than Tokens | OpenReview](https://openreview.net/forum?id=UZ3J8XeRLw)**  
openreview.net

[900] **[Flow Matching for Conditional MRI-CT and CBCT-CT Image Synthesis](https://arxiv.org/pdf/2510.04823)**  
arxiv.org

[901] **[A comparison between reduced-dose computed tomography (CT) with deep...](https://www.researchgate.net/figure/A-comparison-between-reduced-dose-computed-tomography-CT-with-deep-DLR-images-with-and_fig4_393763411)**  
researchgate.net

[902] **[Deep learning-based synthetic CT generation from MR images](https://search.proquest.com/openview/69d2513151dfbcb6ab23f7d1b0dd7104/1.pdf?pq-origsite=gscholar&cbl=105760)**  
proquest.com

[903] **[EqDiff-CT: Equivariant Conditional Diffusion model for CT Image Synthesis from CBCT](https://arxiv.org/pdf/2509.21913?)**  
arxiv.org

[904] **[Compact DINO-ViT: Feature Reduction for Visual Transformer](https://www.mdpi.com/2079-9292/13/23/4694)**  
mdpi.com

[905] **[Top 506 IEEE Transactions on Medical Imaging papers published in 2023](https://scispace.com/journals/ieee-transactions-on-medical-imaging-3bsci4ra/2023)**  
scispace.com

[906] **[Deep Learning-Based Reconstruction vs. Iterative Reconstruction for Quality of Low-Dose Head-and-Neck CT Angiography with Different Tube-Voltage Protocols in Emergency-Department Patients](https://search.proquest.com/openview/612da9d315f73dcc5de55b9895bc78e1/1?pq-origsite=gscholar&cbl=2032410)**  
proquest.com

[907] **[Harmonizing CT scanner acquisition variability in an anthropomorphic phantom: A comparative study of image-level and feature-level harmonization using GAN, ComBat, and their combination | PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0322365)**  
plos.org

[908] **[Automated Liver Lesion Detection and Classification on LiTS'17](https://www.nrfhh.com/index.php/journal/article/download/3596/2116/8114)**  
nrfhh.com

[909] **[Knowledge‐distilled diffusion models for improving cone‐beam CT image quality with meta‐learning under imbalanced data - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13425450/)**  
nih.gov

[910] **[Deep Learning for Computed Tomography Assessment of Hepatic Fibrosis and Cirrhosis: A Systematic Review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11975692/)**  
nih.gov

[911] **[A, B On non-contrast T1-weighted sagittal lumbar MRI images, regions of...](https://www.researchgate.net/figure/A-BOn-non-contrast-T1-weighted-sagittal-lumbar-MRI-images-regions-of-interest-ROI_fig1_398124611)**  
researchgate.net

[912] **[GAN-Based Cross-Modality Brain MRI Synthesis: Paired Versus Unpaired Training and Comparison with Diffusion and Transformer Model](https://bura.brunel.ac.uk/bitstream/2438/33050/1/FullText.pdf)**  
brunel.ac.uk

[913] **[Machine Learning Empowering Personalized Medicine: A Comprehensive Review of Medical Image Analysis Methods](https://search.proquest.com/openview/6d4a34da1e390e65fd122821c812e336/1?pq-origsite=gscholar&cbl=2032404)**  
proquest.com

[914] **[Multi-Task Ultrasound Biometry Landmark Detection | OpenReview](https://openreview.net/forum?noteId=02Rpln85FF)**  
openreview.net

[915] **[Deep Learning-Based Reconstruction vs. Iterative Reconstruction for Quality of Low-Dose Head-and-Neck CT Angiography with Different Tube-Voltage Protocols in Emergency-Department Patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9142122/)**  
nih.gov

[916] **[Deep learning-based synthetic CT generation from MR images: comparison of generative adversarial and residual neural networks](https://search.proquest.com/openview/69d2513151dfbcb6ab23f7d1b0dd7104/1?pq-origsite=gscholar&cbl=105760)**  
proquest.com

[917] **[CIRS phantom CT images The CT images of the CIRS phantom (Model 062M,...](https://www.researchgate.net/figure/CIRS-phantom-CT-images-The-CT-images-of-the-CIRS-phantom-Model-062M-Sun-Nuclear-Corp_fig1_387533762)**  
researchgate.net

[918] **[Three-Dimensional Diffusion Models Advance Volumetric Medical Image Synthesis and Reconstruction Across Clinical Scans](https://bioengineer.org/three-dimensional-diffusion-models-advance-volumetric-medical-image-synthesis-and-reconstruction-across-clinical-scans/)**  
bioengineer.org

[919] **[Deep Learning-Based Reconstruction vs. Iterative Reconstruction for Quality of Low-Dose Head-and-Neck CT Angiography with Differ](https://search.proquest.com/openview/612da9d315f73dcc5de55b9895bc78e1/1.pdf?pq-origsite=gscholar&cbl=2032410)**  
proquest.com

[920] **[Classical and learned MR to pseudo-CT mappings for accurate transcranial ultrasound simulation](https://arxiv.org/pdf/2206.15441)**  
arxiv.org

[921] **[Synthesizing [18F]PSMA-1007 PET bone images from CT images with GAN for early detection of prostate cancer bone metastases: a pilot validation study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12093719/)**  
nih.gov

[922] **[Automatic segmentation of paravertebral muscles in abdominal CT scan by U-Net: The application of data augmentation technique to increase the Jaccard ratio of deep learning - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8568419/)**  
nih.gov

[923] **[Enhanced Muscle and Fat Segmentation for CT-Based Body Composition Analysis: A Comparative Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10896370/)**  
nih.gov

[924] **[OCTDiff: Bridged Diffusion Model for Portable OCT Super-Resolution and Enhancement](https://proceedings.neurips.cc/paper_files/paper/2025/file/3b13a29a93c85055e82e3b69881ebb37-Paper-Conference.pdf)**  
neurips.cc

[925] **[Integration of Time Series Reconstruction, Epidemic Forecasting, and Explainability Analysis to Study COVID-19 | OpenReview](https://openreview.net/forum?noteId=0ni3PLnNHD)**  
openreview.net

[926] **[Deep Learning-Based Reconstruction vs. Iterative Reconstruction for Quality of Low-Dose Head-and-Neck CT Angiography with Different Tube-Voltage Protocols in Emergency-Department Patients](https://www.mdpi.com/2075-4418/12/5/1287)**  
mdpi.com

[927] **[UCLA Electronic Theses and Dissertations](https://escholarship.org/content/qt0f21z1r3/qt0f21z1r3.pdf)**  
escholarship.org

[928] **[Domain-Adapted Granger Causality for Real-Time Cross-Slice Attack Attribution in 6G Networks](https://arxiv.org/pdf/2510.05165)**  
arxiv.org

[929] **[Characterizing the Radiation Dose to Measurement Accuracy Relationship across Multiple Metrics in Opportunistic Chest CT Boyuan](https://arxiv.org/pdf/2603.19651)**  
arxiv.org

[930] **[Radiomics based on multiphasic contrast-enhanced CT combined with clinical features for differentiating hypovascular pancreatic neuroendocrine tumors and pancreatic ductal adenocarcinoma - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13110261/)**  
nih.gov

[931] **[Inter-vendor harmonization of CT reconstruction kernels using unpaired image translation](https://arxiv.org/pdf/2309.12953)**  
arxiv.org

[932] **[A critical review of machine learning interatomic potentials and Hamiltonian](https://www.oaepublish.com/articles/jmi.2025.17)**  
oaepublish.com

[933] **[MRI in the assessment of adipose tissues and muscle composition: how to use it - Huber - Quantitative Imaging in Medicine and Surgery](https://qims.amegroups.org/article/view/38300/html)**  
amegroups.org

[934] **[Graph‐guided frequency‐enhanced state space network for 3D spine segmentation from MR images - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12900570/)**  
nih.gov

[935] **[Oncologic Applications of Dual-Energy CT in the Abdomen | RadioGraphics](https://pubs.rsna.org/doi/10.1148/rg.343135041)**  
rsna.org

[936] **[Artificial intelligence in musculoskeletal radiology: practical aspects and latest perspectives | BJR|Open | Oxford Academic](https://academic.oup.com/bjro/article/7/1/tzaf029/8317543)**  
oup.com

[937] **[Beyond Conventional CT: Role of Dual-Energy CT in Monitoring Response to Therapy in Abdominal Malignancies | Radiology: Imaging Cancer](https://pubs.rsna.org/doi/10.1148/rycan.240142)**  
rsna.org

[938] **[Image Quality Standardization in Radiomics: A Systematic Review of Artifacts, Variability, and Feature Stability - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12900098/)**  
nih.gov

[939] **[Innovations in paediatric orthopaedics: a narrative review of precision, personalisation, and biological restoration](https://www.explorationpub.com/Journals/emd/Article/1007129)**  
explorationpub.com

[940] **[Spectral Precision: The Added Value of Dual-Energy CT for Axillary Lymph Node Characterization in Breast Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12896593/)**  
nih.gov

[941] **[Functional Implications of Genetic Polymorphisms in the Multidrug Resistance Gene MDR1 (ABCB1)](https://search.proquest.com/openview/c3bcd105e91d9e1ab4cf7930b6d2e2fd/1?pq-origsite=gscholar&cbl=37334)**  
proquest.com

[942] **[Cremophor EL: The drawbacks and advantages of vehicle selection for drug formulation | Request PDF](https://www.researchgate.net/publication/11817723_Cremophor_EL_The_drawbacks_and_advantages_of_vehicle_selection_for_drug_formulation)**  
researchgate.net

[943] **[A Phase I Study of Nilotinib in Combination with Paclitaxel in Patients with Advanced Solid Tumors](https://aacrjournals.org/clincancerres/article-pdf/doi/10.1158/1078-0432.CCR-24-3049/3582654/ccr-24-3049.pdf)**  
aacrjournals.org

[944] **[Mechanism-based pharmacometric models to improve the development and use of anticancer therapies](https://www.diva-portal.org/smash/record.jsf?pid=diva2:1992781)**  
diva-portal.org

[945] **[Utilization of human liver microsomes to explain individual differences in paclitaxel metabolism by CYP2C8 and CYP3A4 - PubMed](https://pubmed.ncbi.nlm.nih.gov/15655291/)**  
nih.gov

[946] **[Functional Implications of Genetic Polymorphisms in the Multidrug Resistance Gene MDR1 (ABCB1)](https://search.proquest.com/openview/d346b20cafb781ad0724ce2218694e67/1?pq-origsite=gscholar&cbl=37334)**  
proquest.com

[947] **[Pharmacogenetics Approach for the Improvement of COVID-19 Treatment](https://search.proquest.com/openview/144d3cbfa3a64c3e7571906ca576aa00/1?pq-origsite=gscholar&cbl=2032319)**  
proquest.com

[948] **[Pharmacokinetics of paclitaxel and metabolites in a randomized comparative study in platinum-pretreated ovarian cancer patients - PubMed](https://pubmed.ncbi.nlm.nih.gov/7901342/)**  
nih.gov

[949] **[Saturable Pharmacokinetics and Paclitaxel Pharmacodynamics in Children With Solid Tumors](https://www.ovid.com/jnls/ascojco/pdf/10.1200/jco.1994.12.3.532~saturable-pharmacokinetics-and-paclitaxel-pharmacodynamics)**  
ovid.com

[950] **[Predictive Modeling of Pharmacokinetic Drug–Drug and Herb–Drug Interactions in Oncology: Insights From PBPK Studies - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12397550/)**  
nih.gov

[951] **[Clinical Pharmacokinetics of Paclitaxel Monotherapy: An Updated Literature Review](https://escholarship.org/content/qt57w0x405/qt57w0x405.pdf?v=lg)**  
escholarship.org

[952] **[Enhancing the high-spin reactivity in C–H bond activation by Iron (IV)-Oxo species: insights from paclitaxel hydroxylation by CYP2C8](https://www.frontiersin.org/journals/chemistry/articles/10.3389/fchem.2024.1471741/full)**  
frontiersin.org

[953] **[Structure, function and regulation of P-glycoprotein and its clinical relevance in drug disposition](https://www.tandfonline.com/doi/pdf/10.1080/00498250701867889)**  
tandfonline.com

[954] **[Role of formulation vehicles in taxane pharmacology](https://www.ovid.com/journals/innd/pdf/00004423-200119020-00003~role-of-formulation-vehicles-in-taxane-pharmacology)**  
ovid.com

[955] **[PGx Preventive Panel](https://medicover-genetics.com/our-services/diagnostic-solutions/pharmacogenomics/pgx-preventive-panel)**  
medicover-genetics.com

[956] **[5243 - Gene ResultABCB1 ATP binding cassette subfamily B member 1 [ (human)]](https://www.ncbi.nlm.nih.gov/gene/5243)**  
nih.gov

[957] **[Using maximum plasma concentration (C max ) to personalize taxane treatment and reduce toxicity](https://search.proquest.com/openview/991c4db055ce0e55549f67111b69fb0f/1?pq-origsite=gscholar&cbl=48447)**  
proquest.com

[958] **[Pazenir, INN-paclitaxel](https://www.ema.europa.eu/en/documents/product-information/pazenir-epar-product-information_en.pdf)**  
europa.eu

[959] **[Combining mechanistic quantitative systems pharmacology modeling and patient-derived organoid testing in MET-aberrant non-small cell lung cancer for high-throughput combination efficacy analysis and personalized treatment design](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1685468/full)**  
frontiersin.org

[960] **[Development of a population pharmacokinetic/pharmacodynamic model for various oral paclitaxel formulations co-administered with ritonavir and thrombospondin-1 based on data from early phase clinical studies](https://search.proquest.com/openview/478a5f70373351b4bbb2a6a3c77dc742/1?pq-origsite=gscholar&cbl=48447)**  
proquest.com

[961] **[Role of TDM-based dose adjustments for major taxane anticancer drugs | Authorea](https://www.authorea.com/doi/10.22541/au.158750328.89902967)**  
authorea.com

[962] **[Impact of Genetic Polymorphisms of ABCB1 (MDR1, P-Glycoprotein) on Drug Disposition and Potential Clinical Implications: Update of the Literature](https://search.proquest.com/openview/3a69ed99f1a6f85797edf1afdb0f0693/1?pq-origsite=gscholar&cbl=32335)**  
proquest.com

[963] **[Role of Genetic Polymorphisms in Drug-Metabolizing Enzyme-Mediated Toxicity and Pharmacokinetic Resistance to Anti-Cancer Agents: A Review on the Pharmacogenomics Aspect](https://search.proquest.com/openview/eb681d9ab61da1d6da414cbc8f08d50b/1?pq-origsite=gscholar&cbl=32335)**  
proquest.com

[964] **[Utrecht University Repository](https://researchinformation.umcutrecht.nl/files/270739660/Time_above_threshold_plasma_concentrations_as.9.pdf)**  
umcutrecht.nl

[965] **[Abraxane, Paclitaxel](https://ec.europa.eu/health/documents/community-register/2012/20120627123623/anx_123623_en.pdf)**  
europa.eu

[966] **[Development of bevacizumab in advanced cervical cancer: pharmacodynamic modeling, survival impact and toxicology](https://escholarship.org/content/qt22f8t40b/qt22f8t40b.pdf?v=lg)**  
escholarship.org

[967] **[Hydrogen-Bond-Assisted Catalysis: Hydroxylation of Paclitaxel by Human CYP2C8 | Journal of the American Chemical Society](https://pubs.acs.org/jacsat/article/146/44/30117/92033/Hydrogen-Bond-Assisted-Catalysis-Hydroxylation-of)**  
acs.org

[968] **[P-glycoprotein ABCB1: a major player in drug handling by mammals](http://content-assets.jci.org/manuscripts/70000/70430/JCI70430.v1.pdf)**  
jci.org

[969] **[Schematic setup of the in vitro equilibrium dialysis assay. Two side...](https://www.researchgate.net/figure/Schematic-setup-of-the-in-vitro-equilibrium-dialysis-assay-Two-side-open-glass-insert_fig2_12804626)**  
researchgate.net

[970] **[Cytochrome P450 in Pharmacogenetics: An Update](https://researchportal.helsinki.fi/files/123523328/AdvPhTornioBackman_FinalDraft.pdf)**  
helsinki.fi

[971] **[Abraxane, paclitaxel](https://ec.europa.eu/health/documents/community-register/2012/20120420122550/anx_122550_en.pdf)**  
europa.eu

[972] **[Phase I study of metformin in combination with carboplatin/paclitaxel chemotherapy in patients with advanced epithelial ovarian cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/32146550/)**  
nih.gov

[973] **[pharmacokinetic data. CV coefficient of variation (CV% standard... | Download Scientific Diagram](https://www.researchgate.net/figure/pharmacokinetic-data-CV-coefficient-of-variation-CV-standard-deviation-divided-by-the_tbl3_7171192)**  
researchgate.net

[974] **[Phase I pharmacokinetic study of a weekly liposomal paclitaxel formulation (Genexol ® -PM) in patients with solid tumors](https://www.ovid.com/journals/anonc/fulltext/00002352-201002000-00031~phase-i-pharmacokinetic-study-of-a-weekly-liposomal)**  
ovid.com

[975] **[Clinical trials and progress with paclitaxel in ovarian cancer](https://www.tandfonline.com/doi/pdf/10.2147/IJWH.S7012)**  
tandfonline.com

[976] **[Identification of CYP3A4 and CYP2C8 as the major cytochrome P450 s responsible for morphine N-demethylation in human liver microsomes - PubMed](https://pubmed.ncbi.nlm.nih.gov/12936704/)**  
nih.gov

[977] **[Mastering Michaelis-Menten Kinetics with NONMEM: A Comprehensive Guide to Parameter Estimation for Drug Development](https://www.enzymestudy.com/posts/mastering-michaelismenten-kinetics-with-nonmem-a-comprehensive-guide-to-parameter-estimation-for-drug-development)**  
enzymestudy.com

[978] **[PharmPK Discussion List Archive - 2006](https://www.pharmpk.com/PK_2006.html)**  
pharmpk.com

[979] **[Nonlinear Pharmacokinetics of Paclitaxel in Mice Results from the Pharmaceutical Vehicle Cremophor EL](https://aacrjournals.org/cancerres/article-pdf/56/9/2112/2463354/cr0560092112.pdf)**  
aacrjournals.org

[980] **[Relacorilant + Nab-Paclitaxel in Patients With Recurrent, Platinum-Resistant Ovarian Cancer: A Three-Arm, Randomized, Controlled](https://lirias.kuleuven.be/retrieve/ac201a31-4af5-4f32-9f2b-0d8806d82cc6)**  
kuleuven.be

[981] **[Metabolism of Repaglinide by CYP2C8 and CYP3A4 in vitro](https://www.ovid.com/journals/phtox/fulltext/00152251-200510000-00012~metabolism-of-repaglinide-by-cyp2c8-and-cyp3a4-in-vitro)**  
ovid.com

[982] **[Effect of body mass index on pharmacokinetics of paclitaxel in patients with early breast cancer](https://search.proquest.com/openview/b8f69afb1dcbad36e8e1c7c0dd8bfe6c/1?pq-origsite=gscholar&cbl=2032540)**  
proquest.com

[983] **[PharmPK Discussion List Archive - 2004](https://www.pharmpk.com/PK_2004.html)**  
pharmpk.com

[984] **[Genotypes Affecting the Pharmacokinetics of Anticancer Drugs](https://search.proquest.com/openview/8f0ec85812183d2bb50f51c6b34ed2cd/1?pq-origsite=gscholar&cbl=32335)**  
proquest.com

[985] **[Bortezomib Pharmacogenetic Biomarkers for the Treatment of Multiple Myeloma: Review and Future Perspectives](https://search.proquest.com/openview/2c7cd749da2e14933739dcf68dc1bc21/1?pq-origsite=gscholar&cbl=2032376)**  
proquest.com

[986] **[ABCB1 Polymorphisms Influence on Temozolomide Resistance and Overall Survival in Glioblastoma Patients: A Systematic Review of Clinical Evidence](https://search.proquest.com/openview/1b3acd24ea777071de7c74bdf51d0d0d/1?pq-origsite=gscholar&cbl=2034150)**  
proquest.com

[987] **[CHARACTERIZATION OF THE SELECTIVITY AND MECHANISM OF HUMAN CYTOCHROME P450 INHIBITION BY THE HUMAN IMMUNODEFICIENCY VIRUS-PROTEA](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.1040.7269&rep=rep1&type=pdf)**  
psu.edu

[988] **[Preclinical pharmacokinetics, CYP phenotyping, and tissue distribution study of novel anti-breast cancer candidate S-011-1559](https://www.tandfonline.com/doi/pdf/10.1080/00498254.2022.2101033)**  
tandfonline.com

[989] **[Genetic variations that influence paclitaxel pharmacokinetics and intracellular effects that may contribute to chemotherapy-induced neuropathy: A narrative review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10214418/)**  
nih.gov

[990] **[CYP3A4 and CYP3A5 Polymorphisms as Predictors in Advanced Breast Cancer Treated with Emerging Therapies](https://impactfactor.org/PDF/IJDDT/16/IJDDT,Vol16,Issue4s,Article83.pdf)**  
impactfactor.org

[991] **[CYP3A4 and CYP3A5: the crucial roles in clinical drug metabolism and the significant implications of genetic polymorphisms - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11625447/)**  
nih.gov

[992] **[THE ROLE OF ABCB1 IN BIOLOGY, PHARMACOKINETICS, AND CANCER DRUG RESISTANCE Enni Virtanen Helsingin yliopisto Farmasian tiedekunt](https://helda.helsinki.fi/bitstreams/1743ad45-a9fa-413d-b0ce-07fb65e5b91d/download)**  
helsinki.fi

[993] **[No Association between ABCB1 G2677T/A or C3435T Polymorphisms and Survival of Breast Cancer Patients—A 10-Year Follow-Up Study in the Polish Population](https://search.proquest.com/openview/4fddf0c215263602b1c59d4cd2c35444/1?pq-origsite=gscholar&cbl=2032392)**  
proquest.com

[994] **[ABC transporter genetic polymorphisms in cancer therapy: implications for anticancer drug disposition, efficacy, and toxicity](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1966031/full)**  
frontiersin.org

[995] **[10599 - Gene ResultSLCO1B1 solute carrier organic anion transporter family member 1B1 [ (human)]](https://www.ncbi.nlm.nih.gov/gene/10599)**  
nih.gov

[996] **[Comprehensive In Vitro Analysis of Voriconazole Inhibition of Eight Cytochrome P450 (CYP) Enzymes: Major Effect on CYPs 2B6, 2C9](https://journals.asm.org/doi/pdf/10.1128/aac.01123-08)**  
asm.org

[997] **[Genotypes Affecting the Pharmacokinetics of Anticancer Drugs - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5340837/)**  
nih.gov

[998] **[Why We Need to Take a Closer Look at Genetic Contributions to CYP3A Activity](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2022.912618/full)**  
frontiersin.org

[999] **[Efficacy and safety evaluation of albumin-bound paclitaxel chemotherapy in East Asian patients with gynecological tumors based on](https://www.ovid.com/jnls/anti-cancerdrugs/pdf/10.1097/cad.0000000000001459~efficacy-and-safety-evaluation-of-albumin-bound-paclitaxel)**  
ovid.com

[1000] **[The Complexities of Hepatic Drug Transport: Current Knowledge and Emerging Concepts](https://search.proquest.com/openview/cbbfc1ff98f91a21e2f714b5e76e8aa0/1?pq-origsite=gscholar&cbl=37334)**  
proquest.com

[1001] **[Fatigue in breast cancer patients on chemotherapy: a cross-sectional study exploring clinical, biological, and genetic factors](https://search.proquest.com/openview/a48bcf2f2e32dbf21109323823c0e6ba/1?pq-origsite=gscholar&cbl=44074)**  
proquest.com

[1002] **[Pharmacogenetics, enzyme probes and therapeutic drug monitoring as potential tools for individualizing taxane therapy](https://search.proquest.com/openview/b3d4be888b12cff81189c665efe781fd/1?pq-origsite=gscholar&cbl=54549)**  
proquest.com

[1003] **[SLC22A1 solute carrier family 22 member 1 [ (human)]](https://www.ncbi.nlm.nih.gov/gene/6580)**  
nih.gov

[1004] **[A Phase Ib trial of CA4P (combretastatin A-4 phosphate), carboplatin, and paclitaxel in patients with advanced cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2865759/)**  
nih.gov

[1005] **[Beyond the Michaelis‐Menten: Accurate Prediction of In Vivo Hepatic Clearance for Drugs With Low K M - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7719389/)**  
nih.gov

[1006] **[Drug–Drug Interaction Risk Calculator User Guide](https://supportcontent.elsevier.com/Support%20Hub/Pharmapendium/Documents/16310-PharmaPendium%20DDIRC%20User%20Manual%20June%202017.pdf)**  
elsevier.com

[1007] **[CYP3A4 English](https://www.knmp.nl/sites/default/files/2023-11/CYP3A4_English.pdf)**  
knmp.nl

[1008] **[SA251 WHAT YOU DON’T KNOW ABOUT P-GLYCOPROTEIN CAN HURT YOU (& YOUR PATIENTS!) Katrina L. Mealey DVM, PhD, Dipl. ACVIM, AC](https://www.collielife.com/Health/katrinamealeyveterinaryconference.pdf)**  
collielife.com

[1009] **[Pathological response in the primary breast tumor and axillary lymph... | Download Table](https://www.researchgate.net/figure/Pathological-response-in-the-primary-breast-tumor-and-axillary-lymph-nodes-using-the_tbl1_236692351)**  
researchgate.net

[1010] **[Antimicrotubule Agents | Oncohema Key](https://oncohemakey.com/antimicrotubule-agents-3/)**  
oncohemakey.com

[1011] **[NIH Public Access](https://cdr.lib.unc.edu/downloads/c534fw85h)**  
unc.edu

[1012] **[Phase I study of emactuzumab single agent or in combination with paclitaxel in patients with advanced/metastatic solid tumors reveals depletion of immunosuppressive M2-like macrophages - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8887589/)**  
nih.gov

[1013] **[The effect of trimethoprim on CYP2C8 mediated rosiglitazone metabolism in human liver microsomes and healthy subjects - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC1884957/)**  
nih.gov

[1014] **[The Effect of CYP2C19*2 (rs4244285) and CYP17 (rs743572) SNPs on Adriamycin and Paclitaxel based Chemotherapy Outcomes in Breast Cancer Patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11382849/)**  
nih.gov

[1015] **[Antimicrotubule Agents | Oncohema Key](https://oncohemakey.com/antimicrotubule-agents-4/)**  
oncohemakey.com

[1016] **[Utrecht University Repository](https://dspace.library.uu.nl/server/api/core/bitstreams/51e13049-8dcb-4d1e-a5e9-52b8561825c9/content)**  
uu.nl

[1017] **[Pharmacokinetic Mechanisms in the Development and Prevention of Chemotherapy-Induced Peripheral Neuropathy](https://uu.diva-portal.org/smash/get/diva2:2102964/FULLTEXT01.pdf)**  
diva-portal.org

[1018] **[Population pharmacokinetics and exposure-response analysis of durvalumab in combination with gemcitabine and cisplatin in patients with advanced biliary tract cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11742468/)**  
nih.gov

[1019] **[Pharmacokinetic Herb-Drug Interactions of Xiang-Sha-Liu-Jun-Zi-Tang and Paclitaxel in Male Sprague Dawley](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2022.858007/pdf)**  
frontiersin.org

[1020] **[Pharmacokinetics of paclitaxel and carboplatin in a dose-escalating and dose-sequencing study in patients with non-small-cell lung cancer. The European Cancer Centre - PubMed](https://pubmed.ncbi.nlm.nih.gov/8996159/)**  
nih.gov

[1021] **[Development of a population pharmacokinetic/pharmacodynamic model for various oral paclitaxel formulations co-administered with ritonavir and thrombospondin-1 based on data from early phase clinical studies](https://pmc.ncbi.nlm.nih.gov/articles/PMC9300539/)**  
nih.gov

[1022] **[Neoadjuvant BMS-813160, Nivolumab, Gemcitabine, and Nab-Paclitaxel for Patients with Pancreatic Cancer](https://aacrjournals.org/clincancerres/article-pdf/doi/10.1158/1078-0432.CCR-24-1821/3620298/ccr-24-1821.pdf)**  
aacrjournals.org

[1023] **[Phase II and pharmacological study of oral paclitaxel (Paxoral) plus ciclosporin in anthracycline-pretreated metastatic breast cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2360545/)**  
nih.gov

[1024] **[HIGHLIGHTS OF PRESCRIBING INFORMATION These highlights do not include all the information needed to use LIFYORLI safely and effe](https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/220641s000lbl.pdf)**  
fda.gov

[1025] **[The Emerging Role of Paclitaxel Plus Carboplatin in Non–Small-Cell Lung Cancer | CGTlive®](https://www.cgtlive.com/view/emerging-role-paclitaxel-plus-carboplatin-nonsmall-cell-lung-cancer)**  
cgtlive.com

[1026] **[Development and Evaluation of a Quantitative Systems Pharmacology Model for Mechanism Interpretation and Efficacy Prediction of Atezolizumab in Combination with Carboplatin and Nab-Paclitaxel in Patients with Non-Small-Cell Lung Cancer](https://www.mdpi.com/1424-8247/17/2/238)**  
mdpi.com

[1027] **[Neoadjuvant BMS-813160, Nivolumab, Gemcitabine, and Nab-Paclitaxel for Patients with Pancreatic Cancer](https://aacrjournals.org/clincancerres/article-pdf/31/17/3644/3642244/ccr-24-1821.pdf)**  
aacrjournals.org

[1028] **[Pharmacologic de-escalation of dexamethasone during weekly paclitaxel: a randomized phase III trial evaluating safety, endocrine effects, and quality of life - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13364796/)**  
nih.gov

[1029] **[Why give Taxol (Paxel) before carboplatin?](https://www.drugs.com/medical-answers/give-taxol-paxil-before-carboplatin-3562689/)**  
drugs.com

[1030] **[Oral bioavailability of a novel paclitaxel formulation (Genetaxyl) administered with cyclosporin A in cancer patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2718426/)**  
nih.gov

[1031] **[Carboplatin and Paclitaxel in Combination With Either Vorinostat or Placebo for First-Line Therapy of Advanced Non–Small-Cell Lung Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2799233/)**  
nih.gov

[1032] **[[PDF] Standardization of the infusion sequence of antineoplastic drugs used in the treatment of breast and colorectal cancers | Semantic Scholar](https://www.semanticscholar.org/paper/Standardization-of-the-infusion-sequence-of-drugs-Silva-Carlotto/4e16d6b015f18379a58ea95da129e2d12dd956da)**  
semanticscholar.org

[1033] **[Racial Disparity in Drug Disposition in the Digestive Tract](https://search.proquest.com/openview/ca23fe6180562c82c07d78e8bc4d5ebc/1?pq-origsite=gscholar&cbl=2032341)**  
proquest.com

[1034] **[Intestinal and hepatic metabolic activity of five cytochrome P450 enzymes: impact on prediction of first-pass metabolism - PubMed](https://pubmed.ncbi.nlm.nih.gov/16763093/)**  
nih.gov

[1035] **[204410Orig1s000](https://www.accessdata.fda.gov/drugsatfda_docs/nda/2013/204410Orig1s000ClinPharmR.pdf)**  
fda.gov

[1036] **[CYP3A4∗22 Genotyping in Clinical Practice: Ready for Implementation? - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8296839/)**  
nih.gov

[1037] **[This label may not be the latest approved by FDA. For current labeling information, please visit https://www.fda.gov/drugsatfda](https://www.accessdata.fda.gov/drugsatfda_docs/label/2015/020262s051lbl.pdf)**  
fda.gov

[1038] **[Clinical relevance of genetic polymorphisms in the human CYP2C subfamily](https://www.ovid.com/journals/bjcpha/pdf/00002256-200110000-00002~clinical-relevance-of-genetic-polymorphisms-in-the-human)**  
ovid.com

[1039] **[In vitro evaluation of the inhibition potential of echinacoside on human cytochrome P450 isozymes](https://d-nb.info/1258145383/34)**  
d-nb.info

[1040] **[Mechanism-based pharmacokinetic model for paclitaxel - PubMed](https://pubmed.ncbi.nlm.nih.gov/11600609/)**  
nih.gov

[1041] **[Mechanism-Based Pharmacokinetic Model for... : Journal of Clinical Oncology](https://www.ovid.com/journals/jclon/fulltext/00005083-200110150-00010~mechanism-based-pharmacokinetic-model-for-paclitaxel)**  
ovid.com

[1042] **[1577 - Gene ResultCYP3A5 cytochrome P450 family 3 subfamily A member 5 [ (human)]](https://www.ncbi.nlm.nih.gov/gene/1577)**  
nih.gov

[1043] **[Paclitaxel](https://labeling.pfizer.com/ShowLabeling.aspx?id=4559)**  
pfizer.com

[1044] **[Population pharmacokinetic–pharmacodynamic modelling in oncology: a tool for predicting clinical response - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4294077/)**  
nih.gov

[1045] **[ACTAPAX-NAB](https://registrasiobat.pom.go.id/files/assesment-reports/01757559841.pdf)**  
pom.go.id

[1046] **[Pharmacokinetics of paclitaxel and metabolites in a randomized comparative study in platinum-pretreated ovarian cancer patients.](https://ascopubs.org/doi/pdf/10.1200/jco.1993.11.11.2127)**  
ascopubs.org

[1047] **[GEMFIBROZIL INHIBITS CYP2C8-MEDIATED CERIVASTATIN METABOLISM IN HUMAN LIVER MICROSOMES](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.957.4072&rep=rep1&type=pdf)**  
psu.edu

[1048] **[Population pharmacokinetics of low-dose paclitaxel in patients with brain tumors](https://www.ovid.com/jnls/anti-cancerdrugs/fulltext/00001813-200307000-00005~population-pharmacokinetics-of-low-dose-paclitaxel-in)**  
ovid.com

[1049] **[Cytochrome P450 oxidoreductase, POR, associated with severe paclitaxel-induced peripheral neuropathy in patients of European ancestry from ECOG-ACRIN E5103 - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10411392/)**  
nih.gov

[1050] **[Genetic Polymorphisms of Drug-Metabolising... : Clinical Pharmacokinetics](https://www.ovid.com/journals/clpha/fulltext/00003088-200645030-00003~genetic-polymorphisms-of-drug-metabolising-enzymes-and-drug)**  
ovid.com

[1051] **[Paclitaxel Injection, USP (Patient Information Included) Rx only](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=a1eb16b4-285b-4e81-9c4e-1244d4a52af8&type=display)**  
nih.gov

[1052] **[DRUG NAME: Docetaxel](https://www.bccancer.bc.ca/drug-database-site/Drug%20Index/Docetaxel_monograph.pdf)**  
bccancer.bc.ca

[1053] **[INTERACTIONS OF TWO MAJOR METABOLITES OF PRASUGREL, A THIENOPYRIDINE ANTIPLATELET AGENT, WITH THE CYTOCHROMES P450 Jessica L. Fa](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=e0683365d9494089f27eaca71197ded3e0ade756)**  
psu.edu

[1054] **[Mechanism-based pharmacokinetic model for paclitaxel](https://www.diva-portal.org/smash/record.jsf?pid=diva2:166310)**  
diva-portal.org

[1055] **[Mechanism-Based Pharmacokinetic Model for Paclitaxel](https://ascopubs.org/doi/10.1200/JCO.2001.19.20.4065)**  
ascopubs.org

[1056] **[Plasma concentration–time curves of nifedipine (a) and M-I (b) in the...](https://www.researchgate.net/figure/Plasma-concentration-time-curves-of-nifedipine-a-and-M-I-b-in-the-CYP3A51-3-and_fig2_8984221)**  
researchgate.net

[1057] **[Comparison of CYP Activities from Human Liver Microsome Pools Based on Weight, Gender and Age](https://documents.thermofisher.com/TFS-Assets/LSG/brochures/ISSX2009ComparisonofCYPActivitiesfromHumanLiverMicrosomePools.pdf)**  
thermofisher.com

[1058] **[Clinical pharmacokinetics of paclitaxel monotherapy: an updated literature review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8572663/)**  
nih.gov

[1059] **[Pharmacogenomic Biomarkers for Toxicities Associated With Chemotherapy](https://www.uspharmacist.com/article/pharmacogenomic-biomarkers-for-toxicities-associated-with-chemotherapy)**  
uspharmacist.com

[1060] **[Paclitaxel Through the Ages of Anticancer Therapy: Exploring Its Role in Chemoresistance and Radiation Therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4695897/)**  
nih.gov

[1061] **[Paclitaxel chemotherapy: from empiricism to a mechanism-based formulation strategy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC1661618/)**  
nih.gov

[1062] **[Genetic variations that influence paclitaxel pharmacokinetics and intracellular effects that may contribute to chemotherapy-induced neuropathy: A narrative review](https://www.frontiersin.org/journals/pain-research/articles/10.3389/fpain.2023.1139883/full)**  
frontiersin.org

[1063] **[A whole‐body circulatory neutrophil model with application to predicting clinical neutropenia from in vitro studies - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8302245/)**  
nih.gov

[1064] **[Muscle Mass Affects Paclitaxel Systemic Exposure and May Inform Personalized Paclitaxel Dosing - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9197985/)**  
nih.gov

[1065] **[When Is It Important to Measure Unbound Drug in Evaluating Nanomedicine Pharmacokinetics? - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5118636/)**  
nih.gov

[1066] **[Pharmacokinetics and pharmacodynamics of nab-paclitaxel in patients with solid tumors: Disposition kinetics and pharmacology distinct from solvent-based paclitaxel - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4302229/)**  
nih.gov

[1067] **[Docetaxel Administered Every Two Weeks as Second-line Chemotherapy for Advanced Non-small Cell Lung Cancer: A Phase II Study](https://ar.iiarjournals.org/content/anticanres/25/6C/4713.full-text.pdf)**  
iiarjournals.org

[1068] **[Randomized Phase 2 Trial of the Oncolytic Virus Pelareorep (Reolysin) in Upfront Treatment of Metastatic Pancreatic Adenocarcinoma](https://oncolyticsbiotech.com/wp-content/uploads/2022/12/2016-Noonan-AS-GENE-AND-CELL-THERAPY-Reolysin-carbotax-in-panc.pdf)**  
oncolyticsbiotech.com

[1069] **[Safety and Tolerability of Carboplatin and Paclitaxel in Cancer Patients with HIV (AMC-078), an AIDS Malignancy Consortium (AMC) Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9355812/)**  
nih.gov

[1070] **[paclitaxel protein-bound particles for injectable suspension (albumin-bound)](https://www.accessdata.fda.gov/drugsatfda_docs/label/2023/216338s000lbl.pdf)**  
fda.gov

[1071] **[Daraxonrasib](https://www.accessdata.fda.gov/drugsatfda_docs/label/2026/220910Orig1s000lbl.pdf)**  
fda.gov

[1072] **[Paclitaxel Injection USP](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=e4be6cbf-72b9-4f7f-9b1b-459b2d35961a&type=display)**  
nih.gov

[1073] **[These highlights do not include all the information needed to use PACLITAXEL PROTEIN-BOUND PARTICLES FOR INJECTABLE SUSPENSION (ALBUMIN-BOUND) safely and effectively. See full prescribing information for PACLITAXEL PROTEIN-BOUND PARTICLES FOR INJECTABLE SUSPENSION (ALBUMIN-BOUND). PACLITAXEL protein-bound particles for injectable suspension (albumin-bound), for intravenous useInitial U.S. Approval: 2005](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=135502ff-002c-4a29-ba93-60855cf44f31&type=display)**  
nih.gov

[1074] **[IMFINZI® (durvalumab) Safety Profile & Adverse Reactions in Advanced BTCs](https://www.imfinzihcp.com/biliary-tract-cancers/safety)**  
imfinzihcp.com

[1075] **[Paclitaxel Injection, USP (Patient Information Included) Rx only](https://dailymed.nlm.nih.gov/dailymed/fda/fdaDrugXsl.cfm?setid=9e7bc2c2-a369-4c6f-9dd9-ee98ddaae833&type=display)**  
nih.gov

[1076] **[A Phase I Study of Oral Paclitaxel with a Novel P-Glycoprotein Inhibitor, HM30181A, in Patients with Advanced Solid Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4132447/)**  
nih.gov

[1077] **[Clinical pharmacokinetics and drug exposure-toxicity correlation study of docetaxel based chemotherapy in Chinese head and neck cancer patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7154422/)**  
nih.gov

[1078] **[In Vitro Evaluation of Potential Drug-Drug Interactions with Ticagrelor: Cytochrome P450 Reaction Phenotyping, Inhibition, Induc](https://www.researchgate.net/profile/Tommy-Andersson-4/publication/49702088_In_Vitro_Evaluation_of_Potential_Drug-Drug_Interactions_with_Ticagrelor_Cytochrome_P450_Reaction_Phenotyping_Inhibition_Induction_and_Differential_Kinetics/links/575943d008ae9a9c954eb9b4/In-Vitro-Evaluation-of-Potential-Drug-Drug-Interactions-with-Ticagrelor-Cytochrome-P450-Reaction-Phenotyping-Inhibition-Induction-and-Differential-Kinetics.pdf)**  
researchgate.net

[1079] **[Reference ID: 3196834 This label may not be the latest approved by FDA. For current labeling information, please visit https://](https://www.accessdata.fda.gov/drugsatfda_docs/label/2012/021660s034s035lbl.pdf)**  
fda.gov

[1080] **[ABRAXANE® for Injectable Suspension Overview | for HCPs](https://www.abraxanepro.com/about-abraxane)**  
abraxanepro.com

[1081] **[CYP3A genetic variation and taxane-induced peripheral neuropathy: a systematic review, meta-analysis, and candidate gene study](https://pharmrxiv.de/servlets/MCRFileNodeServlet/pharmrxiv_derivate_00006246/fphar-14-1178421.pdf)**  
pharmrxiv.de

[1082] **[The human hepatic metabolism of simvastatin hydroxy acid is mediated primarily by CYP3A, and not CYP2D6 - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC1884332/)**  
nih.gov

[1083] **[CYP3A4](https://www.clinpgx.org/gene/PA130/variantAnnotation)**  
clinpgx.org

[1084] **[Model of Chemotherapy-Induced Myelosuppression... : Journal of Clinical Oncology](https://www.ovid.com/journals/jclon/fulltext/00005083-200212150-00019~model-of-chemotherapy-induced-myelosuppression-with)**  
ovid.com

[1085] **[Cremophor EL: the drawbacks and advantages of vehicle selection for drug formulation - PubMed](https://pubmed.ncbi.nlm.nih.gov/11527683/)**  
nih.gov

[1086] **[Utility of Intersystem Extrapolation Factors in Early Reaction Phenotyping and the Quantitative Extrapolation of Human Liver Microsomal](https://courses.washington.edu/medch582/PDFs/2015_Oct12_Robert.pdf)**  
washington.edu

[1087] **[Protocol of the IntenSify‐Trial: An open‐label phase I trial of the CYP3A inhibitor cobicistat and the cytostatics gemcitabine and nab‐paclitaxel in patients with advanced stage or metastatic pancreatic ductal adenocarcinoma to evaluate the combination's pharmacokinetics, safety, and efficacy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10719473/)**  
nih.gov

[1088] **[CYP2C8 *3 and *4 define CYP2C8 phenotype: An approach with the substrate cinitapride - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9652446/)**  
nih.gov

[1089] **[Physiologically‐based pharmacokinetic model to predict doxorubicin and paclitaxel exposure in infants through breast milk - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10725259/)**  
nih.gov

[1090] **[Evaluation of sNfL as a Biomarker for Paclitaxel-Induced Peripheral Neurotoxicity Through an Integrated PKPD Model](https://epublications.vu.lt/object/elaba:288619852/288619852.pdf)**  
vu.lt

[1091] **[Hyperthermic Intraperitoneal Chemotherapy (HIPEC): An Overview of the Molecular and Cellular Mechanisms of Actions and Effects on Epithelial Ovarian Cancers](https://search.proquest.com/openview/820c3f4fc0f15e80c6ee20ee1c8605d8/1?pq-origsite=gscholar&cbl=2032341)**  
proquest.com

[1092] **[PACLITAXEL](https://labeling.pfizer.com/ShowLabeling.aspx?id=12868)**  
pfizer.com

[1093] **[Preoperative Paclitaxel and Concurrent Rapid- Fractionation Radiation for Resectable Pancreatic Adenocarcinoma: Toxicities, Hist](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.1033.4550&rep=rep1&type=pdf)**  
psu.edu

[1094] **[Polypharmacy driven synergistic toxicities in elderly breast cancer chemotherapy drug management and adverse drug reactions](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1654353/pdf)**  
frontiersin.org

[1095] **[A Phase II Study of Doxorubicin/Paclitaxel Plus G-CSF for Metastatic Breast Cancer | CancerNetwork](https://www.cancernetwork.com/view/phase-ii-study-doxorubicinpaclitaxel-plus-g-csf-metastatic-breast-cancer)**  
cancernetwork.com

[1096] **[A phase I study of talazoparib (BMN 673) combined with carboplatin and paclitaxel in patients with advanced solid tumors (NCI9782)](https://search.proquest.com/openview/2a9e0c3dd43b62592ff636c904b99859/1?pq-origsite=gscholar&cbl=2032540)**  
proquest.com

[1097] **[A Pharmacometric Model to Predict Chemotherapy-Induced Myelosuppression and Associated Risk Factors in Non-Small Cell Lung Cancer](https://www.mdpi.com/1999-4923/14/5/914)**  
mdpi.com

[1098] **[Chemotherapy-Induced Opportunistic Infection Among Cancer Patients Treated in the Oncology Unit of the Main Tertiary Hospital in the Maldives](https://mnjr.mnu.edu.mv/journal/article/view/204)**  
mnu.edu.mv

[1099] **[Paclitaxel, Albumin-Bound - Medical Clinical Policy Bulletins | Aetna](https://www.aetna.com/cpb/medical/data/800_899/0834.html)**  
aetna.com

[1100] **[Paclitaxel plus Eftilagimod Alpha, a Soluble LAG-3 Protein, in Metastatic, HR Breast Cancer](https://aacrjournals.org/clincancerres/article-pdf/doi/10.1158/1078-0432.CCR-23-1173/3400228/ccr-23-1173.pdf)**  
aacrjournals.org

[1101] **[Phase I Dose-Escalation Study of the Dual PI3K-mTORC1/2 Inhibitor Gedatolisib in Combination with Paclitaxel and Carboplatin in](https://www.celcuity.com/wp-content/uploads/2022/10/Colombo-2021-Phase-1-Dose-Escalation-Study-of-Gedatolisib-with-Paclitaxel-and-Carboplatin-in-Patients-with-Advanced-Solid-Tumors.pdf)**  
celcuity.com

[1102] **[Targeted therapy boosts platinum chemo for resistant ovarian cancer](https://www.facebook.com/CancerToday/posts/a-targeted-therapy-appears-to-boost-the-effectiveness-of-platinum-chemotherapy-a/1709199301211687/)**  
facebook.com

[1103] **[Paclitaxel plus Eftilagimod Alpha, a Soluble LAG-3 Protein, in Metastatic, HR Breast Cancer](https://aacrjournals.org/clincancerres/article-pdf/30/3/532/3406589/532.pdf)**  
aacrjournals.org

[1104] **[Storage & Handling | MVASI® (bevacizumab-awwb)](https://www.mvasi.com/hcp/storage-and-handling)**  
mvasi.com

[1105] **[Towards Quantitative Systems Pharmacology Models of Chemotherapy‐Induced Neutropenia - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5445232/)**  
nih.gov

[1106] **[Irinotecan hydrochloride (Onivyde) - wikidoc](https://www.wikidoc.org/index.php/Irinotecan_hydrochloride_(Onivyde))**  
wikidoc.org

[1107] **[Nab-paclitaxel for the treatment of cervical cancer: a systematic review of clinical safety and effectiveness](https://www.tandfonline.com/doi/pdf/10.1080/1120009X.2026.2625548)**  
tandfonline.com

[1108] **[A Phase 1b Dose Escalation Study of Ipafricept (OMP-54F28) in Combination with Paclitaxel and Carboplatin in Patients with Recurrent Platinum-Sensitive Ovarian Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7397408/)**  
nih.gov

[1109] **[Ayurveda-based Botanicals as Therapeutic Adjuvants in Paclitaxel-induced Myelosuppression - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8902067/)**  
nih.gov

[1110] **[ZYNYZ, INN-retifanlimab](https://www.ema.europa.eu/en/documents/product-information/zynyz-epar-product-information_en.pdf)**  
europa.eu

[1111] **[ABRAXANE® Indications and Important Safety Information](https://www.bmsaccesssupport.com/abraxane/indications-important-safety-information.html)**  
bmsaccesssupport.com

[1112] **[ABRAXANE® Safety Information | for Healthcare Professionals](https://www.abraxanepro.com/important-safety-information)**  
abraxanepro.com

[1113] **[Nanoparticle albumin-bound paclitaxel: a novel Cremphor-EL](https://search.proquest.com/openview/9a2b7718dd3bfc03efb709d44777f46c/1.pdf?pq-origsite=gscholar&cbl=54598)**  
proquest.com

[1114] **[Clinical management of adverse events in patients with human epidermal growth factor receptor 2-positive metastatic breast cancer treated with tucatinib, trastuzumab, and capecitabine | The Oncologist | Oxford Academic](https://academic.oup.com/oncolo/article/31/9/oyag330/8767765)**  
oup.com

[1115] **[Eribulin plus Pyrotinib in Trastuzumab-Resistant, HER2-Positive Advanced Breast Cancer: A Single-Arm, Multicenter Phase II Trial](https://www.tandfonline.com/doi/pdf/10.2147/DDDT.S547569)**  
tandfonline.com

[1116] **[Support and Resources for ABRAXANE® | for Healthcare Professionals](https://www.abraxanepro.com/abraxane-support-and-resources)**  
abraxanepro.com

[1117] **[A Review of Modeling Approaches to Predict Drug Response in Clinical Oncology - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5122624/)**  
nih.gov

[1118] **[Nanoparticle albumin-bound paclitaxel: a novel Cremphor-EL®®-free formulation of paclitaxel](https://search.proquest.com/openview/9a2b7718dd3bfc03efb709d44777f46c/1?pq-origsite=gscholar&cbl=54598)**  
proquest.com

[1119] **[Prospect of research and clinical application of arsenic compounds in chemotherapy for gynecological malignant tumors](https://gocm.bmj.com/content/gocm/2/1/23.full.pdf)**  
bmj.com

[1120] **[Model of Chemotherapy-Induced Myelosuppression With Parameter Consistency Across Drugs | Journal of Clinical Oncology](https://ascopubs.org/doi/10.1200/JCO.2002.02.140)**  
ascopubs.org

[1121] **[NEXAVAR Sorafenib Tosylate 200mg Film-Coated Tablet 1's price in the Philippines | MedsGo Pharmacy](https://medsgo.ph/prescription-medicines/oncology/nexavar-sorafenib-200-mg-film-coated-tablet-1s/)**  
medsgo.ph

[1122] **[AKT inhibitors in gynecologic oncology: past, present and future](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2025.1547083/full)**  
frontiersin.org

[1123] **[Prospect of research and clinical application of arsenic compounds in chemotherapy for gynecological malignant tumors](https://gocm.bmj.com/content/2/1/23)**  
bmj.com

[1124] **[Impact of Baseline Muscle Mass and Myosteatosis on the Development of Early Toxicity During First-Line Chemotherapy in Patients With Initially Metastatic Pancreatic Cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2022.878472/full)**  
frontiersin.org

[1125] **[Construction and Verification of Nomogram Model for Lung Adenocarcinoma With ≤ 5 Bone-Only Metastases Basing on Hematology Markers](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2022.858634/full)**  
frontiersin.org

[1126] **[Lean body mass and total body weight versus body surface area as determinant of docetaxel pharmacokinetics and toxicity | Authorea](https://www.authorea.com/doi/10.22541/au.164226811.14665958)**  
authorea.com

[1127] **[Physical activity as a molecular modulator to enhance immunotherapy and drug sensitivity in the endometrial cancer–comorbidity continuum - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13384861/)**  
nih.gov

[1128] **[Artificial intelligence–assisted rectus femoris ultrasound vs. L3 computed tomography for sarcopenia assessment in oncology pa](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2025.1678989/pdf)**  
frontiersin.org

[1129] **[Prehabilitation during neoadjuvant chemotherapy in advanced ovarian cancer is associated with improved surgical candidacy and ch](https://www.binasss.sa.cr/ago26/35.pdf)**  
binasss.sa.cr

[1130] **[Evaluation of alternate size descriptors for dose calculation of anticancer drugs in the obese - PubMed](https://pubmed.ncbi.nlm.nih.gov/17947717/)**  
nih.gov

[1131] **[Visceral Adipose Mass and Radiation Pneumonitis After Concurrent Chemoradiotherapy in Patients With Non-small-cell Lung Cancer](https://www.cancerdiagnosisprognosis.org/storage/cdp/1/2/cdp-1-61.pdf)**  
cancerdiagnosisprognosis.org

[1132] **[Sarcopenia Is an Independent Prognostic Factor for Squamous Cell Carcinoma of the Cervix Treated With Concurrent Chemoradiotherapy](https://ar.iiarjournals.org/content/anticanres/42/10/4887.full-text.pdf)**  
iiarjournals.org

[1133] **[Psoas muscle index at the fifth lumbar vertebra as a predictor of survival in epithelial ovarian cancers](https://pdfs.semanticscholar.org/51c5/447abbc8be4488fabcc2eaee206b30db08eb.pdf)**  
semanticscholar.org

[1134] **[Computed Tomography-assessed Skeletal Muscle Index and Skeletal Muscle Radiation Attenuation in Patients With Ovarian Cancer Treated With Primary Surgery Followed by Platinum-based Chemotherapy: A Single-center Italian Study | Anticancer Research](https://ar.iiarjournals.org/content/42/2/947)**  
iiarjournals.org

[1135] **[Images of coronal CT for the evaluation of the psoas muscle areas of 3...](https://www.researchgate.net/figure/mages-of-coronal-CT-for-the-evaluation-of-the-psoas-muscle-areas-of-3-patients-with_fig3_352926092)**  
researchgate.net

[1136] **[umcutrecht.nl](https://researchinformation.umcutrecht.nl/files/63330493/156198_laura_molenaarpdf_6208188fb92b5.pdf)**  
umcutrecht.nl

[1137] **[Physical activity as a molecular modulator to enhance immunotherapy and drug sensitivity in the endometrial cancer–comorbidity](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1791875/pdf)**  
frontiersin.org

[1138] **[Lean Body Mass and Total Body Weight Versus Body... : Therapeutic Drug Monitoring](https://www.ovid.com/jnls/drug-monitoring/fulltext/10.1097/ftd.0000000000001029~lean-body-mass-and-total-body-weight-versus-body-surface)**  
ovid.com

[1139] **[The quantification of body composition using computed tomography (CT)... | Download Scientific Diagram](https://www.researchgate.net/figure/The-quantification-of-body-composition-using-computed-tomography-CT-scan-at-the-level_fig1_353271843)**  
researchgate.net

[1140] **[Paclitaxel and carboplatin (PC, CarboTaxol) | Cancer Research UK](https://www.cancerresearchuk.org/about-cancer/treatment/drugs/pc-paclitaxel-carboplatin)**  
cancerresearchuk.org

[1141] **[252-Ovarian advanced cARBOplatin and PACLitaxel three weekly | eviQ](https://www.eviq.org.au/getmedia/13130ca3-9273-478f-82d4-aef0fd38d9dd/ID-252-Ovarian-advanced-cARBOplatin-and-PACLitaxel-three-weekly-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[1142] **[Pretreatment computed tomography-defined sarcopenia, treatment-associated muscle loss and survival in cervical cancer: a systematic review and meta-analysis | Authorea](https://www.authorea.com/doi/10.22541/au.169273813.33679971)**  
authorea.com

[1143] **[Relationship between computed tomography defined lean body mass (LBM)... | Download Scientific Diagram](https://www.researchgate.net/figure/Relationship-between-computed-tomography-defined-lean-body-mass-LBM-and-body-surface_fig1_292115411)**  
researchgate.net

[1144] **[Exploratory analysis of the association between body composition albumin-bound paclitaxel induced peripheral neuropathy](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1644444/full)**  
frontiersin.org

[1145] **[Artificial intelligence–assisted rectus femoris ultrasound vs. L3 computed tomography for sarcopenia assessment in oncology patients: establishing diagnostic cut-offs for muscle mass and quality](https://pmc.ncbi.nlm.nih.gov/articles/PMC12509685/)**  
nih.gov

[1146] **[Do body composition parameters correlate with response to targeted therapy in ER+/HER2- metastatic breast cancer patients? Role of sarcopenia and obesity](https://iris.uniroma1.it/retrieve/3b1ccc87-ff4a-4a17-8cbd-2813343235e5/Kripa_Do%20body%20composition_2022.pdf)**  
uniroma1.it

[1147] **[Low skeletal muscle mass is predictive of dose-limiting toxicities in head and neck cancer patients undergoing low-dose weekly c](https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0282015&type=printable)**  
plos.org

[1148] **["Understanding the Role of Diet, Body Composition, and Exercise across " by Anlan Cao](https://elischolar.library.yale.edu/gsas_dissertations/1311/)**  
yale.edu

[1149] **[Determinants of skeletal muscle loss during initial treatment in patients with ovarian cancer: a brief report](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1794363/pdf)**  
frontiersin.org

[1150] **[Computed Tomography-assessed Skeletal Muscle Index and Skeletal Muscle Radiation Attenuation in Patients With Ovarian Cancer Tre](https://search.proquest.com/openview/bb647037846e89f6327979770839eba2/1.pdf?pq-origsite=gscholar&cbl=2049060)**  
proquest.com

[1151] **[Risk Factors Predicting Chemotherapy-induced Severe Neutropenia and Outcome in Advanced Stage Non-small Cell Lung Cancer](http://waocp.com/journal/index.php/apjcc/article/view/867/2038)**  
waocp.com

[1152] **[Association Between Body Mass Index and Hematotoxicity in Gynecological Cancer Patients Receiving Paclitaxel-Carboplatin Therapy: A Retrospective Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12820743/)**  
nih.gov

[1153] **[The role of diet, obesity and body composition in epithelial ovarian cancer development and progression: Mechanisms and therapeutic implications](https://pmc.ncbi.nlm.nih.gov/articles/PMC11982496/)**  
nih.gov

[1154] **[Addressing Post-Acute COVID-19 Syndrome in Cancer Patients, from Visceral Obesity and Myosteatosis to Systemic Inflammation: Implications in Cardio-Onco-Metabolism - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11351439/)**  
nih.gov

[1155] **[Low skeletal muscle mass is predictive of dose-limiting toxicities in head and neck cancer patients undergoing low-dose weekly cisplatin chemoradiotherapy | PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0282015)**  
plos.org

[1156] **[Predictive efficacy of rectus abdominis muscle and psoas major muscle thickness for postoperative morbidity in patients](https://www.jtgga.org/pdf/a5223c9c-50f0-490d-b293-6a74c2af8d3b/articles/jtgga.galenos.2025.2025-4-6/121-129.pdf)**  
jtgga.org

[1157] **[Skeletal Muscle Radiation Attenuation at C3 Predicts Survival in Head and Neck Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12562968/)**  
nih.gov

[1158] **[Prospective evaluation of dynamic changes in L3 skeletal muscle index and chemotherapy-induced peripheral neuropathy during albumin-bound paclitaxel chemotherapy](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1844651/full)**  
frontiersin.org

[1159] **[Physical activity as a molecular modulator to enhance immunotherapy and drug sensitivity in the endometrial cancer–comorbidity continuum](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1791875/full)**  
frontiersin.org

[1160] **[Standardization of Body Composition Status in Patients with Advanced Urothelial Tumors: The Role of a CT-Based AI-Powered Software for the Assessment of Sarcopenia and Patient Outcome Correlation - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10251974/)**  
nih.gov

[1161] **[Change in skeletal muscle mass during systemic cancer treatment: a systematic review and meta-analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13221715/)**  
nih.gov

[1162] **[Rethinking nutritional risk in cancer: muscle quality, myosteatosis, and prognosis - Jiang](https://hbsn.amegroups.org/article/view/154324/html)**  
amegroups.org

[1163] **[Synergy of Body Composition, Exercise Oncology and Pharmacokinetics: A Narrative Review in Personalizing Paclitaxel Treatment for Breast Cancer](https://www.preprints.org/frontend/manuscript/93132d1622a48ad8ba6cb1862f7ca36d/download_pub)**  
preprints.org

[1164] **[Non small cell lung cancer locally advanced or metastatic cARBOplatin and PACLitaxel](https://www.eviq.org.au/getmedia/747904fd-02b2-4e8e-8be9-5da0e06a1a03/ID-238-Respiratory-NSCLC-Metastatic-Carboplatin-and-Paclitaxel-protocol-and-PI.pdf.aspx)**  
eviq.org.au

[1165] **[Determinants of skeletal muscle loss during initial treatment in patients with ovarian cancer: a brief report - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13035792/)**  
nih.gov

[1166] **[Exploratory analysis of the association between body composition albumin-bound paclitaxel induced peripheral neuropathy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12920509/)**  
nih.gov

[1167] **[The influence of body mass index on the tolerability and effectiveness of full-weight-based paclitaxel chemotherapy in women with early-stage breast cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9464742/)**  
nih.gov

[1168] **[Dose Determination for Hydrophilic and Lipophilic Drugs for Chemotherapy and Immunotherapy](https://austinpublishinggroup.com/clinical-medicine/fulltext/ajcm-v5-id1033.php)**  
austinpublishinggroup.com

[1169] **[Weight Change During Chemotherapy as a Potential Prognostic Factor for Stage Iii Epithelial Ovarian Carcinoma: A Gynecologic Oncology Group Study](https://pmc.ncbi.nlm.nih.gov/articles/PMC2517223/)**  
nih.gov

[1170] **[Carboplatin | Cancer drugs | Cancer Research UK](https://www.cancerresearchuk.org/about-cancer/treatment/drugs/carboplatin)**  
cancerresearchuk.org

[1171] **[](https://certdemy.com/certified-professional-ergonomist-cpe-exam-quiz-51/)**

[1172] **[YUHSpace](https://ir.ymlib.yonsei.ac.kr/)**  
yonsei.ac.kr

[1173] **[The Mitochondria-Targeting Agent MitoQ Improves Muscle Atrophy, Weakness and Oxidative Metabolism in C26 Tumor-Bearing Mice](https://search.proquest.com/openview/380b4fe8d8bbeafb5627fc0679bffccd/1?pq-origsite=gscholar&cbl=7426802)**  
proquest.com

[1174] **[Calvert Formula, Gates (m) - Calculadora Médica - Vera](https://verahealth.ai/pt/calculate/aucf)**  
verahealth.ai

[1175] **[Therapeutic Carbohydrate Restriction as a Metabolic Modality for the Prevention and Treatment of Abnormal Uterine Bleeding](https://pdfs.semanticscholar.org/8112/c3919fa03b6b2985c0fb5711b2049b692cc4.pdf)**  
semanticscholar.org

[1176] **[Paclitaxel-Induced Bowel Perforation: A Rare Cause of Acute Abdomen | Case Reports in Gastroenterology | Karger Publishers](https://karger.com/crg/article/14/3/687/87240/Paclitaxel-Induced-Bowel-Perforation-A-Rare-Cause)**  
karger.com

[1177] **[Energy Balance in Advanced Breast Cancer: Extending Beyond the Curative Setting - Hematology & Oncology](https://www.hematologyandoncology.net/archives/december-2022/energy-balance-in-advanced-breast-cancer-extending-beyond-the-curative-setting/)**  
hematologyandoncology.net

[1178] **[Chemotherapy may lead to mitochondrial dysfunction in skeletal muscle | ScienceDaily](https://www.sciencedaily.com/releases/2018/10/181004131819.htm)**  
sciencedaily.com

[1179] **[An up-to-date view of paclitaxel-induced peripheral neuropathy](https://www.ovid.com/jnls/cancerjournal/fulltext/10.4103/jcrt.jcrt_1982_22~an-up-to-date-view-of-paclitaxel-induced-peripheral)**  
ovid.com

[1180] **[Calvert Formula, Gates (m) - Medical Calculator - Vera](https://verahealth.ai/calculate/aucf)**  
verahealth.ai

[1181] **[A Single Axial Slice of the Sternocleidomastoids and Paravertebral Muscles Associated with Worse Local Progression-Free Survival and Severe Toxicity in Sarcopenic Head and Neck Cancer Patients Undergoing Radiotherapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8942181/)**  
nih.gov

[1182] **[Breast Cancer Endocrine Therapy Promotes Weight Gain With Distinct Adipose Tissue Effects in Lean and Obese Female Mice](https://pmc.ncbi.nlm.nih.gov/articles/PMC8455348/)**  
nih.gov

[1183] **[The effect of skeletal muscle mass on dose-limiting toxicities during (chemo)radiotherapy in patients with head and neck cancer:](https://www.sioechcf.it/wp-content/uploads/2025/02/The-effect-of-skeletal-muscle-mass-on-dose-limiting-toxicities-during.pdf)**  
sioechcf.it

[1184] **[Is cachexia associated with chemotherapy toxicities in gastrointestinal cancer patients? A prospective study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6463470/)**  
nih.gov

[1185] **[Study: Chemotherapy drugs may promote muscle mitochondrial dysfunction](https://www.news-medical.net/news/20181005/Study-Chemotherapy-drugs-may-promote-muscle-mitochondrial-dysfunction.aspx)**  
news-medical.net

[1186] **[Crocetin Impairs the Cytochrome P450 Epoxygenase Pathway toward Potentiating the Therapeutic Efficacy of Paclitaxel in Metastatic Breast Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12529375/)**  
nih.gov

[1187] **[Pseudo-AKI associated with targeted anti-cancer agents&#x2014;the truth is in the eye of the filtration marker](https://lirias.kuleuven.be/retrieve/45e61be5-d385-4a6f-8348-5f3c0d572760)**  
kuleuven.be

[1188] **[Low skeletal muscle mass is a predictive factor for chemotherapy dose- limiting toxicity in patients with locally advanced](https://dspace.library.uu.nl/server/api/core/bitstreams/c6130e53-02b1-4f96-85ad-8a35c0a251d4/content)**  
uu.nl

[1189] **[Novel Treatments for Obesity: Implications for Cancer Prevention and Treatment - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10490004/)**  
nih.gov

[1190] **[Low skeletal muscle mass is predictive of dose-limiting toxicities in head and neck cancer patients undergoing low-dose weekly cisplatin chemoradiotherapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9942991/)**  
nih.gov

[1191] **[Catheter Based Intraperitoneal Administration of Paclitaxel for Peritoneal Metastases From Gastrointestinal Cancer](https://www.preprints.org/frontend/manuscript/f8cdf195927f76a3eb66f17f0898b09c/download_pub)**  
preprints.org

[1192] **[Loganin, an Iridoid Glycoside, Alleviates Paclitaxel‐Induced Skeletal Muscle Toxicity by Enhancing Mitochondrial Function, Boosting Antioxidant Defenses, and Reducing Cellular Senescence - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13147941/)**  
nih.gov

[1193] **[Addressing Chemoresistance in Lung Cancer: Pathways and Therapeutic Approaches | Journal of Bio-X Research](https://mednexus.org/doi/full/10.34133/jbioxresearch.0056)**  
mednexus.org

[1194] **[Association between low temporalis muscle thickness and chemoradiotherapy-induced leukopenia in head and neck squamous cell carc](https://www.tandfonline.com/doi/pdf/10.1080/00016489.2026.2693163)**  
tandfonline.com

[1195] **[Low skeletal muscle mass predicts poor prognosis for patients with stage III cervical cancer on concurrent chemoradiotherapy](https://search.proquest.com/openview/9bfd4bba4197d0d7a7a0a32155854d93/1.pdf?pq-origsite=gscholar&cbl=105601)**  
proquest.com

[1196] **[A Single Axial Slice of the Sternocleidomastoids and Paravertebral Muscles Associated with Worse Local Progression-Free Survival](https://search.proquest.com/openview/f9b60d191691d138f6c34aaef2b0f150/1.pdf?pq-origsite=gscholar&cbl=2045583)**  
proquest.com

[1197] **[The impact of poor metabolic health on aggressive breast cancer: adipose tissue and tumor metabolism](https://www.frontiersin.org/journals/endocrinology/articles/10.3389/fendo.2023.1217875/full)**  
frontiersin.org

[1198] **[Cardiopulmonary Complications in Obese Patients with Gynecologic Cancer: A Narrative Review](https://search.proquest.com/openview/244377e5a0be355c7b1441c50800ee55/1?pq-origsite=gscholar&cbl=2032373)**  
proquest.com

[1199] **[Catheter Based Intraperitoneal Administration of Paclitaxel for Peritoneal Metastases from Gastrointestinal Cancer[v1] | Preprints.org](https://www.preprints.org/manuscript/202606.0429)**  
preprints.org

[1200] **[Doxorubicin-dependent skeletal muscle atrophy: exercise and mitochondrial dysfunction | 2024, Volume 59, Issue 1 | Turkish Journal of Sports Medicine](https://journalofsportsmedicine.org/full-text/725/eng)**  
journalofsportsmedicine.org

[1201] **[REVIEW Cytochrome P450: Polymorphisms and Roles in Cancer, Diabetes and Atherosclerosis](https://journal.waocp.org/article_66160_153b8fc08b64907951c519e8b4f95a40.pdf)**  
waocp.org

[1202] **[Effects of weight loss and sarcopenia on response to chemotherapy, quality of life, and survival](https://search.proquest.com/openview/6eb6aad0d7e70b935eb31c732b5208cf/1.pdf?pq-origsite=gscholar&cbl=105601)**  
proquest.com

[1203] **[Overweight as a Favorable Clinical Biomarker for Checkpoint Inhibitor Therapy Response in Recurrent Gynecologic Cancer Patients](https://www.mdpi.com/2218-273x/11/11/1700)**  
mdpi.com

[1204] **[Effects of weight loss and sarcopenia on response to chemotherapy, quality of life, and survival](https://search.proquest.com/openview/6eb6aad0d7e70b935eb31c732b5208cf/1?pq-origsite=gscholar&cbl=105601)**  
proquest.com

[1205] **[search](https://www.asco.org/search?filters=%7B%22contentTypes%22:%5B%22Presentation%22%5D%7D&sortBy=Newest)**  
asco.org

[1206] **[How Obesity Affects Drugs Used to Treat GI Cancers](https://www.uspharmacist.com/article/how-obesity-affects-drugs-used-to-treat-gi-cancers)**  
uspharmacist.com

[1207] **[Role of Systemic Inflammatory Reaction in Female Genital Organ Malignancies](https://www.dovepress.com/article/download/66779)**  
dovepress.com

[1208] **[西北地区一线患者肌肉流失,化疗诱导神经毒性及其对生存的影响](https://www.hanspub.org/journal/paperinformation?paperID=137396)**  
hanspub.org

[1209] **[Exploring the implications of modified advanced lung cancer inflammation index on outcomes in patients with advanced non-small c](https://www.explorationpub.com/uploads/Article/A1002172/1002172.pdf)**  
explorationpub.com

[1210] **[MDCalc | Services Toolbox](https://www.health-toolbox.com/Services/MDCalc)**  
health-toolbox.com

[1211] **[RBFHSS](https://jhphs.org/sbrafh/article/download/823/700/9324)**  
jhphs.org

[1212] **[Prediction of hematologic toxicity in luminal type breast cancer patients receiving neoadjuvant chemotherapy using CT L1 level skeletal muscle index - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11016056/)**  
nih.gov

[1213] **[Clinical calculators — The Cardiovascular](https://cardvasc.org/docs/tools/calculators)**  
cardvasc.org

[1214] **[Pharmacokinetics of cancer therapeutics and energy balance: the role of diet intake, energy expenditure, and body composition | JNCI Monographs | Oxford Academic](https://academic.oup.com/jncimono/article/2023/61/3/7150911)**  
oup.com

[1215] **[CT-Based Sarcopenic Nomogram for Predicting Progressive Disease in Advanced Non-Small-Cell Lung Cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2021.643941/full)**  
frontiersin.org

[1216] **[Integrated Evaluation of Inflammatory, Nutritional, and Sarcopenia Markers to Predict Survival in Metastatic Breast Cancer Patient](https://iv.iiarjournals.org/content/invivo/37/2/811.full.pdf)**  
iiarjournals.org

[1217] **[Pharmacokinetics of cancer therapeutics and energy balance: the role of diet intake, energy expenditure, and body composition](https://pmc.ncbi.nlm.nih.gov/articles/PMC10157766/)**  
nih.gov

[1218] **[Appropriate Systemic Therapy Dosing for Obese Adult Patients With Cancer: ASCO Guideline Update | Journal of Clinical Oncology](https://ascopubs.org/doi/10.1200/JCO.21.00471)**  
ascopubs.org

[1219] **[Exploring the implications of modified advanced lung cancer inflammation index on outcomes in patients with advanced non-small cell lung cancer](https://www.explorationpub.com/Journals/etat/Article/1002172)**  
explorationpub.com

[1220] **[Progress in Applicability of Scoring Systems Based on Nutritional and Inflammatory Parameters for Ovarian Cancer](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2022.809091/full)**  
frontiersin.org

[1221] **[cAttendee](https://cattendee.abstractsonline.com/meeting/20618/Session/88)**  
abstractsonline.com

[1222] **[Therapeutic drug monitoring for cytotoxic anticancer drugs: Principles and evidence-based practices](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2022.1015200/full)**  
frontiersin.org

[1223] **[Bidirectional crosstalk between sleep disorders and gynecological cancers: unraveling molecular synergies and precision therapeutics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12679473/)**  
nih.gov

[1224] **[Nanoparticles Loaded with Docetaxel and Resveratrol as an Advanced Tool for Cancer Therapy](https://search.proquest.com/openview/1e19fbd347301be5303d0c123fdcc722/1?pq-origsite=gscholar&cbl=2032426)**  
proquest.com

[1225] **[Impact of physical exercise in cancer survivors during and after antineoplastic treatments - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5862633/)**  
nih.gov

[1226] **[Side Effects of Cancer Treatment (Cancer Surgery, Chemotherapy, Radiation Therapy) | PM&R KnowledgeNow](https://now.aapmr.org/side-effects-of-treatment-cancer-surgery-chemotheraphy-radiation-therapy/)**  
aapmr.org

[1227] **[Bidirectional crosstalk between sleep disorders and gynecological cancers: unraveling molecular synergies and precision therapeutics](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2025.1717587/full)**  
frontiersin.org

[1228] **[Nanoparticles Loaded with Docetaxel and Resveratrol as an Advanced Tool for Cancer Therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9138983/)**  
nih.gov

[1229] **[Body Mass Index Does Not Predict High Miller–Payne Response to Neoadjuvant Chemotherapy in Stage II–III Breast Cancer: A Single-Center Retrospective Cohort Study of 647 Patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13163852/)**  
nih.gov

[1230] **[Risk Factors of Chemotherapy-Induced Thrombocytopenia After Oxaliplatin-Containing Chemotherapy for Gastrointestinal Malignancies - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11347477/)**  
nih.gov

[1231] **[Cancer Management Chapter 4: Small-cell lung cancer, mesothelioma, and thymoma | CancerNetwork](https://www.cancernetwork.com/view/cancer-management-chapter-4-small-cell-lung-cancer-mesothelioma-and-thymoma)**  
cancernetwork.com

[1232] **[420-Oesophagitis | eviQ](https://www.eviq.org.au/clinical-resources/side-effect-and-toxicity-management/gastrointestinal/420-oesophagitis)**  
eviq.org.au

[1233] **[Chemotherapy-Induced Peripheral Neuropathy: A Current Review - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5656281/)**  
nih.gov

[1234] **[Ivermectin Dosage for Cancer: Protocols & Safety Guide](https://www.sanarelab.science/ivermectin-dosage-cancer-protocols-safety-guide/)**  
sanarelab.science

[1235] **[Toxicity outcomes of concurrent radiotherapy with adjuvant capecitabine in triple-negative breast cancer (TROD 06-24) - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13373112/)**  
nih.gov

[1236] **[Katherine Pulman's research while affiliated with University of Toronto and other places](https://www.researchgate.net/scientific-contributions/Katherine-Pulman-2084170693)**  
researchgate.net

[1237] **[Prognostic value of changes in skeletal muscle index on serial computed tomography scans for overall survival in patients with advanced non-small cell lung cancer: a single-center retrospective study - Zhou - Journal of Thoracic Disease](https://jtd.amegroups.org/article/view/125903/html)**  
amegroups.org

[1238] **[Multi-source data approach for personalized outcome prediction in lung cancer screening: update from the NELSON trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC10082103/)**  
nih.gov

[1239] **[Ovarian Cancer Management in the Oldest Old: Improving Outcomes and Tailoring Treatments - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5614329/)**  
nih.gov

[1240] **[Exploring Bevacizumab's Role in Gynecological Cancers: An Up-to-Date Narrative Review Focusing on Ovarian Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11830232/)**  
nih.gov

[1241] **[Intrapericardial corticosteroid therapy for recurrent malignant pericardial effusion: a case series - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13151154/)**  
nih.gov

[1242] **[Intravenous contrast media-related variations in CT-derived body composition metrics: associations with sex and adipose tissue | British Journal of Radiology | Oxford Academic](https://academic.oup.com/bjr/advance-article/doi/10.1093/bjr/tqag190/8762936)**  
oup.com

[1243] **[AI-Driven Advances in Cancer Diagnosis and Treatment – 17–18 Page Review](https://wjpsronline.com/images/cc9d6a9f29924bee8d5ecdebf234dea0.pdf)**  
wjpsronline.com

[1244] **[Early capecitabine metronomic chemotherapy improves patient prognosis and safety in early-stage triple-negative breast cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12808031/)**  
nih.gov

[1245] **[Personalized Risk Analysis to Improve the Psychological Resilience of Women Undergoing Treatment for Breast Cancer: Development of a Machine Learning–Driven Clinical Decision Support Tool - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10337304/)**  
nih.gov

[1246] **[Precision Medicine and the Role of Biomarkers of Radiotherapy Response in Breast Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7193869/)**  
nih.gov

[1247] **[Intensity-Modulated Radiation Therapy for Anal Cancer | CancerNetwork](https://www.cancernetwork.com/view/intensity-modulated-radiation-therapy-anal-cancer)**  
cancernetwork.com

[1248] **[Caelyx (Pegylated Liposomal Doxorubicin Hydrochloride Injection): Side Effects, Uses, Dosage, Interactions, Warnings](https://www.rxlist.com/caelyx-drug.htm)**  
rxlist.com

[1249] **[Sarcopenia as a Marker of Immunometabolic Vulnerability in Pancreatic Ductal Adenocarcinoma](https://search.proquest.com/openview/34be3ed1a4613669ea6421d5e23d0759/1?pq-origsite=gscholar&cbl=2032421)**  
proquest.com

[1250] **[Sarcopenia in head-and-neck malignancy: A narrative review](https://www.ovid.com/jnls/crst/fulltext/10.4103/crst.crst_17_26~sarcopenia-in-head-and-neck-malignancy-a-narrative-review)**  
ovid.com

[1251] **[Genetic Complementation of ATP Synthase Deficiency Due to Dysfunction of TMEM70 Assembly Factor in Rat](https://www.mdpi.com/2227-9059/10/2/276)**  
mdpi.com

[1252] **[Novel Biomarkers and Imaging Tests for Acute Kidney Injury Diagnosis in Patients with Cancer](https://www.ovid.com/jnls/kidney360/pdf/10.34067/kid.0000000660~novel-biomarkers-and-imaging-tests-for-acute-kidney-injury)**  
ovid.com

[1253] **[What Types of Cancer Cause Low Hemoglobin?](https://www.patientpower.info/navigating-cancer/what-cancer-types-cause-low-hemoglobin)**  
patientpower.info

[1254] **[Pancreas Cancer‐Associated Weight Loss - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC6516128/)**  
nih.gov

[1255] **[Sarcopenia in the Older Adult With Cancer : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco.21.00102~sarcopenia-in-the-older-adult-with-cancer)**  
ovid.com

[1256] **[Nucleoside Reverse Transcriptase Inhibitor (NRTI)-Induced Neuropathy and Mitochondrial Toxicity: Limitations of the Poly-γ Hypothesis and the Potential Roles of Autophagy and Drug Transport - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11677988/)**  
nih.gov

[1257] **[Novel Biomarkers and Imaging Tests for Acute Kidney Injury Diagnosis in Patients with Cancer](https://journals.lww.com/kidney360/fulltext/10.34067/kid.0000000660~novel-biomarkers-and-imaging-tests-for-acute-kidney-injury)**  
lww.com

[1258] **[Factors Associated With High Risk for Chemotherapy-Induced Myelotoxicity](https://www.researchgate.net/figure/Factors-Associated-With-High-Risk-for-Chemotherapy-Induced-Myelotoxicity_fig3_264055898)**  
researchgate.net

[1259] **[Nutritional status, body composition and diet quality in children with cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2024.1389657/full)**  
frontiersin.org

[1260] **[Comprehensive metabolomics study identifies SN-38 organ specific toxicity in mice](https://d-nb.info/1371513805/34)**  
d-nb.info

[1261] **[Immature Granulocytes: What Are They?](https://www.patientpower.info/navigating-cancer/immature-granulocytes)**  
patientpower.info

[1262] **[Association of Sarcopenia With Toxicity and Survival in Postoperative Recurrent Esophageal Squamous Cell Carcinoma Patients Receiving](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2021.655071/pdf)**  
frontiersin.org

[1263] **[Sarcopenia in the Older Adult With Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8260902/)**  
nih.gov

[1264] **[Cellular consequences of metformin action at the mitochondria.... | Download Scientific Diagram](https://www.researchgate.net/figure/Cellular-consequences-of-metformin-action-at-the-mitochondria-Metformin-enters-the-cell_fig2_267730142)**  
researchgate.net

[1265] **[Medical Calc](https://www.medicalcalc.help/)**  
medicalcalc.help

[1266] **[The three interactive layers of intestinal barrier. The luminal layer... | Download Scientific Diagram](https://www.researchgate.net/figure/The-three-interactive-layers-of-intestinal-barrier-The-luminal-layer-consists-of-the_fig1_369688988)**  
researchgate.net

[1267] **[CHIP and CCUS: Symptoms, Diagnosis and Treatment](https://www.patientpower.info/navigating-cancer/chip-and-ccus-symptoms-diagnosis-and-treatment)**  
patientpower.info

[1268] **[Evaluation of body composition using CT image. Preoperative axial CT... | Download Scientific Diagram](https://www.researchgate.net/figure/Evaluation-of-body-composition-using-CT-image-Preoperative-axial-CT-image-at-the-level_fig4_339636700)**  
researchgate.net

[1269] **[Low muscle mass measured at T12 is a prognostic biomarker in unresectable oesophageal cancers receiving chemoradiotherapy](https://christie.openrepository.com/server/api/core/bitstreams/6ed15a51-7239-482c-86e7-2ccc53b48e45/content)**  
openrepository.com

[1270] **[Drug‐related sarcopenia as a secondary sarcopenia - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11503558/)**  
nih.gov

[1271] **[Cancer Cachexia Rehabilitation in a Novel Outpatient Clinical Program](https://www.ovid.com/jnls/ajpmr/fulltext/10.1097/phm.0000000000002817~cancer-cachexia-rehabilitation-in-a-novel-outpatient)**  
ovid.com

[1272] **[A rare adverse effect while treating lung adenocarcinoma](https://www.pneumon.org/pdf-137156-66063?filename=A-rare-adverse-effect-whi.pdf)**  
pneumon.org

[1273] **[Assessment of GFR in Patients with Cancer: A Statement from the American Society of Onco-Nephrology](https://digitalcommons.library.tmc.edu/cgi/viewcontent.cgi?article=4540&context=uthmed_docs)**  
tmc.edu

[1274] **[Cycloastragenol in inflammation-related diseases: mechanisms, pharmacokinetics, and translational prospects](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1732996/full)**  
frontiersin.org

[1275] **[Regulatory Role of the Adipose Microenvironment on Ovarian Cancer Progression - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9101128/)**  
nih.gov

[1276] **[Cancer Chemotherapy for Pediatric Patients | Oncohema Key](https://oncohemakey.com/cancer-chemotherapy-for-pediatric-patients/)**  
oncohemakey.com

[1277] **[Taxol (paclitaxel) injection label](https://www.accessdata.fda.gov/drugsatfda_docs/label/2011/020262s049lbl.pdf)**  
fda.gov

[1278] **[Integrating CT radiomics and transcriptomics: a biologically- informed machine learning model for predicting chemotherapy response in advanced laryngeal cancer](https://pdfs.semanticscholar.org/19c9/d1dfd4fd4277735e6b067def7be73fcd4cd3.pdf)**  
semanticscholar.org

[1279] **[Remote assessment of cognition and quality of life following radiotherapy for glioma: deep-learning-based predictive models and MRI correlates](https://pmc.ncbi.nlm.nih.gov/articles/PMC10071464/)**  
nih.gov

[1280] **[Pretherapeutic radiological sarcopenia in pancreatic ductal adenocarcinoma: a narrative review](https://www.tandfonline.com/doi/pdf/10.1080/20565623.2026.2728654)**  
tandfonline.com

[1281] **[Interactions between Food and Drugs, and Nutritional Status in Renal Patients: A Narrative Review](https://search.proquest.com/openview/f42670afc44157f17aa38784ad29deaf/1.pdf?pq-origsite=gscholar&cbl=2032353)**  
proquest.com

[1282] **[Mechanisms of gut microbiota in host fat deposition: metabolites, signaling pathways, and translational applications](https://www.frontiersin.org/journals/microbiology/articles/10.3389/fmicb.2025.1675155/full)**  
frontiersin.org

[1283] **[Detoxification Genes: CYP450, Phase II, and Toxins](https://www.geneticlifehacks.com/detoxification-genes/)**  
geneticlifehacks.com

[1284] **[Synergy of Body Composition, Exercise Oncology, and Pharmacokinetics: A Narrative Review of Personalizing Paclitaxel Treatment for Breast Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12025660/)**  
nih.gov

[1285] **[Pharmacogenetics | Veterian Key](https://veteriankey.com/pharmacogenetics/)**  
veteriankey.com

[1286] **[Arava: Uses, Side Effects & Dosage | Healio](https://www.healio.com/clinical-guidance/drugs/leflunomide)**  
healio.com

[1287] **[Transformer-based skeletal muscle deep-learning model for survival prediction in gastric cancer patients after curative resectio](https://d-nb.info/1374487449/34)**  
d-nb.info

[1288] **[Prognosticating salvage stereotactic radiosurgery outcomes in relapsed primary central nervous system lymphoma: A machine learning-driven decision tree analysis](https://pmc.ncbi.nlm.nih.gov/articles/PMC12329516/)**  
nih.gov

[1289] **[Machine learning to predict osteoradionecrosis in head and neck cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1955800/pdf)**  
frontiersin.org

[1290] **[Associations of subcutaneous fat area and Systemic Immune-inflammation Index with survival in patients with advanced gastric cancer receiving dual PD-1 and HER2 blockade](https://jitc.bmj.com/content/11/6/e007054)**  
bmj.com

[1291] **[Buds and Bugs: A Fascinating Tale of Gut Microbiota and Cannabis in the Fight against Cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10815411/)**  
nih.gov

[1292] **[Mass Spectrum of LC-MS/MS fragmentation pattern of main substance, gallic acid (MW 170), from C. gladiata extract (full scan in negative ion mode).](https://www.researchgate.net/figure/Mass-Spectrum-of-LC-MS-MS-fragmentation-pattern-of-main-substance-gallic-acid-MW-170_fig4_367371384)**  
researchgate.net

[1293] **[Taxane treatment outcomes in histologically characterized Algerian lung cancer patients: a population-specific exploratory study of CYP3A4 , CYP2C8 , and ABCG2 variants](https://www.polishjournalofpathology.com/Taxane-treatment-outcomes-in-histologically-characterized-Algerian-lung-cancer-patients,221941,0,2.html)**  
polishjournalofpathology.com

[1294] **[Appropriate Chemotherapy Dosing for Obese Adult... : Journal of Clinical Oncology](https://www.ovid.com/jnls/ascojco/fulltext/10.1200/jco.2011.39.9436~appropriate-chemotherapy-dosing-for-obese-adult-patients)**  
ovid.com

[1295] **[An XGBoost Machine Learning Based Model for Predicting Ki-67 Value ≥ 15% in T2NXM0 Stage Primary Breast Cancer Receiving Neoadjuvant Chemotherapy Using Clinical Data and Delta-Radiomic Features on Ultrasound Images and Overall Survival Analysis: A 5-Year Postoperative Follow-Up Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11551478/)**  
nih.gov

[1296] **[Strategies for prediction and mitigation of radiation-induced liver toxicity - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC5868188/)**  
nih.gov

[1297] **[Interpretable early mortality prediction in oncology ICU patients: A dual-cohort validation of a LASSO–XGBoost–SHAP framework - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13342384/)**  
nih.gov

[1298] **[Role of Machine Learning-Based CT Body Composition in Risk Prediction and Prognostication: Current State and Future Directions](https://search.proquest.com/openview/3ded5a1dcf812f6bd573c768badc3199/1?pq-origsite=gscholar&cbl=2032410)**  
proquest.com

[1299] **[GENETIC VARIATIONS AND CHEMOTHERAPY INDUCED-TOXICITY IN BREAST CANCER- A PHARMACOGENETIC REVIEW | ACTA INNOVATIONS](https://actainnovations.com/index.php/pub/article/view/1643)**  
actainnovations.com

[1300] **[Utility of Normalized Body Composition Areas, Derived From Outpatient Abdominal CT Using a Fully Automated Deep Learning Method, for Predicting Subsequent Cardiovascular Events | AJR](https://ajronline.org/doi/abs/10.2214/AJR.22.27977)**  
ajronline.org

[1301] **[NIH Public Access](https://cdr.lib.unc.edu/downloads/1n79hb530)**  
unc.edu

[1302] **[Advancing Gastrointestinal Cancer Risk Prediction With Patient-Centered Machine Learning](https://medinform.jmir.org/2026/1/e78931/PDF)**  
jmir.org

[1303] **[Platinum Neurotoxicity Pharmacogenetics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC2651829/)**  
nih.gov

[1304] **[Phytochemical-based nanodrugs going beyond the state-of-the-art in cancer management—Targeting cancer stem cells in the framework of predictive, preventive, personalized medicine](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2023.1121950/full)**  
frontiersin.org

[1305] **[Arava: Uses, Side Effects & Dosage | Healio](https://www.healio.com/clinical-guidance/drugs/arava)**  
healio.com

[1306] **[Integrating CT radiomics and transcriptomics: a biologically-informed machine learning model for predicting chemotherapy response in advanced laryngeal cancer - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13124574/)**  
nih.gov

[1307] **[Late Effects of Pelvic Radiation Therapy in the Female Patient: A Comprehensive Review](https://www.appliedradiationoncology.com/articles/late-effects-of-pelvic-radiation-therapy-in-the-female-patient-a-comprehensive-review)**  
appliedradiationoncology.com

[1308] **[Machine learning to predict osteoradionecrosis in head and neck cancer - PubMed](https://pubmed.ncbi.nlm.nih.gov/42985507/)**  
nih.gov

[1309] **[Peppermint Uses, Benefits & Dosage](https://www.drugs.com/npp/peppermint.html)**  
drugs.com

[1310] **[Prognostic impact of CT-derived muscle-adipose index change in patients with inoperable esophageal squamous cell carcinoma](https://pdfs.semanticscholar.org/775a/c55fda2ea485fb10c54ba30955ebc120a4b8.pdf)**  
semanticscholar.org

[1311] **[EMT6/AR1 | Creative Bioarray](https://www.creative-bioarray.com/EMT6-AR1-CSC-C9497J-item-42518.htm)**  
creative-bioarray.com

[1312] **[CT-determined sarcopenia is associated with neutropenia in patients undergoing hyperthermic intraperitoneal chemotherapy for gastrointestinal cancer](https://search.proquest.com/openview/e8fe42e4ccb96bb3bab6f10595a0d697/1?pq-origsite=gscholar&cbl=42870)**  
proquest.com

[1313] **[Carboplatin Dose Calculator - CKD-EPI, Cockcroft-Gault & MDRD Options](https://medplore.com/dose-calculators/carboplatin-dose-calculator/)**  
medplore.com

[1314] **[White Book](https://mghwhitebook.app/)**  
mghwhitebook.app

[1315] **[RETRACTED: Metformin and Breast Cancer: Where Are We Now?](https://search.proquest.com/openview/4e3643d3563281e9ae7bd55d94265fc3/1?pq-origsite=gscholar&cbl=2032341)**  
proquest.com

[1316] **[Carbotin 10 mg/ml | MedEasy](https://medeasy.health/medicines/carbotin-10-mg-ml-iv-infusion)**  
medeasy.health

[1317] **[Representative image of an axial CT scan for the evaluation of the... | Download Scientific Diagram](https://www.researchgate.net/figure/Representative-image-of-an-axial-CT-scan-for-the-evaluation-of-the-psoas-muscle-index_fig2_352926092)**  
researchgate.net

[1318] **[Optimizing Chest Computed Tomography Imaging Protocols: A Narrative Review on Dose Reduction and Diagnostic Efficacy](https://www.ovid.com/jnls/jomp/fulltext/10.4103/jmp.jmp_7_26~optimizing-chest-computed-tomography-imaging-protocols-a)**  
ovid.com

[1319] **[Multi-Parametric Ultrasound Radiomic Kinetics with Machine Learning Ensemble for Early Prediction of Pathologic Response to Neoadjuvant Chemotherapy in Breast Cancer](https://search.proquest.com/openview/ceb697aad3ab0f640bc5636107c9547d/1?pq-origsite=gscholar&cbl=2032410)**  
proquest.com

[1320] **[Oligometastatic Disease in Non-Small Cell Lung Cancer](https://www.intechopen.com/citation-pdf-url/1255618)**  
intechopen.com

[1321] **[Online Resource 1: Protocol-to-analysis reconciliation, recruitment explanation, and STROBE checklist](https://assets-eu.researchsquare.com/files/rs-10804206/v1/ba29bf16d22daba217ad6c4d.pdf)**  
researchsquare.com

[1322] **[Harmonizing multicenter quantitative imaging data: sources of variability, statistical solutions, and practical workflows in CT and MRI](https://www.explorationpub.com/Journals/edht/Article/101185)**  
explorationpub.com

[1323] **[HR-SC—an academic-developed machine learning framework to classify HRD-positive ovarian cancer patients and predict sensitivity to olaparib](https://pmc.ncbi.nlm.nih.gov/articles/PMC12148384/)**  
nih.gov

[1324] **[Validation of two predictive models for survival in anaplastic thyroid cancer (ATC) - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11606035/)**  
nih.gov

[1325] **[Prediction of Radiotherapy-Induced Hematologic Toxicity in Cervical Cancer with Cohort-Aware Framework](https://arxiv.org/pdf/2607.01714)**  
arxiv.org

[1326] **[Assessing the mechanism of osteosarcoma induced by long-term PET exposure: prediction from combined network toxicology, machine learning and molecular docking - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12505009/)**  
nih.gov

[1327] **[Multicenter analysis on the value of standard (chemo)radiotherapy in elderly patients with locally advanced adenocarcinoma of the esophagus or gastroesophageal junction - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10910868/)**  
nih.gov

[1328] **[Radiomics and Deep Learning Prediction of Immunotherapy-Induced Pneumonitis From Computed Tomography - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11867800/)**  
nih.gov

[1329] **[Chemoradiotherapy with concurrent durvalumab for the palliative treatment of oligometastatic oesophageal and gastrooesophageal carcinoma with dysphagia: a single arm phase II clinical trial (PALEO, sponsored by the Australasian Gastro-Intestinal Trials Group) - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9758808/)**  
nih.gov

[1330] **[NCCT chest protocols according to indications](https://www.researchgate.net/figure/NCCT-chest-protocols-according-to-indications_tbl2_336892789)**  
researchgate.net

[1331] **[Deep learning of quantitative ultrasound multi-parametric images at pre-treatment to predict breast cancer response to chemotherapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8831592/)**  
nih.gov

[1332] **[Predictive significance of the hemoglobin, albumin, lymphocyte, and platelet score for radiation pneumonitis in lung cancer patients: a respective comparative study with dosimetric parameters](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2025.1605094/full)**  
frontiersin.org

[1333] **[Predicting Patients with High Risk of Becoming High-Cost Healthcare Users in Ontario (Canada) - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3999564/)**  
nih.gov

[1334] **[Adaptive Margin Ordinal Loss: Penalizing Center-Class Hedging in Ordinal Classification](https://arxiv.org/pdf/2609.10752)**  
arxiv.org

[1335] **[Novel liquid immunocytochemistry with machine learning analysis for bladder cancer detection](https://www.tandfonline.com/doi/pdf/10.1080/01478885.2025.2546655)**  
tandfonline.com

[1336] **[Act or Defer - Error-Controlled Decision Policies for Medical Foundation Models - Zitnik Lab](https://zitniklab.hms.harvard.edu/projects/StratCP/)**  
harvard.edu

[1337] **[Conformal Policy Learning with Distribution-Free Safety Guarantees](https://arxiv.org/pdf/2609.17296)**  
arxiv.org

[1338] **[Development and validation of a cardiac surgery-associated acute kidney injury prediction model using the MIMIC-IV database | PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0325151)**  
plos.org

[1339] **[Artificial intelligence-powered prediction of diabetic complications: from clinical data to molecular omics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12936790/)**  
nih.gov

[1340] **[CBANet: A Compact Attention-Based CNN-BiLSTM Network for Aggressive Driving Event Detection](https://arxiv.org/pdf/2605.23471)**  
arxiv.org

[1341] **[Multi-center study: ultrasound- based deep learning features for predicting Ki-67 expression in breast cancer](https://d-nb.info/1368062881/34)**  
d-nb.info

[1342] **[Act or Defer: Error-Controlled Decision Policies for Medical Foundation Models | medRxiv](https://www.medrxiv.org/content/10.64898/2026.02.23.26346927)**  
medrxiv.org

[1343] **[Decision curve analysis: a novel method for evaluating prediction models.](https://scispace.com/pdf/decision-curve-analysis-a-novel-method-for-evaluating-53ofa2294x.pdf)**  
scispace.com

[1344] **[Diagnostic Testing Accuracy: Sensitivity, Specificity, Predictive Values and Likelihood Ratios - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK557491/)**  
nih.gov

[1345] **[Subgroup Identification and Individualized Treatment Policies: A Tutorial on the Hybrid Two-Stage Workflow](https://arxiv.org/pdf/2601.00136)**  
arxiv.org

[1346] **[Machine Learning and Deep Learning for Predicting Traffic Crash Injury Severity: A Systematic Review and Meta-Analysis (2014-202](https://journalofroadsafety.org/article/156042-machine-learning-and-deep-learning-for-predicting-traffic-crash-injury-severity-a-systematic-review-and-meta-analysis-2014-2025.pdf)**  
journalofroadsafety.org

[1347] **[Error-Controlled Decision Policies for Medical Foundation Models](https://www.medrxiv.org/content/10.64898/2026.02.23.26346927.full.pdf)**  
medrxiv.org

[1348] **[Enhancing Conditional Risk Control in Image Segmentation with Adaptive Conformal Prediction | OpenReview](https://openreview.net/forum?id=7y8YbzB8At)**  
openreview.net

[1349] **[Prompt-Sensitive Decision Behavior of Large Language Models in Intensive Care Unit Mortality Prediction for Spontaneous Intracer](https://www.jmir.org/2026/1/e29701/PDF)**  
jmir.org

[1350] **[A Machine Learning Model to Improve Risk Adjustment Accuracy in Medicare - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12961717/)**  
nih.gov

[1351] **[Set-valued Classification with Out-of-distribution Detection for Many Classes](https://www.jmlr.org/papers/volume24/23-0712/23-0712.pdf)**  
jmlr.org

[1352] **[CLASS-IMBALANCE METHODS IN REGRESSION-BASED ANAEMIA SCREENING: A COMPARATIVE EVALUATION | Zenodo](https://zenodo.org/records/22065587)**  
zenodo.org

[1353] **[Enhancing Breast Cancer Detection Through Optimized Thermal Image Analysis Using PRMS-Net Deep Learning Approach - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12920824/)**  
nih.gov

[1354] **[Comparing machine learning and artificial neural network models in psychological research: a ROC-based analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12963061/)**  
nih.gov

[1355] **[Multi-class Dice Loss for Segmentation](https://www.emergentmind.com/topics/multi-class-dice-loss)**  
emergentmind.com

[1356] **[Optimizing Sequential Decision Rules for Prostate Cancer Biopsy Management: A Multi-Objective Statistical Framework](https://www.tandfonline.com/doi/pdf/10.1080/01621459.2026.2661377)**  
tandfonline.com

[1357] **[Optimizing Laboratory Autoverification in Complete Blood Count Testing Using Machine Learning: A Performance Evaluation Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13458867/)**  
nih.gov

[1358] **[Conformal Risk Control for Pulmonary Nodule Detection](https://arxiv.org/pdf/2412.20167)**  
arxiv.org

[1359] **[Learn then test: Calibrating predictive algorithms to achieve risk control](https://projecteuclid.org/journals/annals-of-applied-statistics/volume-19/issue-2/Learn-then-test--Calibrating-predictive-algorithms-to-achieve-risk/10.1214/24-AOAS1998.pdf)**  
projecteuclid.org

[1360] **[COIN: Uncertainty-Guarding Selective Question Answering for Foundation Models with Provable Risk Guarantees](https://ojs.aaai.org/index.php/AAAI/article/download/40667/44628)**  
aaai.org

[1361] **[Differentially Private Distributed Inference for Multicenter Clinical Studies](https://arxiv.org/pdf/2402.08156)**  
arxiv.org

[1362] **[When Your Probabilities Lie — A Hands-On Guide to Probability Calibration | by Anirban Mukherjee | Jun, 2025 | Medium](https://medium.com/@iamban/why-your-probabilities-lie-a-hands-on-guide-to-probability-calibration-5bc05e4cdb9e)**  
medium.com

[1363] **[Geometry-Aware Optimization for Respiratory Sound Classification: Enhancing Sensitivity with SAM-Optimized Audio Spectrogram Transformers](https://arxiv.org/pdf/2512.22564)**  
arxiv.org

[1364] **[Real-Time Continuous Glucose Monitoring and Diabetic Ketoacidosis Interception: Optimizing Lightweight Random Forest and XGBoost](https://www.thesciencepostjournal.com/index.php/tsp/article/download/150/137)**  
thesciencepostjournal.com

[1365] **[Optimizing Mobile Dermatological Analysis via Synthetic Data and Hardware-Aware Neural Architecture Search](https://www.authorea.com/doi/pdf/10.22541/au.177403188.87449455)**  
authorea.com

[1366] **[Learning Sparse Decision Trees via Transformer Variational Auto-Encoders](https://arxiv.org/pdf/2609.01430)**  
arxiv.org

[1367] **[Evaluation of clinical prediction models (part 3): calculating the sample size required for an external validation study](https://www.bmj.com/content/bmj/384/bmj-2023-074821.full.pdf)**  
bmj.com

[1368] **[Sensitivity & Specificity Calculator | Research Gold](https://researchgold.org/resources/diagnostic-accuracy-calculator)**  
researchgold.org

[1369] **[Minimum Specification Perturbation: Robustness as Distance-to-Falsification in Causal Inference](https://arxiv.org/pdf/2605.01579)**  
arxiv.org

[1370] **[Learn then test: Calibrating predictive algorithms to achieve risk control](https://par.nsf.gov/servlets/purl/10645972)**  
nsf.gov

[1371] **[Leveraging conformal prediction to annotate enzyme function space with limited false positives](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1012135&type=printable)**  
plos.org

[1372] **[ConformalGuard: False-Positive-Controlled Action Gating for LM Classifiers | OpenReview](https://openreview.net/forum?id=bPUdqX3pCF&noteId=bPUdqX3pCF)**  
openreview.net

[1373] **[FAIR CONFORMAL CLASSIFICATION VIA LEARNING REPRESENTATION-BASED GROUPS](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfbd99d8a15a5aeac394578ee6a39a-Paper-Conference.pdf)**  
iclr.cc

[1374] **[Post-Hoc Calibration Methods](https://www.emergentmind.com/topics/post-hoc-calibration-methods)**  
emergentmind.com

[1375] **[Enhancing Clinical Decision Support through Cost-Sensitive CNN and Reliability-Calibrated Pneumonia Classification](https://ejournal.unimman.ac.id/index.php/jusika/article/download/1126/804)**  
unimman.ac.id

[1376] **[A physics-informed, plug-and-play dose engine for gradient-based radiotherapy treatment planning](https://arxiv.org/html/2512.18863v1)**  
arxiv.org

[1377] **[KellyBoost: Growth-Optimal Portfolio Construction with Gradient-Boosted Trees](https://arxiv.org/pdf/2608.23393)**  
arxiv.org

[1378] **[Evaluation of clinical prediction models (part 3): calculating the sample size required for an external validation study](https://ora.ox.ac.uk/objects/uuid:f9e50af0-9290-42b1-97f3-fe430a911ac0/files/snz806186n)**  
ox.ac.uk

[1379] **[Compute CI for a proportion (z-interval)](https://www.varsitytutors.com/practice/subjects/ssat-middle-level-quantitative/lessons/ci-for-a-proportion)**  
varsitytutors.com

[1380] **[Leveraging conformal prediction to annotate enzyme function space with limited false positives](https://par.nsf.gov/servlets/purl/10634066)**  
nsf.gov

[1381] **[UNCERTAINTY SETS FOR IMAGE CLASSIFIERS USING CONFORMAL PREDICTION](https://openreview.net/pdf?id=eNdiU_DbM9)**  
openreview.net

[1382] **[Evaluating Supervised Machine Learning Models: Principles, Pitfalls, and Metric Selection](https://arxiv.org/html/2604.13882v1)**  
arxiv.org

[1383] **[Mitigating Algorithmic Bias Through Probability Calibration: A Case Study on Lead Generation Data](https://search.proquest.com/openview/6f656fc5ecb92cb82464e48076e359f5/1?pq-origsite=gscholar&cbl=2032364)**  
proquest.com

[1384] **[Why Financial Models Need Calibration Now More Than Ever](https://valeman.medium.com/why-financial-models-need-calibration-now-more-than-ever-b835a62ddf7a)**  
medium.com

[1385] **[Adjoint-based machine learning for active flow control | Phys. Rev. Fluids](https://link.aps.org/doi/10.1103/PhysRevFluids.9.013901)**  
aps.org

[1386] **[Efficient Deep Learning for Medical Imaging: Bridging the Gap Between High-Performance AI and Clinical Deployment](https://arxiv.org/html/2602.00910v1)**  
arxiv.org

[1387] **[arXiv:2403.12364v1 [cs.CV] 19 Mar 2024](https://arxiv.org/pdf/2403.12364)**  
arxiv.org

[1388] **[Predict-then-Optimize Approach](https://www.emergentmind.com/topics/predict-then-optimize-po-approach)**  
emergentmind.com

[1389] **[Algorithm Versus Expert: Machine Learning Versus Surgeon-Predicted Symptom Improvement After Carpal Tunnel Release](https://journals.lww.com/neurosurgery/fulltext/2024/07000/algorithm_versus_expert__machine_learning_versus.12.aspx)**  
lww.com

[1390] **[Compute CI for a proportion (z-interval)](https://www.varsitytutors.com/practice/subjects/ssat-upper-level-writing/lessons/ci-for-a-proportion)**  
varsitytutors.com

[1391] **[Bootstrap vs Wilson score confidence interval](https://stats.stackexchange.com/questions/473654/bootstrap-vs-wilson-score-confidence-interval)**  
stackexchange.com

[1392] **[Worst-Case Win Ratios Under Partially Specified Outcome Hierarchies](https://arxiv.org/pdf/2608.29857)**  
arxiv.org

[1393] **[arXiv:2405.08975v1 [stat.ML] 14 May 2024](https://arxiv.org/pdf/2405.08975)**  
arxiv.org

[1394] **[False Discovery Rate (FDR) | Varsity Tutors](https://www.varsitytutors.com/practice/subjects/statistics-graduate-level/lessons/false-discovery-rate-fdr)**  
varsitytutors.com

[1395] **[The Complete Guide to Platt Scaling | Train in Data Blog](https://blog.trainindata.com/complete-guide-to-platt-scaling/)**  
trainindata.com

[1396] **[Bayes at FigLang 2022 Euphemism Detection shared task: Cost-Sensitive Bayesian Fine-tuning and Venn-Abers Predictors for Robust Training under Class Skewed Distributions](https://aclanthology.org/2022.flp-1.13.pdf)**  
aclanthology.org

[1397] **[an enhanced hybrid CRNN with calibration and test-time augmentation for multi-class lung C](https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2026.1798168/pdf)**  
frontiersin.org

[1398] **[Real-Time DDoS Detection in Industrial IoT Using Proximal Policy Optimisation and Deep Reinforcement Learning](https://www.preprints.org/manuscript/202601.0081)**  
preprints.org

[1399] **[Implicit Rate-Constrained Optimization of Non-decomposable Objectives](https://arxiv.org/pdf/2107.10960)**  
arxiv.org

[1400] **[arXiv:2310.10117v3 [cs.LG] 1 May 2024](https://arxiv.org/pdf/2310.10117)**  
arxiv.org

[1401] **[Gradient-based Sample Selection for Faster Bayesian Optimization](https://arxiv.org/pdf/2504.07742)**  
arxiv.org

[1402] **[Sample size requirements for machine learning classification of binary outcomes in bulk RNA-Seq data - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12947515/)**  
nih.gov

[1403] **[Compute CI for a proportion (z-interval)](https://www.varsitytutors.com/practice/subjects/ssat-middle-level-writing/lessons/ci-for-a-proportion)**  
varsitytutors.com

[1404] **[Silent coverage failures in rare-event searches and a degeneracy index that predicts them](https://arxiv.org/pdf/2608.09203)**  
arxiv.org

[1405] **[A Copula Based Supervised Filter for Feature Selection in Diabetes Risk Prediction Using Machine Learning](https://arxiv.org/pdf/2505.22554)**  
arxiv.org

[1406] **[Calibration Meets Reality: Making Machine Learning Predictions Trustworthy](https://arxiv.org/html/2509.23665v1)**  
arxiv.org

[1407] **[Calibrating Multi-Class Models](https://proceedings.mlr.press/v152/johansson21a/johansson21a.pdf)**  
mlr.press

[1408] **[Sigmoid Function and Probability Calibration: Platt Scaling, Temperature Scaling and Use Cases](https://eureka.patsnap.com/report-sigmoid-function-and-probability-calibration-platt-scaling-temperature-scaling-and-use-cases)**  
patsnap.com

[1409] **[Enhancing SQL Code Security and Maintainability: A Deep Learning Based Approach](https://ejournal.gomit.id/ijaaiml/article/download/515/367/7055)**  
gomit.id

[1410] **[Optimizing Disease Prediction with Artificial Intelligence Driven Feature Selection and Attention Networks](https://arxiv.org/pdf/2408.03151)**  
arxiv.org

[1411] **[Constrained Adversarial Perturbation](https://arxiv.org/pdf/2510.15699)**  
arxiv.org

[1412] **[Advances in Neural Information Processing Systems 31](https://papers.nips.cc/paper/2018)**  
nips.cc

[1413] **[Compute CI for a proportion (z-interval)](https://www.varsitytutors.com/practice/subjects/ssat-middle-level-verbal/lessons/ci-for-a-proportion)**  
varsitytutors.com

[1414] **[Understanding P-Values and Statistical Significance](https://www.simplypsychology.org/p-value.html)**  
simplypsychology.org

[1415] **[Confidence Interval Calculator](https://www.omnicalculator.com/statistics/confidence-interval)**  
omnicalculator.com

[1416] **[Two-stage Risk Control with Application to Ranked Retrieval | IJCAI](https://ijcai.org/proceedings/2025/1012)**  
ijcai.org

[1417] **[Validation of Urinary C-C Motif Chemokine Ligand... : Clinical Journal of the American Society of Nephrology](https://journals.lww.com/01277230-990000000-01052)**  
lww.com

[1418] **[Biologically-Constrained Multi-Label Classification with Learnable Domain Knowledge | OpenReview](https://openreview.net/forum?id=DyycxAdJil)**  
openreview.net

[1419] **[The Impact-Driven AI Framework (IDAIF) for Aligning Engineering Architecture with Theory of Change](https://arxiv.org/pdf/2512.08449)**  
arxiv.org

[1420] **[Prognosis Without Prediction: The Intrinsic Geometry of Survival](https://arxiv.org/html/2611.24799v1)**  
arxiv.org

[1421] **[MultiEndpointTox: A Chemoinformatics Platform for Multidimensional Drug Toxicity Profiling Using Interpretable Machine Learning, Multi-Task Learning, and Integrated Risk Scoring](https://www.preprints.org/manuscript/202603.0867)**  
preprints.org

[1422] **[ML-CLAPPS: A Probabilistic Framework for Imbalanced Multilabel Learning under Class Prioritization](https://arxiv.org/pdf/2610.15816)**  
arxiv.org

[1423] **[AI-Driven Polypharmacology in Small-Molecule Drug Discovery](https://search.proquest.com/openview/a8124bd3bf5ad2d11d7ec4287d7cb4e7/1?pq-origsite=gscholar&cbl=2032341)**  
proquest.com

[1424] **[GLP 1 for PCOS: Hormonal Balance Benefits](https://bmjopen.bmj.com/sites/default/files/highwire/i42630_empty_i42630_6r9ok7.html?vid=6yNJ4etTw9)**  
bmj.com

[1425] **[An Oversampling-enhanced Multi-class Imbalanced Classification Framework for Patient Health Status Prediction Using Patient-reported Outcomes](https://arxiv.org/pdf/2411.10819)**  
arxiv.org

[1426] **[Early Warning of Intraoperative Adverse Events via Transformer-Driven Multi-Label Learning](https://arxiv.org/pdf/2603.05212)**  
arxiv.org

[1427] **[DART Predictor: A Multi-Label Attention Model for High-Throughput Screening of Chemicals with Developmental and Reproductive Toxicity (DART) | Environmental Science & Technology | ACS Publications](https://pubs.acs.org/doi/10.1021/acs.est.5c11641)**  
acs.org

[1428] **[Big data and AI: Potential and challenges for digital transformation in toxicology](https://pdfs.semanticscholar.org/6086/f5256851e21e21daf7037af515723090d630.pdf)**  
semanticscholar.org

[1429] **[FerrGAT: Multi-Task Pre-Training of Graph Attention Networks for Low-Data Molecular Activity Prediction](https://search.proquest.com/openview/8fb61eaefaa2d96aa4fc443a5fbfc0f3/1.pdf?pq-origsite=gscholar&cbl=2032364)**  
proquest.com

[1430] **[GanCtrl: a generative AI approach to derive study-aligned synthetic controls for reducing concurrent control animal use](https://academic.oup.com/toxsci/article-pdf/doi/10.1093/toxsci/kfag099/70510357/kfag099.pdf)**  
oup.com

[1431] **[Recent advances in AI-based toxicity prediction for drug discovery](https://www.frontiersin.org/journals/chemistry/articles/10.3389/fchem.2025.1632046/pdf)**  
frontiersin.org

[1432] **[Finding Balance: Multi-Objective Optimization in Molecular Generative Modeling](https://chemrxiv.org/doi/pdf/10.26434/chemrxiv-2025-1h1qd)**  
chemrxiv.org

[1433] **[Medical priority fusion: achieving dual optimization of sensitivity and interpretability in nipt anomaly detection](https://arxiv.org/pdf/2509.17924)**  
arxiv.org

[1434] **[Multidimensional Suicide Risk Assessment with Machine Learning using Electronic Health Records](https://arxiv.org/html/2611.03357v1)**  
arxiv.org

[1435] **[Abstention and Threshold Identification for Uncertainty Management in Clinical Decision Tools: A Case Study using Human-In-The-Loop Pediatric Autism Classifiers](https://psb.stanford.edu/psb-online/proceedings/psb26/ko.pdf)**  
stanford.edu

[1436] **[Machine Learning Strategy Proposed to Target Dual Biofilm Regulators in Diabetic Ulcers](https://bioengineer.org/machine-learning-strategy-proposed-to-target-dual-biofilm-regulators-in-diabetic-ulcers/)**  
bioengineer.org

[1437] **[Leakage-free evaluation of heart disease prediction models under nested cross-validation: discrimination, calibration, and decision-curve analysis - PubMed](https://pubmed.ncbi.nlm.nih.gov/42342721/)**  
nih.gov

[1438] **[Ensemble Threshold Calibration for Stable Sensitivity Control](https://arxiv.org/pdf/2510.02116)**  
arxiv.org

[1439] **[Transformer-Based Predictive Maintenance for Risk-Aware Instrument Calibration](https://arxiv.org/pdf/2603.20297)**  
arxiv.org

[1440] **[Empirical evaluation of internal validation methods for prediction in large-scale clinical data with rare-event outcomes: a case study in suicide risk prediction - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9890785/)**  
nih.gov

[1441] **[Predicting Severe Radiation Pneumonitis in... : Clinical Lung Cancer](https://www.ovid.com/00130365-202507000-00006)**  
ovid.com

[1442] **[Chemotherapy-Induced Neutropenia Treatment Market Size, Drugs by 2034](https://www.delveinsight.com/report-store/chemotherapy-induced-neutropenia-cin-market)**  
delveinsight.com

[1443] **[Gaussian Meta-Space Augmentation for Stacking Ensembles in Multimodal IPMN Risk Stratification](https://arxiv.org/pdf/2608.11472)**  
arxiv.org

[1444] **[Artificial Intelligence Opportunities to Guide Precision Dosing Strategies](https://www.aridhia.com/media/l15hd4hd/barrett-2024e-ai-precision-dosing.pdf)**  
aridhia.com

[1445] **[AI-LEx: An AI-Driven Interoperability Architecture for Laboratory Exception Management, Patient Safety, and Public Health](https://www.scirp.org/journal/paperinformation?paperid=154708)**  
scirp.org

[1446] **[Uncertainty Quantification for Machine Learning in Healthcare:A Survey](https://arxiv.org/html/2505.02874v1)**  
arxiv.org

[1447] **[BELIEF REPRESENTATIONS FOR POLICY-CONDITIONED FORECASTING AND RISK-AWARE CONTROL](https://openreview.net/pdf/0808463c6cbc6fd608b49b360da18b2bd0d9187b.pdf)**  
openreview.net

[1448] **[Neoadjuvant immunotherapy in non-small cell lung cancer — a comprehensive literature review](https://journals.viamedica.pl/oncology_in_clinical_practice/article/download/106550/85404)**  
viamedica.pl

[1449] **[Lung cancer immunotherapy in 2025: where we stand and what comes next?](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2025.1728163/pdf)**  
frontiersin.org

[1450] **[Conformal Prediction Meets Long-tail Classification](https://arxiv.org/pdf/2508.11345)**  
arxiv.org

[1451] **[Empirical evaluation of internal validation methods for prediction in large-scale clinical data with rare-event outcomes](https://d-nb.info/1287441467/34)**  
d-nb.info

[1452] **[An interpretable AutoML-based prediction model for enteral nutrition intolerance in severe pulmonary tuberculosis patients and development of a clinical decision system - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13333408/)**  
nih.gov

[1453] **[Explainable Ensemble Learning for Robust Severity Stratification of Carpal Tunnel Syndrome from Clinical Data](https://search.proquest.com/openview/cf27bfffc5f2eefe7d16c2c5d94bf030/1?pq-origsite=gscholar&cbl=2032410)**  
proquest.com

[1454] **[Correlation does not equal causation: the imperative of causal inference in machine learning models for immunotherapy](https://pdfs.semanticscholar.org/cd1f/6c6b757d87c91a7eb4e60b52406df17ded56.pdf)**  
semanticscholar.org

[1455] **[PersonalizedUS: Interpretable Breast Cancer Risk Assessment with Local Coverage Uncertainty Quantification](https://ojs.aaai.org/index.php/AAAI/article/view/35017/37172)**  
aaai.org

[1456] **[CBCT-based adaptive radiotherapy and automated radiotherapy decision-making systems: development and current status](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1957030/pdf)**  
frontiersin.org

[1457] **[Tail-Aware Spatiotemporal Diffusion for Probabilistic Forecasting of Extreme Traffic Congestion](https://www.tandfonline.com/doi/pdf/10.1080/17538947.2026.2738486)**  
tandfonline.com

[1458] **[Low-Dose Multi-Drug Chemotherapy: Balancing Efficacy and Patient Quality of Life](https://honcology.com/blog/low-dose-multi-drug-chemotherapy-balancing-efficacy-and-patient-quality-of-life)**  
honcology.com

[1459] **[Structure-Informed Cognitive Representation for Predicting Real-World Functioning in Schizophrenia](https://www.medrxiv.org/content/10.64898/2026.06.25.26356524v2.full.pdf)**  
medrxiv.org

[1460] **[Quantum Bit Error Rate Analysis in BB84 Quantum Key Distribution: Measurement, Statistical Estimation, and Eavesdropping Detection](https://arxiv.org/pdf/2603.27278)**  
arxiv.org

[1461] **[Detecting Emerging LLM-Driven Social Bots via Implicit Semantic Representations and AIGC-Enhanced Behavioral Patterns](https://arxiv.org/html/2604.02147v1)**  
arxiv.org

[1462] **[Risk factors and prediction model for mortality risk in older adults septic patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13574795/)**  
nih.gov

[1463] **[Prediction of pulmonary infection during chemotherapy in non-small cell lung cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1926061/pdf)**  
frontiersin.org

[1464] **[Association between treatment decisions and survival outcomes in lung cancer patients under a multidisciplinary team model](https://pmc.ncbi.nlm.nih.gov/articles/PMC13180563/)**  
nih.gov

[1465] **[Comparative efficacy and safety of individual short-acting versus long-acting granulocyte colony-stimulating factors, including](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1764945/pdf)**  
frontiersin.org

[1466] **[A Multi-Modal Framework with Cross-Subject Pseudo-Labeling and Semantic Alignment for Micro-Gesture Recognition](https://arxiv.org/pdf/2606.13030)**  
arxiv.org

[1467] **[Radiation therapy response prediction for head and neck cancer using multimodal imaging and multiview dynamic graph autoencoder feature selection - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12454252/)**  
nih.gov

[1468] **[An explainable covariate compartmental model for predicting the spatio-temporal patterns of dengue in Sri Lanka - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12500091/)**  
nih.gov

[1469] **[Decoding uncertainty for clinical decision-making - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11904615/)**  
nih.gov

[1470] **[Statistical Hand Shape Modeling from Clinical CT Scans Using Deep Learning and Implicit Skinning](https://arxiv.org/pdf/2605.16980)**  
arxiv.org

[1471] **[Evaluating the Cyclical Hybrid Imputation Technique (CHIT) under MCAR, MAR, and MNAR missing data mechanisms: Evidence from health datasets | PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0359577)**  
plos.org

[1472] **[Predictive value of peripheral blood eosinophil levels and dynamics for efficacy and safety of immune checkpoint inhibitors in n](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2026.1816610/pdf)**  
frontiersin.org

[1473] **[Predicting overall survival in non-small cell lung cancer patients receiving concurrent radiochemotherapy and adjuvant durvalumab](https://journals.viamedica.pl/nowotwory_journal_of_oncology/article/download/99179/77749)**  
viamedica.pl

[1474] **[An Acceptance Gate to Block False Improvements in Model Updates, with a Retrospective Clinical Evaluation](https://arxiv.org/pdf/2610.29515)**  
arxiv.org

[1475] **[Safely Mitigating Grid Imbalance: A Hybrid Distributional Wide-Margin Recourse Approach](https://arxiv.org/html/2611.22220v1)**  
arxiv.org

[1476] **[Development and internal validation of a parsimonious logistic regression model integrating multiparametric clinical indicators for predicting prostate cancer](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1883622/pdf)**  
frontiersin.org

[1477] **[XSL•FO](https://pdfs.semanticscholar.org/36f1/e26498571d99a47892a825602f560f7d8aa6.pdf)**  
semanticscholar.org

[1478] **[Cost-effectiveness analysis of granulocyte colony-stimulating factors for the prophylaxis of chemotherapy-induced febrile neutropenia in patients with breast cancer in Taiwan](https://journals.plos.org/plosone/article/file?type=printable&id=10.1371/journal.pone.0303294)**  
plos.org

[1479] **[Ensemble Machine Learning Classifiers Combining CT Radiomics and Clinical-Radiological Features for Preoperative Prediction of Pathological Invasiveness in Lung Adenocarcinoma Presenting as Part-Solid Nodules: A Multicenter Retrospective Study - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12174711/)**  
nih.gov

[1480] **[Development and validation of a deep learning-based model to predict response and survival of T790M mutant non-small cell lung cancer patients in early clinical phase trials using electronic medical record and pharmacokinetic data](https://tlcr.amegroups.org/article/view/85492/html)**  
amegroups.org

[1481] **[Decoding uncertainty for clinical decision-making | Philosophical Transactions of the Royal Society A](https://royalsocietypublishing.org/rsta/article/383/2292/20240207/108462/Decoding-uncertainty-for-clinical-decision)**  
royalsocietypublishing.org

[1482] **[BodyMAE: A Surface-Area Aware Masked Autoencoder for Body Composition Estimation from 3D Body Scans](https://www.medrxiv.org/content/10.64898/2026.06.04.26354925.full.pdf)**  
medrxiv.org

[1483] **[Deep Learning for Multivariate Time Series Imputation: A Survey](https://ijcai.org/proceedings/2025/1187.pdf)**  
ijcai.org

[1484] **[Early dynamics of clinical and laboratory parameters predict primary refractory disease in patients with metastatic urothelial carcinoma receiving atezolizumab](https://jitc.bmj.com/content/13/5/e011740)**  
bmj.com

[1485] **[Predicting overall survival in non-small cell lung cancer patients receiving concurrent radiochemotherapy and adjuvant durvalumab](https://journals.viamedica.pl/biuletyn_pto/article/download/101816/78641)**  
viamedica.pl

[1486] **[When Layer Selection Misleads Speech Depression Detection](https://arxiv.org/html/2610.06465v1)**  
arxiv.org

[1487] **[Adaptive Bayesian Interval Estimation for Rare Binomial Events: A Variance-Blending Calibration Framework[v1] | Preprints.org](https://www.preprints.org/manuscript/202510.2538)**  
preprints.org

[1488] **[Development and Validation of a Lifestyle-Based 10-Year Risk Prediction Model of Colorectal Cancer for Early Stratification: Evidence from a Longitudinal Screening Cohort in China - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12158116/)**  
nih.gov

[1489] **[Development and validation of a machine learning-based prediction model for anemia risk in patients with primary lung cancer rec](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1948751/pdf)**  
frontiersin.org

[1490] **[Cost-effectiveness analysis of granulocyte colony-stimulating factors for the prophylaxis of chemotherapy-induced febrile neutropenia in patients with breast cancer in Taiwan | PLOS One](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0303294)**  
plos.org

[1491] **[Multimodal multilevel neuroimaging fusion with modality‑aware mask‑guided attention and deep canonical correlation analysis to improve dementia risk prediction](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/13926/1392634/Multimodal-multilevel-neuroimaging-fusion-with-modalityaware-maskguided-attention-and-deep/10.1117/12.3087877.full)**  
spiedigitallibrary.org

[1492] **[MMPK: A Multimodal Deep Learning Framework to Predict Human Oral Pharmacokinetic Parameters | Journal of Medicinal Chemistry | ACS Publications](https://pubs.acs.org/jmcmar/article/68/15/16678/5235018/MMPK-A-Multimodal-Deep-Learning-Framework-to)**  
acs.org

[1493] **[Risk Modeling: Definition, Methods, Workflow & Challenges](https://galorath.com/risk/risk-modeling/)**  
galorath.com

[1494] **[and time-resolved immune states in cervical cancer radiotherapy: dynamic multimodal biomarkers for adaptive immunoradiotherapy](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2026.1981103/pdf)**  
frontiersin.org

[1495] **[An ultrasound-based model for predicting the response to neoadjuvant chemotherapy in early stage triple negative breast cancer patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12235784/)**  
nih.gov

[1496] **[Pretreatment prediction of early severe treatment-related toxicity in older patients with lung adenocarcinoma: same-center temporal validation of a risk model - Sun - Journal of Thoracic Disease](https://jtd.amegroups.org/article/view/124072)**  
amegroups.org

[1497] **[Bivariate correlates of febrile neutropenia in the first cycle of chemotherapy](https://www.researchgate.net/figure/Bivariate-correlates-of-febrile-neutropenia-in-the-first-cycle-of-chemotherapy_tbl3_41549046)**  
researchgate.net

[1498] **[Differentiable Simulation & Automatic Differentiation](https://www.emergentmind.com/topics/differentiable-simulation-and-automatic-differentiation)**  
emergentmind.com

[1499] **[Analyzing and Classifying Coronary Artery Disease Severity Using Statistical Methods and Machine Learning Techniques](https://iapress.org/index.php/soic/article/download/2241/1443/11644)**  
iapress.org

[1500] **[Calibration-First Cross-Cohort Multimodal Temporal Learning for Transferable Asthma-Risk Forecasting](https://arxiv.org/pdf/2609.35795)**  
arxiv.org

[1501] **[Advances and Challenges in Gastric Cancer Management: Chemotherapy, Radiation, and Targeted Therapy](https://ajosr.org/wp-content/uploads/journal/published_paper/volume-3/issue-5/ajsr2025_6d3TQAvW.pdf)**  
ajosr.org

[1502] **[ToxLens: A Reproducible Graph-Learning Framework for Leakage-Aware, Uncertainty- Calibrated Molecular Toxicity Prediction](https://arxiv.org/pdf/2608.30472)**  
arxiv.org

[1503] **[Current status and future directions of multimodal deep learning normal tissue complication probability modelling in head and neck cancer radiotherapy](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1893002/pdf)**  
frontiersin.org

[1504] **[Extreme Binary Classification: Extreme Value Theory for Extreme Constraint on False Negative](https://arxiv.org/pdf/2610.09984)**  
arxiv.org

[1505] **[Tensor Neyman-Pearson Classification: Theory, Algorithms, and Error Control](https://arxiv.org/pdf/2512.04583)**  
arxiv.org

[1506] **[Analyzing and Classifying Coronary Artery Disease Severity Using Statistical Methods and Machine Learning Techniques](http://www.iapress.org/index.php/soic/article/download/2241/1443)**  
iapress.org

[1507] **[Distribution-free predictive inference in health sciences: a review of conformal prediction methods for biostatistics and epidem](https://www.tandfonline.com/doi/pdf/10.1080/24709360.2026.2685947)**  
tandfonline.com

[1508] **[Treatment of Early-Stage Unfavorable Hodgkin Lymphoma: Efficacy and Toxicity of 4 Versus 6 Cycles of ABVD Chemotherapy With Radiation](https://pmc.ncbi.nlm.nih.gov/articles/PMC6047754/)**  
nih.gov

[1509] **[A Multi-Cohort Validation of Censoring-Aware Conformal Lower Predictive Bounds for Pathology Survival Models](https://arxiv.org/pdf/2608.04025)**  
arxiv.org

[1510] **[Learning Optimal Dynamic Treatment Regimens Subject to Stagewise Risk Controls - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12711320/)**  
nih.gov

[1511] **[Xin TONG - HKU Business School](https://www.hkubs.hku.hk/people/xin-tong/)**  
hku.hk

[1512] **[Downloads 2024](https://icml.cc/Downloads/2024)**  
icml.cc

[1513] **[MedFusion-gP-AKI: development and multicenter validation of a machine learning fusion model for early prediction of KDIGO stage 3 acute kidney injury in critically ill traumatic cervicothoracic spinal cord injury patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12978183/)**  
nih.gov

[1514] **[Causal Inference and Conformal Prediction in the Age of Technology](https://search.proquest.com/openview/a062d2760b61e4a25a5c5ac309d80c1e/1?pq-origsite=gscholar&cbl=18750&diss=y)**  
proquest.com

[1515] **[Stereotactic Body Radiation Therapy for Locally Advanced Pancreatic Cancer](https://www.dovepress.com/article/download/94318)**  
dovepress.com

[1516] **[Detecting Label Shift for Large Language Models with Conformal Test Martingales](https://raw.githubusercontent.com/mlresearch/v329/main/assets/bostrom26b/bostrom26b.pdf)**  
githubusercontent.com

[1517] **[About Fungal Meningitis](https://www.cdc.gov/meningitis/about/fungal-meningitis.html)**  
cdc.gov

[1518] **[Finite-Sample Type I Error Control](https://www.emergentmind.com/topics/finite-sample-type-1-error-control)**  
emergentmind.com

[1519] **[SNAPO v5b](https://arxiv.org/pdf/2605.06570)**  
arxiv.org

[1520] **[An Explainable Nature-Inspired Framework for Monkeypox Diagnosis: Xception Features Combined with NGBoost and African Vultures O](https://arxiv.org/pdf/2504.17540)**  
arxiv.org

[1521] **[Papers to Appear](https://biometrics.biometricsociety.org/home/papers-to-appear)**  
biometricsociety.org

[1522] **[Stereotactic Body Radiation Therapy for Locally Advanced Pancreatic Cancer](https://www.tandfonline.com/doi/pdf/10.2147/CEG.S341189)**  
tandfonline.com

[1523] **[When Does Active Learning Improve ADMET Prediction? A Multi-Endpoint Benchmark](https://www.biorxiv.org/content/biorxiv/early/2026/10/30/2026.10.26.761649.full.pdf)**  
biorxiv.org

[1524] **[Statistical Rules for Safety Monitoring in Clinical Trials - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11003847/)**  
nih.gov

[1525] **[Xin Tong's Homepage](https://sites.google.com/site/xintonghomepage/)**  
google.com

[1526] **[lapanda: A Matrix-Free Differentiable Solver for Nonconvex Constrained Optimization Layers](https://arxiv.org/pdf/2609.33630)**  
arxiv.org

[1527] **[Causal Inference and Missing Data Group at Inria](https://misscausal.gitlabpages.inria.fr/misscausal.gitlab.io/events.html)**  
inria.fr

[1528] **[INITIAL EFFICACY RESULTS OF RTOG 0319: THREE-DIMENSIONAL CONFORMAL RADIATION THERAPY (3D-CRT) CONFINED TO THE REGION OF THE LUMPECTOMY CAVITY FOR STAGE I/ II BREAST CARCINOMA - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3365530/)**  
nih.gov

[1529] **[Predicting Endocrine Disruption Using Conformal Prediction – A Prioritization Strategy to Identify Hazardous Chemicals with Confidence](https://pmc.ncbi.nlm.nih.gov/articles/PMC9846826/)**  
nih.gov

[1530] **[Machine learning-guided clinical pharmacist interventions improve treatment outcomes in tuberculosis patients: a precision medicine approach - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12756465/)**  
nih.gov

[1531] **[Machine Learning for Money Laundering Detection](https://aisel.aisnet.org/cgi/viewcontent.cgi?article=1004&context=sigdsa2025)**  
aisnet.org

[1532] **[Surrogate-Based Thermal Risk Tool of Aircraft System Placement Optimization](https://arc.aiaa.org/doi/pdf/10.2514/6.2025-98162)**  
aiaa.org

[1533] **[Improving GBDT Performance on Imbalanced Datasets: An Empirical Study of Class-Balanced Loss Functions](https://arxiv.org/html/2407.14381v1)**  
arxiv.org

[1534] **[Baszta: Data-Centric Fine-Tuning of a Polish Multi-Label Safety Classifier](https://arxiv.org/pdf/2609.29266)**  
arxiv.org

[1535] **[Threshold Optimization for Classification Calculator](https://metricgate.com/docs/threshold-optimization-classification/)**  
metricgate.com

[1536] **[Controllable Pareto Trade-off between Fairness and Accuracy](https://aclanthology.org/2026.trustnlp-main.8.pdf)**  
aclanthology.org

[1537] **[PaRaChute: Pathology-Radiology Cross-Modal Fusion for Missing-Modality-Robust Survival Prediction](https://openaccess.thecvf.com/content/WACV2026/papers/Caforio_PaRaChute_Pathology-Radiology_Cross-Modal_Fusion_for_Missing-Modality-Robust_Survival_Prediction_WACV_2026_paper.pdf)**  
thecvf.com

[1538] **[TRACE ELEMENT GEOCHEMICAL IMPRINTS AND MULTI-PATH HEALTH RISK ASSESSMENT OF POTENTIALLY TOXIC ELEMENTS IN SOILS FROM THE POLYMETALLIC AREA OF TASHAN-JATAU, NORTHWESTERN NIGERIA](https://search.proquest.com/openview/3e611be7f45cd87e2037718c1a84a287/1?pq-origsite=gscholar&cbl=55132)**  
proquest.com

[1539] **[Conformal Risk Control under Non-Monotone Losses: Theory and Finite-Sample Guarantees](https://arxiv.org/pdf/2604.01502)**  
arxiv.org

[1540] **[Betting on Equilibrium: Monitoring Strategic Behavior in Multi-Agent Systems](https://arxiv.org/html/2601.05427v1)**  
arxiv.org

[1541] **[Is there a minimum sample size required for the t-test to be valid?](https://stats.stackexchange.com/questions/37993/is-there-a-minimum-sample-size-required-for-the-t-test-to-be-valid)**  
stackexchange.com

[1542] **[Machine Learning for Money Laundering Detection](https://aisel.aisnet.org/cgi/viewcontent.cgi?article=1046&context=sigdsa2025)**  
aisnet.org

[1543] **[ML-AMPSIT: Machine Learning-based Automated Multi-method Parameter Sensitivity and Importance analysis Tool](https://gmd.copernicus.org/preprints/gmd-2024-56/gmd-2024-56-manuscript-version4.pdf)**  
copernicus.org

[1544] **[Cost-Sensitive Fraud Detection with Reliability Calibration: A Practical Pipeline with XGBoost and Focal-Proxy Reweighting | International Journal of Information Technology and Business](https://ejournal.uksw.edu/ijiteb/article/view/15569)**  
uksw.edu

[1545] **[Cause-Effect Driven Optimization for Robust Medical Visual Question Answering with Language Biases | IJCAI](https://ijcai.org/proceedings/2025/280)**  
ijcai.org

[1546] **[End-to-End Explainable Sequential Recommendation Based on Multi-Strategy Training and Adaptive Loss Balancing](https://ieeexplore.ieee.org/iel8/6287639/11323511/11534593.pdf)**  
ieee.org

[1547] **[Geochemical Characterization and Assessment of Potentially Toxic Elements in Agricultural Topsoils of Al-Jouf, Saudi Arabia](https://www.mdpi.com/2075-163X/16/12/1235/pdf)**  
mdpi.com

[1548] **[Aaditya K. Ramdas – Curriculum Vitae](https://stat.cmu.edu/~aramdas/AadityaRamdasCV.pdf)**  
cmu.edu

[1549] **[Non-vacuous Bounds for the test error of Deep Learning without any change to the trained models | OpenReview](https://openreview.net/forum?id=Bitk7yCRXB)**  
openreview.net

[1550] **[Browse Papers - glucose.ai](https://glucose.ai/papers?method=ResNet)**  
glucose.ai

[1551] **[ML-AMPSIT: Machine Learning-based Automated Multi-method Parameter Sensitivity and Importance analysis Tool](https://gmd.copernicus.org/preprints/gmd-2024-56/gmd-2024-56-manuscript-version3.pdf)**  
copernicus.org

[1552] **[Loss Functions in XGBoost. - and how to customize them | by Datamapu | Medium](https://medium.com/@pumaline/loss-functions-in-xgboost-c89885b57346)**  
medium.com

[1553] **[Aligning Evaluation with Clinical Priorities: Calibration, Label Shift, and Error Costs](https://arxiv.org/pdf/2506.14540)**  
arxiv.org

[1554] **[Cost-Sensitive Fraud Detection with Reliability Calibration: A Practical Pipeline with XGBoost and Focal-Proxy Reweighting](https://ejournal.uksw.edu/ijiteb/article/download/15569/3415/70034)**  
uksw.edu

[1555] **[Cause-Effect Driven Optimization for Robust Medical Visual Question Answering with Language Biases](https://arxiv.org/pdf/2506.17903)**  
arxiv.org

[1556] **[Multi-Task Cooperative Learning via Searching for Flat Minima](https://ora.ox.ac.uk/objects/uuid:ecfef9cb-4186-4559-b991-08685a86ef41/files/shd76s1775)**  
ox.ac.uk

[1557] **[Data-driven in silico toxicity profiling of marketed drugs and retrospective analysis of post-marketing withdrawal risk](https://www.tandfonline.com/doi/pdf/10.1080/15376516.2026.2704958)**  
tandfonline.com

[1558] **[Occupancy-based Quantile Risk Control](https://openreview.net/pdf/09426e234b5d2ceeac43b3a05e006666999c59bc.pdf)**  
openreview.net

[1559] **[E-values: Theory and methods](https://sas.uwaterloo.ca/~wang/pages/WPS6.html)**  
uwaterloo.ca

[1560] **[One-Sample t-Test | Introduction to Statistics | JMP](https://www.jmp.com/en/statistics-knowledge-portal/inferential-statistics/hypothesis-testing/one-sample-t-test)**  
jmp.com

[1561] **[Ray Distributed XGBoost on GPU. Garrett Frere](https://medium.com/snowflake/ray-distributed-xgboost-on-gpu-ce5eaf109258)**  
medium.com

[1562] **[Application of Boosting in Recommender Systems](https://search.proquest.com/openview/e3e10a3446f56f5cc237d7c8e6838fc3/1?pq-origsite=gscholar&cbl=326259)**  
proquest.com

[1563] **[Cost-Sensitive Learning: Beyond the Accuracy in Imbalanced Classification | Train in Data Blog](https://blog.trainindata.com/cost-sensitive-learning-for-imbalanced-data/)**  
trainindata.com

[1564] **[Medical artificial intelligence toolbox (MAIT): an explainable machine learning framework for binary classification, survival mo](https://arxiv.org/pdf/2501.04547?)**  
arxiv.org

[1565] **[Controllable Pareto Trade-off between Fairness and Accuracy](https://arxiv.org/pdf/2509.13651)**  
arxiv.org

[1566] **[Performance Evaluation of EfficientNet-V2-S Across Single-Task and Multi-Task Configurations for Mandibular Impacted Third Molar](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/14298/142980L/Performance-evaluation-of-efficientNet-V2-S-across-single-task-and/10.1117/12.3119830.pdf)**  
spiedigitallibrary.org

[1567] **[Accumulation patterns and health risk assessment of potentially toxic elements in the topsoil of two sloping vineyards (Tokaj-He](https://d-nb.info/1265322309/34)**  
d-nb.info

[1568] **[A tiny review on e-values and e-processes](https://sas.uwaterloo.ca/~wang/files/e-review.pdf)**  
uwaterloo.ca

[1569] **[Method Detection Limit - Frequent Questions | US EPA](https://www.epa.gov/cwa-methods/method-detection-limit-frequent-questions)**  
epa.gov

[1570] **[Fitting a Linear Simulation with XGBoost — SHAP latest documentation](https://shap.readthedocs.io/en/latest/example_notebooks/tabular_examples/tree_based_models/Fitting%20a%20Linear%20Simulation%20with%20XGBoost.html)**  
readthedocs.io

[1571] **[NeurIPS Poster Learning Gradient Boosted Decision Trees with Algorithmic Recourse](https://neurips.cc/virtual/2025/poster/115809)**  
neurips.cc

[1572] **[Calibration and Uncertainty Quantification for Safety-Critical Systems](https://www.ijsat.org/papers/2025/4/9291.pdf)**  
ijsat.org

[1573] **[Classifier Calibration and the End of ROC-Based Threshold Selection | by Valeriy Manokhin, PhD, MBA, CQF](https://valeman.medium.com/classifier-calibration-and-the-end-of-roc-based-threshold-selection-d8e52086cb12)**  
medium.com

[1574] **[Transcriptome Transformer: improving patient survival prediction via multitask learning of transcriptomic and clinical features - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12645844/)**  
nih.gov

[1575] **[Class-level DILI saturation and hERG-driven risk stratification among 2024–2025 FDA-approved kinase inhibitors: an in silico multi-platform safety analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13486050/)**  
nih.gov

[1576] **[Statistical hypothesis test - Wikipedia](https://en.wikipedia.org/wiki/Statistical_hypothesis_test)**  
wikipedia.org

[1577] **[Foundation Models in Medical Imaging -A Review and Outlook](https://arxiv.org/html/2506.09095v4)**  
arxiv.org

[1578] **[Multimodal Deep Learning and Data Fusion in Precision Breast Oncology: Clinical Applications, Fusion Strategies, and Future Directions](https://www.isjtrend.com/article_235364.html)**  
isjtrend.com

[1579] **[Deep Neural Frameworks for Integrating Multimodal Healthcare Data](https://aijcst.org/index.php/aijcst/article/download/293/275)**  
aijcst.org

[1580] **[Physiologically Informed Deep Learning: A Multi-Scale Framework for Next-Generation PBPK Modeling](https://arxiv.org/pdf/2602.18472)**  
arxiv.org

[1581] **[arXiv:2405.00166v1 [cs.LG] 30 Apr 2024](https://arxiv.org/pdf/2405.00166)**  
arxiv.org

[1582] **[AI in Pharmacokinetics: The Computational Revolution Reshaping Drug Development - PharmaFeatures](https://pharmafeatures.com/ai-in-pharmacokinetics-the-computational-revolution-reshaping-drug-development/)**  
pharmafeatures.com

[1583] **[Precision Therapeutics: The Applications of Machine Learning in Personalized Medicine and Pharmacogenomics](https://www.igi-global.com/chapter/precision-therapeutics/400694)**  
igi-global.com

[1584] **[vToxiNet: a biologically constrained deep learning framework for interpretable prediction of drug-induced hepatotoxicity - PubMed](https://pubmed.ncbi.nlm.nih.gov/41846970/)**  
nih.gov

[1585] **[Deep Learning–Based Multimodal Prediction of Neoadjuvant Chemotherapy Response in Locally Advanced Rectal Cancer by Integratin](https://synapse.koreamed.org/upload/synapsexml/0036crt/pdf/crt-2025-707.pdf)**  
koreamed.org

[1586] **[AI-powered medicinal chemistry and translational drug development | Chemical Society Reviews](https://pubs.rsc.org/cs/article/55/19/9895/1294567/AI-powered-medicinal-chemistry-and-translational)**  
rsc.org

[1587] **[Modality Fusion of MRI and Clinical Data for Glioma Tumour Grading | medRxiv](https://www.medrxiv.org/content/10.64898/2026.04.20.26351308.full)**  
medrxiv.org

[1588] **[Attention-Based Multimodal Framework Improves Progression-Free Survival Prediction in Metastatic NSCLC | ASCO AI in Oncology](https://ascoai.org/articles/2026/11/attention-based-multimodal-framework-improves-progression-free-survival-prediction-in-metastatic-nsclc/)**  
ascoai.org

[1589] **[Towards Explainable Skin Cancer Classification: A Dual-Network Attention Model with Lesion Segmentation and Clinical Metadata Fusion](https://arxiv.org/html/2510.17773v1)**  
arxiv.org

[1590] **[Bridging Electronic Health Records and Clinical Texts: Contrastive Learning for Enhanced Clinical Tasks](https://arxiv.org/pdf/2505.17643)**  
arxiv.org

[1591] **[Dynamic Graph Neural Networks for Physiological Based Pharmacokinetic Modeling: A Novel Data Driven Approach to Drug Concentration Prediction](https://arxiv.org/pdf/2510.22096)**  
arxiv.org

[1592] **[Network biology to artificial intelligence: building the next generation of predictive drug discovery](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2026.1954008/pdf)**  
frontiersin.org

[1593] **[Physiologically Informed Deep Learning: A Multi-Scale Framework for Next-Generation PBPK Modeling](https://arxiv.org/html/2602.18472v1)**  
arxiv.org

[1594] **[Artificial Intelligence in Pharmacology: From Drug Discovery to Personalized Medicine and Future Horizons | IJPS Journal](https://www.ijpsjournal.com/article/Artificial+Intelligence+in+Pharmacology+From+Drug+Discovery+to+Personalized+Medicine+and+Future+Horizons)**  
ijpsjournal.com

[1595] **[A mechanistic neural network model predicts both potency and toxicity of antimicrobial combination therapies](https://www.medrxiv.org/content/10.1101/2025.03.19.25324270.full.pdf)**  
medrxiv.org

[1596] **[Advancing clinical trial outcomes using deep learning and predictive modelling: bridging precision medicine and patient-centered](https://arxiv.org/pdf/2412.07050)**  
arxiv.org

[1597] **[Towards Explainable Skin Cancer Classification: A Dual-Network Attention Model with Lesion Segmentation and Clinical Metadata Fusion](https://arxiv.org/html/2510.17773)**  
arxiv.org

[1598] **[Multimodal Representation Learning for Healthcare](https://multimodal-rep-learning-for-health.github.io/)**  
github.io

[1599] **[Physics-Informed Machine Learning in Biomedical Science and Engineering](https://arxiv.org/html/2510.05433v1)**  
arxiv.org

[1600] **[Artificial Intelligence in Pharmacokinetics and Biopharmaceutics: Current Applications, Challenges, and Future Perspectives](https://impactfactor.org/PDF/IJDDT/16/IJDDT,Vol16,Issue75s,Article178.pdf)**  
impactfactor.org

[1601] **[Integrated multi-omics and deep learning analysis reveals neurotransmitter metabolism regulatory mechanisms of Tianwang Buxin Dan - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13388300/)**  
nih.gov

[1602] **[Artificial Intelligence in Pharmacology: From Drug Discovery to Personalized Medicine and Future Horizons | IJPS Journal](https://www.ijpsjournal.com/article/artificial-intelligence-in-pharmacology-from-drug-discovery-to-personalized-medicine-and-future-horizons)**  
ijpsjournal.com

[1603] **[AI in Oncology: Predicting Adverse Drug Reactions in Hematologic Malignancies | Blood Cancers Today](https://www.bloodcancerstoday.com/post/ai-in-oncology-predicting-adverse-drug-reactions-in-hematologic-malignancies)**  
bloodcancerstoday.com

[1604] **[Meet Our New Faculty » Artificial Intelligence » UF Health » University of Florida](https://ai.ufhealth.org/connect-collaborators/welcome/)**  
ufhealth.org

[1605] **[Radiomics signature and deep learning signature of intrathrombus and perithrombus for prediction of malignant cerebral edema aft](https://pdfs.semanticscholar.org/df14/e2bbd77decb5f68ae094de19e4468ae556ea.pdf)**  
semanticscholar.org

[1606] **[Editorial: Integrated PK/PD and drug metabolism approaches in drug development and evaluation](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1941847/pdf)**  
frontiersin.org

[1607] **[Advancing Drug Discovery with AI: Machine and Deep Learning Strategies for Target Identification and Precision Nanomedicine - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13264412/)**  
nih.gov

[1608] **[Integrating Pharmacogenomics into the Beers Criteria: A Machine Learning‐driven Risk Assessment Framework for Novel Gene Drug Interactions](https://journals.lww.com/atmr/_layouts/15/oaks.journals/downloadpdf.aspx?an=02275719-202510000-00014)**  
lww.com

[1609] **[Sub-Hypergraph Attention-Based Neural Network For Predicting Effective Responses To Dose Combinations](https://digitalcommons.library.tmc.edu/cgi/viewcontent.cgi?article=1293&context=uthshis_docs)**  
tmc.edu

[1610] **[Machine learning models using multimodal data accurately predict chemotherapy-induced cardiotoxicity in breast cancer](https://www.frontiersin.org/journals/cardiovascular-medicine/articles/10.3389/fcvm.2025.1707889/pdf)**  
frontiersin.org

[1611] **[Design Choices for Multimodal Transformer Learning with Missing and Longitudinal Healthcare Data](https://arxiv.org/html/2610.14436v1)**  
arxiv.org

[1612] **[AI-Enabled Multimodal Clinical Decision Support for Solid Tumor Surveillance: A Structured Narrative Review](https://www.isjtrend.com/article_245499.html)**  
isjtrend.com

[1613] **[Transformer-Based Classification Outcome Prediction for Multimodal Stroke Treatment](https://arxiv.org/pdf/2404.12634)**  
arxiv.org

[1614] **[Discovering Intrinsic PK/PD Models Using Physics Informed Neural Networks for PAGE-Meeting 2024 - IBM Research](https://research.ibm.com/publications/discovering-intrinsic-pkpd-models-using-physics-informed-neural-networks)**  
ibm.com

[1615] **[Emerging Paradigms in Precision Dosing - Clinical Pharmacology - Merck Manual Professional Edition](https://www.merckmanuals.com/professional/clinical-pharmacology/pharmacokinetics/emerging-paradigms-in-precision-dosing)**  
merckmanuals.com

[1616] **[HyperSBINN: A Hypernetwork-Enhanced Systems Biology-Informed Neural Network for Efficient Drug Cardiosafety Assessment](https://arxiv.org/pdf/2408.14266)**  
arxiv.org

[1617] **[A systematic review of biologically-informed deep learning models for cancer](https://d-nb.info/1368629652/34)**  
d-nb.info

[1618] **[URF Publishers |an-overview-of-supervised-machine-learning-in-drug-discovery-pkpd-modeling-and-precision-pharmacogenomics](https://urfpublishers.com/journal/case-reports/article/view/an-overview-of-supervised-machine-learning-in-drug-discovery-pkpd-modeling-and-precision-pharmacogenomics)**  
urfpublishers.com

[1619] **[A novel explainable AI for revealing determinants of cancer drug response through integrative multi-omics analysis](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1759001/pdf)**  
frontiersin.org

[1620] **[AI-Driven Prediction of Cancer Treatment Toxicity Using Real-World Clinical Data](https://www.ijmpsjournal.com/assetsbackoffice/uploads/article/AI-Driven-Prediction-of-Cancer-Treatment-Toxicity-Using-Real-World-Clinical-Data.pdf)**  
ijmpsjournal.com

[1621] **[Beyond Medical Imaging - A Review of Multimodal Deep Learning in Radiology](https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.19103432)**  
techrxiv.org

[1622] **[(PDF) A Physics-Informed Neural Network Framework for Drug Pharmacokinetic-Pharmacodynamic Model Discovery](https://www.researchgate.net/publication/374950933_A_Physics-Informed_Neural_Network_Framework_for_Drug_Pharmacokinetic-Pharmacodynamic_Model_Discovery)**  
researchgate.net

[1623] **[Machine Learning and Artificial Intelligence in PK‐PD Modeling: Fad, Friend, or Foe?](https://pubrica.com/wp-content/uploads/2026/01/CPT_Perspectives.pdf)**  
pubrica.com

[1624] **[PINN-Based Quantum-GenAI Pipeline for Molecular Repurposing](https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.175616660.04650283)**  
techrxiv.org

[1625] **[Machine Learning in Computational Biology: Bridging Data and Discovery for Next-Generation Therapeutics | by Jayesh M | Medium](https://medium.com/@motwanij63/machine-learning-in-computational-biology-bridging-data-and-discovery-for-next-generation-416e07b3e8c6)**  
medium.com

[1626] **[People | AI Hub for Science](https://sciences.ncsu.edu/ai/people/)**  
ncsu.edu

[1627] **[Deep Learning-Based Computer Vision Models for Early Cancer Detection Using Multimodal Medical Imaging and Radiogenomic Integration Frameworks](https://arxiv.org/pdf/2512.00714)**  
arxiv.org

[1628] **[PumasAI is Set to Revolutionize Pharmacometrics and Clinical Pharmacology with the Launch of AskPumas and DeepPumas](https://pumas.ai/news/pumasai-is-set-to-revolutionize-pharmacometrics-and-clinical-pharmacology-with-the-launch-of-askpumas-and-deeppumas)**  
pumas.ai

[1629] **[Predicting Chemotherapy-Induced Peripheral Neuropathy Using Transformer-Based Multimodal Deep Learning - PubMed](https://pubmed.ncbi.nlm.nih.gov/40765998/)**  
nih.gov

[1630] **[of the effects of differences in body size and habitus (eg, obesity) on...](https://www.researchgate.net/figure/of-the-effects-of-differences-in-body-size-and-habitus-eg-obesity-on-pharmacokinetics_fig5_375524203)**  
researchgate.net

[1631] **[Multimodal AI predicts clinical outcomes of drug combinations from preclinical data](https://arxiv.org/html/2503.02781v1)**  
arxiv.org

[1632] **[AI-enabled precision prediction and proactive management of cutaneous toxicities in cancer immunoradiotherapy (ICI+RT)](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1800254/pdf)**  
frontiersin.org

[1633] **[DeepCt: Predicting pharmacokinetic concentration-time curves and compartmental models](https://chemrxiv.org/doi/pdf/10.26434/chemrxiv-2024-vg9h7)**  
chemrxiv.org

[1634] **[Radiomics and artificial intelligence in precision radiotherapy for cervical cancer: a narrative review](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1781422/pdf)**  
frontiersin.org

[1635] **[Multimodal AI Model Prognostic for Long-Term Recurrence Following Treatment for Early Breast Cancer | OncLive](https://www.onclive.com/view/multimodal-ai-model-prognostic-for-long-term-recurrence-following-treatment-for-early-breast-cancer)**  
onclive.com

[1636] **[AI-Driven Modeling and Optimization of Drug Delivery and Pharmacokinetic Processes](https://impactfactor.org/PDF/IJDDT/16/IJDDT,Vol16,Issue21s,Article99.pdf)**  
impactfactor.org

[1637] **[Multimodal prediction for radiotherapy-induced hematologic toxicity in rectal cancer patients - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13421654/)**  
nih.gov

[1638] **[Artificial Intelligence in Designing Personalized Cancer Treatment Plans](https://honcology.com/blog/artificial-intelligence-in-designing-personalized-cancer-treatment-plans)**  
honcology.com

[1639] **[An Overview of Supervised Machine Learning in Drug Discovery, PK/PD Modeling and Precision Pharmacogenomics](https://urfpublishers.com/journal/case-reports/open-access/an-overview-of-supervised-machine-learning-in-drug-discovery-pkpd-modeling-and-precision-pharmacogenomics.pdf)**  
urfpublishers.com

[1640] **[Multimodal Fusion Artificial Intelligence Model to Predict Risk for MACE and Myocarditis in Cancer Patients Receiving Immune Checkpoint Inhibitor Therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11699614/)**  
nih.gov

[1641] **[Automated Comprehensive CT Assessment of the Risk of Diabetes and Associated Cardiometabolic Conditions | Radiology](https://pubs.rsna.org/doi/abs/10.1148/radiol.233410)**  
rsna.org

[1642] **[Systematic Review Evaluates Deep Learning Generative Models in Medical Imaging](https://bioengineer.org/systematic-review-evaluates-deep-learning-generative-models-in-medical-imaging/)**  
bioengineer.org

[1643] **[Beyond the Tumor: Recurrence-Prone Radiomics for Prognostication in Negative PSMA PET/CT scans of Prostate Cancer](https://arxiv.org/pdf/2603.19368)**  
arxiv.org

[1644] **[Lei Zhang's research works | Zhejiang Medical University, Hangzhou and other places](https://www.researchgate.net/scientific-contributions/Lei-Zhang-2367889915)**  
researchgate.net

[1645] **[Current Pharmaceutical Biotechnology](https://www.ingentaconnect.com/content/ben/ctmc/2022/00000022/00000026/art00005?crawler=true&mimetype=application/pdf)**  
ingentaconnect.com

[1646] **[Review of glioblastoma and systemic comorbidities](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2026.1882982/pdf)**  
frontiersin.org

[1647] **[Uncertainty-Aware Longitudinal Forecasting of Alzheimer's Disease Progression Using Deep Learning](https://arxiv.org/pdf/2606.24604)**  
arxiv.org

[1648] **[Inferring Clinically Relevant Molecular Subtypes of Pancreatic Cancer from Routine Histopathology Using Deep Learning - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12803379/)**  
nih.gov

[1649] **[Automated Comprehensive CT Assessment of the Risk of Diabetes and Associated Cardiometabolic Conditions | Radiology](https://pubs.rsna.org/doi/10.1148/radiol.233410)**  
rsna.org

[1650] **[CDFP-Net: Cross-Modal Dynamic Fusion with Diffusion Priors for PET-CT Tumor Segmentation](https://papers.miccai.org/miccai-2026/paper/2844_paper.pdf)**  
miccai.org

[1651] **[CORA: a causal framework for cellular identity and behavior](https://www.facebook.com/groups/SudanResearch.net/posts/10162892973593067/)**  
facebook.com

[1652] **[Misaligned by Design: Incentive Failures in Machine Learning | MIT Economics](https://economics.mit.edu/sites/default/files/2026-05/Misaligned%20by%20Design%20-%20Inventive%20Failures%20in%20Machine%20Learning.pdf)**  
mit.edu

[1653] **[Machine learning models for drug-drug interaction prediction from computational discovery to clinical application - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12957528/)**  
nih.gov

[1654] **[Banana 0.9: An open-source, reproducible medical imaging system for low-resource gastric cancer screening](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0339892)**  
plos.org

[1655] **[AI in Musculoskeletal Imaging: An End-to-End Perspective - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13257737/)**  
nih.gov

[1656] **[Contrast Flow Pattern and Cross-Phase Specificity-Aware Diffusion Model for NCCT-to-Multiphase CECT Synthesis | MICCAI 2025 - Open Access](https://papers.miccai.org/miccai-2025/0175-Paper4773.html)**  
miccai.org

[1657] **[Hybrid Electroencephalogram‑genomic Deep Learning for Personalised Depth of Anaesthesia Monitoring: A Transformer‑based Dept](https://journals.lww.com/atmr/_layouts/15/oaks.journals/downloadpdf.aspx?an=02275719-202507000-00025)**  
lww.com

[1658] **[Position: Biology is the Challenge Physics-Informed ML Needs to Evolve](https://proceedings.neurips.cc/paper_files/paper/2025/file/af6c0a1b4a4faf1c9900d2771bafd672-Paper-Position_Paper_Track.pdf)**  
neurips.cc

[1659] **[ExposoGraph: An Interactive Platform for Carcinogen Bioactivation and Detoxification Pathway Visualization - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13179218/)**  
nih.gov

[1660] **[Asymmetric Focal Loss Improves Graph Neural Network Prediction of Drug-Drug Interactions](https://arxiv.org/pdf/2607.07611)**  
arxiv.org

[1661] **[Inferring Clinically Relevant Molecular Subtypes of Pancreatic Cancer from Routine Histopathology Using Deep Learning - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12869627/)**  
nih.gov

[1662] **[ENERGY DEGRADATION OF SOUND WAVES OF DIFFERENT FREQUENCIES | Seven Editora](https://sevenpubl.com.br/editora/en/article/view/9765)**  
sevenpubl.com.br

[1663] **[Explainable Deep Learning for Tumor Dynamic Modeling and Overall Survival Prediction using Neural-ODE](https://arxiv.org/pdf/2308.01362)**  
arxiv.org

[1664] **[ADMET predictions](https://www.vls3d.com/ADMET.html)**  
vls3d.com

[1665] **[Towards pharmacokinetic profile predictions for monoclonal antibodies using sequence based machine learning derived parameters a](https://www.biorxiv.org/content/10.1101/2025.05.22.655474.full.pdf)**  
biorxiv.org

[1666] **[Quantifying and managing uncertainty in systems biology: Mechanistic and data-driven models](https://digital.csic.es/bitstream/10261/401289/1/Quantifying_managing_OA_2025.pdf)**  
csic.es

[1667] **[Bioptimus Manifesto](https://www.bioptimus.com/manifesto)**  
bioptimus.com

[1668] **[ARTICLE IN PRESS](https://journal.hep.com.cn/acrt/EN/PDF/10.70401/acrt.2026.0031)**  
hep.com.cn

[1669] **[Explainable deep learning approaches and clinical insights for cancer biomarker identification - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13150843/)**  
nih.gov

[1670] **[AI in Musculoskeletal Imaging: An End-to-End Perspective](https://www.mdpi.com/2077-0383/15/11/4077)**  
mdpi.com

[1671] **[a) Summary of domain adaptation methodologies employed in medical imaging](https://www.researchgate.net/figure/a-Summary-of-domain-adaptation-methodologies-employed-in-medical-imaging-b-Different_fig2_343799331)**  
researchgate.net

[1672] **[The Mechanostat Theory (adapted from Frost, 2003).](https://www.researchgate.net/figure/The-Mechanostat-Theory-adapted-from-Frost-2003_fig2_352121595)**  
researchgate.net

[1673] **[Physiology-Informed Conditional Variational Autoencoder for Generating Pediatric Virtual Patients | medRxiv](https://www.medrxiv.org/content/10.64898/2026.01.21.26344442v1.full-text)**  
medrxiv.org

[1674] **[Pharmacokinetics In the Era of Precision Medicine: From Molecular Mechanisms to Artificial Intelligence](https://ijprajournal.com/issue_dcp/Pharmacokinetics%20In%20the%20Era%20of%20Precision%20Medicine%20From%20Molecular%20Mechanisms%20to%20Artificial%20Intelligence.pdf)**  
ijprajournal.com

[1675] **[Diabetic neuropathy’s immune-metabolic network: mechanistic complexity, therapeutic challenges, and the path forward](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2026.1804076/full)**  
frontiersin.org

[1676] **[A Framework for Evaluating Financial Machine Learning Decisions Under Class Imbalance, Temporal S](https://www.preprints.org/frontend/manuscript/c402f515c6563ebeddaf5c02b850b986/download_pub)**  
preprints.org

[1677] **[ATTNSOM: Learning Cross-Isoform Attention for Cytochrome P450 Site-of-Metabolism](https://arxiv.org/pdf/2601.20891)**  
arxiv.org

[1678] **[Precision Pharmacotherapy and the Artificial Intelligence Revolution in the Neonatal Intensive Care Unit: Developmental Pharmacology, Drug Safety, and Generative](https://www.preprints.org/frontend/manuscript/cefbaa6aa0ce449da64d8b0c6197b52d/download_pub)**  
preprints.org

[1679] **[In Silico ADMET Modeling: The 20-Year Machine Learning Roadmap Cutting Drug Attrition and Protecting Pharma’s $2.6B R&D Bets - DrugPatentWatch](https://www.drugpatentwatch.com/blog/advancements-in-in-silico-admet-modeling-a-20-year-journey-of-machine-learning-in-drug-discovery-at-bayer-pharma/)**  
drugpatentwatch.com

[1680] **[A flexible model-free prediction-based framework for feature ranking](http://jmlr.org/papers/volume22/20-673/20-673.pdf)**  
jmlr.org

[1681] **[PSyGenTAB: A Privacy-Preserving Framework for Synthetic Clinical Tabular Data Generation via Constrained Optimization](https://arxiv.org/pdf/2606.18518)**  
arxiv.org

[1682] **[Updates on Anticancer Therapy-Mediated Vascular Toxicity and New Horizons in Therapeutic Strategies](https://www.frontiersin.org/journals/cardiovascular-medicine/articles/10.3389/fcvm.2021.694711/full)**  
frontiersin.org

[1683] **[Transcranial Magnetic Stimulation for the Treatment of Chemo Brain](https://www.mdpi.com/1424-8220/23/19/8017)**  
mdpi.com

[1684] **[Toward evidence-grounded AI systems for medication safety](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2026.1949488/pdf)**  
frontiersin.org

[1685] **[Artificial intelligence in oncology drug development and management: a precision medicine perspective](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2025.1609827/full)**  
frontiersin.org

[1686] **[The Predictive Value of Neutrophil‐To‐Lymphocyte Ratio (NLR) for Response to Neoadjuvant Immunochemotherapy in Resectable IIA–IIIB Non‐Small Cell Lung Cancer in Real‐World Practice - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13328838/)**  
nih.gov

[1687] **[Learning Contrastive Multimodal Fusion with Improved Modality Dropout for Disease Detection and Prediction | MICCAI 2025 - Open Access](https://papers.miccai.org/miccai-2025/0483-Paper2038.html)**  
miccai.org

[1688] **[Multimodal Deep Learning for Uncertainty-Aware Radiation Pneumonitis Risk Prediction](https://arxiv.org/pdf/2608.28937)**  
arxiv.org

[1689] **[Deep learning NTCP model for late dysphagia after radiotherapy for head and neck cancer patients based on 3D dose, CT and segmen](https://www.medrxiv.org/content/10.1101/2025.06.20.25329926v1.full.pdf)**  
medrxiv.org

[1690] **[Endocrine Adverse Events Induced by Cancer Treatments: The Role of 18F-Fluorodeoxyglucose Positron Emission Tomography](https://pmc.ncbi.nlm.nih.gov/articles/PMC12384139/)**  
nih.gov

[1691] **[Artificial Intelligence for COVID-19 Drug Discovery and Vaccine Development](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2020.00065/full)**  
frontiersin.org

[1692] **[Cancer Treatment Side Effects: Chemotherapy, Radiation, Surgery - The Patient Story](https://thepatientstory.com/cancers/faq/side-effects/)**  
thepatientstory.com

[1693] **[Multimodal Regression Framework](https://www.emergentmind.com/topics/multimodal-regression-framework)**  
emergentmind.com

[1694] **[Multi-modal AI in precision medicine: integrating genomics, imaging, and EHR data for clinical insights](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1743921/pdf)**  
frontiersin.org

[1695] **[Causal machine learning for predicting treatment outcomes](https://epub.ub.uni-muenchen.de/121820/1/causal_ml_nature_medicine.pdf)**  
uni-muenchen.de

[1696] **[Multi-Objective Optimization for Differentially Private and Fair Machine Learning](https://aaltodoc.aalto.fi/bitstreams/254ddc77-bfef-4f4f-8619-d5009defa9de/download)**  
aalto.fi

[1697] **[FDG PET/CT to detect bone marrow involvement in the initial staging of patients with aggressive non-Hodgkin lymphoma: results from the prospective, multicenter PETAL and OPTIMAL>60 trials](https://pmc.ncbi.nlm.nih.gov/articles/PMC8440256/)**  
nih.gov

[1698] **[2025 IEEE 37th International Conference on Tools with Artificial Intelligence (ICTAI)](https://www.computer.org/csdl/proceedings/ictai/2025/2ct0EAiUeg8)**  
computer.org

[1699] **[Artificial Intelligence and Multi-Omics in Pharmacogenomics: A New Era of Precision Medicine - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12381589/)**  
nih.gov

[1700] **[Exelixis and Merck Sign Clinical Development Collaboration to Evaluate Investigational Zanzalintinib in Combination With KEYTRUDA® (pembrolizumab) in Head and Neck Cancer and in Combination With WELIREG® (belzutifan) in Renal Cell Carcinoma](https://www.merck.com/news/exelixis-and-merck-sign-clinical-development-collaboration-to-evaluate-investigational-zanzalintinib-in-combination-with-keytruda-pembrolizumab-in-head-and-neck-cancer-and-in-combination-with/)**  
merck.com

[1701] **[MIRNet: Integrating Constrained Graph-Based Reasoning with Pre-training for Diagnostic Medical Imaging](https://ojs.aaai.org/index.php/AAAI/article/view/41218/45179)**  
aaai.org

[1702] **[UC San Francisco Previously Published Works](https://escholarship.org/content/qt5hm0z472/qt5hm0z472.pdf?v=lg)**  
escholarship.org

[1703] **[Chemotherapy and cognitive function: comprehensive review on Methotrexate- induced chemobrain](https://pdfs.semanticscholar.org/89d3/7f99db78d4c11a179a7669b8dd93789b5506.pdf)**  
semanticscholar.org

[1704] **[Artificial Intelligence-Driven Theranostics: Integrating Machine Learning For Precision Diagnosis And Personalized Therapy | IJSRT Journal](https://www.ijsrtjournal.com/article/artificial-intelligence-driven-theranostics-integrating-machine-learning-for-precision-diagnosis-and-personalized-therapy)**  
ijsrtjournal.com

[1705] **[2026 IEEE 39th International Symposium on Computer-Based Medical Systems (CBMS)](https://www.computer.org/csdl/proceedings/cbms/2026/2krxIOHxiV2)**  
computer.org

[1706] **[Vertebral Compression Fractures - StatPearls - NCBI Bookshelf](https://www.ncbi.nlm.nih.gov/books/NBK448171/)**  
nih.gov

[1707] **[Perspective: Leveraging Domain Knowledge for Tabular Machine Learning in the Medical Domain](https://aclanthology.org/2025.trl-1.11.pdf)**  
aclanthology.org

[1708] **[The Effects of Chemotherapy on Your Body](https://www.healthline.com/health/cancer/effects-on-body)**  
healthline.com

[1709] **[QA-MoE: Quality-Aware and Stable Multimodal Mixture-of-Experts for Robust Clinical Prediction in Noisy and Missing-Modal Settings | IJCAI](https://ijcai.org/proceedings/2026/766)**  
ijcai.org

[1710] **[Artificial Intelligence–Driven Personalized Drug Delivery Systems: A Machine Learning Framework](https://impactfactor.org/PDF/IJDDT/16/IJDDT,Vol16,Issue20s,Article42.pdf)**  
impactfactor.org

[1711] **[Risk prediction model for radiation pneumonitis in breast cancer radiotherapy based on dose–volume parameters combined with the neutrophil-to-lymphocyte ratio - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13008648/)**  
nih.gov

[1712] **[Automated CT-Based Muscle Density Predicts... : Journal of Cachexia, Sarcopenia and Muscle - Open Access](https://www.ovid.com/jnls/jcsm/fulltext/10.1002/jcsm.70268~automated-ct-based-muscle-density-predicts-mortality)**  
ovid.com

[1713] **[free (w/ or w/o commercial version) – NMMItools](https://nmmitools.org/category/free-w-or-w-o-commercial-version/)**  
nmmitools.org

[1714] **[Pharmacogenomic biomarkers in oncology: evidence, clinical utility, and barriers to implementation](https://www.tandfonline.com/doi/pdf/10.1080/1120009X.2026.2709952)**  
tandfonline.com

[1715] **[Artificial Intelligence in Dose Selection and Optimization: A Comprehensive Review on Transforming Modern Drug Development](https://ijsrem.com/download/artificial-intelligence-in-dose-selection-and-optimization-a-comprehensive-review-on-transforming-modern-drug-development/fulltext.pdf)**  
ijsrem.com

[1716] **[Jingshen Wang's research works | University of California, Berkeley, Berkeley (UCB) and other places](https://www.researchgate.net/scientific-contributions/Jingshen-Wang-2200586634)**  
researchgate.net

[1717] **[NeurIPS 2023 Papers](https://neurips.cc/virtual/2023/papers.html)**  
neurips.cc

[1718] **[Machine Learning Classifiers on Predicting the Survival of Pediatric Hematologic Transplant Patients](https://www.atlantis-press.com/article/126010285.pdf)**  
atlantis-press.com

[1719] **[Multi-label classification of symptom terms from free-text bilingual adverse drug reaction reports using natural language processing - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9352066/)**  
nih.gov

[1720] **[NMMI tools](https://nmmitools.org/nmmi-tools/)**  
nmmitools.org

[1721] **[Epic Readmission Risk Model Appearance in Patient Lists. Risk variables blurred at request of Epic.](https://www.researchgate.net/figure/Epic-Readmission-Risk-Model-Appearance-in-Patient-Lists-Risk-variables-blurred-at_fig1_343902425)**  
researchgate.net

[1722] **[Comparison of Therapeutic Strategies. (A) The classic “one-drug,...](https://www.researchgate.net/figure/Comparison-of-Therapeutic-Strategies-A-The-classic-one-drug-one-target-model-where_fig2_395639824)**  
researchgate.net

[1723] **[How to Prompt Your Robot: A PromptBook for Manipulation Skills with Code as Policies | OpenReview](https://openreview.net/forum?id=T8AiZj1QdN)**  
openreview.net

[1724] **[Multi-label classification of symptom terms from free-text bilingual adverse drug reaction reports using natural language proces](https://journals.plos.org/plosone/article/file?id=10.1371/journal.pone.0270595&type=printable)**  
plos.org

[1725] **[Automated CT‐Based Muscle Density Predicts Mortality Regardless of Muscle Area](https://search.proquest.com/openview/c73f06f088eca45f3acab7c9d6019839/1?pq-origsite=gscholar&cbl=4370305)**  
proquest.com

[1726] **[image analysis – NMMItools](https://nmmitools.org/category/image-analysis/)**  
nmmitools.org

[1727] **[The Role of Pharmacogenetic Biomarkers in Pain - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12383745/)**  
nih.gov

[1728] **[Toxicogenomics in drug discovery and development: mechanistic analysis of compound/class-dependent effects using the DrugMatrix® database](https://search.proquest.com/openview/c8fbeab3c2bc53cca53dc771981e04c9/1?pq-origsite=gscholar&cbl=54549)**  
proquest.com

[1729] **[Downloads 2019](https://icml.cc/Downloads/2019)**  
icml.cc

[1730] **[Downloads 2019](https://neurips.cc/Downloads/2019)**  
neurips.cc

[1731] **[Determination of the third lumbar vertebra (L3). An isolated CT image... | Download Scientific Diagram](https://www.researchgate.net/figure/Determination-of-the-third-lumbar-vertebra-L3-An-isolated-CT-image-from-the-third_fig2_337057092)**  
researchgate.net

[1732] **[A deep learning algorithm for the detection of aortic dissection on non-contrast-enhanced computed tomography via the identification and segmentation of the true and false lumens of the aorta](https://pmc.ncbi.nlm.nih.gov/articles/PMC11485366/)**  
nih.gov

[1733] **[Medical Marijuana and Treatment Personalization: The Role of Genetics and Epigenetics in Response to THC and CBD](https://www.mdpi.com/2073-4425/16/12/1487)**  
mdpi.com

[1734] **[ICLR 2024 Papers](https://iclr.cc/virtual/2024/papers.html)**  
iclr.cc

[1735] **[CT-Assessed Body Composition as Predictor of Post-Operative Complications in Lung Cancer Patients](https://search.proquest.com/openview/5c5b6e24474c553f162f7ab59c3a32fd/1.pdf?pq-origsite=gscholar&cbl=2032421)**  
proquest.com

[1736] **[Browse Papers - glucose.ai](https://glucose.ai/papers?method=database%20mining)**  
glucose.ai

[1737] **[Examples of multiple organoids chips. a Two-organs chip used to model...](https://www.researchgate.net/figure/Examples-of-multiple-organoids-chips-a-Two-organs-chip-used-to-model-T2DM-Results_fig1_389595964)**  
researchgate.net

[1738] **[ICML 2024 Papers](https://icml.cc/virtual/2024/papers.html)**  
icml.cc

[1739] **[Adaptive Multi-modal Fusion with Temporal Attention for Uncertainty-aware Closed-loop Insulin Delivery Control](https://www.ovid.com/jnls/atmr/fulltext/10.4103/atmr.atmr_77_25~adaptive-multi-modal-fusion-with-temporal-attention-for)**  
ovid.com

[1740] **[List of Accepted Papers](https://cmsworkshops.com/EMBC2026/papers/accepted_papers.php)**  
cmsworkshops.com

[1741] **[Machine Learning and Artificial Intelligence for Biomedical Applications---3rd Edition](https://www.mdpi.com/2306-5354/13/11/1362/pdf)**  
mdpi.com

[1742] **[Pharmacogenomics-Based Detection of Variants Involved in Pain, Anti-inflammatory and Immunomodulating Agents Pathways by Whole Exome Sequencing and Deep in Silico Investigations Revealed Novel Chemical Carcinogenesis and Cancer Risks - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11870856/)**  
nih.gov

[1743] **[GeneSys: Generative Modeling of Developmental System](https://www.biorxiv.org/content/biorxiv/early/2025/08/25/2025.08.20.671385.full.pdf)**  
biorxiv.org

[1744] **[Unlocking the molecular mechanisms of bamboo-based remediation of hazardous contaminants: macromolecular interactions, transport pathways, and predictive approaches](https://www.frontiersin.org/journals/plant-science/articles/10.3389/fpls.2026.1940350/full)**  
frontiersin.org

[1745] **[Curcumin Between Pleiotropic Potential and Translational Constraints](https://search.proquest.com/openview/6734787b0d801758bee399f42fe1334f/1?pq-origsite=gscholar&cbl=2032341)**  
proquest.com

[1746] **[First-Order Softmax Weighted Switching Gradient Method for Distributed Stochastic Minimax Optimization with Stochastic Constraints](https://proceedings.mlr.press/v337/luo26a.html)**  
mlr.press

[1747] **[Maximum Entropy Relaxation of Multi-Way Cardinality Constraints for Synthetic Population Generation](https://arxiv.org/pdf/2603.22558)**  
arxiv.org

[1748] **[NeurIPS Poster Constrained Entropic Unlearning: A Primal-Dual Framework for Large Language Models](https://neurips.cc/virtual/2025/poster/117318)**  
neurips.cc

[1749] **[Dr. Mushir Akhtar | alphaXiv](https://www.alphaxiv.org/@mushir-akhtar)**  
alphaxiv.org

[1750] **[Machine Learning In Pharmaceutical Research | IJSRT Journal](https://www.ijsrtjournal.com/article/machine-learning-in-pharmaceutical-research)**  
ijsrtjournal.com

[1751] **[Artificial Intelligence for Quantitative Modeling in Drug Discovery and Development: An Innovation and Quality Consortium Perspe](https://www.ascpt.org/Portals/28/docs/Annual%20Meetings/2025%20Annual%20Meeting/Summit/Clin%20Pharma%20and%20Therapeutics%20-%202023%20-%20Terranova%20-%20Artificial%20Intelligence%20for%20Quantitative%20Modeling%20in%20Drug%20Discovery%20and.pdf?ver=Y3s6fDLqiynTtSTFBv-3JQ%3D%3D)**  
ascpt.org

[1752] **[Digital Twins and Predictive AI Frameworks for Simulating Health Trajectories and Optimizing Medication Adherence in Geriatric Care[v1] | Preprints.org](https://www.preprints.org/manuscript/202602.0442)**  
preprints.org

[1753] **[Physics-Informed Neural Network Robustness and Applicability on the Curcuminoid Biosynthetic Pathway](https://edepot.wur.nl/699050)**  
wur.nl

[1754] **[Generating synthetic multi-dimensional molecular-mediator time series data for artificial intelligence-based disease trajectory](https://arxiv.org/pdf/2303.09056)**  
arxiv.org

[1755] **[An update on the importance of plasma protein binding in drug discovery and development | Request PDF](https://www.researchgate.net/publication/353967338_An_update_on_the_importance_of_plasma_protein_binding_in_drug_discovery_and_development)**  
researchgate.net

[1756] **[Autophagy-lysosome networks in oligodendrocytes: a dynamic framework for myelin integrity](https://www.frontiersin.org/journals/cell-and-developmental-biology/articles/10.3389/fcell.2026.1818512/full)**  
frontiersin.org

[1757] **[Neyman-Pearson Classification under High-Dimensional Settings](https://www.jmlr.org/papers/volume17/15-418/15-418.pdf)**  
jmlr.org

[1758] **[Untitled](https://www.studentlitteratur.se/globalassets/inriver/resources/an-introduction-to-continuous-optimization---index.pdf)**  
studentlitteratur.se

[1759] **[Constrained Entropic Unlearning: A Primal-Dual Framework for Large Language Models](https://arxiv.org/pdf/2506.05314)**  
arxiv.org

[1760] **[The Precision-Recall curve of R-CNN, Fast R-CNN and Faster R-CNN | Download Scientific Diagram](https://www.researchgate.net/figure/The-Precision-Recall-curve-of-R-CNN-Fast-R-CNN-and-Faster-R-CNN_fig2_350114364)**  
researchgate.net

[1761] **[An intelligent framework for dynamic modeling of therapeutic response using clinical compliance data](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1631599/pdf)**  
frontiersin.org

[1762] **[Early potential metabolic biomarkers of T1 stage lung adenocarcinoma based on serum metabolomics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12061714/)**  
nih.gov

[1763] **[Downloads 2024](https://neurips.cc/Downloads/2024)**  
neurips.cc

[1764] **[Nonlinear Optimization of Enzyme Kinetic Parameters](https://scialert.net/fulltext/?doi=jbs.2008.1322.1327)**  
scialert.net

[1765] **[Advances in computational methods along the exposure to toxicological response paradigm - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC9619339/)**  
nih.gov

[1766] **[Quantitative machine learning of protein interactions reveals the multiscale organization and molecular syntax of signaling networks](https://www.biorxiv.org/content/10.64898/2026.09.25.754499v1.full.pdf)**  
biorxiv.org

[1767] **[Enzyme Activity & Reaction Mechanism by Mass Spectrometry](https://www.creative-proteomics.com/mass-target/enzyme-activity-mechanism.htm)**  
creative-proteomics.com

[1768] **[Biochemically Constrained Multi‐Omics Integration Reveals Protein–Metabolite Dependencies Across Diseases - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13464550/)**  
nih.gov

[1769] **[TUC-PPO: Team Utility-Constrained Proximal Policy Optimization for Spatial Public Goods Games](https://arxiv.org/pdf/2507.02675)**  
arxiv.org

[1770] **[Constrained Entropic Unlearning: A Primal-Dual Framework for Large Language Models](https://openreview.net/pdf?id=ZtB34bQI54)**  
openreview.net

[1771] **[Machine learning models for adverse drug reaction prediction. A systematic review and three-level multilevel meta-analysis - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13617071/)**  
nih.gov

[1772] **[Artificial intelligence in preclinical nonhuman primate xenotransplantation: bridging the gap from data complexity to clinical p](https://www.ctrjournal.org/journal/download_pdf.php?doi=10.4285/ctr.26.0055)**  
ctrjournal.org

[1773] **[Overview of the Bayesian optimization workflow There are several commonalities between the (A) single-objective and (B) multi-objective settings.](https://www.researchgate.net/figure/Overview-of-the-Bayesian-optimization-workflow-There-are-several-commonalities-between_fig2_368431661)**  
researchgate.net

[1774] **[International Journal of Image, Graphics and Signal Processing (IJIGSP)](https://www.mecs-press.org/ijigsp/v18n3.html)**  
mecs-press.org

[1775] **[Homeostatic feedback model of energy metabolism with adaptive enzyme levels exhibits problem solving behavior](https://www.biorxiv.org/content/biorxiv/early/2026/05/11/2026.05.07.721661.full.pdf)**  
biorxiv.org

[1776] **[Pharmacogenetics of Direct Oral Anticoagulants: A Systematic Review](https://www.mdpi.com/2075-4426/11/1/37)**  
mdpi.com

[1777] **[Bridging the brain, body, and behavior with neuromechanical digital twins](https://arxiv.org/pdf/2601.08056)**  
arxiv.org

[1778] **[Full article: Green Innovations in Analytical Methodologies for Metoprolol Determination: A Review on Sustainable Approaches in Pharmaceutical Analysis](https://www.tandfonline.com/doi/full/10.1080/10408347.2025.2562362)**  
tandfonline.com

[1779] **[Autophagy-lysosome networks in oligodendrocytes: a dynamic framework for myelin integrity - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13139324/)**  
nih.gov

[1780] **[SESSION-AWARE PROBABILISTIC RANKING UNDER OPERATIONAL CONSTRAINTS: A UNIFIED BAYESIAN FRAMEWORK FOR COLD-START AND LONG-FORM CONTENT RECOMMENDATION](https://cyberleninka.ru/article/n/session-aware-probabilistic-ranking-under-operational-constraints-a-unified-bayesian-framework-for-cold-start-and-long-form-content)**  
cyberleninka.ru

[1781] **[Artificial intelligence in the task of segmentation and classification of brain metastases images: current challenges and future opportunities](https://www.frontiersin.org/journals/neurology/articles/10.3389/fneur.2025.1581422/full)**  
frontiersin.org

[1782] **[Accelerating the performance of machine learning classifiers using bacterial colony optimization for heart disease prediction - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13100398/)**  
nih.gov

[1783] **[Development of AI-Driven Pharmacokinetic Models for Optimizing Drug Dosing | IJPS Journal](https://www.ijpsjournal.com/article/development-of-ai-driven-pharmacokinetic-models-for-optimizing-drug-dosing)**  
ijpsjournal.com

[1784] **[Homeostatic feedback model of energy metabolism with adaptive enzyme levels exhibits problem solving behavior](https://www.biorxiv.org/content/10.64898/2026.05.07.721661v2.full.pdf)**  
biorxiv.org

[1785] **[Construction and thinking of the safety system for elderly hospitalized patients](https://dl.acm.org/doi/pdf/10.1145/3777577.3777717)**  
acm.org

[1786] **[Multi-Scale Neural Network Enhances Precision and Speed in Brain Tumor Segmentation](https://bioengineer.org/multi-scale-neural-network-enhances-precision-and-speed-in-brain-tumor-segmentation/)**  
bioengineer.org

[1787] **[mRNA-Based Vaccines and Immunomodulatory Strategies for Muscle Regeneration and Recovery: A Comprehensive Review](https://www.tandfonline.com/doi/pdf/10.1080/08820139.2026.2667884)**  
tandfonline.com

[1788] **[Multidimensional modeling and stratification of nutritional risk in non-small cell lung cancer based on artificial intelligence–derived CT body composition phenotypes](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2026.1842431/full)**  
frontiersin.org

[1789] **[Making Radiomics More Reproducible across Scanner and Imaging Protocol Variations: A Review of Harmonization Methods](https://search.proquest.com/openview/ccc7c1e0827a20d9aaf085cfd6f85ac5/1?pq-origsite=gscholar&cbl=2032376)**  
proquest.com

[1790] **[Scientia Iranica - Articles in Press](https://scientiairanica.sharif.edu/?_action=press&issue=-1&_is=Articles%20in%20Press)**  
sharif.edu

[1791] **[Fate-tox: fragment attention transformer for E(3)-equivariant multi-organ toxicity prediction](https://search.proquest.com/openview/38ae95d0c3147f97940be242530d41ba/1?pq-origsite=gscholar&cbl=54992)**  
proquest.com

[1792] **[Multi-Label Text Classification with Label Attention Aware and Correlation Aware Contrastive Learning | IJCAI](https://ijcai.org/proceedings/2025/936)**  
ijcai.org

[1793] **[Machine learning for comprehensive forecasting of Alzheimer’s Disease progression](https://escholarship.org/content/qt9gr9344s/qt9gr9344s.pdf?v=lg)**  
escholarship.org

[1794] **[[2606.20757] Evidential Fusion Network for Multimodal Survival Prediction under Missing Modalities](https://arxiv.org/abs/2606.20757)**  
arxiv.org

[1795] **[Multimodal Survival Modeling and Fairness-Aware Clinical Machine Learning for 5-Year Breast Cancer Risk Prediction](https://arxiv.org/pdf/2602.21648)**  
arxiv.org

[1796] **[Meihua Long's research works | Peking University Health Science Center, Beijing and other places](https://www.researchgate.net/scientific-contributions/Meihua-Long-2278121512)**  
researchgate.net

[1797] **[Lipedema and Dynapenia: Inflammatory Myosteatosis as a Mechanistic Link Between Tissue Expansion and Muscle Dysfunction](https://search.proquest.com/openview/16a119024fbcb96bc2862dac1c82f5c4/1?pq-origsite=gscholar&cbl=2032341)**  
proquest.com

[1798] **[Multidimensional modeling and stratification of nutritional risk in non-small cell lung cancer based on artificial intelligence](https://www.frontiersin.org/journals/nutrition/articles/10.3389/fnut.2026.1842431/pdf)**  
frontiersin.org

[1799] **[DPMix-GAN: Dual-Domain Perception and Dynamic Patch-Wise Mixing GAN for 3D CT Synthesis in MR-only Radiotherapy | MICCAI 2026 - Open Access](https://papers.miccai.org/miccai-2026/0302-Paper0524.html)**  
miccai.org

[1800] **[Yang NI | Rice University, Houston | Department of Statistics | Research profile](https://www.researchgate.net/profile/Yang-Ni-3)**  
researchgate.net

[1801] **[Fate-tox: fragment attention transformer for E(3)-equivariant multi-organ toxicity prediction](https://d-nb.info/1371691479/34)**  
d-nb.info

[1802] **[CVPR Poster Theory-Inspired Deep Multi-View Multi-Label Learning with Incomplete Views and Noisy Labels](https://cvpr.thecvf.com/virtual/2025/poster/34682)**  
thecvf.com

[1803] **[Chemotherapy Side Effects: Management Guide 2026 | HCG](https://www.hcgoncology.com/blog/chemotherapy-side-effects-management-guide-hcg/)**  
hcgoncology.com

[1804] **[NeurIPS 2026 Schedule](https://neurips.cc/virtual/2026/loc/atlanta/calendar)**  
neurips.cc

[1805] **[Deep Multimodal Learning with Missing Modality: A Survey | OpenReview](https://openreview.net/forum?id=tc7RFcx4hT)**  
openreview.net

[1806] **[CPSign - Conformal Prediction for Cheminformatics Modeling](https://www.biorxiv.org/content/10.1101/2023.11.21.568108v1.full.pdf)**  
biorxiv.org

[1807] **[BreastSurPro: A Multimodal Deep Survival Model for Breast Cancer](https://www.isjtrend.com/article_232738.html)**  
isjtrend.com

[1808] **[From Accuracy to Accountability: Reframing Uncertainty in Deep Learning for Medical Imaging](https://www.techrxiv.org/doi/pdf/10.36227/techrxiv.176523434.40527939)**  
techrxiv.org

[1809] **[Machine learning estimation of FVIII pharmacokinetic parameters in Chinese children with severe Hemophilia A](https://search.proquest.com/openview/2d8bc764936933a3ab06af5e25a46fd2/1?pq-origsite=gscholar&cbl=2041915)**  
proquest.com

[1810] **[The trust gap in generative medical imaging: Evidence, risks, and a roadmap toward responsible adoption](https://research-management.mq.edu.au/ws/portalfiles/portal/520925742/Publisher_version_open_access_.pdf)**  
mq.edu.au

[1811] **[Deep conditional generative model for longitudinal single-slice abdominal computed tomography harmonization - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10987005/)**  
nih.gov

[1812] **[MPMR: Multi-Scale Feature and Probability Map for Melanoma Recognition](https://www.frontiersin.org/journals/medicine/articles/10.3389/fmed.2021.775587/full)**  
frontiersin.org

[1813] **[A transformer-based multi-task deep learning model for simultaneous T-stage identification and segmentation of nasopharyngeal carcinoma](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2024.1377366/full)**  
frontiersin.org

[1814] **[Multi-Label Text Classification with Label Attention Aware and Correlation Aware Contrastive Learning](https://ijcai.org/proceedings/2025/0936.pdf)**  
ijcai.org

[1815] **[Tumor cell specific total mRNA expression informed neural networks predicts cancer progression](https://www.biorxiv.org/content/10.64898/2026.05.01.722212.full.pdf)**  
biorxiv.org

[1816] **[Prediction of compound in vivo pharmacokinetics in rats using machine and deep learning](https://www.repository.cam.ac.uk/bitstreams/9fa2c0e3-457e-4418-b412-4da5fddd2543/download)**  
cam.ac.uk

[1817] **[Multimodal Machine Learning for Early Prediction of Metastasis in a Swedish Multi- Cancer Cohort](https://arxiv.org/pdf/2603.29793)**  
arxiv.org

[1818] **[Probabilistic Feature Imputation and Uncertainty-Aware Multimodal Federated Aggregation](https://raw.githubusercontent.com/mlresearch/v315/main/assets/shahid26a/shahid26a.pdf)**  
githubusercontent.com

[1819] **[A review of mechanistic learning in mathematical oncology](https://www.frontiersin.org/journals/immunology/articles/10.3389/fimmu.2024.1363144/pdf)**  
frontiersin.org

[1820] **[Synthetic CT generation for pelvic cases based on deep learning in multi-center datasets](https://d-nb.info/1343306582/34)**  
d-nb.info

[1821] **[Doctor Thanos Avramidis | University of Southampton](https://www.southampton.ac.uk/people/5x5np6/doctor-thanos-avramidis)**  
southampton.ac.uk

[1822] **[A review on integrated machine learning and deep learning driven artificial intelligence models for pharmacokinetics and toxicokinetics predictions, and their application - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13084680/)**  
nih.gov

[1823] **[Multi-Label Contrastive Learning : A Comprehensive Study arXiv:2412.00101v2 [cs.LG] 3 Jan 2025](https://arxiv.org/pdf/2412.00101)**  
arxiv.org

[1824] **[Revolutionizing triple-negative metastatic breast cancer treatment: sacituzumab Govitecan’s role in advancing chemotherapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11374285/)**  
nih.gov

[1825] **[Next-Generation Artificial Intelligence for ADME Prediction in Drug Discovery: From Small Molecules to Biologics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12910220/)**  
nih.gov

[1826] **[Natural Resources for Human Health](https://www.nrfhh.com/index.php/journal/article/download/3834/2270/9105)**  
nrfhh.com

[1827] **[qatab-sclc: an explainable quality-aware multimodal pet/ct–clinical machine learning](https://geneticsmr.com/index.php/gmr/article/download/3950/2500)**  
geneticsmr.com

[1828] **[Principled Uncertainty in Clinical AI: End-to-End Bayesian Modelling and Algorithmic Equity Auditing Across Multimodal Patient D](https://arxiv.org/pdf/2606.09789)**  
arxiv.org

[1829] **[Medical World Model: From Passive Prediction to Active Simulation in Medicine[v1] | Preprints.org](https://www.preprints.org/manuscript/202604.2168)**  
preprints.org

[1830] **[Comparison of Synthetic Computed Tomography Generation Methods, Incorporating Male and Female Anatomical Differences, for Magnetic Resonance Imaging-Only Definitive Pelvic Radiotherapy](https://pmc.ncbi.nlm.nih.gov/articles/PMC8861348/)**  
nih.gov

[1831] **[Multi-task meta-attention network for traditional Chinese medicine diagnostic recommendation](https://www.frontiersin.org/journals/public-health/articles/10.3389/fpubh.2025.1549679/pdf)**  
frontiersin.org

[1832] **[OnSIDES (ON-label SIDE effectS resource) Database: Extracting Adverse Drug Events from Drug Labels using Natural Language Processing Models - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC12256195/)**  
nih.gov

[1833] **[Innovations in colorectal cancer treatment: trifluridine and tipiracil with bevacizumab for improved outcomes – a review](https://www.frontiersin.org/journals/oncology/articles/10.3389/fonc.2024.1296765/full)**  
frontiersin.org

[1834] **[Fast-adapting graph neural network with prior knowledge for drug response prediction across preclinical and clinical data](https://pmc.ncbi.nlm.nih.gov/articles/PMC12613006/)**  
nih.gov

[1835] **[Learning Contrastive Multimodal Fusion with Improved Modality Dropout for Disease Detection and Prediction](https://arxiv.org/html/2509.18284v1)**  
arxiv.org

[1836] **[Position Paper: Integrating Explainability and Uncertainty Estimation in Medical AI](https://arxiv.org/html/2509.18132v1)**  
arxiv.org

[1837] **[Quantitative cancer-immunity cycle modeling: A roadmap from complex dynamics to AI-decoded precision medicine](https://www.aimsciences.org/article/doi/10.3934/dcdsi.P260201?viewType=HTML)**  
aimsciences.org

[1838] **[CausalTwin: Path-Dependent Support-Aware Estimation for Longitudinal Counterfactual Rollout](https://openreview.net/pdf/e6ea73822f8226a05a1b6ac0567e7d1f51b17998.pdf)**  
openreview.net

[1839] **[The Final Frontier of Drug Delivery: Navigating the Blood-Brain Barrier](https://www.trxcap.com/posts/the-final-frontier-of-drug-delivery-navigating-the-blood-brain-barrier)**  
trxcap.com

[1840] **[EG-BINN: Parameter-Efficient Ensembling of Gated Biologically Informed Neural Networks for Epigenetic Age Estimation](https://www.biorxiv.org/content/10.64898/2026.10.17.759869v1.full.pdf)**  
biorxiv.org

[1841] **[Two women with similar age, BMI, and levels of lean muscle mass but...](https://www.researchgate.net/figure/Two-women-with-similar-age-BMI-and-levels-of-lean-muscle-mass-but-with-differing-levels_fig3_260196601)**  
researchgate.net

[1842] **[A Deep Learning Approach to Visualize Aortic Aneurysm Morphology Without the Use of Intravenous Contrast Agents](https://www.ovid.com/jnls/annalsofsurgery/fulltext/10.1097/sla.0000000000004835~a-deep-learning-approach-to-visualize-aortic-aneurysm)**  
ovid.com

[1843] **[Intrapatient Changes in CT-Based Body Composition After Initiation of Semaglutide (Glucagon-Like Peptide-1 Receptor](https://ajronline.org/doi/pdf/10.2214/AJR.24.31805)**  
ajronline.org

[1844] **[Multi-Modal Deep Learning Integrates Spatial Topologies and Sequential Motifs to Identify Class I HDAC Inhibitors as Pan-Cancer Therapeutics | bioRxiv](https://www.biorxiv.org/content/10.64898/2026.04.22.720196v2.full-text)**  
biorxiv.org

[1845] **[The architecture of the hybrid CNN-Transformer brain segmentation... | Download Scientific Diagram](https://www.researchgate.net/figure/The-architecture-of-the-hybrid-CNN-Transformer-brain-segmentation-network-from-mpMRI_fig6_378212103)**  
researchgate.net

[1846] **[Interpreting the Synchronization Gap: The Hidden Mechanism Inside Diffusion Transformers](https://arxiv.org/pdf/2603.20987)**  
arxiv.org

[1847] **[AI-Driven Multi-Omics Integration for Targeted Drug Discovery Against Cancer Stem Cells](https://www.nrfhh.com/index.php/journal/article/download/3752/2207)**  
nrfhh.com

[1848] **[Membrane Transport Proteins: Families, Mechanisms, Drug Discovery, and Multi-Omics Validation](https://www.metwarebio.com/membrane-transport-proteins-drug-discovery/)**  
metwarebio.com

[1849] **[Tissue‐Level Modeling of Xenobiotic Metabolism in Liver: An Emerging Tool for Enabling Clinical Translational Research - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC3068531/)**  
nih.gov

[1850] **[Intermuscular fat is generally considered to be any fat (including the...](https://www.researchgate.net/figure/Intermuscular-fat-is-generally-considered-to-be-any-fat-including-the-fat-between-muscle_fig1_260196601)**  
researchgate.net

[1851] **[Liver tumor segmentation using G-Unet and the impact of preprocessing and postprocessing methods](https://search.proquest.com/openview/d96f5a3a1e1122c0636bf16be4c04ace/1?pq-origsite=gscholar&cbl=54626)**  
proquest.com

[1852] **[The Impact of Radiation Dose on CT‐Based Body Composition Analysis: A Large‐Animal Study](https://duepublico2.uni-due.de/servlets/MCRFileNodeServlet/duepublico_derivate_00084339/J_cachexia_sarcopenia_muscle_2025_16_e13741.pdf)**  
uni-due.de

[1853] **[Spine Research & Innovation](https://stavyaspine.com/technology/innovation-research/)**  
stavyaspine.com

[1854] **[Differentiating true progression from pseudoprogression in glioblastomas: Dynamic contrast-enhanced MRI habitat analysis with parsimonious pharmacokinetic model | Neuro-Oncology Advances | Oxford Academic](https://academic.oup.com/noa/article/8/1/vdag254/9004991)**  
oup.com

[1855] **[Towards World Models in Biomedical Research](https://arxiv.org/html/2606.05925v1)**  
arxiv.org

[1856] **[arXiv:2407.00004v1 [q-bio.BM] 16 Apr 2024](https://arxiv.org/pdf/2407.00004?)**  
arxiv.org

[1857] **[Simulation-Based Study of NH3/H2-Dual Fueled HCCI Engine Performance: Effects of Blending Ratio, Equivalence Ratio, and Compression Ratio Using Detailed Chemical Kinetic Modeling](https://www.mdpi.com/2227-9717/13/7/2049)**  
mdpi.com

[1858] **[BioLM-NET: An Interpretable Deep Learning Model Combining Prior Biological Knowledge and Contextual LLM Gene Embeddings On Multi-Omics Data To Predict Disease](https://psb.stanford.edu/psb-online/proceedings/psb26/rifat.pdf)**  
stanford.edu

[1859] **[Artificial Intelligence Algorithms for Bone Mineral Density Prediction Based on DEXA-DICOM and CT-Images: A Review Approaches](https://ieeexplore.ieee.org/iel8/11257867/11257868/11258127.pdf)**  
ieee.org

[1860] **[Fully Automated Deep Learning Tool for Sarcopenia Assessment on CT: L1 Versus L3 Vertebral Level Muscle Measurements for Opportunistic Prediction of Adverse Clinical Outcomes | AJR](https://ajronline.org/doi/abs/10.2214/ajr.21.26486)**  
ajronline.org

[1861] **[How Artificial Intelligence Is Shaping Medical Imaging Technology: A Survey of Innovations and Applications - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10740686/)**  
nih.gov

[1862] **[Graph Representation Learning of Longitudinal Medical Imaging Trajectories for Treatment Response Prediction](https://arxiv.org/pdf/2607.04912)**  
arxiv.org

[1863] **[Towards interpretable drug interaction prediction via dual-stage attention and Bayesian calibration with active learning](https://search.proquest.com/openview/d546cf3efb60695450fbb12a9e40043d/1?pq-origsite=gscholar&cbl=2045934)**  
proquest.com

[1864] **[Strategy advancements in placental pharmacokinetics: from in vitro experiments to in silico prediction](https://www.frontiersin.org/journals/pharmacology/articles/10.3389/fphar.2025.1694886/full)**  
frontiersin.org

[1865] **[Small Heat Shock Proteins: Protein Aggregation Amelioration and Neuro- and Age-Protective Roles](https://www.mdpi.com/1422-0067/26/4/1525)**  
mdpi.com

[1866] **[PiDeeL: metabolic pathway-informed deep learning model for survival analysis and pathological classification of gliomas - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10663986/)**  
nih.gov

[1867] **[Hubertus PIETSCH | Bayer HealthCare, Leverkusen](https://www.researchgate.net/profile/Hubertus-Pietsch)**  
researchgate.net

[1868] **[Deep learning-quantified body composition from positron emission tomography](https://academic.oup.com/eurheartj/article-pdf/46/24/2336/62493023/ehaf131.pdf)**  
oup.com

[1869] **[CT-Based Body Composition Measures and Systemic Disease: A Population-Level Analysis Using Artificial Intelligence Tools in Over 100,000 Patients | AJR](https://ajronline.org/doi/10.2214/AJR.24.32216)**  
ajronline.org

[1870] **[HAB Central](https://habcentral.habcommunity.com/)**  
habcommunity.com

[1871] **[Recent Technical Advances in Accelerating the Clinical Translation of Small Animal Brain Imaging: Hybrid Imaging, Deep Learning, and Transcriptomics - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC8987112/)**  
nih.gov

[1872] **[Graph Neural Networks in Cancer and Oncology Research: Emerging and Future Trends - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10742144/)**  
nih.gov

[1873] **[Interpretable neural networks prioritize cancer driver genes from genome-wide dependency landscapes](https://journals.plos.org/ploscompbiol/article/file?id=10.1371/journal.pcbi.1014869&type=printable)**  
plos.org

[1874] **[Reducing radiomics errors in nasopharyngeal cancer via deep learning-based synthetic CT generation from CBCT](https://d-nb.info/137984939X/34)**  
d-nb.info

[1875] **[AI-based CT Body Composition Identifies Myosteatosis as Key Mortality Predictor in Asymptomatic Adults | Radiology](https://pubs.rsna.org/doi/abs/10.1148/radiol.222008)**  
rsna.org

[1876] **[RECOVERY OVER AGREEMENT: CROSS-VIEW MASKED GRAPH LEARNING FOR DRUG REPOSI- TIONING](https://openreview.net/pdf/65b37cd98aef1aa6877e73446508e482e6498592.pdf)**  
openreview.net

[1877] **[FlexCare: Leveraging Cross-Task Synergy for Flexible Multimodal Healthcare Prediction](https://arxiv.org/pdf/2406.11928)**  
arxiv.org

[1878] **[A Data-Centric Approach to Water Quality Prediction: Sample Size, Augmentation, and Model Performance with a Focus on Ammonium in a Tropical Wetland](https://www.mdpi.com/2073-4441/18/9/1043)**  
mdpi.com

[1879] **[[2310.16647] Achieving Constraints in Neural Networks: A Stochastic Augmented Lagrangian Approach](https://arxiv.org/abs/2310.16647)**  
arxiv.org

[1880] **[Between Rigor and Relevance: Why the EU Hta Guidelines on Indirect Comparisons Miss the Mark](https://www.preprints.org/manuscript/202506.0161/v1/download)**  
preprints.org

[1881] **[ICML 2025 Papers](https://icml.cc/virtual/2025/papers.html)**  
icml.cc

[1882] **[HyperACP: A cutting-edge hybrid framework for anticancer peptide classification via scalable feature extraction and adaptive neighbor-based synthesis | PLOS Computational Biology](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1013489)**  
plos.org

[1883] **[Conditional Validity for Adaptive Modality Acquisition: When the Policy Chooses Its Own Calibration Group](https://arxiv.org/pdf/2608.15520)**  
arxiv.org

[1884] **[Modality Dropout in Multimodal Learning](https://www.emergentmind.com/topics/modality-dropout)**  
emergentmind.com

[1885] **[Informative relational learning for adverse reaction prediction with enhanced generalization to novel drugs](https://academic.oup.com/bioinformatics/article-pdf/42/7/btag494/68683674/btag494.pdf)**  
oup.com

[1886] **[Myelofibrosis | Blood | American Society of Hematology](https://ashpublications.org/blood/article/141/16/1954/493326/Myelofibrosis)**  
ashpublications.org

[1887] **[A Multi-modal Fusion Framework Based on Multi-task Correlation Learning for Cancer Prognosis Prediction](https://arxiv.org/pdf/2201.10353)**  
arxiv.org

[1888] **[Scholarly Article or Book Chapter | Shared PRAME epitopes are T-cell targets in NUT carcinoma | ID: 0k225t04k | Carolina Digital Repository](https://cdr.lib.unc.edu/concern/articles/0k225t04k)**  
unc.edu

[1889] **[Association Between Communicative Participation and Psychosocial Factors in Patients With Voice Disorders - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC7758827/)**  
nih.gov

[1890] **[A Retention-Centric Framework for Continual Learning with Guaranteed Model Developmental Safety](https://arxiv.org/pdf/2410.03955)**  
arxiv.org

[1891] **[Constrained Entropic Unlearning: A Primal-Dual Framework for Large Language Models](https://arxiv.org/html/2506.05314v1)**  
arxiv.org

[1892] **[Evidential Fusion Network for Multimodal Survival Prediction Under Missing Modalities | MICCAI 2026 - Open Access](https://papers.miccai.org/miccai-2026/0355-Paper6476.html)**  
miccai.org

[1893] **[Type of the Paper (Article](https://www.mdpi.com/1424-8220/26/22/7290/pdf)**  
mdpi.com

[1894] **[Modality Dropout in Multimodal Learning](https://www.emergentmind.com/topics/modality-dropout-strategy)**  
emergentmind.com

[1895] **[NeurIPS Poster Flex-MoE: Modeling Arbitrary Modality Combination via the Flexible Mixture-of-Experts](https://neurips.cc/virtual/2024/poster/93993)**  
neurips.cc

[1896] **[A Multi-Scale Graph Neural Process with Cross-Drug Co-Attention for Drug-Drug Interactions Prediction](https://arxiv.org/pdf/2509.15256)**  
arxiv.org

[1897] **[Neutropenic Enterocolitis in Acute Myeloid Leukemia and Morbus Behcet: Pivotal Role of Medical Imaging and](https://iv.iiarjournals.org/content/invivo/39/5/3008.full.pdf)**  
iiarjournals.org

[1898] **[HyperCausal: A Multi-Task Causal Learning Framework for Cancer Drug Response Prediction](https://ieeexplore.ieee.org/iel8/11355913/11355975/11356459.pdf)**  
ieee.org

[1899] **[Beyond Convexity: Proximal-Perturbed Lagrangian Methods for Efficient Functional Constrained Optimization](https://arxiv.org/pdf/2406.17107)**  
arxiv.org

[1900] **[From Inference to Ritual: Why Frequentist Statistics Became Hard to Understand and Teach in Medicine - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13589657/)**  
nih.gov

[1901] **[A review of machine learning methods for imbalanced data challenges in chemistry | Chemical Science](https://pubs.rsc.org/sc/article/16/18/7637/909843/A-review-of-machine-learning-methods-for)**  
rsc.org

[1902] **[Downloads 2018](https://neurips.cc/Downloads/2018)**  
neurips.cc

[1903] **[Uncertainty-Aware Machine Learning for Predicting Axillary Lymph Node Metastasis Using Breast MRI - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13149346/)**  
nih.gov

[1904] **[Resilient Vision-Tabular Multimodal Learning under Modality Missingness](https://arxiv.org/pdf/2605.12031)**  
arxiv.org

[1905] **[Deep learning for cardiovascular management: optimizing pathways and cost control under diagnosis-related group models](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2025.1580445/pdf)**  
frontiersin.org

[1906] **[Structure-Agnostic Drug–Drug Interaction Prediction with MeSH Semantics and a Drug–Target](https://www.biorxiv.org/content/10.64898/2026.08.10.743843.full.pdf)**  
biorxiv.org

[1907] **[Neutropenic Enterocolitis in Acute Myeloid Leukemia and Morbus Behcet: Pivotal Role of Medical Imaging and Multidisciplinary Management in a Complex Clinical Case | In Vivo](https://iv.iiarjournals.org/content/39/5/3008)**  
iiarjournals.org

[1908] **[Graph machine learning for integrated multi-omics analysis](https://d-nb.info/1336393556/34)**  
d-nb.info

[1909] **[The inexact power augmented Lagrangian method for constrained nonconvex optimization](https://arxiv.org/pdf/2410.20153)**  
arxiv.org

[1910] **[Patient mistreatment, emotional exhaustion and work-family conflict among nurses: a moderated mediation model of social sharing of negative work events and perceived organizational support](https://pmc.ncbi.nlm.nih.gov/articles/PMC11429466/)**  
nih.gov

[1911] **[Bioethical challenges in the implementation of targeted anti-tumor therapies in low-resource settings: a perspective from Latin America](https://www.explorationpub.com/Journals/etat/Article/1002397)**  
explorationpub.com

[1912] **[A Novel Ensemble Method for Imbalanced Data Learning: Bagging of Extrapolation-SMOTE SVM](https://search.proquest.com/openview/03037833e1a8e42971eaa974348b1742/1?pq-origsite=gscholar&cbl=237303)**  
proquest.com

[1913] **[CausalDisenSeg: A Causality-Guided Disentanglement Framework with Counterfactual Reasoning for Robust Brain Tumor Segmentation U](https://arxiv.org/pdf/2604.13409)**  
arxiv.org

[1914] **[Overview of the Tox21 challenge dataset. | Download Scientific Diagram](https://www.researchgate.net/figure/Overview-of-the-Tox21-challenge-dataset_fig1_285593237)**  
researchgate.net

[1915] **[Heterogeneous Aligned Fusion for Survival Classification with Missing Modalities](https://raw.githubusercontent.com/mlresearch/v315/main/assets/zheng26a/zheng26a.pdf)**  
githubusercontent.com

[1916] **[From Research Frontier to Laboratory Bench: Design of a Four-Tier Experimental Teaching System for Multimodal Medical Image Inte](https://arxiv.org/pdf/2609.22790)**  
arxiv.org

[1917] **[Adverse Drug Reaction Detection with Drug Prediction Using BERT–LSTM–SVM | Journal of ICT Research and Applications](https://journals.itb.ac.id/index.php/jictra/article/view/27164)**  
itb.ac.id

[1918] **[Vision Transformer-Based Multilabel Survival Prediction for Oropharynx Cancer After Radiation Therapy - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC11161220/)**  
nih.gov

[1919] **[Juan Ramirez | alphaXiv](https://www.alphaxiv.org/@juan-ramirez)**  
alphaxiv.org

[1920] **[Statistical tests, P values, confidence intervals, and power: a guide to misinterpretations - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC4877414/)**  
nih.gov

[1921] **[Minimax Group Fairness: Algorithms and Experiments - Amazon Science](https://cdn.amazon.science/9d/a9/e085008e45b2b32b213786ac0149/minimax-group-fairness-algorithms-and-experiments.pdf)**  
amazon.science

[1922] **[Multimodal Deep Learning for Medical Image Analysis | Request PDF](https://www.researchgate.net/publication/396129843_Multimodal_Deep_Learning_for_Medical_Image_Analysis)**  
researchgate.net

[1923] **[CLoE: Expert Consistency Learning for Missing Modality Segmentation](https://arxiv.org/pdf/2603.09316)**  
arxiv.org

[1924] **[Resource-efficient Medical Image Segmentation Based on Self-supervised Learning and Dynamic Multimodal Sensor Fusion](https://sensors.myu-group.co.jp/sm_pdf/SM4399.pdf)**  
myu-group.co.jp

