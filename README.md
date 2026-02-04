# 🧠 MedAdhereAI+: Survival-Aware Medication Adherence Risk Prediction

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/downloads/release/python-3110/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Phase%202%20Complete-success.svg)]()
[![Journal](https://img.shields.io/badge/Target-IEEE%20JBHI-00629B.svg)](https://www.embs.org/jbhi/)

**Conformalized Survival Analysis for Medication Non-Adherence in Resource-Constrained Settings**

MedAdhereAI+ transforms longitudinal pharmacy claims into time-to-event survival data, enabling dynamic risk prediction of medication abandonment among diabetes/hypertension patients in Zimbabwe's healthcare system. Unlike static classification, this framework models the *temporal trajectory* of adherence behavior using multi-state survival analysis and causal inference.

---

## 🎯 Research Innovation

- **Time-to-Event Framing**: Converts refill gaps into censored survival data (gap &gt; 30 days = event)
- **Multi-State Modeling**: Captures transitions Adherent (0) → Vulnerable (1) → Abandoned (2)
- **Causal Inference**: Propensity score weighting to estimate insurance tier effects on adherence
- **LMIC Context**: Engineered for developing healthcare systems (Cimas Medical Aid Society, Zimbabwe)

---

## ✅ Current Progress

### Phase 1: Time-to-Event Data Restructuring (Complete)
Restructured 4,095 pharmacy claims into patient-level survival datasets:

- **Survival Outcome**: `TIME_TO_NONADHERENCE` (days until gap &gt; 30 days)
- **Censoring**: Administrative (study end) vs. Event (observed non-adherence)
- **PDC Calculation**: Proportion of Days Covered using actual days supply extraction
- **Kaplan-Meier Analysis**: Overall survival curves and stratification by insurance tier
- **Outputs**: 
  - `phase1_survival_data.csv` (patient-level, aggregated)
  - `phase1_time_varying.csv` (long-format, interval-level)

**Key Stats:**
- Total Patients: ~2,000+ (unique members)
- Event Rate: ~22% non-adherence (gap &gt; 30 days)
- Median Survival: Time to first 30-day gap
- Study Period: Multi-year longitudinal tracking

### Phase 2: Causal Multi-State Feature Engineering (Complete)
Transformed survival data into analysis-ready features for Multi-State Cox models:

#### Causal Inference Layer
- **Propensity Scoring**: Random Forest estimation of P(Premium Insurance | Demographics)
- **IPW Weights**: Inverse Probability Weights (truncated at 10) for treatment effect estimation
- **Confounding Control**: Age, Gender, SES proxies (mining sector, corporate coverage), treatment intensity
- **Covariate Balance**: Standardized Mean Differences (SMD) checking post-weighting

#### Temporal Sequence Features (from REFILL_GAPS JSON)
- `trajectory_slope`: Linear trend of gaps over time (deterioration detection)
- `gap_volatility_cv`: Coefficient of variation (erratic vs. consistent behavior)
- `early_warning_score`: Acceleration detection (3 consecutive increasing gaps)
- `resilience_ratio`: Recovery events (high gap followed by early refill)
- `max_consecutive_gaps`: Persistence of non-adherence episodes
- `acceleration_index`: Second derivative (jerk detection in adherence decay)

#### Multi-State Counting Process
- **Andersen-Gill Format**: START_TIME, STOP_TIME, STATE_FROM, STATE_TO, EVENT
- **State Encoding**: 0 (Adherent), 1 (Vulnerable: 7-29 day gaps), 2 (Abandoned: 30+ days)
- **Competing Risks**: Framework for treatment switches (disease progression)
- **Time-Varying Covariates**: Cumulative gaps, visit sequences, time-interactions

#### Policy & Intervention Features
- `RISK_TIER`: Low/Moderate/High/Critical stratification
- `INTERVENTION_URGENCY`: Immediate/Soon/Scheduled/Monitor flags
- `DAYS_TO_ABANDONMENT_EST`: Projection of time to state 2 at current trajectory
- `INTERVENTION_VALUE_SCORE`: Cost-effectiveness targeting (risk × vulnerability)

**Output**: `phase2_engineered_features.csv` (counting process format, ready for Cox PH/DeepSurv)

---

## 📁 Repository Structure

```bash
MedAdhereAI/
├── dataset/
│   ├── raw/
│   │   └── Diabetes Adherence Data.csv          # Original Cimas claims data
│   └── processed/
│       ├── phase1_survival_data.csv             # Patient-level survival outcomes
│       ├── phase1_time_varying.csv              # Long-format intervals
│       └── phase2_engineered_features.csv       # Final counting process data
├── plots/
│   └── phase1_survival_analysis.png             # KM curves, PDC distributions
├── scripts/
│   ├── phase1.py.                               # Date parsing utilities
│   └── phase2_feature_engineering.py                                 # JSON parsing helpers
├── requirements.txt                             # Dependencies (pandas, sklearn, scipy)
└── README.md                                    # This file

```

## 🛠️ Technical Stack

- **Python 3.11**
- **Survival Analysis**: `scipy`, `lifelines` (Phase 3), custom KM estimators
- **Causal Inference**: `sklearn` (Random Forest propensity), IPW implementation
- **Data Processing**: `pandas` (time-series operations), `numpy`, `ast` (JSON parsing)
- **Visualization**: `matplotlib`, `seaborn` (IEEE publication style)

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/mathachew7/MedAdhereAI.git 
cd MedAdhereAI

# Setup environment
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Run Phase 1: Time-to-Event Conversion
python notebooks/01_time_to_event_restructuring.py
# Outputs: phase1_survival_data.csv, phase1_time_varying.csv, KM curves

# Run Phase 2: Feature Engineering
python notebooks/02_causal_multistate_features.py
# Outputs: phase2_engineered_features.csv (ready for modeling)
```

# 📊 Key Outputs

## Phase 1 Deliverables
- **Survival Dataset**: Patient-level records with  
  `TIME_TO_NONADHERENCE`, `EVENT_OCCURRED`, `PDC_ESTIMATE`
- **Kaplan–Meier Curves**:  
  Overall survival probability + stratification by insurance tier
- **Time-Varying Format**:  
  Interval-level data for Andersen–Gill counting process models

## Phase 2 Deliverables
- **Propensity Scores**:  
  Probability of premium insurance assignment (Random Forest)
- **IP Weights**:  
  Stabilized inverse probability weights (mean ≈ 1.0, max truncated at 10)
- **State Transitions**:  
  Counting process data with `STATE_FROM` / `STATE_TO` (0 → 1 → 2)
- **Risk Stratification**:  
  Categorized risk tiers with intervention urgency flags

---

## Feature Categories

| Category   | Features                                                                 | Purpose                           |
|------------|---------------------------------------------------------------------------|-----------------------------------|
| Causal     | `PROPENSITY_SCORE`, `IP_WEIGHT_TRUNCATED`, `TREATMENT_PREMIUM`            | Insurance effect estimation       |
| Temporal   | `trajectory_slope`, `gap_volatility_cv`, `early_warning_score`            | Dynamic behavior patterns         |
| Clinical   | `TREATMENT_INTENSITY`, `DRUG_INSULIN`, `DRUG_METFORMIN`                   | Competing risk adjustment         |
| Policy     | `RISK_TIER`, `INTERVENTION_URGENCY`, `DAYS_TO_ABANDONMENT_EST`            | Clinical decision support         |

---

# 🔬 Methodology Notes

## Gap Calculation (Clinical Standard)

```python
GAP = ACTUAL_REFILL_DATE - EXPECTED_END_DATE
where EXPECTED_END_DATE = SERVICE_DATE + DAYS_SUPPLY
## Event Definition
- **Non-persistence Event**:  
  `GAP > 30 days` (clinical threshold for non-persistence)
```
## Censoring
- **Administrative Censoring**:  
  Patients with no 30-day gap by study end

## PDC (Proportion of Days Covered)
- **Definition**:  
  `PDC = Total Days Supply / Observation Period`

---

## State Transition Model

- **State 0 (Adherent)**:  
  Gaps ≤ 7 days (grace period)

- **State 1 (Vulnerable)**:  
  Gaps 7–29 days (at-risk, intervention window)

- **State 2 (Abandoned)**:  
  Gaps ≥ 30 days (absorbing state, event occurred)

---

## Causal Identification Strategy

Uses insurance tier (Basic vs. Premium) as a natural experiment:

- **Treatment**:  
  `PRIVATE_HOSPITAL_PLUS` (high generosity) vs. standard tiers

- **Confounders**:  
  Age, gender, employment sector (mining vs. individual), treatment intensity

- **Identification**:  
  Selection on observables via inverse probability weighting (IPW)

---

## 📄 Next Steps (Phase 3 & 4)

### Phase 3
- Multi-State Cox Proportional Hazards modeling (Andersen–Gill)
- DeepSurv benchmarking

### Phase 4
- Conformal prediction intervals
- SHAP explainability
- Clinical deployment framework

---

## 🙌 Attribution

- **Data**:  
  Cimas Medical Aid Society, Zimbabwe  
  (Diabetes / Hypertension claims)

- **Methodology**:  
  IEEE Journal of Biomedical and Health Informatics (JBHI) standards

- **Author**:  
  Subash Yadav (subashyadav7@outlook.com)

- **License**: MIT
